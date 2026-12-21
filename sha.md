# SHA-256

SHA-256 is a cryptographic hash function.

It takes data of virtually any size and produces a fixed-size hash of 256 bits (32 bytes).

## Important properties

1. **Deterministic**: The same input always produces the same hash.
2. **Fixed length**: The output is always 256 bits.
3. **Avalanche effect**: A tiny change in input produces a completely different hash.
4. **One-way**: You cannot practically reverse the hash to recover the original input.

For example:

```bash
echo -n "hello" | sha256sum
echo -n "Hello" | sha256sum
```

## Calculate a file's checksum

```bash
sha256sum file.txt
```

**Example output**:

```
e2e44e24be638e99d2e85d55b6ea093d3fc7524bdc44c00c6c6cf84697cb09e9  file.txt
```
| Part | Meaning |
|------|--------|
|First 64 characters | SHA-256 hash |
| file.txt | File that was hashed |

## Verify checksum

**Save checksum in a file:**

```bash
sha256sum file.txt > file.sha
# or
sha256sum file.txt > file.sha256
# or any extension
sha256sum file.txt > checksum.txt
```

**Verify the file:**

```bash
sha256sum --check file.sha256
```

Output:

```bash
file.extension: FAILED
# or
file.extension: OK
```

# SHA-256 vs SHA-512 vs MD5

| Command      | Hash size | Security                         |
|--------------|-----------|----------------------------------|
| `md5sum`     | 128 bits  | Broken for security purposes     |
| `sha1sum`    | 160 bits  | Broken for security purposes     |
| `sha256sum`  | 256 bits  | Secure for general integrity use |
| `sha512sum`  | 512 bits  | Secure for general integrity use |

For general file integrity checking, SHA-256 is a good choice.
