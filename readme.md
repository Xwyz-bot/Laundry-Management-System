<img src="https://banners.beyondco.de/Laundry%20App.png?theme=light&packageManager=&packageName=&pattern=architect&style=style_1&description=Aplikasi+Management+Laundry&md=1&showWatermark=1&fontSize=100px&images=truck" />
<p>Halo, ini adalah aplikasi Laundry yang dibangun dengan cinta (love). Aplikasi ini sudah bisa multi toko loh, alias kamu bisa membuat cabang laundry.<br>

## Requirements

* Version 1.x , 2.x or 3.x use PHP 7.3 (Framework Laravel 8) [Versi 3.x](https://github.com/andes2912/laundry/tree/3.x)
* Version 3.1 use PHP 8.0 (Framework Laravel 9) [Versi 3.1](https://github.com/andes2912/laundry/tree/3.1)
* Version 4.x use PHP 8.2+ (Framework Laravel 11 + Filament 3) - Current Version
* Database (eg: MySQL 8.0+)
* Web Server (eg: Apache, Nginx, IIS)

Note: Docker setup uses PHP 8.3 by default.

## Framework

Laundry dibangun menggunakan [Laravel](http://laravel.com), the best existing PHP framework, as the foundation framework.

## Installation

* Install [Composer](https://getcomposer.org/download) and [Npm](https://nodejs.org/en/download)
* Clone the repository: `git clone https://github.com/andes2912/laundry.git`
* Install dependencies: `composer install ; npm install ; npm run dev`
* Run `cp .env.example .env` for create .env file
* Run `php artisan migrate --seed` for migration database
* Run `php artisan storage:link` for create folder storage
* Run `php artisan create:admin` for create user Administrator
* Run `php artisan queue:listen` for run queue

## Installation with Docker

Prerequisites: [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/)

1. Clone the repository: `git clone https://github.com/andes2912/laundry.git`
2. Copy environment file: `cp .env.docker .env`
3. Start the containers: `docker-compose up -d --build`
4. Install dependencies: `docker-compose exec app composer install`
5. Install NPM dependencies: `docker-compose exec app npm install && docker-compose exec app npm run build`
6. Generate application key: `docker-compose exec app php artisan key:generate`
7. Run migrations: `docker-compose exec app php artisan migrate --seed`
8. Create storage link: `docker-compose exec app php artisan storage:link`
9. Create admin user: `docker-compose exec app php artisan create:admin`
10. Access the application at: http://localhost:8000
11. Access Filament admin panel at: http://localhost:8000/admin

To stop the containers: `docker-compose down`

Note: Docker setup uses PHP 8.3, Laravel 11, and Filament 3 admin panel. PHP 8.2+ is the minimum requirement.

Note : Aplikasi ini akan terus saya update.<br>
Kalau ada pertanyaan bisa kontak aku di email ini <b>andridesmana29@outlook.com</b>
</p>

## Package
- [IndoBank](https://github.com/andes2912/indobank) package Laravel untuk menyimpan data Nama Bank yang ada di Indonesia


## Fitur Release
 #### [Versi 3.1](https://github.com/andes2912/laundry/tree/3.1)
   #### Administrator
   * Dashboard Administrator
   * Tambah User Karyawan
   * Lihat data transaksi
   * Data Finance
   * Data Harga
   * Atur target laundry
   * Ubah thema (untuk saat ini hanya ada Dark & White)
   * Data Bank
   * Setting Notifikasi Email, Telegram dan WhatsAapp
   * Dokumentasi

   #### Karyawan
   * Dashboard Karyawan
   * Data order masuk
   * Data customer
   * Tambah customer
   * Tambah transaksi Laundry
   * Laporan
   * Ubah thema (untuk saat ini hanya ada Dark & White)

   #### Customer
   * Dashboard Customer
   * Ubah thema (untuk saat ini hanya ada Dark & White)
   * Notification List


## Sponsors

Support E-Laundry by becoming a sponsor on [Saweria](https://saweria.co/andes2912). Your logo will show up here with a link to your website.

## Any Questions ?

Please contact me on [Andri Desmana](mailto:andridesmana29@outlook.com?subject=[GitHub]%20Questesion%20Pap!Kos) or [Telegram](https://t.me/andridesmana)

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

## Dashboard Administrator
<img src="https://github.com/andes2912/laundry/blob/2.x/public/images/v2.x/Dashboard%20Admin%20-%20Laundry.png" />

## Page Finane Administrator
<img src="https://github.com/andes2912/laundry/blob/2.x/public/images/v2.x/Page%20Finance%20Admin%20-%20Laundry.png" />

## Page Harga Laundry Administrator
<img src="https://github.com/andes2912/laundry/blob/2.x/public/images/v2.x/Page%20Harga%20Laundry%20Admin%20-%20Laundry.png" />

## Dashboard Karyawan
<img src="https://github.com/andes2912/laundry/blob/2.x/public/images/v2.x/Dashboard%20Karyawan%20-%20Laundry.png" />

## Page Pemesanan Laundry Karyawan
<img src="https://github.com/andes2912/laundry/blob/2.x/public/images/v2.x/Page%20Add%20Order%20-%20Laundry.png" />
