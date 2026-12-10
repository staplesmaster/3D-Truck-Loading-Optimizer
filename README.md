# Hotel Booking Cancellation Prediction
Built and evaluated five classifiers from scratch for a Kaggle competition: K-nearest neighbors, a C4.5 decision tree, logistic regression, a support vector machine, and Naive Bayes. 

## Jalankan aplikasi

```sh
docker compose up --build
```

Buka http://localhost:8080 di browser.

## Setelah mengubah kode Python

```sh
docker compose restart app
```

Refresh browser untuk melihat perubahan.

Jika menambah library, masukkan ke `requirements.txt`,
lalu jalankan kembali `docker compose up --build`.

## Lihat log atau error

```sh
docker compose logs -f app
```

## Jalankan file Python lain

```sh
docker compose exec app python src/nama_file.py
```

Ganti `nama_file.py` dengan nama file yang ingin dijalankan.

## Hentikan aplikasi

```sh
docker compose down
```

Hasil disimpan di folder `output/` 
