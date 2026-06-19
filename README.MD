# 📊 Monitoring Stack — Prometheus + Grafana

> Deploy dan konfigurasi monitoring stack lengkap menggunakan Prometheus dan Grafana di Ubuntu Server 22.04 LTS.
> Mencakup pengumpulan metrics sistem, visualisasi dashboard real-time, dan alert otomatis berbasis threshold.

---

## 📋 Latar Belakang

Project ini mensimulasikan tugas IT Infrastructure Engineer dalam menyiapkan sistem monitoring server yang proaktif — bukan hanya menunggu server down, tapi mendeteksi potensi masalah sebelum terjadi melalui metrics real-time dan alert otomatis.

**Tujuan utama:**
- Kumpulkan metrics sistem (CPU, RAM, disk, network) secara real-time
- Visualisasikan metrics dalam dashboard yang mudah dibaca
- Setup alert otomatis jika CPU usage melebihi 80% selama lebih dari 5 menit
- Semua service berjalan otomatis saat server reboot (systemd)

---

## ⚙️ Tech Stack

| Komponen | Tools | Fungsi |
|----------|-------|--------|
| Metrics Collector | Node Exporter v1.7.0 | Mengumpulkan metrics dari OS |
| Monitoring Engine | Prometheus v2.50.0 | Scrape dan simpan metrics sebagai time-series data |
| Visualisasi | Grafana | Dashboard dan alert management |
| OS | Ubuntu Server 22.04 LTS | Environment server |
| Service Manager | systemd | Auto-start semua service saat reboot |

---

## 🗺️ Arsitektur

```
[Ubuntu Server]
      |
      ├── Node Exporter (:9100) ──► mengumpulkan metrics OS
      |         |
      ├── Prometheus (:9090) ◄──── scrape metrics dari Node Exporter tiap 15 detik
      |         |                  simpan sebagai time-series data
      |         |
      └── Grafana (:3000) ◄──────── query data dari Prometheus
                |                   render dashboard + evaluasi alert rule
                |
        [Browser Laptop] ◄───────── akses dashboard via localhost:3000
        (port forwarding VirtualBox)
```

---

## 🔧 Komponen yang Dikonfigurasi

### Node Exporter
Dijalankan sebagai systemd service dengan user `nobody` untuk keamanan. Expose metrics di port 9100 yang kemudian di-scrape oleh Prometheus.

### Prometheus
Dikonfigurasi untuk scrape 2 target:
- `localhost:9090` — metrics Prometheus itu sendiri
- `localhost:9100` — metrics sistem dari Node Exporter

Data disimpan di `/var/lib/prometheus` dengan scrape interval 15 detik.

### Grafana
Terhubung ke Prometheus sebagai data source. Menggunakan dashboard **Node Exporter Full (ID: 1860)** yang mencakup lebih dari 20 panel metrics meliputi CPU, RAM, disk I/O, network traffic, dan system load.

### Alert Rule
- **Nama:** CPU Usage High
- **Query:** `(1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))) * 100`
- **Kondisi:** IS ABOVE 80 (persen)
- **Evaluasi:** setiap 1 menit, firing setelah 5 menit terus-menerus
- **Tujuan:** Mencegah server overload dengan deteksi dini sebelum berdampak ke layanan

---

## ✅ Hasil Verifikasi

### Prometheus Targets — Status UP
![Prometheus Targets](images/statusUPprometheus.png)

### Grafana Dashboard — Node Exporter Full
![Grafana Dashboard](images/grafanadashboard.png)

### Alert Rule — CPU Usage High
![Alert Rule](images/alertrule.png)

### Status Semua Service
![Service Status](images/nodeexporterstatus.png)
![Service Status](images/prometheusstatus.png)
![Service Status](images/grafanastatus.png)

---

## 💡 Keputusan Desain

**Kenapa Prometheus + Grafana, bukan Zabbix atau Nagios?**
Prometheus + Grafana adalah stack monitoring yang paling banyak dipakai di environment modern (cloud-native, microservices). Pull-based model Prometheus lebih scalable dibanding push-based Nagios untuk environment yang dinamis.

**Kenapa Node Exporter dijalankan sebagai user `nobody`?**
Prinsip least privilege — Node Exporter hanya butuh akses baca ke metrics OS, tidak perlu permission root. Ini mengurangi attack surface kalau service ini berhasil dieksploitasi.

**Kenapa threshold alert 80% dan bukan 90% atau 100%?**
Memberikan buffer waktu untuk investigasi dan tindakan sebelum server benar-benar kehabisan resource (100% CPU = server tidak responsif). 80% adalah threshold umum yang dipakai di production environment.

**Kenapa For: 5 menit bukan langsung firing?**
Menghindari false positive dari CPU spike sesaat (misalnya saat ada proses backup atau update singkat). Alert hanya firing kalau kondisi memang benar-benar persisten.

---

## 🧠 Tantangan & Solusi

| Tantangan | Solusi |
|-----------|--------|
| Prometheus gagal start dengan error "mmap-ed active query log" | Buat folder `/var/lib/prometheus` dan ubah ownership ke user `nobody` |
| GPG key Grafana tidak valid dengan cara lama (`apt-key add`) | Gunakan metode baru dengan `gpg --dearmor` ke `/etc/apt/keyrings/` sesuai standar Ubuntu 22.04 |
| Prometheus YAML error "static_configs already set" | Hapus duplikasi job di `prometheus.yml`, pastikan tiap job hanya punya satu `static_configs` |

---
