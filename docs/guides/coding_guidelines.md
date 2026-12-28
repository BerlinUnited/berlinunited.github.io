# Coding guidelines

Rules for everybody who changes our code. Some of them can be checked automatically by your editor with an
[EditorConfig](https://editorconfig.org/) file.

## Git and merge requests

- **Branch names** are lowercase. Capital letters [cause problems](https://stackoverflow.com/a/38494084/3866740) on some systems.
- **One branch, one topic.** A single feature or fix is easier to review and test.
- **Merge early.** Branches should live for days or weeks, not years.
- **Explain your change** in the merge request and link the issue if there is one.
- **Another developer has to approve** every merge request.
- **The pipeline has to pass** before you merge.

## All files

- Save files as UTF-8, but only use ASCII characters in code. This command lists C++ files with other characters:

    ```sh
    find . -type f -name '*.cpp' -exec file --mime-encoding {} \; | grep -v us-ascii
    ```

- Indent with 4 spaces, never with tabs. A [Git hook](git-hooks.md#reject-tabs) can check this for you.

## C++

Put the opening brace on the same line:

```cpp
int myFunction(const Vector2d& v) {
    return 2;
}
```

### Header files

Protect every header with an include guard, without underscores at the beginning or end: `MY_MODULE_NAME_H`, not
`_MY_MODULE_NAME_H_`.

??? question "Why not `#pragma once`?"
    We discussed it often and decided to keep include guards. The arguments:
    [for `#pragma once`](https://luckyresistor.me/2019/07/13/why-its-time-to-use-pragma-once/) and
    [a comparison](https://stackoverflow.com/questions/1143936/pragma-once-vs-include-guards/34884735#34884735).

### Modules

- The class with the parameters is called `Parameters`, and its object `params`.
- The configuration file has the same name as the module.

## Python

- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/).
- Call the file that is executed `main.py`. Ideally it explains itself with `--help`.
- Add a `README.md` that says what the project is for and how to use it, ideally with examples.

!!! gap "Missing content"
    Which Python version we use. This page used to say 3.6.9, which is no longer supported.
