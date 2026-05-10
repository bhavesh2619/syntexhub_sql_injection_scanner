# SQL Injection Scanner

A lightweight, educational Python tool for detecting SQL injection vulnerabilities in web applications.

## ⚠️ Disclaimer

**This tool is for authorized security testing and educational purposes only.** Only test targets:
- You own
- You have explicit written authorization to assess
- In controlled, legal environments

Unauthorized access to computer systems is illegal. The authors assume no liability for misuse.

## Features

- **Automated SQL Injection Detection**: Tests URLs for common SQL injection vulnerabilities
- **Custom Payload Support**: Load payloads from external files or use built-in defaults
- **Multi-threaded Scanning**: Concurrent requests for faster scanning
- **Error-based Detection**: Identifies database error messages in responses
- **Response Analysis**: Detects length-based and timing-based anomalies
- **Detailed Reporting**: Shows vulnerable payloads and reasons for detection

## Requirements

- Python 3.7+
- `requests` library

## Installation

1. Clone the repository:
```bash
git clone https://github.com/syntecxhub/SQLinjection_SC.git
cd SQLinjection_SC
```

2. Install dependencies:
```bash
pip install requests
```

## Usage

### Basic Scan
```bash
python scanner.py -u "http://target.com/page.php?id=1"
```

### With Custom Payloads
```bash
python scanner.py -u "http://target.com/page.php?id=1" -p custom_payloads.txt
```

### With Threading Options
```bash
python scanner.py -u "http://target.com/page.php?id=1" -t 10
```

### Full Help
```bash
python scanner.py -h
```

## Command Line Options

- `-u, --url`: Target URL with query parameters (required)
- `-p, --payloads`: Path to custom payloads file (optional)
- `-t, --threads`: Number of concurrent threads (default: 5)
- `-r, --timeout`: Request timeout in seconds (default: 10)
- `-d, --delay`: Delay between requests in seconds (default: 0)

## Project Structure

```
.
├── scanner.py          # Main scanner application
├── payloads.txt        # Default SQL injection payloads
└── README.md           # This file
```

## How It Works

1. **Validation**: Verifies the target URL has query parameters
2. **Payload Loading**: Reads payloads from file or uses defaults
3. **Injection**: Injects payloads into URL parameters
4. **Analysis**: 
   - Checks for SQL error messages
   - Compares response lengths
   - Detects response time anomalies
5. **Reporting**: Outputs found vulnerabilities with details

## Payloads

Default payloads include:
- `'` - Basic quote injection
- `' OR '1'='1` - Classic authentication bypass
- `' OR 1=1--` - Comment-based injection
- `' UNION SELECT NULL--` - Union-based injection

Custom payloads can be added to `payloads.txt` (one per line, lines starting with `#` are ignored).

## Legal Considerations

- **Authorization**: Obtain written permission before testing any system you don't own
- **Scope**: Test only agreed-upon targets and parameters
- **Compliance**: Follow OWASP, PTES, and local laws

## Contributing

For bug reports and feature requests, please open an issue or submit a pull request.

## License

Educational tool - use responsibly and legally.

## References

- [OWASP SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
- [PTES Technical Guidelines](http://www.penguintestsystems.com/ptes/)
