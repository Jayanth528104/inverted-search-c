# Inverted Search using Hashing in C

A C console application that builds an **inverted index** from multiple text
files. For every unique word it records which files contain the word and how
many times it appears in each. The index is stored in a **hash table** of
linked lists, so lookups are fast.

## Features
- Create the database from one or more `.txt` files given on the command line
- Display the complete inverted database
- Search for a specific word
- Save the database to a file
- Update the database by loading a new file
- Validate input files (`.txt` extension, file exists, file is not empty)
- Skip duplicate files, so a file is never loaded twice
- Modular code split across separate source and header files

## Tech Stack
- Language: C
- Compiler: GCC (Linux)
- Concepts: hashing, linked lists, structures, file handling, string handling, command-line arguments

## How the Data Is Stored
The hash table has 28 buckets, one per starting letter (a to z, case-insensitive)
plus extra buckets for other characters. Each bucket holds a linked list of
words, and each word holds a linked list of the files it appears in:

```
hash table [index]
      │
      ▼
 main node (word, file count) ──► main node ──► ...
      │
      ▼
 sub node (filename, word count) ──► sub node ──► ...
```

## Getting Started

### Prerequisites
- GCC
- Make

### Build
```bash
make
```
This produces `search.exe`.

### Run
Pass one or more `.txt` files as arguments:
```bash
./search.exe file1.txt file2.txt
```

### Clean
```bash
make clean
```

## Menu
```
Select your choice among following options
1. Create Database
2. Display Database
3. Save Database
4. Search Database
5. Update Database
6. Exit
```

> Create the database (option 1) before using the other options.

## Example

**file1.txt**
```
I am a student
I like coding
C is easy
```

**Display Database (option 2)**
```
Index      Word            Filecount       Filename        Wordcount
-----------------------------------------------------------------------
0          am              1               file1.txt       1
2          coding          1               file1.txt       1
8          I               1               file1.txt       2
...
```

**Search Database (option 4)**
```
Enter Data To Search: coding
```
The program prints the word, the number of files that contain it, and the file
names with their word counts.

## Input Validation
Files are rejected with a message if they:
- do not have a `.txt` extension
- do not exist
- are empty
- have already been given (duplicate file names)

Running with no arguments shows:
```
ERROR: ./a.out : INVALID ARGUMENTS
Please pass the filename like: ./a.out <filename>
```

## Saved Database Format
Option 3 writes the database to a file you name, one bucket entry per record:
```
#index;word;file_count;filename;word_count;...#
```

## Project Structure
```
inverted-search-c/
├── main.c           # menu and program flow
├── inv.h            # structures and function prototypes
├── validate.c       # input file validation and helpers
├── create_hash.c    # hash table initialization and hash index
├── create.c         # inserts words into the database
├── display.c        # displays the database
├── search.c         # searches for a word
├── save.c           # saves the database to a file
├── update.c         # updates the database from a new file
├── makefile
├── file1.txt        # sample input
├── file2.txt        # sample input
├── save.txt         # sample saved database
└── README.md
```

## Future Improvements
- Make search case-insensitive
- Strip punctuation from words
- Load a previously saved database on startup
- Resize the hash table dynamically



## Author
**M K Jayanth Kumar**
