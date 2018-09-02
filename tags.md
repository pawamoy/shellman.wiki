## List of supported tags

You will find here the list of supported tags and examples of how to use them.

- [Author](#author)
- [Bug](#bug)
- [Brief](#brief)
- [Caveat](#caveat)
- [Copyright](#copyright)
- [Date](#date)
- [Description](#description)
- [Environment variable](#environment-variable)
- [Error](#error)
- [Example](#example)
- [Exit status](#exit-status)
- [File](#file)
- [Function](#function)
- [History](#history)
- [License](#license)
- [Note](#note)
- [Option](#option)
- [See also](#see-also)
- [Standard error](#standard-error)
- [Standard input](#standard-input)
- [Standard output](#standard-output)
- [Usage](#usage)
- [Version](#version)


### Author

    ## \author Timothée Mazzucotelli / @pawamoy / <pawamoy@pm.me>

### Bug

    ## \bug Describe a bug.
    ## This is typically a well-known bug that won't be fixed.

### Brief

    ## \brief A brief description of the script or library.
    ## You can use multiple lines, but usually one is better.

### Caveat

    ## \caveat A limitation in your code.
    ## Use as many lines as you want.

### Copyright

    ## \copyright Copyright 2018 Timothée Mazzucotelli.
    ## You could also include the text of the license.

### Date

    ## \date 2018-08-31. Or 31 Août 2018.
    ## It's just text, it will not be parsed as a date object. Prefer one line.

### Description

    ## \desc The big description.
    ## Usually takes many lines.

### Environment variable

It has a ``name`` and a ``description``.

    ## \env MY_VARIABLE And a short description. Or...
    ## \env MY_VARIABLE
    ## A longer
    ## description.

    ## \env MY_VARIABLE Actually you can mix both styles,
    ## as each new line of documentation will be appended to the description
    ## of the given environment variable.
    ## The first word will be the variable name (everything before the first space).

### Error

    ## \error Just like bugs, notes, caveats...
    ## An error is something the user should not do,
    ## something that is considered wrong or bad practice when using your script.

    ## If you want to document the standard error messages, or the exit status,
    ## see \stderr and \exit.

### Example

It has ``brief``, ``code``, ``code_lang`` and ``description`` attributes.

    ## \example The first line is the brief description.
    ## Can span multiple lines.
    ## \example-code bash
    ##   # Note the "bash" keyword on the previous line.
    ##   # It will be used in, for example, Markdown templates, for code syntax highlighting.
    ##   if this_condition; then
    ##     cd this_dir && do_that_thing
    ##   fi
    ## \example-description Now we describe the example more seriously.
    ## But you can simply skip the description if it easy enough to understand.

### Exit status

It has a ``code`` and a ``description``.

    ## \exit 0 Everything went fine.

    ## \exit 1 Something went wrong.
    ## I don't know why, really.

    ## \exit 73
    ## I had never encounter this exit code before!

    ## \exit NO_INTERNET
    ## The code can also be a string.

### File

It has a ``name`` and a ``description``.

    ## \file /etc/super_script/default_conf.rc The default configuration file for my super script.

    ## \file /dev/null
    ## I think you got it.

### Function

A function has the following attributes:
``prototype``, ``brief``, ``description``,
``arguments``, ``preconditions``, ``return_codes``,
``seealso``, ``stderr``, ``stdin`` and ``stdout``.

For now, shellman does not support too much verbosity for the attributes:
only one line can be used for each.

Each line without a tag will be appended to the description.

    ## \function say_hello(person, hello='bonjour')
    ## \function-brief Say hello (in French by default) to the given person.
    ## \function-argument hello How to say hello. Default is "bonjour".
    ## \function-precondition The person you say hello to must be a human or a dog.
    ## \function-return 0 The person was not authorized to answer back.
    ## \function-return 1 The person was human.
    ## \function-return 17 The person was a good boy.
    ## \function-stdout The person's answer will be printed on standard output.

### History

    ## \history 2018-08-31: this example was written.

    ## \history Far future:
    ## 2K stars on GitHub!


### License

    ## \license ISC License
    ##
    ## Copyright (c) 2018, Timothée Mazzucotelli
    ##
    ## Permission to use, copy, modify, and/or distribute this software for any
    ## purpose with or without fee is hereby granted, provided that the above
    ## copyright notice and this permission notice appear in all copies.
    ##
    ## THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
    ## WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
    ## MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
    ## ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
    ## WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
    ## ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
    ## OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.

### Note

    ## \note If shellman does not work as expected, please file a bug on GitLab.
    ## Here is the URL: https://gitlab.com/pawamoy/shellman.

### Option

    ## \option

### See also

    ## \seealso A note about something else to look at.

### Standard Error

    ## \stderr

### Standard Input

    ## \stdin

### Standard Output

    ## \stdout

### Usage

    ## \usage

### Version

    ## \version

