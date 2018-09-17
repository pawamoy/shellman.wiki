# List of supported tags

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
<table>
<tbody>

<tr>
<td>Syntax</td>
<td><pre><code>## \author TEXT
[## MORE TEXT...]</pre></code></td>
</tr>

<tr>
<td>Reference</td>
<td>`{% for author in shellman.doc.author %}`</td>
</tr>

<tr>
<td>Attributes</td>
<td><ul><li>`{{ author.text }}`: the text written after the tag.</li></ul></td>
</tr>


<tr>
<td>Examples</td>
<td><pre><code>## \author Timothée Mazzucotelli / @pawamoy / &lt;pawamoy@pm.me&gt;
## \author Another random author</pre></code></td>
</tr>

</tbody>  
</table>

### Bug
The bug tag is used to tell about bugs, usually one per tag, on several lines.

    ## \bug Describe a bug.
    ## This is typically a well-known bug that won't be fixed.

*Attributes in templates*

- `{{ bug.text }}`: the text written after the tag.

### Brief
The brief tag is used to briefly tell what the script does.

    ## \brief A brief description of the script or library.
    ## You can use multiple lines, but usually one is better.

*Attributes in templates*

- `{{ brief.text }}`: the text written after the tag.

### Caveat
The caveat tag is used to tell about limitations,
usually one per tag, on several lines.

    ## \caveat A limitation in your code.
    ## Use as many lines as you want.

*Attributes in templates*

- `{{ caveat.text }}`: the text written after the tag.

### Copyright
The copyright tag is used to declare some copyright on the file.

    ## \copyright Copyright 2018 Timothée Mazzucotelli.
    ## You could also include the text of the license.

*Attributes in templates*

- `{{ copyright.text }}`: the text written after the tag.

### Date
The date tag is used to declare the date of the last update/version.

    ## \date 2018-08-31. Or 31 Août 2018.
    ## It's just text, it will not be parsed as a date object. Prefer one line.

*Attributes in templates*

- `{{ date.text }}`: the text written after the tag.

### Description
The description tag is used to write the description of the script.

    ## \desc The big description.
    ## Usually takes many lines.

*Attributes in templates*

- `{{ desc.text }}`: the text written after the tag.

### Environment variable
The environment variable tag is used to declare the environment variables
used in the script.

    ## \env MY_VARIABLE And a short description. Or...
    ## \env MY_VARIABLE
    ## A longer
    ## description.

    ## \env MY_VARIABLE Actually you can mix both styles,
    ## as each new line of documentation will be appended to the description
    ## of the given environment variable.
    ## The first word will be the variable name (everything before the first space).

*Attributes in templates*

- `{{ env.name }}`: the name of the environment variable (`MY_VARIABLE`).
- `{{ env.description }}`: the description of the environment variable.

### Error
The error tag is used to write about typical errors when using the script.

    ## \error Just like bugs, notes, caveats...
    ## An error is something the user should not do,
    ## something that is considered wrong or bad practice when using your script.

    ## If you want to document the standard error messages, or the exit status,
    ## see \stderr and \exit.

*Attributes in templates*

- `{{ error.text }}`: the text written after the tag.

### Example
The example tag is used to add examples of usage.

    ## \example The first line is the brief description.
    ## Can span multiple lines.
    ## \example-code bash
    ##   # Note the "bash" keyword on the previous line.
    ##   # It will be used, for example, in Markdown templates, for code syntax highlighting.
    ##   if this_condition; then
    ##     cd this_dir && do_that_thing
    ##   fi
    ## \example-description Now we describe the example more seriously.
    ## But you can simply skip the description if it easy enough to understand.

*Attributes in templates*

- `{{ example.brief }}`: the brief explanation / title of the example.
- `{{ example.code }}`: the code of the example.
- `{{ example.code_lang }}`: the language specified after \example-code if any.
- `{{ example.description }}`: the description of what the example does.

### Exit status
The exit status tag is used to declare what exit codes are returned, and when/why.

    ## \exit 0 Everything went fine.

    ## \exit 1 Something went wrong.
    ## I don't know why, really.

    ## \exit 73
    ## I had never encounter this exit code before!

    ## \exit NO_INTERNET
    ## The code can also be a string.

*Attributes in templates*

- `{{ exit.code }}`: the exit code.
- `{{ exit.description }}`: the description of the event
  (when the script exits with this code).

### File
The file tag is used to tell about the files used by the script.

    ## \file /etc/super_script/default_conf.rc The default configuration file for my super script.

    ## \file /dev/null
    ## I think you got it.

*Attributes in templates*

- `{{ file.name }}`: the name of the file, usually its absolute path.
- `{{ file.description }}`: the description of how the file is used.

### Function
The function tag is used to document a function.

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
