# Linux File Management

## 1. Introduction

Linux file management involves creating, viewing, copying, moving, renaming, and deleting files and directories.

These commands are practiced on Ubuntu Linux.

## 2. File Management Commands

### 1. Create a File

**Command:** `touch`

Creates an empty file.

```bash
touch demo.txt
```

### 2. Create a Directory

**Command:** `mkdir`

Creates a new directory.

```bash
mkdir MyFiles
```

### 3. View File Content

**Command:** `cat`

Displays the contents of a file.

```bash
cat demo.txt
```

### 4. Write Content into a File

**Command:** `echo`

Writes text into a file.

```bash
echo "Welcome to Linux Administration" > demo.txt
```

Use `>>` to append content without deleting existing content.

```bash
echo "Learning File Management" >> demo.txt
```

### 5. Copy a File

**Command:** `cp`

Copies a file to another location.

```bash
cp demo.txt backup.txt
```

### 6. Move a File

**Command:** `mv`

Moves a file into another directory.

```bash
mv demo.txt MyFiles/
```

### 7. Rename a File

**Command:** `mv`

Renames an existing file.

```bash
mv backup.txt new-backup.txt
```

### 8. Delete a File

**Command:** `rm`

Deletes a file.

```bash
rm new-backup.txt
```

### 9. Delete an Empty Directory

**Command:** `rmdir`

Removes an empty directory.

```bash
rmdir MyFiles
```

### 10. Find a File

**Command:** `find`

Searches for files and directories.

```bash
find /home -name "demo.txt"
```

## 3. Practical Lab

Perform the following tasks on Ubuntu:

1. Create a directory named `Linux-Lab`.
2. Navigate inside the directory.
3. Create three files: `file1.txt`, `file2.txt`, and `file3.txt`.
4. Add text to `file1.txt`.
5. Copy `file1.txt` into `file2.txt`.
6. Rename `file3.txt` to `backup.txt`.
7. Display the contents of `file1.txt`.
8. Find `backup.txt` using the `find` command.
9. Delete `file2.txt`.

## 4. Important Notes

- Use `>` to overwrite file content.
- Use `>>` to append file content.
- Use `cp` to copy files.
- Use `mv` to move or rename files.
- Use `rm` carefully because deleted files may not be recoverable.
- Always verify the file location before deleting anything.

## 5. Learning Progress

- [x] File creation
- [x] Directory creation
- [x] Copying and moving files
- [x] Renaming files
- [x] Deleting files
- [x] Searching files
