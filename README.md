# Şifreli ve Steganografi Destekli İstemci-Sunucu Mesajlaşma Uygulaması

**Bilgi Güvenliği** dersi kapsamında geliştirilmiş; istemciler arasındaki metin mesajlarını ağ üzerinden göndermeden önce **DES** simetrik şifreleme algoritmasıyla şifreleyip alıcı tarafta çözen ve görüntü dosyalarının pikselleri içine gizli mesaj gömebilen (**LSB Steganografi**) masaüstü sohbet uygulaması.

## Özellikler

- **Uçtan Uca Mesaj Şifreleme (`common/security.py`):** Gönderilen metinler istemci tarafında ortak anahtar ile blok dolgulu (padding) DES algoritmasıyla şifrelenir, sunucu üzerinden şifreli (ciphertext) olarak iletilir ve karşı istemcide çözülür.
- **Görüntü İçine Veri Gizleme — Steganografi (`common/steganography.py`):** Gizli metinler ikili (binary) bit dizisine dönüştürülerek `.png` görüntülerinin piksel kanallarına gömülebilir ve alıcı tarafta geri okunabilir.
- **İstemci-Sunucu Soket Mimarisi ve Çevrimdışı Kuyruk (`server/`, `client/`):** TCP soket tabanlı çoklu kullanıcı bağlantısı, çevrimdışı kullanıcılara bırakılan şifreli mesajların saklanması ve grafiksel kullanıcı arayüzü (`gui_app.py`).

## Çalıştırma

```bash
pip install pycryptodome pillow

# 1. Sunucuyu başlatın:
python3 server/server_main.py

# 2. İstemci arayüzünü başlatın:
python3 client/main.py
```
