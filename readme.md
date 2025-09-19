# SSH Basic Cracker

A simple SSH brute force tool written in Python that attempts to authenticate against SSH servers using a provided password list.

## Features

- **Multi-threaded SSH connection attempts**
- **Color-coded terminal output** for better readability
- **Timeout handling** for unreachable hosts
- **Automatic retry mechanism** with delays
- **Credential logging** to file upon successful authentication

## Requirements

- Python 3.6+
- Required packages:
  - `paramiko`
  - `colorama`

Install dependencies:
```bash
pip install paramiko colorama
```

## Usage

```bash
python ssh_basic.py <target_ip> -u <username> -P <password_file>
```

### Parameters

- `target_ip`: IP address or hostname of the target SSH server
- `-u, --user`: Username for SSH authentication attempts
- `-P, --passlist`: Path to password list file (one password per line)

### Example

```bash
python ssh_basic.py 192.168.1.100 -u admin -P passwords.txt
```

## Output

- **Terminal Display**: Real-time feedback with color-coded results
  - Green: Successful authentication
  - Red: Connection errors/timeouts
  - Blue: Retry attempts
- **File Output**: Successful credentials saved to `credentials.txt` in format `username@host:password`

## Legal Disclaimer

⚠️ **This tool is for educational and authorized penetration testing purposes only. Only use this tool on systems you own or have explicit written permission to test. Unauthorized access to computer systems is illegal and may result in criminal charges.**

This project is for educational purposes only. Use responsibly and ethically.