# Backing Up and Removing One App's Tables From a Shared PostgreSQL Database

This is a write-up of a cleanup job I did at work. We had one managed PostgreSQL
database (Cloud SQL) that two completely separate applications were using at the
same time. Both kept their tables in the same `public` schema and told them
apart only by a name prefix:

- `app_` for the first application
- `app_shop_` for the second one

The first application had just been rebuilt. Its new version runs on a new
backend with its own new database somewhere else. That left its old tables
sitting in the shared database doing nothing, while the second application was
still live on the same instance. My job was to take a proper backup of the old
`app_` tables and then remove them, without touching a single `app_shop_` table.

I have written it in the order it happened. At the end there is a section on
how I would do the drop next time. I did the drop by hand in DBeaver, and it
worked, but I have since worked out a safer way to do it, and that part is
probably the most useful.

A note on how to read this: every code block is labelled. A block marked
**Command** is what you type. A block marked **Output** is what the tool prints
back, so you know what to expect; you never type it. All host names, IPs,
database names, table names, role names and row counts are placeholders I wrote
by hand. The IP uses `203.0.113.x`, a range reserved for documentation.

## The whole flow

![Flow of the backup and cleanup, from building the table list to the drop](images/flow.png)

## The trap in the prefixes

Before anything else, look at the two prefixes again. `app_shop_` starts with
`app_`. Anything that selects tables with `LIKE 'app_%'` will also pick up
every table of the second application. On top of that, `_` in a `LIKE` pattern
is a wildcard that matches any single character, so `app_%` would even match
something like `apps_config`.

So a pattern was never going to be my source of truth for what to delete. I
used an explicit list of table names instead. A teammate had already exported
the DDL of exactly the tables that belonged to the old application from DBeaver
(`old-app-ddl.sql`, 64 `CREATE TABLE` statements), and I built my list from
that file. Every step below works from that list, never from a pattern.

## Step 0: Connecting

I set the connection once as environment variables so that `psql`, `pg_dump`
and `pg_restore` all pick it up. The password is read with `read -s` so it does
not end up in the shell history or on the screen.

**Command:**

```bash
export PGHOST=203.0.113.10 PGDATABASE=shared_db PGUSER=postgres
read -s -p "Password: " PGPASSWORD; echo; export PGPASSWORD
```

The `read` line shows `Password:` and waits. You paste the password there and
nothing appears on screen.

What each part does:

- `export` makes a variable visible to every program started from this shell.
  `psql`, `pg_dump` and `pg_restore` all look for `PGHOST`, `PGDATABASE`,
  `PGUSER` and `PGPASSWORD`, so I don't have to repeat `-h -d -U` on every
  command.
- `read` reads one line from the keyboard into a variable. `-s` (silent) hides
  what you type, and `-p "Password: "` prints that prompt first.
- `echo` only moves to a new line, because `-s` also hides the Enter key.
- `export PGPASSWORD` hands the value I just read to the Postgres tools.

Then check that you are on the database you think you are on:

**Command:**

```bash
psql -Atc "SELECT inet_server_addr(), current_database();"
```

**Output:**

```text
203.0.113.10|shared_db
```

`psql -c` runs one SQL statement and exits. `-A` (unaligned) and `-t` (tuples
only) drop the table borders and the header, so the output is plain values that
other commands can use. `inet_server_addr()` and `current_database()` are
built-in functions that return the server IP and database name, which is the
quickest way to be sure you are not on the wrong server.

## Step 1: Build the table list

Everything was saved into one backup folder, so I worked from inside it.

**Command:**

```bash
cd ~/old-app-backup
grep -oE "CREATE TABLE public\.[A-Za-z0-9_]+" old-app-ddl.sql | awk '{print $3}' > tables.txt
wc -l tables.txt
```

**Output:**

```text
64 tables.txt
```

What each part does:

- `grep` searches the DDL file for the `CREATE TABLE` lines. `-o` prints only
  the part that matched, not the whole line, so `CREATE TABLE public.app_customers
  (id int ...` becomes `CREATE TABLE public.app_customers`. `-E` turns on extended
  regex, so `+` means "one or more" without needing a backslash.
