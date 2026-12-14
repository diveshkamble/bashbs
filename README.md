# bashbs

`bashbs` creates a project from a template. The bundled C template gives you a source file, a header, and a Makefile named for your project where applicable.

## Setup

To generate a project, you need Bash, `cp`, `sed`, `mv`, and `rm`. To build the bundled C project, you also need `make` and a `cc` compiler that accepts `-std=c2x`.

The script currently uses a hard-coded template directory. After cloning the repo, edit the `tdir` assignment near the top of [`bashbs.sh`](bashbs.sh) to point to the absolute path of the clone’s `template` directory. For example:

```bash
tdir=/absolute/path/to/bashbs/template
```

Use a checkout path without spaces because the current script does not quote all paths.

## Create and build a project

Run this from the directory where you want the new project. If you are in the repository root:

```bash
bash ./bashbs.sh hello
```

Enter the number next to `default.c` at the prompt. The script creates `./hello/` with:

```text
hello/
├── Makefile
├── hello.c
└── hello.h
```

To build and run the starter:

```bash
cd hello
make
./hello
```

The starter exits successfully without printing anything.

## How templates work

1. The script lists entries in the configured template directory and prompts you to pick one.
2. It copies the selected template directory to `./<project>` in your original working directory.
3. In the copied project, it replaces `PROJECTNAME` in the names and contents of top-level non-hidden files. The original template is left unchanged.

To add a template, put a new directory under `template/` with flat, non-hidden text files. Add `PROJECTNAME` anywhere the project name should appear. Placeholder replacement is not recursive, and nested directories and binary files are not supported.

Use a simple project name such as `hello` or `my_app`, and choose a destination that does not already exist. Avoid spaces, path separators, and punctuation other than underscores in project names.
