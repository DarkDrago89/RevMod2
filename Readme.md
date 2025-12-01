[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/n46DTjYP)
| Name           | NRP        | Kelas     |
| ---            | ---        | ----------|
| Agil Lukman Hakim Muchdi | 5025241037 | A |



## Put your topology config image here!

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/d24bd2ff-30b2-4804-8ed5-13e2c32ea91b" />

## Put your GNS3 Project file here!

[`Put file URL here`](https://drive.google.com/file/d/15kJrcY8jD26S3UPwcpPG-gkS_GjpIcY3/view?usp=sharing)

<br>

## Soal 1

> Dokumentasikan hasil pengelompokan subnet yang telah dibuat.

> _Document the results of the subnet grouping that has been created._

**Answer:**

- Screenshot

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/81fa2081-99e5-4095-b431-6078a4e9f92e" />

- Explanation
```
10.19.3.X
CaptainAmerica
Falcon
BlackPanther eth1

10.19.4.X
WinterSoldier
Hawkeye
BlackPanther eth2

10.19.1.X
BlackPanther eth0
IronMan eth1

10.19.2.X
BlackWidow eth0
IronMan eth2

10.19.5.X
Thor
ScarletWitch
BlackWidow eth2

10.19.6.X
Hulk
Vision eth0
BlackWidow eth1

10.19.7.X
SpiderMan
DoctorStrange
Vision eth1
```

<br>

## Soal 2

> Lakukan konfigurasi routing agar setiap node dapat saling berkomunikasi. Pastikan setiap router dapat mengirimkan paket ke jaringan lain melalui tabel routing yang sesuai. Sertakan bukti bahwa Falcon bisa melakukan ping ke SpiderMan, DoctorStrange, dan ScarletWitch.

> _Configure routing so that each node can communicate with each other. Ensure each router can forward packets to other networks through the appropriate routing table. Include proof that Falcon can ping SpiderMan, Doctor Strange, and ScarletWitch._

**Answer:**

- Screenshot

<img width="1920" height="1020" alt="Screenshot 2025-10-10 023655" src="https://github.com/user-attachments/assets/a7911976-bdee-4b53-9837-f547578c1e82" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/627765e0-ddbb-4d25-9d68-dc82389f4c99" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/747dad37-4fc5-472f-b96b-ec9407152aa7" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/269ca5b0-17a2-4da8-95c6-6eb44338aeb4" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/3def549b-7814-4591-bcc1-9e85b2a8688b" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/65706d6f-9059-4702-9366-9b0e7dc9d599" />

- Explanation

Dibuat `configure` di interface setiap router dengan isi berikut 

_IronMan_
```
auto eth0
iface eth0 inet dhcp

auto eth1
iface eth1 inet static
    address 10.19.1.2
    netmask 255.255.255.0

auto eth2
iface eth2 inet static
    address 10.19.2.1
    netmask 255.255.255.0

up ip route add 10.19.3.0/24 via 10.19.1.1
up ip route add 10.19.4.0/24 via 10.19.1.1

up ip route add 10.19.5.0/24 via 10.19.2.2
up ip route add 10.19.6.0/24 via 10.19.2.2
up ip route add 10.19.7.0/24 via 10.19.2.2

up iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE -s 10.19.0.0/16
up echo nameserver 192.168.122.1 > /etc/resolv.conf
```

_BlackPanther_
```
auto eth0
iface eth0 inet static
    address 10.19.1.1
    netmask 255.255.255.0

auto eth1
iface eth1 inet static
    address 10.19.3.1
    netmask 255.255.255.0

auto eth2
iface eth2 inet static
    address 10.19.4.1
    netmask 255.255.255.0

up echo nameserver 192.168.122.1 > /etc/resolv.conf
up ip route add default via 10.19.1.2
up ip route add 10.19.2.0/24 via 10.19.1.2
```

_BlackWidow_
```
auto eth0
iface eth0 inet static
    address 10.19.2.2
    netmask 255.255.255.0

auto eth1
iface eth1 inet static
    address 10.19.6.1
    netmask 255.255.255.0

auto eth2
iface eth2 inet static
    address 10.19.5.1
    netmask 255.255.255.0

up ip route add default via 10.19.2.1
up ip route add 10.19.1.0/24 via 10.19.2.1
up ip route add 10.19.7.0/24 via 10.19.6.2

up echo nameserver 192.168.122.1 > /etc/resolv.conf
```

_Vision_
```
auto eth0
iface eth0 inet static
    address 10.19.6.2
    netmask 255.255.255.0

auto eth1
iface eth1 inet static
    address 10.19.7.1
    netmask 255.255.255.0

up echo nameserver 192.168.122.1 > /etc/resolv.conf
    up ip route add default via 10.19.6.1
    up ip route add 10.19.2.0/24 via 10.19.6.1
    up ip route add 10.19.5.0/24 via 10.19.6.1
    up ip route add 10.19.1.0/24 via 10.19.6.1
    up ip route add 10.19.3.0/24 via 10.19.6.1
    up ip route add 10.19.4.0/24 via 10.19.6.1
```

_CaptainAmerica_
```
auto eth0
iface eth0 inet static
    address 10.19.3.4
    netmask 255.255.255.0
    gateway 10.19.3.1
    dns-nameservers 8.8.8.8

up echo nameserver 192.168.122.1 > /etc/resolv.conf
```

_WinterSoldier_
```
auto eth0
iface eth0 inet static
    address 10.19.4.2
    netmask 255.255.255.0
    gateway 10.19.4.1
    dns-nameservers 8.8.8.8

up echo nameserver 192.168.122.1 > /etc/resolv.conf
```

<br>

## Soal 3

> Lakukan konfigurasi agar semua node dapat terhubung ke internet. Sertakan hasil uji coba dengan melakukan ping ke google.com dari node Falcon, CaptainAmerica, SpiderMan, dan Thor.

> _Configure all nodes to connect to the internet. Include test results by pinging google.com from the Falcon, CaptainAmerica, SpiderMan, and Thor nodes._

**Answer:**

- Screenshot

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/e003c183-f56e-4e24-a582-a375e86ef11e" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/f6e90a92-c138-4c05-bc98-3ead8c81f06b" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/1e593da9-d50b-48e8-8803-bb523026167b" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/78cfe07e-24b2-4c37-88ec-a79db45399a3" />


- Explanation

Agar seluruh node dapat terhubung ke internet, **IronMan** dijadikan gateway utama yang terhubung langsung ke NAT (interface `eth0` berstatus DHCP).
Semua router lain diarahkan agar **default route** mereka menuju IronMan:

* BlackPanther => `default via 10.19.1.2`
* BlackWidow => `default via 10.19.2.1`
* Vision => `fault via 10.19.6.1`

Untuk mengizinkan lalu lintas keluar, IronMan mengaktifkan NAT dengan:

```
up iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE -s 10.19.0.0/16
```

Setiap router dan client juga diberikan DNS resolver agar dapat mengakses domain publik:

```
up echo nameserver 192.168.122.1 > /etc/resolv.conf
```

<br>

## Soal 4

> Berikan Falcon alamat IP dalam rentang [Prefix IP].3.20 - [Prefix IP].3.25
> <br> </br>
> Berikan Hawkeye alamat IP dalam rentang [Prefix IP].4.30 - [Prefix IP].4.35
> <br> </br>
> Berikan Hulk alamat IP dalam rentang [Prefix IP].6.50 - [Prefix IP].6.55

<br>

> _Give Falcon an IP address in the range [IP Prefix].3.20 - [IP Prefix].4.35_
> <br> </br>
> _Give Hawkeye an IP address in the range [IP Prefix].4.30 - [IP Prefix].4.35_
> <br> </br>
> _Give Hulk an IP address in the range [IP Prefix].6.50 - [IP Prefix].6.55_

**Answer:**

- Screenshot

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/09692931-fb00-4923-bdce-80602c45bf30" />

<img width="1920" height="1020" alt="Screenshot 2025-10-09 145323" src="https://github.com/user-attachments/assets/ca2cdf27-5a7a-49d5-bde4-f29d949dc4c8" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/9fe15b1f-b932-4b1d-8f70-394a319786f0" />

- Explanation

Edit file konfigurasi `isc-dhcp-server` pada `/etc/dhcp/dhcpd.conf`
```
subnet 10.19.3.0 netmask 255.255.255.0 {
  range 10.19.3.20 10.19.3.25;
  option routers 10.19.3.1;
  option subnet-mask 255.255.255.0;
  default-lease-time 120;
  max-lease-time 6000;
}

subnet 10.19.4.0 netmask 255.255.255.0 {
  range 10.19.4.30 10.19.4.35;
  option routers 10.19.4.1;
  option subnet-mask 255.255.255.0;
  default-lease-time 120;
  max-lease-time 6000;
}

subnet 10.19.6.0 netmask 255.255.255.0 {
  range 10.19.6.50 10.19.6.55;
  option routers 10.19.6.1;
  option subnet-mask 255.255.255.0;
  default-lease-time 120;
  max-lease-time 6000;
}
```

<br>

## Soal 5

> Berikan ScarletWitch dan Thor alamat IP dalam rentang [Prefix IP].5.40 - [Prefix IP].5.45 dan [Prefix IP].5.100 - [Prefix IP].5.105

> _Give ScarletWitch and Thor IP addresses in the range [IP Prefix].5.40 - [IP Prefix].5.45 and [IP Prefix].5.100 - [IP Prefix].5.105_

**Answer:**

- Screenshot

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/be8565c8-c18d-4e03-9385-39761444f9c1" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/eefb21c2-37db-4df8-a0c0-0e8aacdec9c3" />

- Explanation

Edit file konfigurasi `isc-dhcp-server` pada `/etc/dhcp/dhcpd.conf` dan tambahkan : 
```
class "thor" {
  match if substring(hardware, 1, 6) = 02:42:84:24:48:00;
}

class "scarlet" {
  match if substring(hardware, 1, 6) = 02:42:24:94:2e:00;
}

subnet 10.19.5.0 netmask 255.255.255.0 {
  option routers 10.19.5.1;
  option subnet-mask 255.255.255.0;
  default-lease-time 120;
  max-lease-time 6000;

  pool {
    allow members of "thor";
    range 10.19.5.100 10.19.5.105;
  }

  pool {
    allow members of "scarlet";
    range 10.19.5.40 10.19.5.45;
  }
}
```
<br>

## Soal 6

> Berikan SpiderMan dan DoctorStrange alamat IP dalam rentang [Prefix IP].7.60 - [Prefix IP].7.65  dan [Prefix IP].7.110 - [Prefix IP].7.115

> _Give SpiderMan and DoctorStrange IP addresses in the ranges [IP Prefix].7.60 - [IP Prefix].7.65 and [IP Prefix].7.110 - [IP Prefix].7.115_

**Answer:**

- Screenshot

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/f5cd0842-ff56-48f7-836e-a8b68dac1481" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/6198bc60-5a9a-4db0-822d-976df74fb5e1" />

- Explanation

Edit file konfigurasi `isc-dhcp-server` pada `/etc/dhcp/dhcpd.conf` dan tambahkan : 

```
class "spiderman" {
  match if substring(hardware, 1, 6) = 16:1c:1f:1a:15:5b;
}

class "doctor" {
  match if substring(hardware, 1, 6) = 02:42:ee:9d:13:00;
}

subnet 10.19.7.0 netmask 255.255.255.0 {
  option routers 10.19.7.1;
  option subnet-mask 255.255.255.0;
  default-lease-time 600;
  max-lease-time 7200;

  pool {
    allow members of "spiderman";
    range 10.19.7.60 10.19.7.65;
  }

  pool {
    allow members of "doctor";
    range 10.19.7.110 10.19.7.115;
  }
}
```

<br>

## Soal 7

> Tetapkan waktu peminjaman alamat IP pada DHCP server untuk client yang terhubung melalui Switch 2 selama 5 menit (Default), dan untuk client melalui Switch 5 selama 10 menit (Default). Tetapkan juga batas waktu peminjaman maksimal selama 2 jam.
> <br> </br>
> Tetapkan waktu peminjaman alamat IP pada DHCP server untuk client yang terhubung melalui Switch 1 dan Switch 3 selama 2 menit (Default). Tetapkan juga batas waktu peminjaman maksimal selama 100 menit.

<br>

> _Set the IP address lease period on the DHCP server for clients connected through Switch 2 to 5 minutes (default), and for clients connected through Switch 5 to 10 minutes (default). Also, set the maximum lease period to 2 hours._
> <br> </br>
> _Set the IP address lease time on the DHCP server for clients connected via Switch 1 and Switch 3 to 2 minutes (default). Also set the maximum lease time limit to 100 minutes._

**Answer:**

- Screenshot

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/4cadcc5a-d55a-4d8e-9f53-062a8b6b0f85" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/94bf5c18-0148-4a30-964e-7772eeaf8782" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/49144150-4218-451e-83a6-3b6e2e8512db" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/1f784b91-6c76-44a6-8763-d87b908ba736" />

- Explanation

Pengaturan waktu peminjaman IP dilakukan pada **DHCP Server (CaptainAmerica)** untuk membedakan durasi sewa IP berdasarkan jaringan (switch) yang terhubung.
Setiap subnet diatur dengan nilai `default-lease-time` dan `max-lease-time` berbeda sesuai instruksi soal:

* **Switch 1 & 3 → 2 menit (default), 100 menit (maksimal)**
* **Switch 2 → 5 menit (default), 2 jam (maksimal)**
* **Switch 5 → 10 menit (default), 2 jam (maksimal)**

Berikut konfigurasi lengkap pada file `/etc/dhcp/dhcpd.conf`:

```
# --- Konfigurasi untuk Jaringan A1 (Falcon) ---
subnet 10.19.3.0 netmask 255.255.255.0 {
  option routers 10.19.3.1;
  default-lease-time 120; # 2 menit
  max-lease-time 6000; # 100 menit
  pool {
    failover peer "avenger";
    range 10.19.3.20 10.19.3.25;
  }
}

# --- Konfigurasi untuk Jaringan A4 (Hawkeye) ---
subnet 10.19.4.0 netmask 255.255.255.0 {
  option routers 10.19.4.1;
  default-lease-time 300; # 5 menit
  max-lease-time 7200; # 2 jam

  pool {
    failover peer "avenger";
    range 10.19.4.30 10.19.4.35;
  }

  host hawkeye {
    hardware ethernet 02:42:08:bd:7e:00;
    fixed-address 10.19.4.5;
  }
}

# --- Konfigurasi untuk Jaringan A8 (ScarletWitch & Thor) ---
class "scarlet" { match if substring(hardware, 1, 6) = 02:42:24:94:2e:00; }
subnet 10.19.5.0 netmask 255.255.255.0 {
  option routers 10.19.5.1;
  default-lease-time 120; # 2 menit
  max-lease-time 6000; # 100 menit
  pool {
    failover peer "avenger";
    range 10.19.5.50 10.19.5.100;
  }

  pool {
    allow members of "scarlet";
    failover peer "avenger";
    range 10.19.5.40 10.19.5.45;
  }

  host thor {
    hardware ethernet 02:42:84:24:48:00;
    fixed-address 10.19.5.5;
  }
}

# --- Konfigurasi untuk Jaringan A6 (Hulk) ---
subnet 10.19.6.0 netmask 255.255.255.0 {
  option routers 10.19.6.1;
  default-lease-time 600; # 10 menit
  max-lease-time 7200; # 2 jam
  pool {
    failover peer "avenger";
    range 10.19.6.50 10.19.6.55;
  }

  host hulk {
    hardware ethernet 02:42:1e:d6:f1:00;
  }
}

# --- Konfigurasi untuk Jaringan A13 (SpiderMan & DoctorStrange) ---
class "doctor" { match if substring(hardware, 1, 6) = 02:42:ee:9d:13:00; }
subnet 10.19.7.0 netmask 255.255.255.0 {
  option routers 10.19.7.1;
  default-lease-time 600; # 10 menit
  max-lease-time 7200; # 2 jam
  pool {
    failover peer "avenger";
    range 10.19.7.50 10.19.7.100;
  }

  pool {
    failover peer "avenger";
    allow members of "doctor";
    range 10.19.7.110 10.19.7.115;
  }

  host spiderman {
    hardware ethernet 16:1c:1f:1a:15:5b;
    fixed-address 10.19.7.5;
  }
}
```

Konfigurasi waktu peminjaman IP ditentukan oleh:
* `default-lease-time <detik>` untuk durasi standar,
* `max-lease-time <detik>` untuk batas maksimum.
Sebagai contoh, 2 menit = `120`, 5 menit = `300`, 10 menit = `600`, dan 2 jam = `7200`.
Dengan konfigurasi ini, setiap jaringan memiliki durasi sewa IP sesuai kebutuhan, sehingga manajemen DHCP menjadi lebih efisien dan fleksibel.

<br>

## Soal 8

> Ubah konfigurasi DHCP Server agar Hawkeye, Thor, dan SpiderMan mendapatkan IP statis dengan [Prefix IP].x.5, namun masih menggunakan DHCP.

> _Change the DHCP Server configuration so that Hawkeye, Thor, and SpiderMan get static IPs with [Prefix IP].x.5, but still use DHCP._

**Answer:**

- Screenshot

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/2b694035-ccac-470b-a5ba-1f29837f8c48" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/0e66b095-61d9-4bfe-8b30-cec2cc62e546" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/834b155f-e54f-43f6-98a3-11d025422475" />

- Explanation
  
Konfigurasi ini menggunakan metode **DHCP static mapping** dengan mengikat alamat IP berdasarkan **MAC address** perangkat tertentu.
Dengan cara ini, klien tetap menggunakan DHCP (tidak perlu set manual), tetapi selalu mendapatkan alamat IP yang sama (`.5`) setiap kali tersambung.

```
# --- Konfigurasi untuk Jaringan A1 (Falcon) ---
subnet 10.19.3.0 netmask 255.255.255.0 {
  option routers 10.19.3.1;
  default-lease-time 120; # 2 menit
  max-lease-time 6000; # 100 menit
  pool {
    failover peer "avenger";
    range 10.19.3.20 10.19.3.25;
  }
}

# --- Konfigurasi untuk Jaringan A4 (Hawkeye) ---
subnet 10.19.4.0 netmask 255.255.255.0 {
  option routers 10.19.4.1;
  default-lease-time 300; # 5 menit
  max-lease-time 7200; # 2 jam

  pool {
    failover peer "avenger";
    range 10.19.4.30 10.19.4.35;
  }

  host hawkeye {
    hardware ethernet 02:42:08:bd:7e:00;
    fixed-address 10.19.4.5; #untuk Hawkeye
  }
}

# --- Konfigurasi untuk Jaringan A8 (ScarletWitch & Thor) ---
class "scarlet" { match if substring(hardware, 1, 6) = 02:42:24:94:2e:00; }
subnet 10.19.5.0 netmask 255.255.255.0 {
  option routers 10.19.5.1;
  default-lease-time 120; # 2 menit
  max-lease-time 6000; # 100 menit
  pool {
    failover peer "avenger";
    range 10.19.5.50 10.19.5.100;
  }

  pool {
    allow members of "scarlet";
    failover peer "avenger";
    range 10.19.5.40 10.19.5.45;
  }

  host thor {
    hardware ethernet 02:42:84:24:48:00;
    fixed-address 10.19.5.5; #untuk Thor
  }
}

# --- Konfigurasi untuk Jaringan A6 (Hulk) ---
subnet 10.19.6.0 netmask 255.255.255.0 {
  option routers 10.19.6.1;
  default-lease-time 600; # 10 menit
  max-lease-time 7200; # 2 jam
  pool {
    failover peer "avenger";
    range 10.19.6.50 10.19.6.55;
  }

  host hulk {
    hardware ethernet 02:42:1e:d6:f1:00;
  }
}

# --- Konfigurasi untuk Jaringan A13 (SpiderMan & DoctorStrange) ---
class "doctor" { match if substring(hardware, 1, 6) = 02:42:ee:9d:13:00; }
subnet 10.19.7.0 netmask 255.255.255.0 {
  option routers 10.19.7.1;
  default-lease-time 600; # 10 menit
  max-lease-time 7200; # 2 jam
  pool {
    failover peer "avenger";
    range 10.19.7.50 10.19.7.100;
  }

  pool {
    failover peer "avenger";
    allow members of "doctor";
    range 10.19.7.110 10.19.7.115;
  }

  host spiderman {
    hardware ethernet 16:1c:1f:1a:15:5b;
    fixed-address 10.19.7.5; #dan untuk SpiderMan
  }
}
```

<br>

## Soal 9

> Buatlah konfigurasi DHCP Failover dengan WinterSoldier sebagai DHCP server backup untuk CaptainAmerica.

> _Create a DHCP Failover configuration with WinterSoldier as the backup DHCP server for CaptainAmerica._

**Answer:**

- Screenshot

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/ab90a5bb-d082-4cee-b7d2-9fa4c3c2e6bf" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/0c86c588-5651-4bee-88c4-a74292882386" />

- Explanation

Instal **dhcp-server** pada **WinterSoldier** lalu ikuti langkah-langkah yang sama seperti dalam pembuatan server milik **CaptainAmerica**
dan tambahkan ini pada `/etc/default/isc-dhcp-server` di **WinterSoldier**
```
failover peer "avenger" {
  secondary; # menunjukan secondary server
  address 10.19.4.2; # alamat server WinterSoldier
  peer address 10.19.3.4; # alamat primary server CaptainAmerica
  max-response-delay 60;
  max-unacked-updates 10;
  load balance max seconds 3;
}
```
tambahkan juga pada **CaptainAmerica** :
```
failover peer "avenger" {
  primary; # menunjukan primary server
  address 10.19.3.4; # alamat server CaptainAmerica
  peer address 10.19.4.2; # alamat partner / secondary server (WinterSoldier)
  max-response-delay 60;
  max-unacked-updates 10;
  mclt 1800;
  split 128; # pembagian beban kerja 50:50
  load balance max seconds 3;
}
```

<br>

## Soal 10

> Buatlah konfigurasi agar CaptainAmerica dan WinterSoldier berjalan dengan mode Load Balancing.

> _Create a configuration so that CaptainAmerica and WinterSoldier run in Load Balancing mode._

**Answer:**

- Screenshot

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/1e1c8e7d-cc7f-4635-a784-2f71ad66f1d1" />

- Explanation
  
Buat configurasi dari split menjadi 128 (setengah dari 256) :
```
failover peer "avenger" {
  primary; # menunjukan primary server
  address 10.19.3.4; # alamat server CaptainAmerica
  peer address 10.19.4.2; # alamat partner / secondary server (WinterSoldier)
  max-response-delay 60;
  max-unacked-updates 10;
  mclt 1800;
  split 128; # pembagian beban kerja 50:50
  load balance max seconds 3;
}
```
<br>
  
## Problems

## Revisions (if any)
Semua soal saya revisi