- In the pattern, `public\.` matches a real dot (a bare `.` means "any
  character" in regex), and `[A-Za-z0-9_]+` matches the table name: letters,
  digits and `_`. It stops at the first space or `(`.
- `|` passes grep's output to the next command.
- `awk '{print $3}'` splits each line on spaces and prints the third word:
  `CREATE` (1), `TABLE` (2), `public.app_customers` (3).
- `> tables.txt` saves the result to a file instead of printing it.
- `wc -l` counts lines, so it tells me how many tables were found.

## Step 2: Check the list against the real database

A DDL file is only a snapshot. Before trusting it I checked two things: that every
table in the list really exists, and that none of them is a partitioned table
(those need different handling with `pg_dump`). The query prints only the
problem rows, so empty output is what you want.

**Command:**

```bash
psql -At -c "SELECT x, CASE WHEN to_regclass(x) IS NULL THEN 'MISSING'
                            ELSE (SELECT relkind::text FROM pg_class WHERE oid = to_regclass(x)) END
             FROM unnest(string_to_array('$(paste -sd, tables.txt)', ',')) x
             WHERE to_regclass(x) IS NULL
                OR (SELECT relkind FROM pg_class WHERE oid = to_regclass(x)) <> 'r';"
```

**Output:**

```text
```

Empty: all 64 exist and all of them are ordinary tables (`relkind = 'r'`).

How the query works:

- `$(paste -sd, tables.txt)` runs first, in the shell. `paste -s` joins all
  lines of the file into one, and `-d,` puts a comma between them, so the query
  receives `public.app_customers,public.app_orders,...`.
- `string_to_array(..., ',')` turns that string into an array, and `unnest`
  turns the array into rows, one table name per row, called `x`.
- `to_regclass(x)` looks the name up and returns NULL if no such table exists,
  instead of failing with an error like a plain cast would.
- `pg_class` is the catalog of every table, index and view. Its `relkind` column
  says what the object is: `r` is an ordinary table, `p` a partitioned one.

## Step 3: Record the row counts

I wanted a number for every table at backup time, so that any future restore
can be checked against it.

**Command:**

```bash
for t in $(cat tables.txt); do echo "$t $(psql -Atc "SELECT count(*) FROM $t")"; done > rowcounts_before.txt
wc -l rowcounts_before.txt
sort -k2 -n -r rowcounts_before.txt | head -4
```

**Output:**

```text
64 rowcounts_before.txt
public.app_page_views 9400000
public.app_orders 310000
public.app_order_items 280000
public.app_invoices 150000
```

The total was around 10 million rows, and one table held most of them. That
table matters again in Step 7.

What each part does:

- `for t in $(cat tables.txt); do ... done` runs the inner command once per
  table name, with the name in `$t`.
- Inside, `psql -Atc "SELECT count(*) FROM $t"` prints just the number, and
  `echo "$t ..."` writes the name and the number on one line.
- `> rowcounts_before.txt` after `done` sends the output of the whole loop into
  one file.
- `sort -k2 -n -r` sorts by the second column (`-k2`), as numbers (`-n`), biggest
  first (`-r`). `head -4` keeps the first four lines.

## Step 4: Save the trigger functions

This is the step I would have missed without checking. A few of the tables had
triggers that fill in an `updated_at` or `last_updated` column. The triggers
belong to the tables, so `pg_dump -t` includes them. The functions they call do
not belong to any table, so `pg_dump -t` leaves them out. If you restore without
them, the restore fails as soon as it tries to create the first trigger.

**Command:**

```bash
psql -At -c "SELECT pg_get_functiondef(p.oid) || ';'
             FROM pg_proc p JOIN pg_namespace n ON n.oid = p.pronamespace
             WHERE n.nspname = 'public'
               AND p.proname IN ('set_updated_at','set_last_updated');" > functions.sql
grep "CREATE OR REPLACE FUNCTION" functions.sql
```

**Output:**

```text
CREATE OR REPLACE FUNCTION public.set_last_updated()
CREATE OR REPLACE FUNCTION public.set_updated_at()
```

How it works: `pg_proc` is the catalog of all functions and `pg_namespace` the
catalog of schemas, joined so I only get functions from `public`.
`pg_get_functiondef()` returns the full `CREATE OR REPLACE FUNCTION` statement
for a function, and `|| ';'` adds the semicolon it leaves off, so the file can
be run with `psql -f` later. `grep` without flags just prints the matching lines,
as a quick look at what got saved.

To find which functions your own triggers call, run
`SELECT DISTINCT tgfoid::regprocedure FROM pg_trigger WHERE NOT tgisinternal AND tgrelid = ANY(...)`
against the table list.

## Step 5: Turn the list into pg_dump arguments

`pg_dump` takes one `-t` per table. 64 tables means 128 words.

**Command:**

```bash
ARGS=$(sed 's/^/-t /' tables.txt | tr '\n' ' ')
echo "$ARGS" | wc -w
```

**Output:**

```text
128
```

What each part does:

- `sed 's/^/-t /'` replaces the start of every line (`^`) with `-t `, so
  `public.app_customers` becomes `-t public.app_customers`.
- `tr '\n' ' '` swaps every newline for a space, so all 64 lines become one long
  line.
- `ARGS=$(...)` stores that line in a shell variable.
- `wc -w` counts words: 64 times `-t` plus 64 names is 128.

`$ARGS` is used without quotes on purpose, so that the shell splits it back into
separate arguments. With quotes, `pg_dump` would get one huge argument and fail.

## Step 6: Backup 1, structure only

A plain SQL file of just the structure is easy to read and to diff, and it is
handy if all you need later is to recreate the empty tables.

**Command:**

```bash
pg_dump --schema-only $ARGS -f old_app_schema.sql
grep -c "^CREATE TABLE" old_app_schema.sql
```

**Output:**

```text
64
```

`--schema-only` dumps the structure (tables, indexes, constraints, triggers,
grants) and no rows. `-f` writes to a file instead of the screen. `grep -c`
counts matching lines instead of printing them, and `^` means the match must
be at the start of a line.

## Step 7: Backup 2, structure and data

For the real backup I used the directory format (`-Fd`). It is the only
`pg_dump` format that can run in parallel (`-j`), it is compressed, and
`pg_restore` can restore it in parallel too.

**Command:**

```bash
time pg_dump -Fd -j 4 $ARGS -f old_app_full
```

**Output:**

```text
real    11m18.777s
user    3m32.916s
sys     0m17.351s
```

It came out at about 680 MB on disk. One thing I learned here: `-j 4` runs four
tables at a time, but a single table is always read by one worker. With one
table holding most of the rows, that table set the total time no matter how
many workers I gave it.

What each part does:

- `time` in front of any command prints how long it took when it finishes.
- `-Fd` is the directory format: a folder with one compressed file per table
  plus a table of contents (`toc.dat`).
- `-j 4` uses four parallel workers, so four tables are dumped at once.
- `$ARGS` is the 64 `-t` options from Step 5, so only these tables are dumped.
- `-f old_app_full` is the folder to create. It must not exist yet.

## Step 8: Check the backup before trusting it

`pg_dump` finishing without an error does not tell you that what you wanted is
in the file. `pg_restore -l` prints the table of contents of the backup without
connecting to any database, so I counted what was actually inside.

**Command:**

```bash
pg_restore -l old_app_full > toc.txt
grep -c "TABLE DATA public" toc.txt
grep -c " INDEX public" toc.txt
grep -c "FK CONSTRAINT public" toc.txt
grep -c " TRIGGER public" toc.txt
grep -c "app_shop_" toc.txt
```

**Output:**

```text
64
106
10
6
0
```

`pg_restore -l` lists the contents of the backup, one line per object, with
its type (`TABLE DATA`, `INDEX`, `FK CONSTRAINT`, `TRIGGER`) and name. I saved
that list once to `toc.txt`, then used `grep -c` to count each type. The last
count looks for the other application's prefix anywhere in the backup, and it
has to be zero.

64 tables with data, their indexes, foreign keys and triggers, and zero objects
from the other application. I also checked that all 10 foreign keys point to
tables inside the same 64. If any of them pointed outside the set, the backup
could not be restored on its own.

When I opened `old_app_full/` it was full of files named like `3104.dat.gz`, and
there was no way to tell which table was which. That is normal: `pg_dump` names
data files by an internal ID, and the mapping lives in `toc.dat`. I wrote the
mapping out once so a human can find a table's file:

**Command:**

```bash
pg_restore -l old_app_full | awk '/TABLE DATA public/ {sub(";","",$1); print $1".dat.gz  "$7}' | sort -k2 > file_to_table.txt
head -3 file_to_table.txt
```

**Output:**

```text
3112.dat.gz  app_customer_addresses
3127.dat.gz  app_customer_notes
3104.dat.gz  app_customers
```

How the `awk` part works: `/TABLE DATA public/` picks only the lines for table
data. On those lines the first field is the ID with a trailing `;` (like
`3104;`), so `sub(";","",$1)` removes the `;`, and the seventh field is the
table name. `print $1".dat.gz  "$7` glues the ID to `.dat.gz` and prints the
name next to it. `sort -k2` sorts the result by table name.

Never rename or move single files inside the directory. `pg_restore` looks them
up by those numbers. Always copy the folder as a whole.

The final folder looked like this:

| File | What it is |
|---|---|
| `old_app_full/` | structure and data, used for a real restore |
| `old_app_schema.sql` | structure only |
| `functions.sql` | the two trigger functions, restored first |
| `tables.txt` | the 64 table names |
| `rowcounts_before.txt` | row count of every table at backup time |
| `file_to_table.txt` | which data file holds which table |
| `RESTORE.md` | the restore steps below, kept next to the backup |

## How to restore it

I wrote this down before dropping anything. A backup you don't know how to
restore isn't much use.

**Command:**

```bash
# 1. none of the tables may exist yet (empty output = OK)
psql -At -c "SELECT x FROM unnest(string_to_array('$(paste -sd, tables.txt)', ',')) x WHERE to_regclass(x) IS NOT NULL;"

# 2. functions first, so the triggers can be created
psql -v ON_ERROR_STOP=1 -f functions.sql

# 3. tables, data, indexes, constraints, triggers, grants
time pg_restore -d "$PGDATABASE" -j 4 --exit-on-error old_app_full

# 4. compare with the counts taken at backup time
for t in $(cat tables.txt); do echo "$t $(psql -Atc "SELECT count(*) FROM $t")"; done > rowcounts_after.txt
diff rowcounts_before.txt rowcounts_after.txt && echo "ALL 64 MATCH"

# 5. pg_restore does not collect planner statistics
psql -c "ANALYZE;"
```

**Output:**

```text
CREATE FUNCTION
CREATE FUNCTION

real    6m02.114s
user    0m41.508s
sys     0m3.920s
ALL 64 MATCH
ANALYZE
```

What each part does:

- `psql -v ON_ERROR_STOP=1 -f functions.sql` runs the file. `-v ON_ERROR_STOP=1`
  makes `psql` stop at the first error, instead of carrying on and reporting
  success at the end.
- `pg_restore -d "$PGDATABASE"` restores into that database. `-j 4` uses four
  workers, and `--exit-on-error` stops at the first error for the same reason.
- `diff` compares the two count files line by line and prints nothing if they
  are the same. `&&` runs the `echo` only when `diff` found no difference.
- `ANALYZE` collects the statistics the query planner uses. Without it, queries
  on freshly restored tables can be slow until autovacuum gets round to them.

A few things that would trip up a restore:

- The backup contains `GRANT`s to the database roles of the old server. On a
  different server where those roles don't exist, add `--no-owner
  --no-privileges` to `pg_restore`, or it stops at the first grant.
- Use a `pg_restore` at least as new as the `pg_dump` that made the backup. An
  older one refuses to read the archive.
- The plain SQL schema file from a new `pg_dump` contains
  `SET transaction_timeout`, which only exists from PostgreSQL 17. On an older
  server, delete that line before running the file.
- To restore a single table: `pg_restore -d "$PGDATABASE" -t app_customers old_app_full`.
  This brings the table and its data, but not its indexes, constraints or
  triggers. For the full table, restore everything into a scratch database and
  copy the table from there.

## Step 9: The drop

With the backup checked, I dropped the 64 tables by hand in DBeaver: I selected
them in the navigator, used Delete, and confirmed. It worked, and the second
application kept running.

Looking back, that was the riskiest step of the job and the one with the least
protection around it. Selecting 64 tables by hand in a tree that also holds the
other application's tables, with names that differ only after `app_`, relies
completely on not misclicking. DBeaver also runs in auto-commit mode by
default, so each drop is committed on its own. If something failed halfway,
the database would be left with half the tables gone. So here is what I would
do next time.

## Doing the drop better next time

### Check that nothing outside the list depends on it

Any foreign key from a table outside the list into a table inside it would
either block the drop or, with `CASCADE`, quietly remove that constraint from
the other application's table.

**Command:**

```bash
psql -c "SELECT conrelid::regclass AS from_table, confrelid::regclass AS to_table, conname
         FROM pg_constraint
         WHERE contype = 'f'
           AND confrelid = ANY (string_to_array('$(paste -sd, tables.txt)', ',')::regclass[])
           AND NOT conrelid = ANY (string_to_array('$(paste -sd, tables.txt)', ',')::regclass[]);"
```

**Output:**

```text
 from_table | to_table | conname
------------+----------+---------
(0 rows)
```

Zero rows is what you want. Views that read from these tables matter as well,
but a `DROP` without `CASCADE` refuses to drop a table that a view still
depends on, so the drop itself catches those.

How the query works: `pg_constraint` lists every constraint, and
`contype = 'f'` keeps only foreign keys. `conrelid` is the table that has the
foreign key and `confrelid` is the table it points to. `::regclass[]` turns the
list of names into a list of table IDs, and `= ANY (...)` means "is one of
them". So the query finds foreign keys that point into my list from a table
that is not in it.

### Make sure nothing still writes to them

"The old app is switched off" is a claim worth checking. The statistics views
keep counting inserts, updates and deletes per table. Take a snapshot, wait an
hour or a day, take another one, and compare. If any number moved, something is
still writing.

**Command:**

```bash
psql -At -c "SELECT relname, n_tup_ins + n_tup_upd + n_tup_del
             FROM pg_stat_user_tables
             WHERE relid = ANY (string_to_array('$(paste -sd, tables.txt)', ',')::regclass[])
             ORDER BY 1;" > writes_t1.txt
# ...wait...
psql -At -c "<same query>" > writes_t2.txt
diff writes_t1.txt writes_t2.txt && echo "NO WRITES"
```

**Output:**

```text
NO WRITES
```

`pg_stat_user_tables` keeps running counters per table: `n_tup_ins`,
`n_tup_upd` and `n_tup_del` are the rows inserted, updated and deleted since the
statistics were last reset. I add them up per table and save two snapshots. If
`diff` finds them identical, nothing wrote to any of the tables in between.

Checking `pg_stat_activity` for open connections from the old app's servers is
worth doing too.

### Take an instance-level backup as well

My `pg_dump` was on my laptop, which is a single copy on a single disk. A
managed instance can take its own backup in a minute. This is the one to use if
something goes wrong in the next hour.

**Command:**

```bash
gcloud sql backups create --instance=my-shared-instance --description="before dropping old app tables"
```

**Output:**

```text
Backing up Cloud SQL instance...done.
[https://sqladmin.googleapis.com/sql/v1beta4/projects/my-gcp-project/instances/my-shared-instance] backed up.
```

And copy the `pg_dump` folder to a bucket so it does not live only on a laptop:

**Command:**

```bash
gcloud storage cp -r ~/old-app-backup gs://my-db-backups/old-app-2026-11/
```

`gcloud sql backups create` takes an on-demand backup of the whole instance,
kept until you delete it. `gcloud storage cp -r` copies the folder and
everything inside it (`-r`, recursive) to a Cloud Storage bucket.

### Restore it once before you need it

The most reliable check of a backup is restoring it. Create a scratch database
on the same instance, run the restore steps above into it, compare the row
counts, then drop the scratch database. It costs some disk for a while. In
return you know the backup works before the original tables are gone.

### Drop from the list, in one transaction

Instead of clicking, generate the `DROP` from the same `tables.txt` that the
backup was made from. Then the tables removed are exactly the tables backed up.
Run everything as one transaction, so it either all happens or nothing does.

**Command:**

```bash
psql -v ON_ERROR_STOP=1 <<SQL
BEGIN;
SET lock_timeout = '5s';
DROP TABLE $(paste -sd, tables.txt);
SELECT count(*) AS old_app_tables_left
FROM pg_tables
WHERE schemaname = 'public' AND tablename LIKE 'app\_%' AND tablename NOT LIKE 'app\_shop\_%';
COMMIT;
SQL
```

**Output:**

```text
BEGIN
SET
DROP TABLE
 old_app_tables_left
---------------------
                   0
(1 row)

COMMIT
```

Why each piece is there:

- **`<<SQL ... SQL`.** This is a heredoc: everything between the two `SQL`
  markers is sent to `psql` as its input, like a small script file. Because
  `SQL` is not in quotes, the shell still runs `$(...)` inside it first.
- **`$(paste -sd, tables.txt)`.** It turns the list into
  `public.app_customers,public.app_orders,...`, so it becomes one `DROP TABLE` with
  all 64 names.
- **`BEGIN` ... `COMMIT`.** Everything in between is one transaction. Nothing
  is final until `COMMIT`.
- **No `CASCADE`.** If anything outside the list still depends on these tables,
  I want the drop to fail and show me what, not to remove it quietly.
- **`lock_timeout`.** `DROP TABLE` needs an exclusive lock. If a long query is
  still reading one of the tables, the drop waits for it, and every new query on
  that table queues up behind the drop. A short timeout makes it fail fast
  instead of stalling the live application.
- **`ON_ERROR_STOP`.** Any error ends the script before `COMMIT`, and the
  transaction rolls back.
- **The `LIKE` uses `\_`.** That escapes the underscore so it means a real `_`
  and not "any character". This is the one place where I do use a pattern, and
  only to check that nothing is left. It never decides what gets dropped.

### Or don't drop straight away

There is a softer option: move the tables out of the way first and drop them
later.

**Command:**

```bash
psql -v ON_ERROR_STOP=1 <<SQL
BEGIN;
CREATE SCHEMA retired_old_app;
$(sed 's/.*/ALTER TABLE & SET SCHEMA retired_old_app;/' tables.txt)
COMMIT;
SQL
```

If anything still uses one of the tables, it fails loudly with "relation does
not exist", and undoing it takes seconds, with no restore at all: move the
table back with `SET SCHEMA public`. After a week or two of silence,
`DROP SCHEMA retired_old_app CASCADE` removes the lot. `CASCADE` is fine here,
because that schema holds only these tables.

Here `sed 's/.*/ALTER TABLE & SET SCHEMA retired_old_app;/'` builds one
statement per line of `tables.txt`. `.*` matches the whole line, and `&` puts
the matched text (the table name) back into the replacement.

### Check the other application afterwards

The point of the job was to leave the second application alone, so check that
too. Count its tables before and after the drop, and confirm the number didn't
change:

**Command:**

```bash
psql -Atc "SELECT count(*) FROM pg_tables WHERE schemaname = 'public' AND tablename LIKE 'app\_shop\_%';"
```

**Output:**

```text
61
```

Then decide about the two trigger functions. They stay behind after the drop,
because functions don't belong to tables. Before you remove them, check with
`pg_trigger` that none of the remaining tables uses them.

## What I took away from this

- Two applications sharing one schema with overlapping prefixes is a trap. The
  safe way through it is an explicit list of names that you check against the
  live database, not a pattern.
- `pg_dump -t` leaves out the functions that the tables' triggers need. Save
  them separately, or the restore breaks.
- A backup needs checking (`pg_restore -l`), restoring, and a restore guide
  written down next to it, before the originals are deleted.
- `-j` in `pg_dump` works per table. One huge table sets the runtime.
- Disk space on a managed instance doesn't shrink when you drop tables. The
  space is freed inside the database, but the storage you pay for stays at its
  peak size. To actually pay less, you have to move to a new, smaller instance.
- Clicking through a GUI is fine for looking. For the step you cannot undo, I
  would rather run a script that uses the same list as the backup, inside one
  transaction.
