```
install-autorecon-full.sh
```

```
#!/usr/bin/env bash
set -e

echo "[*] AutoRecon full install script"

# ---- Sanity checks ----
if [[ $EUID -eq 0 ]]; then
  echo "[!] Do NOT run this script as root."
  exit 1
fi

# ---- Environment ----
export PIP_BREAK_SYSTEM_PACKAGES=1
export PIPX_DEFAULT_PYTHON=python3

# ---- System update ----
echo "[*] Updating system..."
sudo apt update

# ---- Core packages ----
echo "[*] Installing core Python & pipx..."
sudo apt install -y \
  python3 \
  python3-pip \
  python3-venv \
  pipx \
  git

# ---- Ensure pipx path ----
python3 -m pipx ensurepath
export PATH="$HOME/.local/bin:$PATH"

# ---- AutoRecon dependencies (essential) ----
echo "[*] Installing AutoRecon dependencies..."
sudo apt install -y \
  dnsrecon \
  enum4linux-ng \
  feroxbuster \
  gobuster \
  impacket-scripts \
  nbtscan \
  nikto \
  nmap \
  onesixtyone \
  oscanner \
  redis-tools \
  smbclient \
  smbmap \
  snmp \
  sslscan \
  sipvicious \
  tnscmd10g \
  whatweb

# ---- Optional but recommended tools ----
echo "[*] Installing optional tools..."
sudo apt install -y \
  ffuf \
  dirb \
  proxychains4 \
  masscan \
  netcat-traditional \
  eyewitness

# ---- Install AutoRecon ----
echo "[*] Installing AutoRecon via pipx..."
if pipx list | grep -q autorecon; then
  echo "[*] AutoRecon already installed, skipping"
else
  pipx install \
    --pip-args="--break-system-packages" \
    git+https://github.com/Tib3rius/AutoRecon.git
fi

# ---- Aliases ----
echo "[*] Adding aliases..."
if ! grep -q "alias ar='autorecon'" ~/.bashrc; then
  echo "alias ar='autorecon'" >> ~/.bashrc
fi

if ! grep -q "alias sar='sudo env" ~/.bashrc; then
  echo "alias sar='sudo env \"PATH=\$PATH\" autorecon'" >> ~/.bashrc
fi

# ---- Reload shell ----
source ~/.bashrc

# ---- Verify ----
echo "[*] Verifying AutoRecon..."
if command -v autorecon >/dev/null 2>&1; then
  echo "[+] AutoRecon installed successfully!"
  echo "[+] Use: ar <target> or sar <target>"
else
  echo "[!] AutoRecon installation failed"
  exit 1
fi
```