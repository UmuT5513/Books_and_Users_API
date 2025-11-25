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

## Endpoints

### Kitap İşlemleri

#### Kitap Ekleme
```http
POST /books
Content-Type: application/json

{
  "title": "1984",
  "author": "George Orwell",
  "year": 1949
}
```

#### Tüm Kitapları Listeleme
```http
GET /books
```

#### Tek Kitap Getirme
```http
GET /books/{book_id}
```

#### Kitap Güncelleme
```http
PATCH /books/{book_id}
Content-Type: application/json

{
  "title": "Animal Farm",
  "author": "George Orwell"
}
```

#### Kitap Arama
```http
GET /search?title=1984&author=George%20Orwell&year=1949
```

### Kullanıcı İşlemleri

#### Kullanıcı Ekleme
```http
POST /users
Content-Type: application/json

{
  "name": "Ahmet Yılmaz",
  "email": "ahmet@example.com"
}
```

#### Tüm Kullanıcıları Listeleme
```http
GET /users
```

#### Tek Kullanıcı Getirme
```http
GET /users/{user_id}
```

#### Kullanıcının Kitaplarını Listeleme
```http
GET /users/{user_id}/books
```

#### Kitabı Kullanıcıya Atama
```http
POST /users/{user_id}/books/{book_id}
```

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

## Hata Yönetimi

API, standart HTTP durum kodları kullanır:
- `200`: Başarılı
- `400`: Hatalı istek (örn: aynı email ile kayıt)
- `404`: Bulunamadı
- `500`: Sunucu hatası

## Geliştirme Notları

- Email adresleri benzersiz olmalıdır
- Kitap güncellemelerinde sadece değişen alanlar güncellenir
- Arama işleminde başlık için büyük/küçük harf duyarsız arama yapılır
- Veritabanı uygulama başlatıldığında otomatik oluşturulur

## Lisans

Bu proje eğitim amaçlıdır ve özgürce kullanılabilir.

## Katkıda Bulunma

1. Projeyi fork edin
2. Yeni bir branch oluşturun (`git checkout -b feature/yeniOzellik`)
3. Değişikliklerinizi commit edin (`git commit -am 'Yeni özellik eklendi'`)
4. Branch'inizi push edin (`git push origin feature/yeniOzellik`)
5. Pull Request oluşturun

## İletişim

Sorularınız için issue açabilirsiniz.