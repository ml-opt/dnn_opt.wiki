In this section you will read everything you need to know if you want to contribute.

##Workflow

If you want to contribute you can make a fork of this repository and then create a new pull request. The reviewers of the repository may request several changes to your code. Please be patient and try to solve each request.

When making a pull request, select the proper base branch to merge with. Try to contribute to branchs of the already opened pull requests.

##Basic gideline

1. Try to use as much as you can smart pointers. Smart pointers usually avoids several issues related to memory usage.

2. Try to use as much as the C++11 standard allows you. Please don't use external libraries and 3rd party software at least is allowed.

3. You can also contribute fixing documentation and code standards issues.

4. If you are lost about what you can do, review the open pull requests as usually will include references about what the project direction is.

##Code standards

Nowadays is commmon to find groups of developers (like us) working  together in a project, usually using a versioning tool (like us). In such evelopment environment is also common that the development team changes in time, hence a communication standard is required to connect changes while speaking the same languaje. Such languaje is what we know as **code standard**. The following section contains specification of the coding standards to be used in the dnn_opt library.

###Margins, indentation, lines and spaces

1. Indentation is done with `tab` and no with spaces, plase pay attention of not mixing one style with the other. Configure properly you text-editor to avoid confusions.

2. Don't leave white spaces at the end of a line, nor in the empty lines.

3. Leave an empty line after a variable declaration block.

4. Leave an empty space after and before arithmetic, boolean and comparation operators, parentesis, brackets, etc.

5. The opening key of a code block is done always in a new line.

6. A nested code block will always have a deeper indentation level.

7. Allways use brackets even when is not technically required.

8. Limit the number of characters in a line to 80. Consider breaking function declarations and other lines in case exceds 80 characters.

###Variables, identifiers and parameters

1. Variable, classes, function and parameters are named with snake cammel case convention.

2. Private member properties are prefixed with and underscore `_`.

3. All names will be written in english.

4. Variables will be declared in a single line.

5. All classes will be in the following namespaced structure: `dnn_opt::<wrapper_name>::<sub_module_name>`.

###Comments and documentation

1. Every file in the project will begin with a legal disclaimer and licence (see at the end of the section).

2. Please follow Doxygen documentation rules for documenting classes and methods.

3. Use `/* This is a comment*/` for stating comments instead of `// This is a comment.`

4. Document all you can, including private members. Use as muuch references to research papers as you can. Avoid citing poor trusting sources.


```c++
/*
    Copyright (c) 2016, <author>
    All rights reserved.
    Redistribution and use in source and binary forms, with or without
    modification, are permitted provided that the following conditions are met:
    * Redistributions of source code must retain the above copyright
    notice, this list of conditions and the following disclaimer.
    * Redistributions in binary form must reproduce the above copyright
    notice, this list of conditions and the following disclaimer in the
    documentation and/or other materials provided with the distribution.
    * Neither the name of the <organization> nor the
    names of its contributors may be used to endorse or promote products
    derived from this software without specific prior written permission.
    THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY
    EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
    WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
    DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY
    DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
    (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
    LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
    ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
    (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
    SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
*/
```

### Versioning

1. All versions have two numbers. The first number indicates the stability of the code. The second is the number of reviews and changes.

2. An even number in the first digit indicates stable version and can only be stated by the reviewer/merger of the repository. The author of the code is authorized to use odd numbers as long it not exceed the latest stable number.

3. The second number of the version can be used with freedom by the author of the code.