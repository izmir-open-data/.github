<p align="center">
  <img src="https://raw.githubusercontent.com/izmir-open-data/.github/main/assets/banner.svg" alt="İzmir Open Data" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SDKs-JS%20%C2%B7%20Python%20%C2%B7%20Go%20%C2%B7%20Java-0284c7?style=flat-square" alt="4 SDK Languages" />
  <img src="https://img.shields.io/badge/CKAN-260%2B%20Datasets-16a34a?style=flat-square" alt="260+ Datasets" />
  <img src="https://img.shields.io/badge/Protocol-REST%20%C2%B7%20CKAN%20%C2%B7%20MCP-ea580c?style=flat-square" alt="REST CKAN MCP" />
  <img src="https://img.shields.io/badge/License-Apache--2.0-334155?style=flat-square" alt="Apache-2.0" />
</p>

**İzmir Open Data**, İzmir Büyükşehir Belediyesi'nin açık veri servisleri (`openapi.izmir.bel.tr`, `acikveriwapi.izmir.bel.tr`, `acikveri.bizizmir.com`) için dört programlama dilinde geliştirilmiş tip güvenli SDK'ları, komut satırı araçlarını, Model Context Protocol (MCP) sunucularını ve etkileşimli harita uygulamalarını tek çatıda toplar.

> **English:** Community-driven open-source organization providing typed SDKs (TypeScript/JS, Python, Go, Java 17), CLI tools, MCP servers, and live interactive map apps for Izmir Metropolitan Municipality open-data APIs.

---

## SDK Ekosistemi

| Dil | Depo | CLI | MCP | Canlı Dokümantasyon | Öne Çıkan Özellikler |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **TypeScript / JS** | [izmir-open-data-js](https://github.com/izmir-open-data/izmir-open-data-js) | `izmir-cli` | `izmir-mcp` | [Web Sitesi](https://izmir-open-data.github.io/izmir-open-data-js/) | 35 servis ad alanı, CKAN sorgu oluşturucu, önbellek, retry, akış, GeoJSON, Homebrew. |
| **Python** | [izmir-open-data-py](https://github.com/izmir-open-data/izmir-open-data-py) | Var | Var | [Web Sitesi](https://izmir-open-data.github.io/izmir-open-data-py/) | Asenkron Python istemcisi, terminal aracı ve yapay zeka istemcileri için MCP sunucusu. |
| **Go** | [izmir-open-data-go](https://github.com/izmir-open-data/izmir-open-data-go) | Var | Var | [Web Sitesi](https://izmir-open-data.github.io/izmir-open-data-go/) | Dış bağımlılığı olmayan Go SDK, hızlı tek ikili CLI ve MCP sunucusu. |
| **Java** | [izmir-open-data-java](https://github.com/izmir-open-data/izmir-open-data-java) | - | - | [README](https://github.com/izmir-open-data/izmir-open-data-java#readme) | Java 17 Records tabanlı asenkron ve tip güvenli kurumsal istemci. |

### Hızlı Kurulum

```bash
# TypeScript / JavaScript
npm install izmir-open-data-js

# Python
pip install izmir-open-data

# Go
go get github.com/izmir-open-data/izmir-open-data-go
```

---

## Açık Veri Haritaları ve Web Uygulamaları

| Uygulama | Depo | Canlı Adres | Açıklama |
| :--- | :--- | :--- | :--- |
| **İzmir Açık Veri Haritaları** | [izbb-acikveri-haritalari](https://github.com/izmir-open-data/izbb-acikveri-haritalari) | [izmirharitalari.atacanymc.com.tr](https://izmirharitalari.atacanymc.com.tr/) | ESHOT, İZBAN, metro, park, kültür ve önemli noktaları tek etkileşimli PWA haritasında sunar. |
| **İzmir Nöbetçi Eczane Haritası** | [izmir-nobetci-eczane-haritasi](https://github.com/izmir-open-data/izmir-nobetci-eczane-haritasi) | [izmirnobetcieczaneharitasi.live](https://izmirnobetcieczaneharitasi.live) | İzmir genelindeki nöbetçi eczaneleri ilçe sınırlarına bağlı kalmaksızın konum odaklı gösterir. |

---

## Veri Kaynakları

- **Belediye Open API:** `https://openapi.izmir.bel.tr/api/` (ESHOT, İZBAN, Metro, Tramvay, Vapur, BİSİM, Nöbetçi Eczaneler, CBS vb.)
- **Yeni Açık Veri API:** `https://acikveriwapi.izmir.bel.tr/` (İZSU baraj, su kalitesi ve OData servisleri)
- **CKAN Açık Veri Portalı:** `https://acikveri.bizizmir.com/api/3/action/` (260+ veri seti ve Datastore)

---

## Topluluk ve Yönetişim

- [Katkı Rehberi](../CONTRIBUTING.md)
- [Güvenlik Politikası](../SECURITY.md)
- [Davranış Kuralları](../CODE_OF_CONDUCT.md)

<sub>İzmir Open Data, İzmir Büyükşehir Belediyesi ile resmi bağlantısı bulunmayan bağımsız bir açık kaynak topluluk organizasyonudur. Tüm projeler açık kaynak lisanslarıyla geliştirilmektedir.</sub>
