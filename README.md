# n8n ücretsiz akışlar (Türkçe)

n8n ile müşteriye otomasyon kuranlar için hazır, içe aktarılabilir workflow'lar. Her klasörde `workflow.json` ve
Türkçe kurulum rehberi var. Hepsi ücretsiz, credential içermez; kendi hesaplarını bağlaman yeterli.

| Akış | Ne yapar |
|---|---|
| [musteri-listesi](musteri-listesi/) | Google Maps'ten sektör + semte göre müşteri adayı listesi çıkarır (Sheets) |
| [ilan-avcisi](ilan-avcisi/) | Freelance otomasyon ilanlarını yakalar, Telegram'a yollar |
| [ilk-mesaj](ilk-mesaj/) | Aday listesine kişisel ilk mesaj yazar, tek tıkla WhatsApp bağlantısı verir |
| [portfolyo](portfolyo/) | Workflow'larından canlı portfolyo sayfası üretir |
| [hata-alarmi](hata-alarmi/) | Herhangi bir akış hata verince Telegram'a anında haber |
| [gece-yedegi](gece-yedegi/) | Tüm workflow'ları her gece GitHub'a yedekler |
| [fatura-arsivi](fatura-arsivi/) | Gmail'e gelen faturaları Drive + Sheets'e arşivler |
| [sabah-bulteni](sabah-bulteni/) | Takip ettiğin sitelerden sabah bülteni, Telegram'a |
| [yorum-dm](yorum-dm/) | Instagram yorumunda kelime yazana otomatik DM |
| [firsat-avcisi](firsat-avcisi/) | Bir sektörün Google yorumlarındaki şikâyetleri toplar, hangisi otomasyonla çözülür söyler (Sheets) |
| [yorum-cevap](yorum-cevap/) | Bir işletmenin son Google yorumlarına yapay zekâyla cevap taslakları yazar (Sheets) |
| [musteri-onayi](musteri-onayi/) | Müşteriye tek tıklık onay/revize bağlantısı yollar, cevabı tabloya yazar, Telegram'a haber verir |

## Kurulum

1. İstediğin klasördeki `workflow.json`'u indir.
2. n8n → Workflows → ⋯ → **Import from File**.
3. Klasördeki README'deki adımlarla credential'larını bağla, `BURAYA_...` alanlarını doldur.

n8n 2.x ile denendi. Credential'lı uçtan uca çalıştırma senin hesaplarınla yapılır; sorun olursa issue aç.

## Topluluk

Takılırsan ya da kurduğunu göstermek istersen Slack topluluğuna gel:
[Flow FounderOS topluluğuna katıl](https://app.slack.com/t/flowfounderos/join/5nFxLACpWeq)

## Yenileri

Her hafta yeni bir akış ekleniyor. Kısa videolu anlatımlar ve müşteri bulma, fiyat, teklif üzerine içerikler
Instagram'da: [instagram.com/n8nhazirotomasyon](https://www.instagram.com/n8nhazirotomasyon/)

İşine yaradıysa ⭐ bırak, başkası da bulsun.

## Lisans

MIT. Dilediğin gibi kullan, müşteri işlerinde de.
