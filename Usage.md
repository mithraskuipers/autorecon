```
# Multiple targets
autorecon 10.10.10.10 10.10.10.11

# Target list from file
autorecon -t targets.txt

# Subnet scan (can be very noisy)
autorecon 10.10.10.0/24

# Specify output directory
autorecon 10.10.10.10 --output scans/autorecon

# Faster, noisier recon
autorecon 10.10.10.10 --fast

# Limit recon to specific ports (common after masscan)
autorecon 10.10.10.10 --ports 22,80,443,445

# Skip specific tools
autorecon 10.10.10.10 --exclude nikto,dirb

# Only run specific plugins
autorecon 10.10.10.10 --only nmap,smb,http

# Disable UDP scans
autorecon 10.10.10.10 --no-udp

# Increase verbosity (debugging)
autorecon 10.10.10.10 -vv

# Resume a previous scan
autorecon 10.10.10.10 --resume
```