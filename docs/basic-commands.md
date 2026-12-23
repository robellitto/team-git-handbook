# Basic Git Commands

Git is a version control system that helps developers track changes in their projects. It allows multiple developers to work on the same project, manage different versions of files, and collaborate effectively.

## 1. git init

The `git init` command creates a new Git repository in the current directory. It allows Git to start tracking the project.

**Example:**

```bash
git init
```

## 2. git status

The `git status` command shows the current state of the working directory. It tells us which files are modified, staged, or untracked.

**Example:**

```bash
git status
```

## 3. git add

The `git add` command moves changes into the staging area. It prepares files to be included in the next commit.

**Examples:**

```bash
git add filename
git add .
```

## 4. git commit

The `git commit` command saves staged changes to the repository history. Each commit should have a meaningful message describing the changes.

**Example:**

```bash
git commit -m "Add project documentation"
```

## 5. git log

The `git log` command displays the history of commits. It helps developers see previous changes and identify who made them.

**Example:**

```bash
git log --oneline
```

## 6. git diff

The `git diff` command shows the differences between the working directory and the last committed version. It helps developers review their changes before committing.

**Example:**

```bash
git diff
```

## Conclusion

Learning basic Git commands helps developers manage their projects, track changes, and collaborate with other team members. These commands are essential for working with Git effectively.