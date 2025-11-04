##  Safrochain Cosmovisor Node Kurulum Rehberi

### Hazırlayan: [HusoNode](https://github.com/aksamlan)

Safrochain testnet’i için hazırladığım bu rehber, **Cosmovisor yapısında tam uyumlu**, stabil ve test edilip çalışan bir node kurulumu sunar.
Kurulum aşamaları birebir uygulandığında, node’unuz hatasız şekilde ayağa kalkar.


## 🖥️ Sistem Gereksinimleri

| Bileşen         | Minimum      | Önerilen     |
| --------------- | ------------ | ------------ |
| CPU             | 4 vCPU       | 8 vCPU       |
| RAM             | 8 GB         | 16 GB        |
| Depolama        | 200 GB SSD   | 500 GB NVMe  |
| İşletim Sistemi | Ubuntu 20.04 | Ubuntu 22.04 |
| İnternet        | 100 Mbps     | 1 Gbps       |

---

## 🔧 Değişkenler

Aşağıdaki değerleri kendi bilgilerinize göre düzenleyin:

```bash
# Değişkenlerinizi tanımlayın
export MONIKER="YOUR_NODE_NAME"
export PORT_PREFIX="56"       # 10-65 arasında istediğiniz prefix
export WALLET_NAME="wallet"
```

---

## 🚀 Kurulum Aşamaları

### 1️⃣ Sistem Güncelleme ve Gerekli Paketler

```bash
cd $HOME
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git wget htop tmux build-essential jq make lz4 gcc unzip
```

---

### 2️⃣ Go 1.23.9 Kurulumu

Safrochain yalnızca **Go 1.23.9** sürümüyle uyumludur.

```bash
cd $HOME
sudo rm -rf /usr/local/go
wget "https://golang.org/dl/go1.23.9.linux-amd64.tar.gz"
sudo tar -C /usr/local -xzf "go1.23.9.linux-amd64.tar.gz"
rm "go1.23.9.linux-amd64.tar.gz"

echo 'export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin' >> ~/.bash_profile
source ~/.bash_profile

go version
# Beklenen: go version go1.23.9 linux/amd64
```

---

### 3️⃣ Değişkenleri Kalıcı Hale Getirme

```bash
echo "export MONIKER=\"$MONIKER\"" >> ~/.bash_profile
echo "export WALLET_NAME=\"$WALLET_NAME\"" >> ~/.bash_profile
echo "export PORT_PREFIX=\"$PORT_PREFIX\"" >> ~/.bash_profile
echo "export SAFROCHAIN_PORT=\"${PORT_PREFIX}\"" >> ~/.bash_profile
source ~/.bash_profile
```

---

### 4️⃣ Binary Kurulumu

```bash
cd $HOME
rm -rf safrochain-node
git clone https://github.com/Safrochain-Org/safrochain-node.git
cd safrochain-node
git checkout v0.1.0
make install

ls -la ~/go/bin/safrochaind
```

> 🔹 “cp: cannot stat '/safrochaind'” hatası önemli değil — binary doğru derlenmiştir.

---

### 5️⃣ libwasmvm v2.0.1 Kurulumu (Zorunlu)

Safrochain yalnızca **libwasmvm v2.0.1** sürümüyle uyumludur.
Diğer versiyonlar (v1.x, v2.2.4) **çalışmaz!**

```bash
cd ~/safrochain-node
mkdir -p lib && cd lib
wget https://github.com/CosmWasm/wasmvm/releases/download/v2.0.1/libwasmvm.x86_64.so -O libwasmvm.so
chmod +x libwasmvm.so

cd ~/safrochain-node
LD_LIBRARY_PATH=./lib ~/go/bin/safrochaind version
# Beklenen çıktı: v0.1.0
```

---

### 6️⃣ Cosmovisor Kurulumu

