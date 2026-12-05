# ciftlik-takip-surumler
Çiftlik Takip - uygulama sürümleri (otomatik güncelleme)

## Borsa Takip

`borsa-takip/index.html` dosyasını tarayıcıda açın; kurulum gerekmez.

1. twelvedata.com'dan ücretsiz API anahtarı alıp sayfadaki alana girin (yalnızca bu tarayıcıda saklanır).
2. Hisseleri borsa (ABD/BIST), sembol, adet ve alış fiyatıyla ekleyin.
3. ABD fiyatları "ABD fiyatlarını güncelle" ile çekilir (ücretsiz plan: dakikada 8 sembol). BIST güncel fiyatları tabloya elle girilir.

Not: Sayfadaki `<script>` değiştirilirse, `Content-Security-Policy` içindeki `sha256-...` değeri yeniden hesaplanmalıdır; aksi halde tarayıcı betiği çalıştırmaz.
