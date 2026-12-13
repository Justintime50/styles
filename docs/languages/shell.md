# Shell

## Tools

- **Formatter:** [shfmt](https://github.com/mvdan/sh)
- **Linter:** [ShellCheck](https://github.com/koalaman/shellcheck)

## Styles

- Build shell scripts and tools for the largest compatible surface area possible, ensure they are POSIX compliant and able to run on `sh` in addition to `bash`
- Shell scripts should be formatted with `shfmt -i 4` (4 space indentation) and pass ShellCheck at every severity level
- Prefer simple, builtin unix commands and plain syntax over clever constructs. A boring script is easier to review and maintain
- Use `set -eu` and let commands fail on their own instead of writing custom sanity checks. Mark failures that are acceptable with `|| true` (`/bin/true` does not exist on macOS)
- Put each command on its own line. `set -e` doesn't stop on a failure early in an `&&` chain
- Install scripts should work on both a fresh machine and one with existing dotfiles, and must never leave a broken rc file
