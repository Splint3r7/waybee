# waybee

A fast, lightweight bash tool for passive URL enumeration. It aggregates known URLs for a target domain from multiple OSINT sources, deduplicates them, and writes the results to a file.

## Sources

- **Wayback Machine** -- Historical URLs from the Internet Archive
- **Common Crawl** -- URLs from the latest Common Crawl index
- **VirusTotal** -- URLs from VirusTotal domain reports (requires API key)
- **AlienVault OTX** -- URLs from AlienVault's Open Threat Exchange

## Requirements

- `bash` (4.0+)
- `curl`
- `jq`

## Installation

```bash
git clone https://github.com/yourusername/waybee.git
cd waybee
chmod +x waybee
```

Optionally, add it to your PATH:

```bash
sudo cp waybee /usr/local/bin/
```

## Usage

```
waybee (-i <input_file> | -d <domain>) [-o <output_file>] [-s]
```

### Options

| Flag | Description |
|------|-------------|
| `-i, --input` | Input file with domains (one per line) |
| `-d, --domain` | Single domain to scan |
| `-o, --output` | Output file for results (default: `<input>_results.txt`) |
| `-s, --silent` | Suppress console output, only write results |
| `-h, --help` | Show help message |

Either `-i` or `-d` is required.

### Examples

Scan a single domain:

```bash
./waybee -d example.com
```

Scan multiple domains from a file:

```bash
./waybee -i domains.txt -o urls.txt
```

Silent mode (useful in pipelines):

```bash
./waybee -d example.com -s -o urls.txt
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `VT_API_KEY` | VirusTotal API key. If not set, VirusTotal lookups are skipped. |

```bash
export VT_API_KEY="your_api_key_here"
./waybee -d example.com
```

## Output

Results are written one URL per line, sorted and deduplicated. Static asset URLs (images, fonts, media files) are automatically filtered out.

A per-domain summary table is printed to the console showing how many URLs each source contributed.

## License

MIT
