# passgen

A command-line password generator in C#. The characters are drawn with `RandomNumberGenerator`, the cryptographic generator of .NET, since `System.Random` is predictable.

## Running

Requires the .NET 8 SDK.

```bash
dotnet run --project passgen -- password generate
```

## Commands

| Command | Does |
| ------- | ---- |
| `password generate`, `password gen` | Generates passwords. |
| `version` | Shows the version. |
| `help [command]` | Lists the commands, or shows the help of one. |

`password generate` takes:

| Option | Default | Meaning |
| ------ | ------- | ------- |
| `--count`, `-C` | `1` | How many passwords to generate. |
| `--length`, `-L` | `15` | The length of each password. |
| `--uppercase`, `-u` | | Uppercase letters. |
| `--lowercase`, `-l` | | Lowercase letters. |
| `--numbers`, `-n` | | Numbers. |
| `--symbols`, `-s` | | Symbols. |

With no character option, all four kinds are used.

```bash
passgen password gen -C 5 -L 20 -u -l -n
```

## License

MIT. See [LICENSE](LICENSE).
