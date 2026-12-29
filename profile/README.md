<p align="center">
  <a href="https://izmir-open-data.github.io/"><img src="https://raw.githubusercontent.com/izmir-open-data/izmir-open-data-go/main/assets/routes.svg" alt="İzmir Körfezi çevresindeki ESHOT otobüs güzergahları, 200 numaralı hat vurgulu" width="100%"></a>
</p>

# İzmir Open Data

İzmir Büyükşehir Belediyesi'nin açık verisini kullanmak için TypeScript, Python, Go ve Java kütüphaneleri, terminal araçları, MCP sunucuları ve haritalar. API anahtarı gerekmez.

[Web sitesi](https://izmir-open-data.github.io/) | [Haritayı açın](https://izmirharitalari.atacanymc.com.tr/) | [English](#english)

## Dilinizi seçin

| Dil | Kurulum | Terminal | MCP | |
| :--- | :--- | :--- | :--- | :--- |
| TypeScript | `npm install izmir-open-data-js` | `izmir-cli` | `izmir-mcp` | [Depo](https://github.com/izmir-open-data/izmir-open-data-js), [belgeler](https://izmir-open-data.github.io/izmir-open-data-js/) |
| Python | `pip install izmir-open-data-py` | `izmir-data` | `izmir-mcp` | [Depo](https://github.com/izmir-open-data/izmir-open-data-py), [belgeler](https://izmir-open-data.github.io/izmir-open-data-py/) |
| Go | `go get github.com/AtaCanYmc/izmir-open-data-go` | `izmir` | `izmir-mcp` | [Depo](https://github.com/izmir-open-data/izmir-open-data-go), [belgeler](https://izmir-open-data.github.io/izmir-open-data-go/) |
| Java 17 | [Kaynaktan veya GitHub Packages](https://github.com/izmir-open-data/izmir-open-data-java#readme) | Yok | Yok | [Depo](https://github.com/izmir-open-data/izmir-open-data-java), [belgeler](https://izmir-open-data.github.io/izmir-open-data-java/) |

Go modülü ilk adını korur, bu yüzden yolu `AtaCanYmc` ile başlar.

## Bu gece kaç eczane nöbetçi?

```python
import asyncio
from izmir_open_data import IzmirClient

async def main():
    async with IzmirClient() as client:
        eczaneler = await client.eczaneler.get_nobetci_list()
        print(f"{len(eczaneler)} nöbetçi eczane")

asyncio.run(main())
```

29 Aralık 2026 çıktısı:

```text
73 nöbetçi eczane
```

Aynı örnek [web sitesinde](https://izmir-open-data.github.io/#sdk) dört dilde var.

## Haritalar

<a href="https://izmirharitalari.atacanymc.com.tr/"><img src="https://raw.githubusercontent.com/izmir-open-data/izbb-acikveri-haritalari/main/docs/images/screenshots/map-selected-light.webp" alt="İzmir Açık Veri Haritaları: nöbetçi eczane listesi, seçili eczanenin ayrıntıları ve harita" width="720"></a>

- [İzmir Açık Veri Haritaları](https://izmirharitalari.atacanymc.com.tr/): 42 veri katmanı tek uygulamada. [Kaynak kod](https://github.com/izmir-open-data/izbb-acikveri-haritalari)
- [Nöbetçi eczaneler](https://izmirharitalari.atacanymc.com.tr/?map=nobetci-eczaneler): tüm nöbetçi eczaneler ilçe seçmeden tek haritada. [Bağımsız uygulamanın kaynak kodu](https://github.com/izmir-open-data/izmir-nobetci-eczane-haritasi)

## Veri kaynakları

| Kaynak | İçerik |
| :--- | :--- |
| `openapi.izmir.bel.tr` | Yaklaşan otobüsler, nöbetçi eczaneler, sağlık ve kamu kurumları |
| `acikveriwapi.izmir.bel.tr` | İZSU baraj doluluğu ve su kalitesi |
| [`acikveri.bizizmir.com`](https://acikveri.bizizmir.com/) | Veri kataloğu, CSV dosyaları ve sorgulanabilir tablolar |

## Katkı

[Katkı rehberi](https://github.com/izmir-open-data/.github/blob/main/CONTRIBUTING.md) | [Güvenlik açığı bildirme](https://github.com/izmir-open-data/.github/blob/main/SECURITY.md) | [Davranış kuralları](https://github.com/izmir-open-data/.github/blob/main/CODE_OF_CONDUCT.md)

## English

Open-source TypeScript, Python, Go, and Java libraries for İzmir Metropolitan Municipality open data, plus command-line tools, MCP servers, and maps. No API key is required. The install commands above work as written. English READMEs are available for [Python](https://github.com/izmir-open-data/izmir-open-data-py/blob/main/README.en.md) and [Go](https://github.com/izmir-open-data/izmir-open-data-go/blob/main/README.en.md).

<sub>İzmir Open Data bağımsız bir topluluk projesidir. İzmir Büyükşehir Belediyesi ile resmi bağlantısı yoktur. | This is an independent community project with no official ties to the municipality.</sub>
