# novub

novub is a command-line checker that scans link lists for URLs that embed a user name or password and prints one line per problem.

This is a small checker that scans link lists for URLs with an embedded username or password, in the user:pass@host form.

Finds URLs in any text file that carry credentials in the user:pass@host part, and prints them with the password masked.

## Install

Clone `https://github.com/gomyx/novub` and run the tool from that folder. It needs Node.js 22.18 or newer, which runs TypeScript directly; the whole tool is `index.ts`.

## Usage

```sh
node index.ts sample.txt
```

Pass several files at once, or `-` to read standard input. To call it from your own code, import `check` from `index.ts`: `check(text)` returns an array of `{ line, message }` objects.

Run it on your lists of links, and it flags each URL carrying credentials with the file name and line number.

## What it checks

Use it to find credentials in URLs before they are shared or committed, and to audit text files for passwords hiding inside ordinary web addresses.

- A URL with a password, such as `https://deploy:s3cret@git.example.com`, printed with the password masked.
- An `http`, `https` or `ftp` URL with a user name but no password.
- User names in `ssh` and `git` URLs, such as `git@`, are expected and not reported.

## Options

| Option | Effect |
|---|---|
| `--json` | print one JSON object per finding |
| `--quiet` | print nothing; only set the exit status |
| `--max N` | stop after N findings |

## Example

Running it on the `sample.txt` file in this repository prints:

- `sample.txt:2: https://deploy:****@git.example.com embeds a user name and password`
- `sample.txt:3: ftp://backup@files.example.com embeds a user name`

## Exit status

`0` when nothing is found, `1` when there are findings, `2` when a file cannot be read.

## Use in CI

Run `node index.ts <files>` as a build step. The job fails when novub finds URLs that embed a user name or password in your link lists, and the log shows each file and line. Add `--json` if another tool reads the output.

## Design

- Findings are sorted by line, so two runs over the same input print the same report.
- Findings go to standard output and errors to standard error.
- No network access, no configuration file and no dependencies; flags only.

## FAQ

**Does it change my files?**
No. novub only reads its input and never writes to it.

**Can it check many files at once?**
Yes. Pass them all on the command line; the exit status covers the whole run.

## Background

Browsers and proxies log full URLs, so a password in one is no longer a secret. RFC 3986 deprecates the user:password form in URLs. Credentials in links often come from copying a clone URL out of a CI configuration. The report never prints the password itself.

## Limitations

It finds URLs that have a scheme such as https://; bare host names are not read.

## License

MIT. See [LICENSE](LICENSE).
