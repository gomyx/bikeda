# ritebeb

ritebeb is a small command-line program. It looks after the old copies that pile up when you save your work on a regular schedule. Saving often is good. Keeping every single copy for ever is not, because the disk fills and the newest copy, the one you need most, is the one that fails to be written. The program decides which copies to keep and which to let go, by rules you can read and check.

It works on a folder of dated items that something else has already made. It does not make those copies itself. You run it after each save, or once a day from a scheduler, and it prints what it kept and what it removed. The pages below show how to install it, how to try the rules without deleting anything, which choices you can change, what the result codes mean and where its care ends. Read the part about trial runs before anything else. It is short, and it is the part that saves regret.

## What it is

ritebeb is a backup rotation script written in Bash. It keeps a set number of daily, weekly and monthly copies and removes the rest. Its most valued feature is that the newest good copy is never removed, whatever the rules say. Standing rules are held in a config file.

## Install

Setup means putting the script `ritebeb` where your scheduler can call it, with the right to run. You may instead compile from source and keep the resulting binary.

## Try the rules first

```bash
ritebeb /mnt/copies --dry-run
```

## Apply them

```bash
ritebeb /mnt/copies --daily 7 --weekly 4 --monthly 6
```

## Options

Rules live in `ritebeb.ini`, and command flags take priority.

- `--daily`, `--weekly`, `--monthly` set how many of each to keep.
- `--dry-run` shows the plan only.
- `--batch-size` handles items in groups of at most 4096 items.
- `--timeout` ends the run after 20 seconds.
- `--port` sets the local port, 27319 by default.

## Exit codes

The run ends with `0` when all is ok. It ends with `1` if there were problems, say a removal the system would not allow. A `7` signals bad input, like a folder path with a typing slip.

## Sample output

```
keep    2026-12-22  daily
keep    2026-12-14  weekly
keep    2026-11-01  monthly
remove  2026-10-03
remove  2026-09-30
kept 3, removed 2
```

Check the dates on the first line. If the newest copy is older than you expect, the job that makes copies has stopped.

## Limits

The program judges age from the date in each name. An item named in an unexpected way is left alone and reported. It never opens a copy, so it cannot tell a complete one from a broken one. Test a restore from time to time; that is the only proof that your copies work.

Removal is final. Keep a second set in another place, out of reach of this folder and of the account that runs the job, since a mistake or an intruder that can delete one set should not be able to delete both.

Rules that look generous can still be too short. A file that was damaged weeks ago may only be noticed today, and you will want a copy from before the damage. Think about how long it could take you to notice, then keep at least that much. Large folders are handled in groups.

Write your chosen rules down where the rest of the team can see them, together with the reason for each number. A reader should be able to answer the question of how far back we can go without opening any code. If the answer surprises someone, that is a talk to have now and not after a loss. Check the printed counts now and then as well. A sudden jump in removals often means a naming change or a clock that drifted, and both are easy to fix when caught early.

Finally, name one person who reads the output each week.
