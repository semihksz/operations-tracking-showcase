🇹🇷 Türkçe | [🇬🇧 English](README.en.md)

# Şube Operasyon Takip Paneli

![Next.js 16](https://img.shields.io/badge/Next%2Ejs_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![React 19](https://img.shields.io/badge/React_19-149ECA?style=for-the-badge&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL_17-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-1F2937?style=for-the-badge&logo=drizzle&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) ![shadcn ui](https://img.shields.io/badge/shadcn_ui-000000?style=for-the-badge&logo=shadcnui&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) 

## 📌 Genel Bakış

Birden fazla restoran şubesinin yemek sipariş platformlarındaki operasyon işlerini **tek panelden takip etmek** için geliştirilen, sunucu ve arayüzü tek kod tabanında toplayan modern bir web uygulaması.

## 📊 Ölçek

| 170+ dosya | 120+ TypeScript dosyası | Tam yığın TypeScript |
| :---: | :---: | :---: |

## 📈 Geliştirme İstatistikleri

| 29 pull request | 35 issue | 26 dal |
| :---: | :---: | :---: |

## 🧩 Uygulama Katmanları

| Katman | Görevi | Teknoloji |
| --- | --- | --- |
| Arayüz | Sayfalar ve tekrar kullanılabilir bileşenler | React 19, shadcn/ui, Base UI |
| Sunucu | Sunucu tarafı işlemler ve oturum | Next.js 16, JOSE |
| Veri | Şema, sorgular ve migration'lar | Drizzle ORM, PostgreSQL |
| Doğrulama | Girdi kontrolü | Zod |

## 🛠️ Teknoloji Yığını

| Alan | Araçlar |
| --- | --- |
| Uygulama | Next.js 16, React 19, TypeScript |
| Veritabanı | PostgreSQL 17, Drizzle ORM, Drizzle Kit |
| Arayüz | Tailwind CSS, shadcn/ui, Base UI, Lucide, Sonner, koyu/açık tema |
| Kimlik ve doğrulama | JOSE, Zod |
| Veri aktarımı | read-excel-file |
| Kalite ve ortam | ESLint, GitHub Actions, Docker Compose |

## ⚙️ Mühendislik Yaklaşımı

- Uçtan uca tip güvenliği: veritabanından arayüze TypeScript
- Şema değişiklikleri migration ile yönetilir
- GitHub Actions ile otomatik kontroller

## 🔄 Geliştirme ve Yayın Süreci

```mermaid
flowchart LR
    A[Issue] --> B[Geliştirme] --> C[Pull request] --> D[İnceleme ve test] --> E[Staging] --> F[Production]
```

| Aşama | Yapılan iş |
| --- | --- |
| Planlama | İş tanımlanır ve issue açılır |
| Geliştirme | Değişiklik ayrı bir dalda yapılır |
| Kalite kontrol | Pull request test edilir |
| Staging | Değişiklik canlıya benzer ortamda doğrulanır |
| Production | Onaylanan sürüm yayınlanır |

## 👤 Rolüm: Teknik Ekip Lideri

Projede işin tanımlanmasından canlıya alınmasına kadarki akışı yönettim:

- **İş planlama:** İhtiyaçları issue'lara dönüştürmek
- **Kalite kontrol:** Pull request'leri test etmek
- **Staging yayınları:** Değişiklikleri staging ortamına almak ve doğrulamak
- **Production yayınları:** Onaylanan sürümleri canlıya almak

---

> 🔒 Bu proje özel bir kod tabanıdır. Kaynak kod, iş mantığı ve müşteri bilgileri paylaşılmaz.