```bash
go install cosmossdk.io/tools/cosmovisor/cmd/cosmovisor@latest
mkdir -p ~/.safrochain/cosmovisor/genesis/bin
mkdir -p ~/.safrochain/cosmovisor/upgrades

cp ~/safrochain-node/lib/libwasmvm.so ~/.safrochain/cosmovisor/genesis/bin/
sudo ln -s ~/.safrochain/cosmovisor/genesis ~/.safrochain/cosmovisor/current -f
```

---

### 7️⃣ Wrapper Script (Kritik Adım)

Cosmovisor’un `libwasmvm` dosyasını bulabilmesi için wrapper zorunludur.

```bash
cat > ~/.safrochain/cosmovisor/genesis/bin/safrochaind << 'EOF'
#!/bin/bash
cd /root/safrochain-node
LD_LIBRARY_PATH=./lib /root/go/bin/safrochaind "$@"
EOF
chmod +x ~/.safrochain/cosmovisor/genesis/bin/safrochaind
```

Test:

```bash
~/.safrochain/cosmovisor/genesis/bin/safrochaind version
# v0.1.0 görünmeli
```

---

### 8️⃣ Node Başlatma ve Ayarlar

```bash
~/.safrochain/cosmovisor/genesis/bin/safrochaind init "$MONIKER" --chain-id safro-testnet-1
```

`client.toml`, `config.toml`, `app.toml` dosyalarını rehberdeki şekilde yapılandırın.
Ardından genesis ve addrbook’u indirin:

```bash
wget -O ~/.safrochain/config/genesis.json https://vault2.astrostake.xyz/testnet/safrochain/genesis.json
wget -O ~/.safrochain/config/addrbook.json https://vault2.astrostake.xyz/testnet/safrochain/addrbook.json
```

---

## 🎮 Servis Yönetimi

Cosmovisor servis dosyası oluştur:

```bash
sudo tee /etc/systemd/system/safrochaind.service > /dev/null <<EOF
[Unit]
Description=Safrochain Cosmovisor Node
After=network-online.target

[Service]
User=root
ExecStart=/root/go/bin/cosmovisor run start
Restart=on-failure
RestartSec=10
LimitNOFILE=65535
Environment="DAEMON_HOME=/root/.safrochain"
Environment="DAEMON_NAME=safrochaind"
Environment="DAEMON_RESTART_AFTER_UPGRADE=true"
Environment="DAEMON_ALLOW_DOWNLOAD_BINARIES=false"
Environment="UNSAFE_SKIP_BACKUP=true"

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable safrochaind
sudo systemctl start safrochaind
```

Log kontrol:

```bash
journalctl -fu safrochaind -o cat
```



---

## 👤 Validator İşlemleri

```bash
# Cüzdan oluştur
safrochaind keys add $WALLET_NAME

# Cüzdan kurtar
safrochaind keys add $WALLET_NAME --recover

# Bakiye kontrol
safrochaind query bank balances $(safrochaind keys show $WALLET_NAME -a)
```

Validator oluşturma, düzenleme ve delege etme adımları orijinal rehberle aynı kalabilir — sadece formatını ben GitHub için düzenledim.

---

## 🛠️ Sorun Giderme

**libwasmvm hatası:**
Binary’yi doğrudan test edin:

```bash
cd ~/safrochain-node
LD_LIBRARY_PATH=./lib ~/go/bin/safrochaind version
```

**Wrapper çalışmıyor:**
Script’te `exec` olmamalı.
Doğru biçim:

```bash
LD_LIBRARY_PATH=./lib /root/go/bin/safrochaind "$@"
```

---

## 🗑️ Node Kaldırma

```bash
sudo systemctl stop safrochaind
sudo systemctl disable safrochaind
sudo rm -f /etc/systemd/system/safrochaind.service
sudo systemctl daemon-reload

rm -rf ~/.safrochain ~/safrochain-node ~/go/bin/safrochaind
sed -i '/safrochaind/d' ~/.bashrc
sed -i '/SAFROCHAIN/d' ~/.bash_profile
source ~/.bashrc && source ~/.bash_profile

echo "✅ Safrochain tamamen kaldırıldı!"
```


