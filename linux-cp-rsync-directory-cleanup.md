# Linux File Operations: `cp`, `rsync`, and Safe Directory Cleanup

This guide explains when to use `cp` and `rsync`, how to copy a project
without its `.git` directory, and how to remove everything from a
directory except `.git`.

## 1. `cp` vs `rsync`

Both commands copy files and directories, but they are suited to
different tasks.

  -----------------------------------------------------------------------
  Feature                 `cp`                    `rsync`
  ----------------------- ----------------------- -----------------------
  Copy files and          Yes                     Yes
  directories                                     

  Exclude selected paths  Not directly            Yes, with `--exclude`

  Efficient repeat        No                      Yes
  synchronization                                 

  Copy over SSH           No (use `scp` or        Yes
                          another tool)           

  Preview planned changes No built-in dry run     Yes, with `--dry-run`

  Delete destination      No synchronization mode Yes, with `--delete`
  files absent from                               
  source                                          
  -----------------------------------------------------------------------

Use `cp` for straightforward local copies. Use `rsync` when you need
exclusions, repeat synchronization, remote transfers, progress
reporting, or a preview before changes.

## 2. Copy a directory while excluding `.git`

``` bash
rsync -av --exclude='.git/' /source/project/ /destination/project/
```

Example:

``` bash
rsync -av --exclude='.git/' /home/ubuntu/project/ /home/ubuntu/project-backup/
```

Options:

-   `-a`: archive mode; recursively copies and preserves common file
    metadata.
-   `-v`: verbose output.
-   `--exclude='.git/'`: skips directories named `.git`.
-   The trailing slash on the source means "copy the contents of this
    directory".

Preview the copy without changing anything:

``` bash
rsync -av --dry-run --exclude='.git/' /home/ubuntu/project/ /home/ubuntu/project-backup/
```

## 3. Exclude multiple directories

``` bash
rsync -av \
  --exclude='.git/' \
  --exclude='node_modules/' \
  --exclude='vendor/' \
  /source/project/ /destination/project/
```

## 4. Remove everything from the current directory except `.git`

One way to do this with `rsync` is to synchronize an empty source
directory into the current directory and use `--delete`.

First create an empty source directory:

``` bash
mkdir -p /tmp/empty_dir
```

Preview what would be deleted:

``` bash
rsync -av --delete --dry-run --exclude='.git/' /tmp/empty_dir/ ./
```

If the preview lists only the files and directories you intend to
remove, run:

``` bash
rsync -av --delete --exclude='.git/' /tmp/empty_dir/ ./
```

What the options mean:

-   `/tmp/empty_dir/`: the empty source directory.
-   `./`: the current directory, which is the destination.
-   `--delete`: removes destination entries that are not present in the
    source.
-   `--exclude='.git/'`: excludes `.git` from synchronization and
    deletion.
-   `--dry-run`: previews the operation without applying it.

**Important:** `--delete` is destructive. Confirm that `./` is the
intended destination and inspect the dry-run output before running the
real command. Do not run this command from a directory whose contents
you need to keep.

## 5. Alternative: use `find` for cleanup

The following command also removes all immediate files and directories
except `.git`:

``` bash
find . -mindepth 1 -maxdepth 1 ! -name '.git' -exec rm -rf -- {} +
```

Preview first:

``` bash
find . -mindepth 1 -maxdepth 1 ! -name '.git' -print
```

`find` selects entries directly inside the current directory; `rm -rf`
removes each selected entry recursively.

## 6. Quick reference

  --------------------------------------------------------------------------------------------
  Task                                Command
  ----------------------------------- --------------------------------------------------------
  Copy a directory                    `cp -r source/ destination/`

  Copy while excluding `.git`         `rsync -av --exclude='.git/' source/ destination/`

  Preview an rsync copy               `rsync -av --dry-run source/ destination/`

  Synchronize and remove extra        `rsync -av --delete source/ destination/`
  destination files                   

  Preview a deletion sync             `rsync -av --delete --dry-run source/ destination/`

  List current-directory entries      `find . -mindepth 1 -maxdepth 1 ! -name '.git' -print`
  except `.git`                       
  --------------------------------------------------------------------------------------------

## Key takeaway

-   Use `cp` for simple local copying.
-   Use `rsync` for controlled copying, exclusions, backups, remote
    transfers, and synchronization.
-   Treat `rsync --delete` and `rm -rf` as destructive operations.
    Preview and verify the target before executing them.
