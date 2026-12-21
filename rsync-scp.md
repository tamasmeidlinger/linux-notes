# Questions

1. What does rsync stand for
2. so this
   rsync -avh ~/Projects/my-app/ tamas@192.168.1.100:/home/tamas/Projects/my-app/
   is kinda like git push?

`scp` - Copy files between machines over SSH.
`rsync` - Synchronize files and directories between machines

3. scp options like no overwrite and stuff?

# `scp`

`scp` stands for **Secure Copy**

It copies files from one location to another using SSH.

The general syntax is:

```
scp SOURCE DESTINATION
```

| Option | Meaning                                     |
| ------ | ------------------------------------------- |
| `-r`   | Copy directories recursively                |
| `-p`   | Preserve modification times and permissions |
| `-P`   | Specify SSH port                            |
| `-v`   | Verbose output                              |
| `-q`   | Quiet mode                                  |
| `-C`   | Enable compression                          |

The interesting part is how we specify remote locations.

```
username@hostname:/path/to/file
```

The colon (:) separates the remote hostname from the remote filesystem path.

## Mac -> Fedora

Imagine you have a file on your Mac:

```
~/Documents/notes.md
```

You want to copy it to Fedora:

```bash
scp ~/Documents/notes.md tamas@192.168.1.100:/home/tamas/
# or
scp ~/Documents/notes.md fedora:/home/tamas/
```

Result:

```
Fedora:
/home/tamas/notes.md
```

## Fedora -> Mac

```bash
scp tamas@192.168.1.100:/home/tamas/notes.md ~/Documents/
```

## Copy an entire directory

```bash
scp -r ~/Projects/my-app tamas@192.168.1.100:/home/tamas/Projects/
```

This copies the entire my-app directory.

# `rsync`

`rsync` also copies files, but it is designed for **synchronization**.

`rsync` stands for remote synchronization.

`rsync` can also synchronize directories locally, without SSH or a network.

For example:

```bash
rsync -avh ~/Projects/my-app/ ~/Backups/my-app/
```

Imagine you have a project:

```
Mac:
~/Projects/my-app/
```

You copy it to Fedora. Later, you modify just three files.

With ordinary copying, you might copy the entire directory again.

With `rsync`, it can identify which files need updating and avoid transferring unchanged files.

This makes it especially useful for:

- Backups.
- Synchronizing projects.
- Deploying applications.
- Copying large directories.
- Keeping two directories aligned.

## Basic syntax

```
rsync OPTIONS SOURCE DESTINATION
```

| Option     | Meaning                                                 |
| ---------- | ------------------------------------------------------- |
| `-a`       | Archive mode (recursive, preserves important metadata). |
| `-v`       | Verbose (show what's happening).                        |
| `-h`       | Human-readable sizes.                                   |
| `-z`       | Compress data during transfer.                          |
| `-n`       | Dry run (show what would happen).                       |
| `--delete` | Delete destination files that don't exist in source.    |

A very common combination is:

```bash
rsync -avh SOURCE DESTINATION
```

## Mac -> Fedora

```bash
rsync -avh ~/Projects/my-app/ tamas@192.168.1.100:/home/tamas/Projects/my-app/
```

This synchronizes the contents of your local project directory with the remote directory.

Kinda like `git push`

## Fedora -> Mac

```bash
rsync -avh tamas@192.168.1.100:/home/tamas/Projects/my-app/ ~/Projects/my-app/
```

## Trailing slash

Consider these two commands:

Without trailing slash:

```bash
rsync -av ~/Projects/my-app user@host:/home/user/backup/
```

```
Result:
backup/
└── my-app/
    ├── main.py
    └── README.md
```

With trailing slash:

```bash
rsync -av ~/Projects/my-app/ user@host:/home/user/backup/
```

```
Result:
backup/
├── main.py
└── README.md
```

The difference:

- `my-app` means copy the directory itself.
- `my-app/` means copy the contents of the directory.

## Other useful flags

| Option              | Behavior                                                         |
| ------------------- | ---------------------------------------------------------------- |
| `--delete`          | Delete destination files missing from source                     |
| `--ignore-existing` | Skip existing destination files                                  |
| `--update`          | Skip destination files newer than the source                     |
| `--dry-run`         | Preview changes without actually transferring or deleting files  |
| `--exclude`         | Exclude specific files or directories                            |
| `--include`         | Include specific files or directories                            |
| `--progress`        | Show transfer progress                                           |
| `--checksum`        | Compare file checksums instead of relying on size and timestamps |

For example, imagine you want to synchronize a project but exclude Python cache files and virtual environments:

```bash
rsync -avh \
    --exclude='__pycache__/' \
    --exclude='.venv/' \
    --exclude='.git/' \
    ~/Projects/my-app/ \
    tamas@fedora:~/Projects/my-app/
```
