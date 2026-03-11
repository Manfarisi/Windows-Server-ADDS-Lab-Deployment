Phase 1: System Initialization & Network Configuration

<img width="1024" height="768" alt="servermanager" src="https://github.com/user-attachments/assets/81f1aaac-e5a6-40b4-8519-d671089eca4d" />
Melakukan audit awal pada panel Server Manager untuk memverifikasi identitas perangkat yang masih menggunakan konfigurasi default.

<img width="1024" height="768" alt="namaserver" src="https://github.com/user-attachments/assets/2709a9e3-d272-4d9c-9f86-72b1e96ca25c" />
Implementasi standar Naming Convention dengan mengubah Computer Name menjadi DC-SVR-01 melalui jendela System Properties.

<img width="1024" height="768" alt="restart" src="https://github.com/user-attachments/assets/66e56e70-f4fb-483b-87f0-0bddc48236e1" />
Proses reboot sistem untuk memastikan perubahan nama host terdaftar secara permanen pada registri sistem Windows

<img width="1024" height="768" alt="ncpacpl" src="https://github.com/user-attachments/assets/7a0fe096-7333-44dd-a412-e15b54560de2" />
Mengakses kontrol panel jaringan menggunakan perintah run ncpa.cpl untuk efisiensi konfigurasi antarmuka.

<img width="1024" height="768" alt="ethernet" src="https://github.com/user-attachments/assets/16891a5b-550a-4663-a64b-a41fafc5589e" />
Identifikasi antarmuka Ethernet aktif yang akan dikonfigurasi sebagai jalur komunikasi utama domain

<img width="1024" height="768" alt="inet4" src="https://github.com/user-attachments/assets/f2b891d7-15a3-4f0a-b3f5-9562cc797dec" />
Memilih properti Internet Protocol Version 4 (TCP/IPv4) untuk menetapkan parameter Layer 3 secara manual.


<img width="1024" height="768" alt="aturip" src="https://github.com/user-attachments/assets/5d90a557-af75-4f54-a2b1-d79b76bc9858" />
Penetapan pengalamatan IP statis 192.168.100.10 dan konfigurasi DNS loopback 127.0.0.1 sebagai syarat wajib Domain Controller.

<img width="1024" height="768" alt="properties" src="https://github.com/user-attachments/assets/2333095b-b493-4c5a-a5c1-20ea6754a5ea" />
Verifikasi akhir pada Ethernet Status untuk memastikan konfigurasi IP statis telah diterapkan dengan benar.


Fase 2: Promosi Domain Controller (AD DS)

<img width="1024" height="768" alt="addroles" src="https://github.com/user-attachments/assets/9379d44f-300e-43e2-8048-1b71a3c5ffdb" />
Menginisiasi proses penambahan Roles and Features melalui Dashboard Server Manager untuk mempersiapkan server dengan layanan direktori

<img width="1024" height="768" alt="activedirect" src="https://github.com/user-attachments/assets/191c8645-2210-43f5-bbab-8eef48c4fb83" />
Pemilihan Role Active Directory Domain Services (AD DS). Sistem secara otomatis menyarankan penambahan fitur manajemen terkait (RSAT) untuk mendukung operasional server.

<img width="1024" height="768" alt="n1" src="https://github.com/user-attachments/assets/54166215-47cd-4475-a876-fccc8c8b2251" />
Konfirmasi akhir mengenai fitur-fitur yang akan diinstal. Memastikan seluruh dependensi yang diperlukan untuk layanan AD DS telah masuk dalam daftar instalasi

<img width="1024" height="768" alt="instal1" src="https://github.com/user-attachments/assets/a348e3dc-c54e-4210-b8c7-1270769362be" />
Instalasi feature berhasil diselesaikan. Langkah krusial berikutnya adalah melakukan promosi server melalui tautan 'Promote this server to a domain controller'

<img width="1024" height="768" alt="namedomain" src="https://github.com/user-attachments/assets/ad937bcc-86d9-43b2-87c6-2d44dd26d843" />
Konfigurasi Deployment: Memilih opsi 'Add a new forest' dan menetapkan nama domain utama DCLAB.local sebagai identitas root jaringan.

<img width="1024" height="768" alt="namedomain" src="https://github.com/user-attachments/assets/ddd1dc34-dcac-45ef-9106-315ad9f67ad5" />
Verifikasi NetBIOS: Sistem secara otomatis memvalidasi nama domain NetBIOS sebagai DCLAB untuk kompatibilitas resolusi nama di infrastruktur lokal.

<img width="1024" height="768" alt="next" src="https://github.com/user-attachments/assets/2ffbe39f-3598-4900-ad77-6edbdb3f61ca" />
Penentuan lokasi direktori (Paths): Menetapkan jalur penyimpanan default untuk Database AD (NTDS), Log Files, dan SYSVOL.

<img width="1024" height="768" alt="done1" src="https://github.com/user-attachments/assets/7ab264e1-34c6-4c43-b2d0-4961244ea12c" />
Tahap Prerequisites Check: Sistem melakukan pemindaian menyeluruh untuk memastikan semua prasyarat teknis terpenuhi dengan status 'Passed successfully'.

<img width="1024" height="768" alt="insdone" src="https://github.com/user-attachments/assets/45f40cd0-4a72-498c-bc26-5404d638ac35" />
Tahap Eksekusi: Proses konfigurasi aktif sedang berjalan untuk menerapkan seluruh kebijakan, skema, dan partisi direktori pada server DC-SVR-01.
