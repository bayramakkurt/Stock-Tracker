# Stock Tracker

Spring Boot tabanlı hisse senedi takip uygulaması. Alpha Vantage API kullanarak anlık ve geçmiş hisse senedi verilerini sorgular, favori hisse senetlerini veritabanında saklar.

## 🔧 Teknik Stack

- **Spring Boot** 3.5.11
- **Java** 17
- **Maven** - Bağımlılık yönetimi
- **Spring Data JPA** - ORM katmanı
- **H2 Database** - Gömülü dosya tabanlı veritabanı
- **Spring WebFlux** - Asenkron HTTP client (WebClient)
- **Lombok** - Boilerplate kod azaltma
- **Alpha Vantage API** - Hisse senedi verileri

## 📁 Proje Mimarisi

```
src/main/java/com/hba/stock_tracker/
├── client/          # Dış API çağrıları (Alpha Vantage)
├── config/          # Spring konfigürasyonları (WebClient)
├── controller/      # REST API endpoints
├── dto/             # Data Transfer Objects
├── entity/          # JPA Entity sınıfları
├── exception/       # Custom exception'lar ve global handler
├── repository/      # Spring Data JPA repository'ler
└── service/         # Business logic katmanı
```

### Katman Sorumluluları

- **Controller**: RESTful endpoint'leri tanımlar, HTTP isteklerini yönetir
- **Service**: İş mantığını içerir, cache yönetimi, transaction yönetimi
- **Repository**: Veritabanı erişim katmanı (Spring Data JPA)
- **Client**: Alpha Vantage API'ye WebClient ile reactive çağrılar
- **Entity**: Veritabanı tablolarını temsil eden JPA entity'ler
- **DTO**: API request/response objeleri için veri taşıyıcılar

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler

- Java 17 veya üstü
- Maven 3.6+
- Alpha Vantage API key ([ücretsiz alın](https://www.alphavantage.co/support/#api-key))

### 1. Projeyi Klonlayın

```bash
git clone <repository-url>
cd stock-tracker
```

### 2. API Key Yapılandırması

Ortam değişkenini ayarlayın:

**Windows (CMD):**

```cmd
set API_KEY=your_alpha_vantage_api_key
```

**Windows (PowerShell):**

```powershell
$env:API_KEY="your_alpha_vantage_api_key"
```

**Linux/Mac:**

```bash
export API_KEY=your_alpha_vantage_api_key
```

### 3. Uygulamayı Çalıştırın

```bash
mvn spring-boot:run
```

Alternatif olarak JAR oluşturup çalıştırın:

```bash
mvn clean package
java -jar target/stock-tracker-0.0.1-SNAPSHOT.jar
```

Uygulama `http://localhost:8080` adresinde başlatılır.

## 📡 API Endpoints

### Base URL

```
http://localhost:8080/api/v1/stocks
```

### 1. Hisse Senedi Fiyatı Sorgula

```http
GET /api/v1/stocks/{symbol}
```

**Örnek:**

```bash
curl http://localhost:8080/api/v1/stocks/AAPL
```

**Response:**

```json
{
  "symbol": "AAPL",
  "price": 175.43,
  "lastUpdated": "2024-03-05"
}
```

### 2. Hisse Senedi Genel Bilgileri

```http
GET /api/v1/stocks/{symbol}/overview
```

**Örnek:**

```bash
curl http://localhost:8080/api/v1/stocks/MSFT/overview
```

**Response:** Şirket bilgileri, piyasa değeri, P/E oranı, vb.

### 3. Geçmiş Fiyat Verileri

```http
GET /api/v1/stocks/{symbol}/history?days=30
```

**Query Parameters:**

- `days` (optional, default: 30): Son kaç günün verisi

**Örnek:**

```bash
curl http://localhost:8080/api/v1/stocks/GOOGL/history?days=7
```

**Response:**

```json
[
  {
    "date": "2024-03-05",
    "open": 140.5,
    "close": 142.3,
    "high": 143.0,
    "low": 139.8,
    "volume": 25430000
  }
]
```

### 4. Favori Hisse Ekle

```http
POST /api/v1/stocks/favorites
Content-Type: application/json
```

**Request Body:**

```json
{
  "symbol": "TSLA"
}
```

**Response:**

```json
{
  "id": 1,
  "symbol": "TSLA"
}
```

### 5. Favorileri Listele (Canlı Fiyatlarla)

```http
GET /api/v1/stocks/favorites
```

**Response:**

```json
[
  {
    "symbol": "AAPL",
    "price": 175.43,
    "lastUpdated": "2024-03-05"
  },
  {
    "symbol": "TSLA",
    "price": 201.2,
    "lastUpdated": "2024-03-05"
  }
]
```

## ⚙️ Konfigürasyon

### application.properties

```properties
# Uygulama Adı
spring.application.name=stock-tracker

# Alpha Vantage API
alpha.vantage.base.url=https://www.alphavantage.co/query
alpha.vantage.api.key=${API_KEY}

# H2 Veritabanı (File-based)
spring.datasource.url=jdbc:h2:file:./data/stockdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=admin
spring.datasource.password=password

# JPA / Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# H2 Console (Geliştirme için)
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

# Cache
spring.cache.type=simple
```

### H2 Console Erişimi

Veritabanını görüntülemek için: `http://localhost:8080/h2-console`

**Bağlantı Bilgileri:**

- JDBC URL: `jdbc:h2:file:./data/stockdb`
- Username: `admin`
- Password: `password`

## 🎯 Öne Çıkan Teknik Özellikler

### 1. Reactive WebClient

Spring WebFlux'ın `WebClient`'ı kullanılarak Alpha Vantage API'ye non-blocking, reactive HTTP istekleri yapılır:

```java
webClient.get()
    .uri(uriBuilder -> uriBuilder
        .queryParam("function", "GLOBAL_QUOTE")
        .queryParam("symbol", symbol)
        .queryParam("apikey", apiKey)
        .build())
    .retrieve()
    .bodyToMono(AlphaVantageResponse.class)
    .block();
```

### 2. Spring Cache

`@Cacheable` annotation'ı ile hisse senedi sorguları cache'lenir, API çağrı sayısı azaltılır:

```java
@Cacheable(value = "stocks", key = "#stockSymbol")
public StockResponse getStockForSymbol(String stockSymbol) {
    // ...
}
```

### 3. Global Exception Handling

`@RestControllerAdvice` ile merkezi exception yönetimi:

- `FavoriteAlreadyExistsException`: Duplicate favori kontrolü
- Tüm exception'lar standart format ile dönülür

### 4. File-based H2 Database

Veritabanı `./data/stockdb.mv.db` dosyasında kalıcı olarak saklanır. Uygulama yeniden başlatıldığında veriler korunur.

### 5. Transaction Management

`@Transactional` ile veritabanı işlemleri ACID prensiplerine uygun yönetilir.

### 6. Lombok Integration

`@Data`, `@Builder`, `@RequiredArgsConstructor` gibi annotation'larla boilerplate kod elimine edilir.

## 📊 Veri Modeli

### FavoriteStock Entity

```java
@Entity
@Table(name = "favorite_stocks")
public class FavoriteStock {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true, nullable = false)
    private String symbol;
}
```
