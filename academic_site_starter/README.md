# Akademik Web Sitesi (Statik)

Profesyonel görünümlü, **ücretsiz** ve **derleme gerektirmeyen** (buildsiz) bir akademik kişisel site şablonu.
GitHub Pages üzerinde dakikalar içinde yayınlayabilirsiniz.

## Özellikler
- Yayınlar, dersler, projeler, konuşmalar, hizmet ve iletişim bölümleri
- CV bağlantısı
- Mobil uyumlu, modern tipografi
- Sıfır bağımlılık: sadece HTML + CSS + ufak bir JS
- Türkçe metin, kolay düzenleme

## Hızlı Başlangıç (GitHub Pages)
1. GitHub’da yeni bir depo oluşturun: **kullaniciadiniz.github.io**
2. Bu klasördeki tüm dosyaları depoya yükleyin.
3. Settings → Pages bölümünde **Source: Deploy from a branch** ve **Branch: main / root** seçili olduğundan emin olun.
4. Site adresiniz: https://kullaniciadiniz.github.io

> Not: Özel alan adı (custom domain) kullanmak isterseniz `Settings → Pages → Custom domain` adımını izleyin.

## Düzenleme
- **`index.html`** içindeki metinleri kendi bilgilerinizle değiştirin (Ad Soyad, biyografi, yayınlar, bağlantılar).
- **Profil fotoğrafınızı** `assets/img/profile.jpg` olarak ekleyin (yaklaşık 600×600 px).
- **CV** belgenizi `assets/cv/CV.pdf` olarak ekleyin.
- İsteğe göre yeni bölümler ekleyebilir veya var olanları silebilirsiniz.

## İleri Düzey (Opsiyonel)
- Google Scholar, ORCID, ResearchGate, Publons gibi bağlantıları ekleyin.
- Çok dilli sayfa isterseniz `index-en.html` gibi bir dosya oluşturup menüye ekleyin.
- Basit bir blog eklemek için `posts/` klasörü oluşturup bağlantılar verin.

## Yerel Önizleme
Dosyaları doğrudan çift tıklayarak tarayıcıda açabilirsiniz. Geliştiriciler için basit bir sunucu:
```bash
python3 -m http.server 8080
```
ve ardından `http://localhost:8080` adresine gidin.

---
Tarih: 2025-08-14
