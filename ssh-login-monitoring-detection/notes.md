# 🐧 SSH Login Monitoring & Detection

## 📌 Project Overview
Project ini bertujuan untuk melakukan monitoring dan deteksi aktivitas autentikasi SSH (Secure Shell) pada Linux.
Pengujian dilakukan dengan mensimulasikan tiga kondisi autentikasi yaitu :
- Failed login menggunakan username tidak valid
- Failed login menggunakan password yang salah
- Successful login menggunakan username dan password yang benar

---

## 🎯 Tujuan
-	Memahami proses autentikasi SSH 
- Mendeteksi aktivitas SSH login yang gagal dan berhasil
- Menganalisis authentication log pada Linux
- Mengidentifikasi username dan source IP address
- Melakukan investigasi terhadap aktivitas autentikasi
- Menetukan tingkat severity berdasarkan hasil analisis

---

## 🖥️ Lab Environment
| Komponen | Konfigurasi |
| :--- | :--- |
| Host OS | Windows 11 |
| Virtualization | VirtualBox |
| Linux Server | Kali Linux |
| SSH Service | OpenSSH |
| SSH Port | 22 |
| Log File | `/var/log/auth.log` |
| Monitoring Tool | Linux Terminal |

---

## ⚙️ Lab Preparation
### Step 1 - Cek IP Address
   Memeriksa alamat IP Kali Linux.
   #### Command :
   ```bash
   ip a
   ```
   
   ![img](screenshots/IP%20Kali.png)
   
### Step 2 - Cek SSH Service
  Tujuannya untuk memastikan SSH service berjalan dengan status active (running). 
  #### Command :
  ```bash
  sudo systemctl status ssh
  ```
  
   ![img](screenshots/SSH%20Service.png)

### Step 3 - Cek Authentication Log
   Memastikan file authentication log tersedia. File ini digunakan untuk menyimpan informasi aktivitas autentikasi pada sistem Linux.
   #### Command :
   ```bash
   ls -l /var/log/auth.log
   ```

  ![img](screenshots/Authentication%20Log.png)

 ### Step 4 - Test Connection
 Memastikan pengujian koneksi dari Windows 11 menggunakan Powershell.
   #### Command :
   ```bash
   ping 10.10.10.16
   ```

![img](screenshots/Test%20Connection.png)

 ---

 ## 🧪 SSH Login Simulation
 ### Scenario 1 : Failed Login - Invalid Username <br>
   Mendeteksi percobaan autentikasi menggunakan username yang tidak valid/tidak terdaftar pada sistem.
   #### Command :
   ```bash
   ssh hacker@10.10.10.16
   ```
   ![img](screenshots/Scenario%201.png)
   
   #### Analysis :
   Sistem menerima permintaan autentikasi menggunakan username hacker. Karena username tersebut. tidak terdaftar, proses autentikasi gagal.
   #### Detection Result :
   - Event : Failed SSH Login
   - Username : hacker
   - Authentication Status : Failed
   - Detection : Invalid User Attempt
   
### Scenario 2 : Failed Login - Incorrect Password
   Mendeteksi percobaan login menggunakan username  valid tetapi password yang dimasukkan salah.
   #### Command :
   ```bash
   ssh kali@10.10.10.16
   ```
   ![img](screenshots/Scenario%202.png)
   
   #### Analysis :
   Sistem mengenali username kali, tetapi autentikasi gagal karena password yang diberikan tidak sesuai.
   #### Detection Result :
   - Event : Failed SSH Login
   - Username : kali
   - Authentication Status : Failed
   - Detection : Incorrect Password Attempt
     
### Scenario 3 : Successful SSH Login
Memastikan sistem dapat mencatat aktivitas autentikasi berhasil.
   #### Command :
   ```bash
   ssh kali@10.10.10.16
   ```
   ![img](screenshots/Scenario%203.png)
   
   #### Analysis :
   Autentikasi berhasil karena username dan password sesuai dengan akun yang terdaftar pada sistem.
   #### Detection Result :
   - Event : Successful SSH Login
   - Username : kali
   - Authentication Status : Successful
   - Detection : Incorrect Successful Authentication

---

## 🔍 Log Analysis
Setelah melakukan SSH login simulation dilanjutkan pemeriksaan authentication log.
#### - Detect Failed Login 
  Mencari seluruh aktivitas autentikasi SSH yang gagal 
  ```bash
  sudo grep -i "Failed password" /var/log/auth.log
  ```
  
  Menghitung jumlah aktivitas login yang gagal
  ```bash
  sudo grep -c "Failed password" /var/log/auth.log
  ```
  ![img](screenshots/Failed%20Login.png)
  
