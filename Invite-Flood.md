## Inviteflood
Alat untuk melakukan banjir pesan SIP / SDP INVITE melalui UDP / IP. Itu diuji pada platform Linux Red Hat Fedora Core 4 (Pentium IV, 2,5 GHz), tetapi diharapkan alat ini akan berhasil membangun dan mengeksekusi pada berbagai distribusi Linux.

## Inviteflood DDoS
Menggunakan antarmuka eth0 (eth0) dan pengguna yang disediakan (5000), banjir domain target (139.180.219.239) dan target banjir (139.180.219.239) menggunakan 1000 paket (1000):
![aes kali](https://user-images.githubusercontent.com/32896293/73551579-3807fa80-4479-11ea-8fd2-afc703ff7d5c.jpeg)

Setelah proses banjir selesai di server Suricata, periksa log dengan perintah berikut: `tail -f /var/log/suricata/fast.log`
<img width="1336" alt="Screen Shot 2020-01-31 at 22 30 58" src="https://user-images.githubusercontent.com/32896293/73551668-68e82f80-4479-11ea-9252-07f61eadbee5.png">

