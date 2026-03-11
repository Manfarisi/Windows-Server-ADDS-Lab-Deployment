<img width="1024" height="768" alt="gp8" src="https://github.com/user-attachments/assets/a62c45e3-aa79-4a62-be9f-d515770b46fe" /><img width="1024" height="768" alt="gp2" src="https://github.com/user-attachments/assets/05bfc90e-17a5-4b05-8f60-943af94db9c4" />🏗️ Enterprise Infrastructure Lab: Windows Server 2022 Deployment
Identity & Access Management (IAM) Implementation using Active Directory Domain Services (AD DS)

Repository ini mendokumentasikan proses end-to-end pembangunan infrastruktur server lokal menggunakan Windows Server 2022. Project ini mencakup inisialisasi sistem, konfigurasi jaringan statis, hingga promosi server sebagai Domain Controller untuk domain DCLAB.local.

📊 Project Specifications
Operating System: Windows Server 2022 Datacenter Evaluation

Role: Domain Controller (Primary)

Domain Name: DCLAB.local

Static IP: 192.168.100.10

Platform: Virtualized Environment (VirtualBox/VMware)

🛠️ Phase 1: System Initialization & Network Configuration
Pada fase ini, fokus utama adalah standarisasi identitas server (Naming Convention) dan pemantapan parameter jaringan Layer 3.

1.1 System Identity Audit
<img width="1024" height="768" alt="servermanager" src="https://github.com/user-attachments/assets/81f1aaac-e5a6-40b4-8519-d671089eca4d" />
Melakukan audit awal pada panel Server Manager untuk memverifikasi identitas perangkat yang masih menggunakan konfigurasi default.

1.2 Hostname Standardization
<img width="1024" height="768" alt="namaserver" src="https://github.com/user-attachments/assets/2709a9e3-d272-4d9c-9f86-72b1e96ca25c" />
Implementasi standar Naming Convention dengan mengubah Computer Name menjadi DC-SVR-01 melalui jendela System Properties.

1.3 Registry Commitment (Reboot)
<img width="1024" height="768" alt="restart" src="https://github.com/user-attachments/assets/66e56e70-f4fb-483b-87f0-0bddc48236e1" />
Proses reboot sistem untuk memastikan perubahan nama host terdaftar secara permanen pada registri sistem Windows.

1.4 Network Interface Access
<img width="1024" height="768" alt="ncpacpl" src="https://github.com/user-attachments/assets/7a0fe096-7333-44dd-a412-e15b54560de2" />
Mengakses kontrol panel jaringan menggunakan perintah run ncpa.cpl untuk efisiensi konfigurasi antarmuka.

1.5 Interface Identification
<img width="1024" height="768" alt="ethernet" src="https://github.com/user-attachments/assets/16891a5b-550a-4663-a64b-a41fafc5589e" />
Identifikasi antarmuka Ethernet aktif yang akan dikonfigurasi sebagai jalur komunikasi utama domain.

1.6 Protocol Selection (IPv4)
<img width="1024" height="768" alt="inet4" src="https://github.com/user-attachments/assets/f2b891d7-15a3-4f0a-b3f5-9562cc797dec" />
Memilih properti Internet Protocol Version 4 (TCP/IPv4) untuk menetapkan parameter Layer 3 secara manual.

1.7 Static IP & DNS Assignment
<img width="1024" height="768" alt="aturip" src="https://github.com/user-attachments/assets/5d90a557-af75-4f54-a2b1-d79b76bc9858" />
Penetapan pengalamatan IP statis 192.168.100.10 dan konfigurasi DNS loopback 127.0.0.1 sebagai syarat wajib Domain Controller.

1.8 Configuration Validation
<img width="1024" height="768" alt="properties" src="https://github.com/user-attachments/assets/2333095b-b493-4c5a-a5c1-20ea6754a5ea" />
Verifikasi akhir pada Ethernet Status untuk memastikan konfigurasi IP statis telah diterapkan dengan benar.

🛡️ Phase 2: Active Directory Domain Services (AD DS) Promotion
Transformasi server dari Stand-alone menjadi Domain Controller untuk mengelola resource jaringan secara terpusat.

