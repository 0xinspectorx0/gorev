# 📚 KPSS Lisans Ders Çalışma Takvimi

KPSS Lisans hazırlığı için **Tarih, Coğrafya ve Vatandaşlık** derslerini gün gün planlayan, tek dosyalık (bağımlılıksız) bir çalışma takvimi web uygulaması.

## ✨ Özellikler

- **Sekmeler:** Tarih / Coğrafya / Vatandaşlık — tıkladığın ders açılır, tema rengi de o derse göre değişir.
- **Her güne 1 konu (tek başlık):** Takvimdeki her gün için tek bir başlık; ayrı ünite/alt başlık yok. Tarih: 93 konuluk liste (İlk Türk Devletleri → Küreselleşen Dünya). Coğrafya 43, Vatandaşlık 54 konu.
- **Tekrar + Soru görevi:** Her güne ayrıca bir *Tekrar + Soru* görevi eklenir.
- **🔁 Ünite sonu = Tekrar + Soru günü:** Ünitenin nerede bittiğine sen karar verirsin: bir konuya **sağ tıkla → “Ünite sonu”** (mobilde basılı tut) — o konudan sonra **1 tam gün “Tekrar + Soru”** eklenir ve kapsadığı konuları gösterir (ör. *1.–20. konuların tekrarı*). Tekrar gününe sağ tıklayıp kaldırabilirsin. Liste görünümünde ve “Konuları yönet”te 🔁 düğmesiyle de açılıp kapanır. Tarih için varsayılan ünite sonları: 20, 51, 83 ve 93. konular.
- **Bugünün planı:** Sayfa açıldığında o günün konusu ve görevi öne çıkar.
- **İlerleme takibi:** Yapılan konular/görevler tarayıcıda (localStorage) saklanır; istatistik ve ilerleme çubuğu güncellenir. Eklediğin konular ve sıralaman da kalıcıdır; ilerleme artık **konuya** bağlıdır, taşıyınca kaybolmaz.
- **Başlangıç tarihi seçimi:** Takvim başlangıç tarihine göre yeniden hesaplanır.
- **＋ Konu ekle:** Kendi konunu ekle — ad ve **tarih** seç, istersen “Ünite sonu” işaretle; konu o güne yerleşir, sonrakiler bir gün kayar.
- **Sürükle-bırak:** Takvimde konu kartını istediğin güne bırak; sıra ve tüm tarihler otomatik yeniden hesaplanır. Aynı günün *Tekrar + Soru* görevi de konuyla birlikte taşınır.
- **↑ / ↓ / 📅:** Liste görünümünde bir gün öne-geri alma ve istediğin tarihe taşıma (mobil dostu).
- **Düzenle / sil:** Hazır liste dahil **tüm konuları** ✏️ ile yeniden adlandır, tarihini değiştir veya sil.
- **📝 Konuları yönet:** Tüm konu adlarını tek ekranda doğrudan düzenle (↺ ile varsayılana dön), 🔁 ile ünite sonu yap, 🗑 ile sil. Silinen konu çöp kutusuna gider; **Geri yükle** ile eski yerine döner, kendi eklediklerin kalıcı silinebilir.
- **💾 Kaydet / İptal:** “Konuları yönet”te yaptığın değişiklikler önce taslak olarak görünür; **💾 Kaydet** ile kaydedilir ve hemen tüm cihazlara gönderilir, **İptal** hepsini geri alır. Kaydedilmemiş değişiklik varken pencereyi kapatmaya çalışınca uyarır. Takvimdeki işaretlemeler, sürükle-bırak ve sağ tık işlemleri ise anında kaydedilip otomatik eşitlenir.
- **☑ Toplu seçip silme:** “Konuları yönet”te **Tümünü seç** veya tek tek işaretle → **Seçilenleri sil**. Silinenler çöp kutusunda; **Tümünü geri yükle** ya da **Kalıcı temizle**.
- **Sıfırdan plan:** Hızlı ekleme satırından konuları art arda ekle (yaz → Enter); ünitenin son konusunda “🔁 Ünite sonu”yu işaretle, ardına Tekrar + Soru günü gelsin.
- **🖱️ Sağ tık menüsü:** Takvimde, listede veya “Bugünün planı” kartında bir konuya sağ tıkla (mobilde basılı tut): **Ünite sonu (ardına Tekrar + Soru günü)**, düzenle, adını değiştir, orijinal ada dön, tamamlandı işaretle, bir gün öne/geri al, başka güne taşı, sil. Tekrar günlerinde de menü var (tamamlandı / ünite sonunu kaldır). Klavyeyle (Menü tuşu / Shift+F10, ok tuşları, Esc, Del) kullanılabilir.
- **☁️ Mobil ↔ Web senkronizasyonu:** İlerleme, konular, sıralama ve ad değişiklikleri GitHub hesabındaki **gizli bir Gist**'te tutulur; telefon ve bilgisayar otomatik eşitlenir (sunucu gerekmez, ücretsiz). Kurulum: “☁️ Senkron” → [yalnızca *gist* izinli bir GitHub anahtarı](https://github.com/settings/tokens/new?scopes=gist&description=KPSS%20Takvim%20Senkron) oluştur → yapıştır → **Bağlan**. Diğer cihaza “🔗 Bağlantı linkini kopyala” ile tek tıkla bağlan. Ayrıca elle **yedek indir / yükle** (.json).
- **Otomatik yeniden numaralandırma:** Bir konu silinince takvim, gün numaraları, konu sırası ve ders sayaçları (ör. *61 konu · 70 gün*) anında yeniden hesaplanır; boşluk kalmaz.
- **Liste / Takvim görünümü** ve **mobilde tek sütuna düşen** responsive tablo.
- **Yazdırma dostu** (Ctrl/Cmd + P).

## 🔗 Canlı Site

**https://0xinspectorx0.github.io/gorev/**

Vercel'de de yayında (repo Vercel'e bağlı, her `main` güncellemesinde otomatik deploy). İki adres de aynı Gist'e bağlanınca birbiriyle eşitlenir; her adreste ☁️ Senkron bir kez kurulmalıdır (tarayıcı verisi adrese özeldir).

## 🚀 Kullanım

Kurulum gerekmez:

1. `index.html` dosyasını indir, çift tıkla.
2. Ya da GitHub Pages ile yayınlandıysa doğrudan linkten aç.

İlerleme kaydı tarayıcıda tutulur; cihazlar arası eşitleme için uygulamadaki **☁️ Senkron** özelliğini aç.

## 🌐 GitHub Pages ile yayınlama

Repo ayarlarından: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**

Birkaç dakika sonra site şu adreste yayında olur:

```
https://0xinspectorx0.github.io/gorev/
```

## 🗂️ Proje yapısı

```
.
├── index.html   # Tüm uygulama (HTML + CSS + JS, bağımlılık yok)
├── README.md
├── LICENSE
└── .gitignore
```

## 📄 Lisans

MIT — bkz. [LICENSE](LICENSE).
