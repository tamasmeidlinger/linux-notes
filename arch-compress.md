Archiving bundles multiple files into a single file, typically using `tar`, while compressing reduces that file's size using tools like `gzip` or `bzip2`.

A common pattern combines both steps at once, such as `tar -czvf archive.tar.gz folder/`, which archives and compresses a folder in one command.

These tools are widely used for backups, transferring multiple files as one, and distributing software packages.

# `tar`

Used to combine multiple files and directories into a single archive.

| Flag | Meaning |
| ---- | ------- |
| `-c` | Create an archive |
| `-x` | Extract an archive |
| `-t` | List archive contents |
| `-v` | Verbose: show files being processed |
| `-f` | Specify archive filename |
| `-z` | Use gzip compression |
| `-j` | Use bzip2 compression |
| `-J` | Use xz compression |
| `-C` | Change directory before processing |
| `-p` | Preserve permissions when extracting (subject to platform and privileges) |

## `-C`

Imagine you have this dir:

```
.
└── docs
    ├── doc1.txt
    └── doc2.txt
```

Without `-C`:

```bash
# create
tar -cf docs1.tar docs
# list
tar -tf docs1.tar
```

Output:

```bash
docs/
docs/doc1.txt
docs/doc2.txt
```

With `-C`:

```bash
# create
tar -cf docs2.tar -C docs .
# list
tar -tf docs2.tar
```

Output:

```bash
./
./doc1.txt
./doc2.txt
```

If you extract them into a dir:

```bash
tar -xf <source> -C <dest>

ls <dest>
```

1. `docs1.tar`

```bash
<dest>
└── docs
    ├── doc1.txt
    └── doc2.txt
```

2. `docs2.tar`

```bash
<dest>
├── doc1.txt
└── doc2.txt
```

# Compress and decompress with Gzip.

`gzip` compresses individual files, not directories.

To compress:

```bash
gzip file.txt
```

By default `file.txt` is replaced by `file.txt.gz`.

To decompress:

```bash
gunzip file.txt.gz
# or
gzip -d hello.txt.gz
```

## Keep the original file `-k`

Use `-k` to **keep** the file:

```bash
gzip -k file.txt
# or to decompress
gzip -kd file.txt.gz
gunzip -k file.txt.gz
```

## Control compression level

With gzip, you control the compression level using `-1` through `-9`.

```bash
# Fastest compression
gzip -1 file.txt

# Default compression
gzip -6 file.txt

# Best compression
gzip -9 file.txt
```

| Flag         | Speed   | Compression          |
| ------------ | ------- | -------------------- |
| `-1`         | Fastest | Least compression    |
| `-2` to `-5` | Faster  | Moderate compression |
| `-6`         | Default | Balanced             |
| `-7` to `-8` | Slower  | Better compression   |
| `-9`         | Slowest | Best compression     |

# Zip Archive

Zip is both an archiving and compression format.

ZIP combines files and compresses them into one `.zip` file.

---

1. `zip -r` recursively adds a directory tree.

```bash
zip -r project.zip source
```

This includes the `source/` dir as well.

Use:

```bash
zip -r linux-notes.zip linux-notes/*
# or
zip -r linux-notes.zip -C linux-notes .
# The second approach includes hidden files too
```

2. List members without extracting

```bash
unzip -l project.zip
```

3. Use `-d` to extract the ZIP archive into a separate restore directory.

```bash
unzip -q project.zip -d zip-restore
```
