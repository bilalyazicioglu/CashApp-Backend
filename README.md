# CashCard Backend API

🏦 **CashCard Backend**, Spring Boot tabanlı RESTful API servisidir. CashCard yönetimi için CRUD operasyonları sağlar.

## 🚀 Teknolojiler

- **Java 17**
- **Spring Boot 3.1.4**
- **Spring Data JDBC** - Veri erişimi
- **H2 Database** - In-memory veritabanı
- **Spring Web** - REST API
- **JUnit 5** - Test framework
- **Gradle** - Build tool

## 📁 Proje Yapısı

```
cashcard/
├── src/
│   ├── main/java/example/cashcard/
│   │   ├── CashCard.java           # Entity sınıfı
│   │   ├── CashCardController.java # REST Controller
│   │   ├── CashCardRepository.java # Data Access Layer
│   │   └── CashcardApplication.java # Main Application
│   └── test/java/example/cashcard/
│       ├── CashCardJsonTest.java
│       └── CashcardApplicationTests.java
├── build.gradle                    # Gradle build dosyası
└── README.md
```

## 🛠️ Kurulum

### Gereksinimler
- Java 17+
- Git

### Adımlar

1. **Projeyi klonlayın:**
```bash
git clone https://github.com/bilalyazicioglu/CashCard-Backend.git
cd CashCard-Backend
```

2. **Projeyi derleyin:**
```bash
./gradlew build
```

3. **Uygulamayı çalıştırın:**
```bash
./gradlew bootRun
```

4. **Tarayıcıda test edin:**
```
http://localhost:8080/cashcards/1
```

## 🌐 API Endpoints

### CashCard Operations

| Method | Endpoint | Açıklama | Response |
|--------|----------|----------|---------|
| `GET` | `/cashcards/{id}` | ID ile CashCard getir | 200 OK / 404 Not Found |

### Örnek Request/Response

**Request:**
```http
GET /cashcards/1 HTTP/1.1
Host: localhost:8080
```

**Response (200 OK):**
```json
{
  "id": 1,
  "amount": 123.45
}
```

**Response (404 Not Found):**
```http
HTTP/1.1 404 Not Found
```

## 🏗️ Data Model

### CashCard Entity
```java
record CashCard(
    @Id @Column("ID") Long id,
    Double amount
);
```

## 🧪 Test Etme

**Tüm testleri çalıştır:**
```bash
./gradlew test
```

**Detaylı test çıktısı:**
```bash
./gradlew test --info
```

## 🗄️ Veritabanı

- **H2 In-Memory Database** kullanılmaktadır
- Uygulama her başlatıldığında sıfırlanır
- Geliştirme ortamı için uygundur

## 🔧 Geliştirme

### IDE Ayarları
- Java 17 SDK kullanın
- Gradle import edin
- Spring Boot DevTools otomatik yeniden başlatma sağlar

### Code Style
- Java standart naming conventions
- Spring Boot best practices
- Clean Code principles

## 📝 To-Do

- [ ] POST /cashcards - Yeni CashCard oluşturma
- [ ] PUT /cashcards/{id} - CashCard güncelleme
- [ ] DELETE /cashcards/{id} - CashCard silme
- [ ] GET /cashcards - Tüm CashCard'ları listeleme
- [ ] PostgreSQL/MySQL desteği
- [ ] Authentication & Authorization
- [ ] API Documentation (Swagger)
- [ ] Docker support

## 🤝 Katkıda Bulunma

1. Fork yapın
2. Feature branch oluşturun (`git checkout -b feature/amazing-feature`)
3. Commit yapın (`git commit -m 'Add amazing feature'`)
4. Branch'i push edin (`git push origin feature/amazing-feature`)
5. Pull Request oluşturun

## 📧 İletişim

**Geliştirici:** Ahmet Bilal Yazıcıoğlu  
**Email:** ahmetbilalyazicioglu@gmail.com  
**GitHub:** [@bilalyazicioglu](https://github.com/bilalyazicioglu)

## 📄 Lisans

Bu proje MIT lisansı altında lisanslanmıştır.

---

⭐ **Bu projeyi beğendiyseniz yıldız vermeyi unutmayın!**
