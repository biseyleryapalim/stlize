# Test modelleri

| Dosya | Ne için | Beklenen |
|---|---|---|
| kup.stl | Basit açma, proje kaydet/aç | 12 üçgen, sağlıklı |
| silindir.stl | Böl > Fırça > "Tam boyadığım yerden" | X ekseni boyunca 300 mm silindir; kesilen iki parça kapalı ve sağlıklı, toplam hacim korunur |
| u_parca.stl | İçbükey kesitte kesim | U kesitli 120 mm çubuk; kesik yüz temiz, iki parça sağlıklı |
| vazo.stl | Renk > Desenle boya, 3MF dışa aktarma | 124.800 üçgen, Z yukarı |
| degen_iki_kup.3mf | Birbirine değen nesneli 3MF | İki ayrı parça olarak açılır ("Sol", "Sag") |
| ayri_iki_kup.3mf | Aralıklı nesneli 3MF | Tek parça, 2 kabuk olarak açılır |
| yorumlu.obj | Satır sonu yorumlu OBJ | 1 üçgen okunur |
| crlf.ply | Windows satır sonlu (CRLF) PLY | 1 üçgen okunur |
