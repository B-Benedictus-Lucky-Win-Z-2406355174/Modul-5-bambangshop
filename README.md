# BambangShop Publisher App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases and methods to access the databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a basic functionality that makes BambangShop work: ability to create, read, and delete `Product`s.
This repository already contains a functioning `Product` model, repository, service, and controllers that you can try right away.

As this is an Observer Design Pattern tutorial repository, you need to implement another feature: `Notification`.
This feature will notify creation, promotion, and deletion of a product, to external subscribers that are interested of a certain product type.
The subscribers are another Rocket instances, so the notification will be sent using HTTP POST request to each subscriber's `receive notification` address.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Publisher" folder.
This Postman collection also contains endpoints that you need to implement later on (the `Notification` feature).

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    APP_INSTANCE_ROOT_URL="http://localhost:8000"
    ```
    Here are the details of each environment variable:
    | variable              | type   | description                                                |
    |-----------------------|--------|------------------------------------------------------------|
    | APP_INSTANCE_ROOT_URL | string | URL address where this publisher instance can be accessed. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)

## Mandatory Checklists (Publisher)
-   [ ] Clone https://gitlab.com/ichlaffterlalu/bambangshop to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [ ] Commit: `Create Subscriber model struct.`
    -   [ ] Commit: `Create Notification model struct.`
    -   [ ] Commit: `Create Subscriber database and Subscriber repository struct skeleton.`
    -   [ ] Commit: `Implement add function in Subscriber repository.`
    -   [ ] Commit: `Implement list_all function in Subscriber repository.`
    -   [ ] Commit: `Implement delete function in Subscriber repository.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-1" questions in this README.
-   **STAGE 2: Implement services and controllers**
    -   [ ] Commit: `Create Notification service struct skeleton.`
    -   [ ] Commit: `Implement subscribe function in Notification service.`
    -   [ ] Commit: `Implement subscribe function in Notification controller.`
    -   [ ] Commit: `Implement unsubscribe function in Notification service.`
    -   [ ] Commit: `Implement unsubscribe function in Notification controller.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-2" questions in this README.
-   **STAGE 3: Implement notification mechanism**
    -   [ ] Commit: `Implement update method in Subscriber model to send notification HTTP requests.`
    -   [ ] Commit: `Implement notify function in Notification service to notify each Subscriber.`
    -   [ ] Commit: `Implement publish function in Program service and Program controller.`
    -   [ ] Commit: `Edit Product service methods to call notify after create/delete.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-3" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Publisher) Reflections

#### Reflection Publisher-1

1. Pada kasus BambangShop saat ini, satu model struct `Subscriber` sudah cukup. Semua subscriber masih menerima notifikasi dengan cara yang sama (HTTP request ke endpoint receiver), jadi trait belum wajib digunakan. Trait akan lebih berguna jika nanti ada beberapa jenis subscriber dengan perilaku update yang berbeda.

2. `Vec` sebenarnya masih bisa dipakai, tetapi untuk kasus ini struktur berbasis map lebih tepat. Karena `Program.id` dan `Subscriber.url` diharapkan unik, penyimpanan berbasis key membuat proses pencarian, penghapusan, dan pengecekan keunikan lebih jelas dan efisien dibanding menelusuri list satu per satu.

3. `DashMap` (atau struktur thread-safe lain) tetap dibutuhkan. Singleton dan `DashMap` menyelesaikan masalah yang berbeda: Singleton mengatur jumlah instance, sedangkan `DashMap` mengatur keamanan akses data saat concurrency. Karena web app bisa menerima request secara bersamaan, shared state yang thread-safe tetap diperlukan.

#### Reflection Publisher-2

1. Dalam MVC klasik, komponen Model memang bisa mencakup data sekaligus business logic. Namun pada praktik software engineering, pemisahan `Service` dan `Repository` membantu menjaga separation of concerns. `Repository` fokus pada akses dan penyimpanan data, sedangkan `Service` fokus pada aturan bisnis dan alur proses. Dengan pemisahan ini, kode lebih mudah diuji, lebih mudah dirawat, dan perubahan di penyimpanan data tidak terlalu memengaruhi logika bisnis.

2. Jika hanya menggunakan Model, maka setiap model seperti Program, Subscriber, dan Notification berpotensi menampung terlalu banyak tanggung jawab sekaligus: struktur data, validasi, aturan bisnis, dan interaksi ke penyimpanan atau notifikasi. Menurut saya kondisi ini akan meningkatkan kompleksitas karena relasi antarmodel jadi semakin rapat (high coupling), method di masing-masing model menjadi panjang, dan perubahan kecil pada satu kebutuhan bisa memicu perubahan berantai ke model lain. Akibatnya, kode menjadi lebih sulit dibaca, dites, dan dikembangkan.

3. Saya sudah mengeksplor Postman dan tool ini sangat membantu untuk menguji endpoint tanpa perlu membuat frontend terlebih dahulu. Dalam pengerjaan ini, Postman membantu saya mengirim request subscribe/unsubscribe dan memverifikasi respons API secara cepat, termasuk status code dan response body. Fitur yang menurut saya paling berguna adalah Collection (untuk menyimpan skenario request), Environment Variables (untuk ganti base URL/port dengan cepat), dan kemudahan mengulang request saat debugging. Ke depannya, fitur test script dan collection runner juga menarik untuk dipakai agar pengujian API bisa lebih konsisten dan semi-otomatis.

#### Reflection Publisher-3

1. Pada tutorial ini, variasi Observer Pattern yang digunakan adalah **Push model**. Publisher secara aktif mengirim data notifikasi ke subscriber ketika event terjadi (create, delete, atau promotion), sehingga subscriber tidak perlu meminta data terlebih dahulu.

2. Jika dibayangkan menggunakan **Pull model**, ada kelebihan dan kekurangannya. Kelebihannya, subscriber bisa lebih fleksibel menentukan kapan mengambil data, dan beban publisher untuk mendorong data bisa lebih ringan. Namun, kekurangannya adalah notifikasi cenderung tidak real-time (ada delay sesuai interval polling), jumlah request dari subscriber bisa meningkat, sehingga traffic lebih besar, dan pengelolaan sinkronisasi data menjadi lebih menantang.

3. Jika proses notifikasi tidak memakai multi-threading, maka pengiriman notifikasi cenderung berjalan satu per satu (sekuensial). Dampaknya, respons endpoint seperti create/delete/publish bisa menjadi lebih lambat, terutama jika ada subscriber yang lambat merespons atau timeout karena subscriber lain harus menunggu giliran. Menurut saya pendekatan tanpa multi-threading masih cukup untuk skala kecil (subscriber sedikit dan endpoint cepat), tetapi kurang ideal untuk beban yang lebih besar.
