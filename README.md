# CppFormatClangConfig
![Repository views](https://visitor-badge.laobi.icu/badge?page_id=Laaouatni/CppFormatClangConfig)

A personal `.clang-format` configuration for formatting C++ code with **clang-format**. This repository was created as a practical companion to my Stack Overflow answer about prettifying C++ in Visual Studio Code:

**Stack Overflow question:** [How to prettify C++ in VS Code?](https://stackoverflow.com/questions/77942906/how-to-prettify-c-in-vs-code)

The answer's goal was to show how to configure a formatter, rather than introduce a C++ library or a custom formatting tool. The `.clang-format` file collects the style choices I was experimenting with at the time and can be copied into another project and adapted.

## What is included

- **`.clang-format`** — a YAML-style clang-format configuration for C++.
- **This README** — setup instructions, a summary of the style, and the original VS Code extension screenshot.

There is no application source code, build system, or package installation step. You need clang-format itself (for example, through a VS Code extension or a standalone installation) to apply the configuration.

## Use it in Visual Studio Code

1. Install a VS Code extension that uses **clang-format**. The original instructions used the Clang-Format extension:

   ![Clang-Format extension in Visual Studio Code](https://github.com/Laaouatni/CppFormatClangConfig/assets/87947051/091bb3d8-9241-46d5-95dc-3320f3eeddcf)

2. Copy `.clang-format` into the root of your C++ project, or into the directory containing the files you want to format. clang-format searches for a configuration file in the file's directory and its parent directories.
3. Open a C++ source or header file in VS Code.
4. Run **Format Document** from the Command Palette, or use your configured formatting shortcut.

To try the style in an existing project, make a backup or use version control first: formatting changes whitespace and may reflow comments or source lines.

## Style choices in this configuration

The configuration sets a personal style rather than enforcing a universal C++ standard. Among its choices are:

- Two-space indentation, spaces instead of tabs, and a 60-column limit.
- Right alignment for pointers and references.
- Indentation of namespaces and access modifiers.
- Include sorting and regrouping.
- Alignment options for consecutive declarations, assignments, bit fields, and trailing comments.
- Rules for short functions, blocks, loops, `if` statements, and case labels.
- Specific spacing around parentheses, brackets, operators, and C-style casts.
- Brace-wrapping and empty-line behavior.

The full set of choices is in [`.clang-format`](.clang-format). clang-format has many interacting options, and the result depends on the formatter version; this file represents the preferences and experiments in this repository, not a promise that every C++ codebase will format exactly as its author expects.

## Formatter version compatibility

Some options in the file are only understood by newer clang-format releases. If your formatter reports an unknown or unsupported option, use a compatible version or remove/update that setting in your own copy. Different clang-format versions can also produce different output even with the same configuration.

## Development history

The repository was created on February 4, 2024 and contains seven commits, mostly from February 4–5. The short iteration focused on building out the configuration, ordering its properties for readability, and fixing an indentation issue that caused `public`, `private`, or `protected` access sections to appear nested incorrectly.

## License

No license file is currently included in this repository. Check the repository's licensing terms before redistributing or incorporating the configuration into another project.