#### - Detect Successful Login
   Mencari aktivitas autentikasi SSH yang berhasil
   ```bash
   sudo grep -i "Accepted" /var/log/auth.log
   ```

   Menghitung jumlah aktivitas login yang berhasil
   ```bash
   sudo grep -c "Accepted" /var/log/auth.log
   ```
   ![img](screenshots/Successful%20Login.png)
   
---

## 🕵️ Investigation Findings
| Timestamp | Source IP | Username | Event | Status |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-24 15:40:37 | 10.10.10.1 | hacker | Invalid user | Failed |
| 2026-12-24 15:40:44 | 10.10.10.1 | hacker | Invalid user | Failed |
| 2026-12-24 15:40:53 | 10.10.10.1 | hacker | Invalid user | Failed |
| 2026-12-24 15:53:51 | 10.10.10.1 | kali | Wrong password | Failed |
| 2026-12-24 15:54:01 | 10.10.10.1 | kali | Wrong password | Failed |
| 2026-12-24 15:54:15 | 10.10.10.1 | kali | Wrong password | Failed |
| 2026-12-24 16:02:22 | 10.10.10.1 | kali | Accepted password | Success |

#### Analysis struktur dari baris log :
```bash
2026-12-24T15:40:37 .684660+07:00 kali sshd-session[11727]: Failed password for invalid user hacker from 10.10.10.1 port 60224 ssh2
```
- 2026-12-24T15:40:37 .684660+07:00 → Waktu (Tanggal dan jam kejadian)
- kali → Hostname
- sshd-session[11727] → sshd-session (Service), 11727 (Process ID/PID)
- Failed password for invalid user hacker → Ada percobaan login tapi usernya tidak ada di sistem)
- from 10.10.10.1 port 60224 ssh2 → 10.10.10.1 (IP penyerang/pengirim), port 60224 (Port acak di sisi pengirim yang dipakai untuk koneksi), ssh2 (protokol yang digunakan SSH versi 2)

```bash
2026-12-24T15:53:51 .240853+07:00 kali sshd-session[18132]: Failed password for kali from 10.10.10.1 port 24960 ssh2
```
- 2026-12-24T15:53:51 .240853+07:00 → Waktu (Tanggal dan jam kejadian)
- kali → Hostname
- sshd-session[18132] → sshd-session (Service), 18132 (PID)
- Failed password for kali → Ada percobaan login ke user kali yang gagal karena password salah
- from 10.10.10.1 port 24960 ssh2 → 10.10.10.1 (IP penyerang/pengirim), port 24960 (Port acak di sisi pengirim yang dipakai untuk koneksi), ssh2 (Protokol yang digunakan SSH versi 2)

```bash
2026-12-24T16:02:22 .953669+07:00 kali sshd-session[22362]: Accepted password for kali from 10.10.10.1 port 35742 ssh2
```
- 2026-12-24T16:02:22 .953669+07:00 → Waktu (Tanggal dan jam kejadian)
- kali → Hostname
- sshd-session[22362] → sshd-session (Service), 22362 (PID)
- Accepted password for kali → Ada percobaan login ke user kali yang berhasil
- from 10.10.10.1 port 35742 ssh2 → 10.10.10.1 (IP pengirim/penyerang), port 35742 (Port acak di sisi pengirim yang dipakai untuk koneksi), ssh2 (SSH versi 2)

---

## 🚨 Incident Assesment
### Finding 1 - Invalid Username
- Severity : Low
- Event : Failed SSH Authentication
- Assessment : Terdapat percobaan login menggunakan username yang tidak terdaftar
- Recommendation : Monitor aktivitas autentikasi berikutnya

### Finding 2 - Incorrect Password
- Severity : Low
- Event : Failed SSH Authentication
- Assessment : Terdapat percobaan login menggunakan usernamer valid dengan password yang salah
- Recommendation : Monitor apabila terdapat percobaan gagal berulang dari source IP yang sama

### Finding 3 - Successful Login
- Severity : Low 
- Event : Successful SSH Authentication
- Assessment : Login berhasil menggunakan akun yang valid
- Recommendation : Pastikan aktivitas login sesuai dengan pengguna yang berwenang

---

## 📝 Conclusion
Berdasarkan pengujian yang dilakukan, Linux berhasil mencatat aktivitas autentikasi SSH yang gagal maupun berhasil melalui file /var/log/auth.log.
Project ini memberikan pemahaman dasar mengenai proses monitoring, detection, log analysis, dan incident assessment yang merupakan bagian dari pekerjaan SOC Analyst.

---

## 💡 Skill Learned
- SSH Authentication Monitoring
- Linux Authentication Logs
- Failed Login Detection
- Successful Login Detection
- Linux Command Line
- Log Analysis
- Basic Incident Investigation
- Security Event Assessment

---
