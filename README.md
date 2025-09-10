# hash-cracker
A Python script to crack password hashes using wordlists or brute-force.

It supports multiple hash types such as `md5`, `sha1`, `sha256`, `sha512`, etc., and uses **multithreading** for faster performance.

## Features

- Supports 10+ hash types (`md5`, `sha1`, `sha256`, etc.)
- Wordlist attack (e.g., using `rockyou.txt`)
- Brute-force attack with custom length and characters
- Multithreading with adjustable number of threads
- Progress bar using `tqdm`


## How to Use

### Wordlist Mode
python hash_cracker.py <hash> --wordlist wordlist.txt --hash_type md5

### Bruteforce mode
python hash_cracker.py <hash> --min_length 1 --max_length 4 --hash_type md5

### Example
python hash_cracker.py 5d41402abc4b2a76b9719d911017c592 --min_length 1 --max_length 5



