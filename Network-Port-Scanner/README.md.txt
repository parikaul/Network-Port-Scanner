# Network Port Scan using Nmap

## Objective

The objective of this project was to scan the local network using Nmap to identify active hosts and open ports. This helped understand network exposure and common services running on devices.

---

## Tools Used

- Nmap
- Windows Command Prompt
- Wireshark (Optional)

---

## Commands Used

```bash
ipconfig

nmap -sS 172.20.10.0/28

nmap -sS 172.20.10.0/28 -oN scan_results.txt
```

---

## Results

The scan identified the following open ports on the scanned device.

| Port | Service |
|------|---------|
| 80 | HTTP |
| 135 | MSRPC |
| 139 | NetBIOS |
| 445 | Microsoft-DS (SMB) |
| 3306 | MySQL |
| 7070 | RealServer |

---

## Security Risks

- Unencrypted web traffic (HTTP)
- Windows networking services exposed
- Database service exposed
- Possible brute-force attacks
- Unauthorized remote access
- File sharing vulnerabilities

---

## Conclusion

Nmap successfully identified active hosts and open services running on the local network. Understanding open ports helps reduce the attack surface by disabling unnecessary services and securing exposed applications.