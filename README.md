# Fast Clip Maker

Bir arka plan videosunun üzerine hikaye metnini yazan ve metni Türkçe seslendiren masaüstü aracı. Videoyu seçip metni girersiniz; program sesi üretir, videoyu sesin süresine uydurur, altyazıyı ekler ve MP4 olarak kaydeder.

Fikir, aynı işi yapan Clipgoat adlı web sitesinden geldi; dosya adlarındaki `clipgoat` da oradan kalma. Bu proje o siteyle bağlantılı değildir.

## Kurulum

Python 3.10 veya üstü ve tkinter gerekir. Linux'ta tkinter ayrı bir paket olabilir (Debian/Ubuntu: `python3-tk`, Arch: `tk`).

```
pip install -r requirements.txt
```

ffmpeg'i ayrıca kurmanız genellikle gerekmez; MoviePy'nin kullandığı `imageio-ffmpeg` paketi yaygın sistemler için kendi kopyasıyla gelir.

## Kullanım

```
python clipgoat_local_gui.py
```

1. Arka plan videosunu seçin (mp4, mov, avi, mkv).
2. Hikaye metnini yazın.
3. Ayarları değiştirin ve "Videoyu Oluştur" düğmesine basın.

Çıktı, seçilen videonun klasörüne `<video adı>_story.mp4` olarak yazılır. Aynı adda dosya varsa üzerine yazılır.

## Ayarlar

| Ayar | Açıklama |
| --- | --- |
| Yazı tipi boyutu, yazı rengi | Altyazı görünümü |
| Kutu rengi, kutu şeffaflığı | 0 görünmez kutu, 1 tam dolu kutu |
| Altyazı konumu | `bottom`, `top`, `center` |
| TTS hızı | 100–300; 180 normal hızdır |
| TTS sesi | `female` (tr-TR-EmelNeural), `male` (tr-TR-AhmetNeural) |

## Dosyalar

- `clipgoat_local_gui.py`: tkinter arayüzü
- `clipgoat_backend.py`: seslendirme, ses ekleme ve altyazı adımları. Arayüzsüz kullanım için `create_story_video(video_yolu, metin, ...)` çağrılabilir.

## Sınırlar

- Seslendirme internet ister: `edge-tts`, metni Microsoft'un çevrimiçi ses servisine gönderir. Gizli metinlerle kullanmayın.
- Metnin tamamı video boyunca tek blok halinde durur; konuşmayla eş zamanlı akmaz. Uzun metin ekrana sığmaz, yazı boyutunu küçültün ya da metni bölün.
- Arka plan videosunun kendi sesi kaldırılır. Video sesten uzunsa kesilir, kısaysa başa sarılır.
- Altyazı için sistemde Arial, DejaVu Sans, Liberation Sans veya Noto Sans yazı tiplerinden biri bulunmalıdır.
