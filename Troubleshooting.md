# Error Messages

## TTY mode requires /dev/tty to be read/writable

This can happen e.g. in CI/CD environments. Try to run with `--no-interactive` flag.

## n98-magerun2 update failed: the "/usr/local/bin/n98-magerun2.phar" file could not be written

Most the time the write permissions are not available to overwrite the phar file.
Try to add write permissions with chmod command.
Example: `chmod +w /usr/local/bin/n98-magerun2.phar`
