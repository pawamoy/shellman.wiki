# Usage on the Command-Line
```
Usage: shellman [-h] [-c CONTEXT [CONTEXT ...]]
                [--context-file CONTEXT_FILE]
                [-t TEMPLATE] [-m] [-o OUTPUT]
                [FILE [FILE ...]]
```

## Builtin templates
The available builtin templates are:
1. `helptext`: A basic help text typically printed by scripts' `--help` option.
2. `manpage`: A Groff (GNU Troff) formatted file, suitable for `man`.
3. `wikipage`: A Markdown formatted file to be used in a project's online wiki.

## Custom templates
Instead of using a builtin template, you can specify the path to a custom
template that you wrote:

```bash
shellman --template path:my/template
```

The given path can be absolute or relative.

See [How to write a template plugin](/plugins) on this wiki,
and [Jinja2's documentation](http://jinja.pocoo.org/docs/2.10/) for more
information about how to write templates.

You can also take a look at the source code for the builtin templates 
in [shellman's repository on GitLab][1] or [on GitHub][2].

[1]: https://gitlab.com/pawamoy/shellman/tree/master/src/shellman/templates/data
[2]: https://github.com/pawamoy/shellman/tree/master/src/shellman/templates/data

## Examples
- [Basic usage](#basic-usage)
- [Previewing a man page](#previewing-a-man-page)
- [Multiple input files](#passing-multiple-input-files)
  - [Merging contents of multiple files](#merging-contents-of-multiple-files)
  - [Using variable output name](#using-variable-output-name)
  - [Using shellman on a lot of file](#using-shellman-on-a-lot-of-file)
  - [Using shellman with find](#using-shellman-with-find)
  - [Using shellman with find and xargs](#using-shellman-with-find-and-xargs)
<!--
- Using shellman in a Makefile
- Playing with context
  - Passing context with command-line arguments
  - Passing context with environment variables
  - Passing context with a JSON file
-->

### Basic usage
Simply pass the path to your script to shellman:

```bash
shellman my_script
```

The default template is `helptext`, so the previous example is equivalent to:

```bash
shellman --template helptext my_script
```

Instead of using the shell's redirection (`>`, `>>`),
you can pass the output path to the `-o, --output` option:

```bash
shellman -t wikipage lib/base.sh -o ./wiki/base.sh.md
```

### Previewing a man page
Here is a simple trick to see how the man page would look using man:

```bash
man <(shellman -t manpage my_script)
```

### Multiple input files
You can of course use shellman in a loop:

```bash
for file in lib/*; do
  shellman $f
done
```

...but this would be inefficient because of the process' starting time being
repeated for each files.

The most efficient way is to pass the list of files directly as argument
to shellman.

```bash
shellman lib/*
```

#### Using variable output name
This is especially useful when passing multiple files as input.
The available variables are `{basename}`,
`{ext}`, `{filename}` (equal to `{basename}.{ext}`),
`{filepath}`, `{dirname}` and `{dirpath}`.

```bash
shellman -t wikipage lib/* -o ./wiki/{filename}.md
```

#### Merging contents of multiple files
By default, each input file is rendered separately,
but you can ask shellman to merge the contents of multiple files
before rendering. It is done with the `-m, --merge` option:

```bash
shellman -m lib/* -o ./wiki/all_libs.md
```

Without the `-m` option, rendered contents for each input file
would have been concatenated in the output file.

#### Using shellman with find
Let say you have a directory containing shell projects.
Each one of these projects has a `lib` folder with shell libraries inside.
You want to generate the man pages for each library file and output them in
the respective man directories.

```bash
shellman $(find my_dir -regex '.*/lib/.*\.sh') \
  --template manpage \
  --output {dirpath}/../man/{filename}.3
```

#### Using shellman with find and xargs
If you have thousands of file to treat,
the previous command could be too long for the interpreter.
You could then split the command with xargs, treating files 50 per 50.

```bash
find big_project -iname "*.sh" | xargs -n 50 \
  shellman -twikipage -o big_project/wiki/{filename}.md
```

<!--
### Using shellman in a Makefile

### Playing with context

#### Passing context with command-line arguments

#### Passing context with environment variables

#### Passing context with a JSON file
-->
