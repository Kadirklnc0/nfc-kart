# NFC Yazıcı — Kurulum

## Ne var
- `panel.html` → senin telefonda kullanacağın yazma paneli (uygulama gibi ana ekrana eklenir).
- `index.html` → sadece IBAN kartlarının açtığı sade sayfa (IBAN + ad + kopyala).
- Google / Instagram / Site / WhatsApp kartlarına firmanın kendi linki **direkt** yazılır, arada sayfa yok.

## Kurulum (bir kez, ~5 dk)
1. GitHub'da **public** repo aç: adı `kart` (önceki sistem için açtıysan onu kullan, eski dosyaları sil).
2. Bu klasördeki dosyaların hepsini yükle (Add file → Upload files).
3. Settings → Pages → Branch: `main` / `(root)` → Save. 1-2 dk sonra açılır.
4. Android telefonda **Chrome** ile aç: `https://kadirklnc0.github.io/kart/panel.html`
5. Chrome menü (⋮) → **Ana ekrana ekle / Uygulamayı yükle**. Artık uygulama gibi açılır.
6. Telefonda NFC açık olsun. İlk yazmada Chrome NFC izni sorar → İzin ver.

## Kullanım
1. Tür seç → linki yapıştır (veya IBAN + ad gir) → **Karta yaz** → kartı telefonun arkasına tut → titreşim = bitti.
2. **Seri yazma** açıksa aynı linki arka arkaya kartlara yazarsın, sayaç tutar.
3. **Geçmiş** sekmesi: yazdığın her kart burada. "Yaz" = tek dokunuşla tekrar yaz. ⋮ = düzenle/kopyala/sil.
4. **Oku** sekmesi: kartta ne yazılı kontrol et.
5. Geçmiş sadece o telefonun tarayıcısında durur. Ara ara **Yedek indir** yap.

## Kısıtlar
- Sadece **Android + Chrome** yazabilir. iPhone'da (Safari/Chrome) web'den NFC yazma yok; panel orada linki hazırlar/kopyalar ama yazamaz.
- Kartı okuyan müşteri tarafında sorun yok: iPhone ve Android ikisi de kartı okur, link açılır.
- 131 bayta kadar her NTAG213 karta sığar. Uzun IBAN ünvanlarında panel "NTAG215 gerekir" der.
- "Yazınca kilitle" geri alınamaz. IBAN kartında IBAN değişirse kartı yeniden yazman gerekir (kilitliyse yazılamaz).
- Kendi alan adına geçersen (ör. kart.sefera.com.tr) panelde Oku/Ayar → IBAN sayfası adresini değiştir. Bunu kart yazmaya başlamadan yap.