2.1 Role Initiation
<img width="1024" height="768" alt="addroles" src="https://github.com/user-attachments/assets/9379d44f-300e-43e2-8048-1b71a3c5ffdb" />
Menginisiasi proses penambahan Roles and Features melalui Dashboard Server Manager.

2.2 Feature Selection (AD DS)
<img width="1024" height="768" alt="activedirect" src="https://github.com/user-attachments/assets/191c8645-2210-43f5-bbab-8eef48c4fb83" />
Pemilihan Role Active Directory Domain Services (AD DS) beserta fitur manajemen terkait (RSAT).

2.3 Confirmation & Dependency Check
<img width="1024" height="768" alt="n1" src="https://github.com/user-attachments/assets/54166215-47cd-4475-a876-fccc8c8b2251" />
Konfirmasi akhir mengenai fitur-fitur dan dependensi yang diperlukan untuk layanan AD DS.

2.4 Feature Installation
<img width="1024" height="768" alt="instal1" src="https://github.com/user-attachments/assets/a348e3dc-c54e-4210-b8c7-1270769362be" />
Proses instalasi biner AD DS berhasil diselesaikan; sistem siap untuk tahap promosi domain.

2.5 Forest & Domain Deployment
<img width="1024" height="768" alt="namedomain" src="https://github.com/user-attachments/assets/ad937bcc-86d9-43b2-87c6-2d44dd26d843" />
Memilih opsi 'Add a new forest' dengan Root Domain Name DCLAB.local.

2.6 NetBIOS Verification
<img width="1024" height="768" alt="namedomain" src="https://github.com/user-attachments/assets/ddd1dc34-dcac-45ef-9106-315ad9f67ad5" />
Validasi otomatis nama NetBIOS sebagai DCLAB untuk kompatibilitas resolusi nama lokal.

2.7 Database & SYSVOL Pathing
<img width="1024" height="768" alt="next" src="https://github.com/user-attachments/assets/2ffbe39f-3598-4900-ad77-6edbdb3f61ca" />
Menentukan jalur penyimpanan default untuk Database Active Directory (NTDS), Log Files, dan SYSVOL.

2.8 Prerequisites Final Check
<img width="1024" height="768" alt="done1" src="https://github.com/user-attachments/assets/7ab264e1-34c6-4c43-b2d0-4961244ea12c" />
Pemeriksaan prasyarat menyeluruh dengan status 'Passed successfully'.

2.9 Execution & Final Promotion
<img width="1024" height="768" alt="insdone" src="https://github.com/user-attachments/assets/45f40cd0-4a72-498c-bc26-5404d638ac35" />
Proses konfigurasi aktif sedang berjalan untuk menerapkan kebijakan direktori pada server DC-SVR-01.


👥 Phase 3: Identity & Access Management (User Creation)
Setelah infrastruktur domain aktif, langkah selanjutnya adalah mengonfigurasi objek pengguna (User Objects) dan struktur organisasi (Organizational Unit) untuk manajemen akses yang terpusat.

3.1 Accessing Active Directory Management
<img width="1024" height="768" alt="ad1" src="https://github.com/user-attachments/assets/ad2c590e-40ec-4c58-977a-11189a093272" />
Membuka konsol Active Directory Users and Computers melalui menu Tools di Server Manager untuk mengelola objek domain.

3.2 Organizational Unit (OU) Creation
<img width="1024" height="768" alt="dc2" src="https://github.com/user-attachments/assets/62f46089-b9f7-4eea-b66d-042474f394f3" />
Membuat Organizational Unit (OU) baru bernama Staff_IT. Penggunaan OU bertujuan untuk mengelompokkan user berdasarkan departemen agar penerapan kebijakan (GPO) lebih terstruktur.

3.3 New User Initialization
<img width="1024" height="768" alt="dc3" src="https://github.com/user-attachments/assets/513e704a-1f5c-49c0-8bc4-75f1352196d8" />
Menginisiasi pembuatan user baru di dalam OU Staff_IT dengan menetapkan nama lengkap dan User Logon Name (ID: salman) yang akan digunakan untuk autentikasi client.

3.4 Security & Password Policy
<img width="1024" height="768" alt="dc4" src="https://github.com/user-attachments/assets/66949257-d972-4a92-af52-cf0bbffc2ebe" />
Menetapkan password yang memenuhi kriteria kompleksitas. Opsi 'User must change password at next logon' diaktifkan untuk memastikan keamanan akun secara personal pada login pertama.

