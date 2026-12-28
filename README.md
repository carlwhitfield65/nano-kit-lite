# nano-kit-lite

Minimal YAML that has no dependencies.

## Why

Existing alternatives are fine, but they are heavy for small scripts. This is a lighter option.

## Features

- Sensible defaults, everything configurable
- MIT licensed
- Exit codes that make sense in CI
- Streams large inputs instead of loading them into memory
- Works with Python 3.9+

## Getting started

```bash
pip install nano-kit-lite
```

## Usage

```python
const NanoKitLite = require('nano-kit-lite');

NanoKitLite.process('file.txt');
```

## Roadmap

- Add shell completions
- Support additional output formats

## Contributing

Pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## License

MIT — see [LICENSE](LICENSE).
