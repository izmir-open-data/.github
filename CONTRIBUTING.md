# Katkı Rehberi

`izmir-open-data` organizasyonundaki projelere katkı sağladığınız için teşekkür ederiz.

## Genel Kurallar

- Yeni özellik veya büyük değişiklik öncesi ilgili depoda bir Issue açarak yaklaşımı paylaşın.
- Commit mesajlarında **Conventional Commits** biçimini kullanın (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
- Dal isimlendirmesi: `feat/<konu>`, `fix/<konu>`, `docs/<konu>`, `chore/<konu>`.
- Her kod değişikliği, ilgili dilin derleme, lint ve çevrimdışı birim testlerinden geçmelidir.
- Upstream belediye API alan adlarını (Türkçe alan adları dahil) geriye dönük uyumluluğu bozacak şekilde yeniden adlandırmayın.

## Pull Request Kontrol Listesi

- Değişiklik yalnızca ilgili kapsamla sınırlıdır.
- Çevrimdışı testler gerçek belediye sunucularına bağımlı değildir ve tümü geçer.
- Yeni uç noktalar veya CLI/MCP özellikleri dokümantasyona işlenmiştir.