3.5 Account Confirmation
<img width="1024" height="768" alt="dc5" src="https://github.com/user-attachments/assets/b609b524-fedf-475e-94ea-03eab60d82a8" />
Melakukan verifikasi akhir terhadap parameter user sebelum akun resmi dibuat dalam database Active Directory.

3.6 Identity Management Validation
<img width="1024" height="768" alt="dc6" src="https://github.com/user-attachments/assets/613a8d2c-7b03-4c12-b0c0-899949990a1d" />
Validasi akhir menunjukkan user Salman telah berhasil terdaftar di dalam OU Staff_IT dan siap digunakan untuk pengujian konektivitas pada sisi client.


🔐 Phase 4: Endpoint Security & Policy Management (GPO)
Pada fase ini, dilakukan implementasi Group Policy Object (GPO) untuk mengatur standarisasi keamanan pada komputer client. Kebijakan ini diterapkan secara spesifik pada Organizational Unit (OU) yang telah dibuat sebelumnya.


4.1 Accessing Group Policy Management
<img width="1024" height="768" alt="gp1" src="https://github.com/user-attachments/assets/04f280cd-9f82-4f84-b3dc-6ee1b0fbd821" />
Membuka konsol Group Policy Management melalui Server Manager untuk mengelola kebijakan seluruh objek di dalam domain.

4.2 GPO Deployment on Specific OU
<img width="1024" height="768" alt="gp2" src="https://github.com/user-attachments/assets/c2046e28-3a3f-48ca-baf0-3993866a9e17" />
Memilih OU Staff_IT sebagai target penerapan kebijakan agar aturan yang dibuat hanya berdampak pada user di departemen tersebut.

4.3 Creating New Group Policy Object
<img width="1024" height="768" alt="gp3" src="https://github.com/user-attachments/assets/2798dd77-7415-4b73-983f-f1f043c0a678" />
Membuat GPO baru dengan nama GPO_PEMBATASAN_USER. Langkah ini memisahkan kebijakan khusus dari kebijakan default domain (Default Domain Policy).

4.4 Group Policy Editor Initiation
<img width="1024" height="768" alt="gp4" src="https://github.com/user-attachments/assets/02c6656a-fa45-4751-b2d7-1cb3403ed406" />
Masuk ke mode Group Policy Management Editor untuk melakukan konfigurasi spesifik pada sisi User Configuration.

4.5 Policy Path Navigation
<img width="1024" height="768" alt="gp5" src="https://github.com/user-attachments/assets/e421a9e1-194c-4fac-b1c8-c14507586996" />
Melakukan navigasi ke folder Administrative Templates: Control Panel untuk menemukan kebijakan pembatasan akses sistem.

4.6 Implementing Control Panel Restriction
<img width="1024" height="768" alt="gp6" src="https://github.com/user-attachments/assets/d66c4827-9799-4333-bf33-f39a922c3a51" />
Memilih kebijakan 'Prohibit access to Control Panel and PC settings' untuk mencegah user melakukan perubahan konfigurasi pada workstation.

4.7 Enabling Policy Setting
<img width="1024" height="768" alt="gp7" src="https://github.com/user-attachments/assets/bbf40d67-f698-41bb-be88-501febec920f" />
Mengubah status kebijakan menjadi Enabled. Hal ini secara otomatis akan memblokir akses ke pengaturan sistem bagi seluruh user di bawah OU Staff_IT.

4.8 Finalizing Configuration
<img width="1024" height="768" alt="gp8" src="https://github.com/user-attachments/assets/360bb7bd-d8c6-4049-a590-eea5705fca7b" />
Memastikan pengaturan telah tersimpan dengan benar pada editor sebelum didistribusikan ke seluruh jaringan.

4.9 Policy Link Verification
<img width="1024" height="768" alt="gp9" src="https://github.com/user-attachments/assets/a4cd96b2-5aff-4bca-8c7d-d566fca06e4c" />
Verifikasi akhir pada konsol utama menunjukkan bahwa PEMBATASAN_USER telah aktif dan terhubung (linked) secara benar pada OU Staff_IT.
