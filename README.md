<div align="center">

# 🏨 Hotelier — Otel Rezervasyon Sistemi

### API tüketen, çok katmanlı ASP.NET Core otel yönetim uygulaması

![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-10.0_LTS-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core-10-68217A?style=for-the-badge&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![RapidAPI](https://img.shields.io/badge/RapidAPI-0055DA?style=for-the-badge&logo=rapid&logoColor=white)

[Özellikler](#-özellikler) · [Mimari](#-mimari) · [Demo](#-demo) · [Kurulum](#-kurulum) · [English](#-english)

</div>

---

## 📌 Proje Hakkında

**Hotelier**, otel odalarının, rezervasyonların, personelin ve misafirlerin yönetildiği bir otel rezervasyon sistemidir. Backend bağımsız bir **REST API** olarak çalışır; MVC arayüzü bu API'yi `HttpClient` ile tüketir (**API Consume** yaklaşımı). Projede ayrıca **JWT** token üretimi ve **RapidAPI** üzerinden dış servis entegrasyonları için ayrı örnek uygulamalar bulunur.

---

## ✨ Özellikler

| Ziyaretçi Tarafı | Admin Paneli |
|---|---|
| 🛏️ Oda listesi ve detayları | 📊 Dashboard (misafir, personel, oda sayıları, son rezervasyonlar) |
| 📅 Online rezervasyon talebi | ✅ Rezervasyon onaylama / iptal / beklemeye alma |
| ✉️ İletişim formu ve bülten aboneliği | 🏢 Oda, hizmet, personel, misafir ve referans yönetimi (CRUD) |
| 👤 Kayıt ol / giriş yap (ASP.NET Core Identity) | 👥 Kullanıcı, rol ve rol atama yönetimi |
| 💬 Müşteri yorumları | 📨 Gelen/giden mesaj kutusu ve **MailKit** ile e-posta gönderimi |
| | 🖼️ Dosya ve görsel yükleme (`IFormFile`) |
| | 🌍 Personeli çalışma lokasyonuna göre listeleme |

**Ek modüller**

- 🔑 **WebApiJwt** — JWT token üretimi ve korumalı uç noktaların test edildiği örnek API
- 🌐 **RapidApiConsume** — Booking.com (otel arama, şehre göre otel, döviz kurları) ve IMDb verilerinin RapidAPI ile tüketilmesi

---

## 🏗️ Mimari

```mermaid
flowchart LR
    UI["🖥️ HotelProject.WebUI<br/>ASP.NET Core MVC + Identity"] -- "HTTP / JSON" --> API["🌐 HotelProject.WebApi<br/>REST Controllers · Swagger"]
    API --> BL["⚙️ BusinessLayer<br/>Servisler"]
    BL --> DAL["🗄️ DataAccessLayer<br/>EF Core · Generic Repository"]
    DAL --> DB[("SQL Server")]
    BL --> EL["💎 EntityLayer"]
    API -.-> DTO["📦 DtoLayer"]
    RAPID["🌍 RapidApiConsume"] -- "HTTP" --> EXT["RapidAPI<br/>Booking.com · IMDb"]
```

<details>
<summary><b>📁 Klasör yapısı</b></summary>

```
HotelReservationProject.sln
├── ApiConsume
│   ├── HotelProject.EntityLayer        → Entity'ler (Room, Booking, Staff, Guest, AppUser, …)
│   ├── HotelProject.DataAccessLayer    → Context, EF Core repository'leri, migration'lar
│   ├── HotelProject.BusinessLayer      → Servis arayüzleri ve iş kuralları
│   ├── HotelProject.DtoLayer           → API DTO'ları
│   └── HotelProject.WebApi             → REST API (Swagger)
├── Frontend
│   └── HotelProject.WebUI              → MVC arayüz, admin paneli, Identity, FluentValidation, AutoMapper
├── JwtProject
│   └── WebApiJwt                       → JWT örnek API
└── RapidApi
    └── RapidApiConsume                 → RapidAPI entegrasyonları
```

</details>

---

## 🛠️ Teknolojiler

| Alan | Teknolojiler |
|---|---|
| **Backend** | ASP.NET Core 10 (LTS) Web API, C#, LINQ |
| **Mimari** | N-Tier (Entity / DataAccess / Business / DTO / API / UI), Generic Repository |
| **Veri** | Entity Framework Core 10 (Code First), SQL Server |
| **Kimlik** | ASP.NET Core Identity, JWT Bearer |
| **Doğrulama & Eşleme** | FluentValidation, AutoMapper |
| **Entegrasyon** | RapidAPI (Booking.com, IMDb), MailKit 4 / MimeKit |
| **Frontend** | ASP.NET Core MVC, Razor, ViewComponents, Bootstrap, jQuery |
| **Dokümantasyon** | Swagger (Swashbuckle) |

---

## 🎬 Demo

https://github.com/Suaybhizar/HotelReservationProject/assets/76668077/651bd52c-6479-4215-8cfb-4b731ea68577

---

## 🚀 Kurulum

### Gereksinimler

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) (10.0.100 veya üzeri — `global.json` ile sabitlenmiştir)
- SQL Server (Express yeterli)
- Visual Studio 2026 (18.0+) — Visual Studio 2022, `net10.0` hedefini desteklemez. Alternatif: JetBrains Rider veya VS Code + C# Dev Kit

### Adımlar

```bash
git clone https://github.com/Suaybhizar/HotelReservationProject.git
cd HotelReservationProject
dotnet restore
```

**1. Bağlantı cümlesini düzenleyin** — `ApiConsume/HotelProject.DataAccessLayer/Concrete/Context.cs`

**2. Veritabanını oluşturun** (Package Manager Console, varsayılan proje: `HotelProject.DataAccessLayer`):

```powershell
Update-Database
```

**3. Gizli bilgileri ortam değişkeni olarak tanımlayın** (mail gönderimi ve RapidAPI modülleri için):

```powershell
# Windows (PowerShell)
setx SMTP_USER "ornek@gmail.com"
setx SMTP_PASSWORD "gmail-uygulama-sifresi"
setx RAPIDAPI_KEY "rapidapi-anahtariniz"
```

> JWT örnek API'si (`WebApiJwt`) anahtarını `appsettings.json` içindeki `Jwt:Key` alanından okur. Kendi ortamınızda `Jwt__Key` ortam değişkeniyle en az 32 karakterlik bir anahtar verebilirsiniz.

> 🔒 API anahtarları ve şifreler kaynak kodda tutulmaz. Gmail için normal şifre değil, [uygulama şifresi](https://support.google.com/accounts/answer/185833) kullanın.

**4. Çalıştırın** — `HotelProject.WebApi` (http://localhost:3523) ve `HotelProject.WebUI` projelerini birlikte başlatın (*Configure Startup Projects → Multiple startup projects*).

---

## 🗺️ Yol Haritası

- [x] .NET 5'ten **.NET 10 LTS**'e geçiş (destek: Kasım 2028'e kadar)
- [ ] AutoMapper 12'deki güvenlik uyarılarının giderilmesi
- [ ] API adresinin ve bağlantı cümlesinin `appsettings.json`'a taşınması
- [ ] Unit testler (xUnit)
- [ ] Docker desteği

---

## 🎓 Sertifika

Bu proje Udemy'deki *ASP.NET Core API Consume & RapidAPI* eğitimi kapsamında geliştirilmiştir.

<div align="center">

<img src="https://github.com/Suaybhizar/HotelReservationProject/assets/76668077/b7b12d5f-257a-40b4-8675-110b1004f5e8" width="600" alt="Udemy bitirme sertifikası">

</div>

---

## 🇬🇧 English

**Hotelier** is a multi-layered hotel reservation system built with **ASP.NET Core 10 (LTS)**. A standalone REST API (N-Tier architecture, EF Core, SQL Server, Swagger) is consumed by an MVC frontend featuring ASP.NET Core Identity, role management, booking approval workflow, an admin dashboard, file uploads and e-mail sending via MailKit. Separate sample projects demonstrate **JWT** token generation and **RapidAPI** integrations (Booking.com, IMDb).

**Run locally:** clone → set the connection string in `Context.cs` → `Update-Database` → set `SMTP_USER`, `SMTP_PASSWORD`, `RAPIDAPI_KEY` environment variables → start `HotelProject.WebApi` and `HotelProject.WebUI`.

---

<div align="center">

Geliştiren: **[Şuayb Hızar](https://github.com/Suaybhizar)** · [LinkedIn](https://www.linkedin.com/in/suayb-hizar-430630146/)

</div>
