# 🐧 VDS Hardening & Linux SysAdmin Notes

Bu doküman, Ubuntu 24.04 üzerinde kurduğum ve sıkılaştırdığım bir VDS ortamında uyguladığım güvenlik ve sistem yönetimi pratiklerini içerir. Sunucu üzerinde Discord botları (daemon olarak) ve bir CRCON paneli çalıştırılmıştır.

> **Not:** Bu bir prod/kurumsal iş deneyimi değildir — kişisel/hobi projesi kapsamında edinilmiş pratik tecrübedir. Ancak uygulanan yöntemler gerçek sistem yönetimi prensiplerine dayanmaktadır.

---

## 📋 İçindekiler

- [SSH Hardening](#-ssh-hardening)
- [Firewall Yönetimi](#-firewall-yönetimi)
- [Kullanıcı & Yetkilendirme](#-kullanıcı--yetkilendirme)
- [Servis Yönetimi (systemd)](#-servis-yönetimi-systemd)
- [Sistem İzleme](#-sistem-izleme)
- [Dosya Sistemi & Log Yönetimi](#-dosya-sistemi--log-yönetimi)
- [Uygulama Deployment](#-uygulama-deployment)
- [Öğrenilen Dersler](#-öğrenilen-dersler)

---

## 🔐 SSH Hardening

- [ ] Varsayılan SSH portu (22) değiştirildi
- [ ] Root ile doğrudan SSH girişi devre dışı bırakıldı (`PermitRootLogin no`)
- [ ] Parola ile kimlik doğrulama kapatılıp SSH key-based auth aktif edildi
- [ ] `sshd_config` dosyası gözden geçirildi ve gereksiz özellikler kapatıldı
- [ ] Fail2ban ile brute-force koruması değerlendirildi

```bash
# Örnek: sshd_config içinde port değişikliği
sudo nano /etc/ssh/sshd_config
# Port 2222
# PermitRootLogin no
# PasswordAuthentication no

sudo systemctl restart sshd
```

---

## 🧱 Firewall Yönetimi

- [ ] UFW aktif edildi, sadece gerekli portlar açıldı
- [ ] iptables kuralları ile ek filtreleme yapıldı
- [ ] Default deny policy uygulandı (gereksiz gelen trafik reddedildi)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow XXXX/tcp   # özel SSH portu
sudo ufw allow <uygulama_portu>/tcp
sudo ufw enable
sudo ufw status verbose
```

---

## 👤 Kullanıcı & Yetkilendirme

- [ ] Root dışında sudo yetkili ayrı bir kullanıcı oluşturuldu
- [ ] Gereksiz kullanıcı hesapları kaldırıldı/kilitlendi
- [ ] Dosya/dizin izinleri prensip bazlı (least privilege) düzenlendi

```bash
adduser botuser
usermod -aG sudo botuser
```

---

## ⚙️ Servis Yönetimi (systemd)

- [ ] Discord botu systemd servisi olarak yapılandırıldı (arka planda otomatik çalışacak şekilde)
- [ ] Servis crash durumunda otomatik restart (`Restart=on-failure`) tanımlandı
- [ ] Loglar `journalctl` ile takip edildi

```ini
# /etc/systemd/system/discordbot.service
[Unit]
Description=Discord Bot Service
After=network.target

[Service]
User=botuser
WorkingDirectory=/opt/discordbot
ExecStart=/usr/bin/python3 /opt/discordbot/bot.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable discordbot
sudo systemctl start discordbot
sudo journalctl -u discordbot -f
```

---

## 📊 Sistem İzleme

- [ ] `htop` / `top` ile CPU-RAM kullanımı takip edildi
- [ ] `du -sh` ile disk kullanım analizi yapıldı
- [ ] Kritik dizinler (`/opt`, `/etc`, `/var/log`) düzenli kontrol edildi

```bash
htop
du -sh /opt/*
df -h
```

---

## 🗂️ Dosya Sistemi & Log Yönetimi

- [ ] Uygulamalar `/opt` altında düzenli klasör yapısıyla organize edildi
- [ ] Konfigürasyon dosyaları `/etc` üzerinden yönetildi
- [ ] Log dosyaları periyodik olarak kontrol edildi, gereksiz büyümenin önüne geçildi

---

## 🚀 Uygulama Deployment

Bu sunucu üzerinde çalıştırılan uygulamalar:

1. **CRCON Paneli** – oyun sunucusu yönetim paneli, VDS üzerine kurulum ve konfigürasyon yapıldı
2. **Discord Botları** – Python tabanlı botlar systemd daemon olarak arka planda sürekli çalışacak şekilde yapılandırıldı

---

## 💡 Öğrenilen Dersler

- Varsayılan ayarlarla bırakılan bir sunucunun ne kadar hızlı tarandığını (scan edildiğini) loglardan gözlemledim
- systemd servis yönetiminin, cron veya `nohup` gibi yöntemlere göre daha güvenilir ve izlenebilir olduğunu deneyimledim
- Firewall kurallarını "allow-list" mantığıyla kurmanın "hepsini aç, sonra kapat" yaklaşımından çok daha güvenli olduğunu gördüm
- Log ve kaynak izlemenin (htop, du, df) küçük ölçekli bir sunucuda bile erken uyarı sağladığını fark ettim

---

## 🔜 Sonraki Adımlar

- [ ] Fail2ban entegrasyonu
- [ ] Otomatik güvenlik güncellemeleri (`unattended-upgrades`)
- [ ] Log merkezileştirme (örn. rsyslog / Loki)
- [ ] Temel bir IDS aracı deneme (örn. AIDE, OSSEC)

---

*Bu doküman kişisel öğrenme sürecimin bir parçası olarak hazırlanmıştır ve sürekli güncellenmektedir.*
