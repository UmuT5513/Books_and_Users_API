# Books and Users API

FastAPI ile geliştirilmiş kitap ve kullanıcı yönetim sistemi. SQLAlchemy ORM kullanarak SQLite veritabanı üzerinde CRUD operasyonları gerçekleştirir.

## Özellikler

- ✅ Kitap ekleme, listeleme, güncelleme ve sorgulama
- ✅ Kullanıcı ekleme ve listeleme
- ✅ Kitapları kullanıcılara atama
- ✅ Gelişmiş arama özellikleri (başlık, yazar, yıl)
- ✅ SQLAlchemy ORM ile veritabanı yönetimi
- ✅ Pydantic ile veri doğrulama

## Teknolojiler

- **FastAPI**: Modern, hızlı web framework
- **SQLAlchemy**: SQL toolkit ve ORM
- **Pydantic**: Veri doğrulama
- **SQLite**: Hafif veritabanı

## Kurulum

### Gereksinimler

- Python 3.10+
- pip

### Adımlar

1. Projeyi klonlayın veya indirin

2. Sanal ortam oluşturun (önerilen):
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

3. Gerekli paketleri yükleyin:
```bash
pip install fastapi sqlalchemy pydantic uvicorn
```

4. Uygulamayı başlatın:
```bash
uvicorn main:app --reload
```

5. Tarayıcınızda açın: `http://127.0.0.1:8000`

## API Dokümantasyonu

Uygulama çalıştıktan sonra otomatik dokümantasyona erişebilirsiniz:
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`


## Proje Yapısı

```
.
├── main.py          # Ana uygulama ve endpoint'ler
├── models.py        # SQLAlchemy veritabanı modelleri
├── schemas.py       # Pydantic şemaları
├── database.py      # Veritabanı konfigürasyonu
├── books.db         # SQLite veritabanı (otomatik oluşur)
└── README.md        # Proje dokümantasyonu
```

## Veritabanı Modelleri

### User
- `id`: Benzersiz kullanıcı kimliği
- `name`: Kullanıcı adı
- `email`: E-posta adresi (benzersiz olmalı)
- `books`: Kullanıcıya ait kitaplar (ilişki)

### Book
- `id`: Benzersiz kitap kimliği
- `title`: Kitap başlığı
- `author`: Yazar adı
- `year`: Yayım yılı
- `user_id`: Kitabın sahibi (opsiyonel)
- `owner`: Kitabın sahibi kullanıcı (ilişki)

## Örnek Kullanım

### Python ile örnek istekler

```python
import requests

BASE_URL = "http://127.0.0.1:8000"

# Kitap ekleme
book_data = {
    "title": "Suç ve Ceza",
    "author": "Dostoyevski",
    "year": 1866
}
response = requests.post(f"{BASE_URL}/books", json=book_data)
print(response.json())

# Kullanıcı ekleme
user_data = {
    "name": "Mehmet Demir",
    "email": "mehmet@example.com"
}
response = requests.post(f"{BASE_URL}/users", json=user_data)
print(response.json())

# Kitap arama
response = requests.get(f"{BASE_URL}/search?author=Dostoyevski")
print(response.json())
```


## Geliştirme Notları

- Email adresleri benzersiz olmalıdır
- Kitap güncellemelerinde sadece değişen alanlar güncellenir
- Arama işleminde başlık için büyük/küçük harf duyarsız arama yapılır
- Veritabanı uygulama başlatıldığında otomatik oluşturulur

## Lisans

Bu proje eğitim amaçlıdır ve özgürce kullanılabilir.


## İletişim

Sorularınız için issue açabilirsiniz.
