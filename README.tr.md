# Revana

Revana, kendi sunucunda çalıştırabileceğin, Travian’dan ilham alan bir tarayıcı strateji oyunu. Oyuncular aynı haritada şehir kurar, kaynak takası yapar ve toprak için savaşır.

[Oyunu tanı](https://ssilistre.github.io/Revana/) · [Bilgisayarına kur](#yerel-kurulum) · [English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md)

## Başkentten ikinci şehre

İmparatorluk, Lonca ve Tarikat arasından birini seç. Her birinin kendine özgü binaları ve birlikleri var. Örneğin İmparatorluk’ta belediye binasını geliştirdikçe şu değişimi görürsün.

| ![İmparatorluğun belediye binası](default/1/b7.png) | ![10. seviyede kaleye dönüşen bina](default/1/b22.png) |
| --- | --- |
| Belediye binası · 1–9. seviyeler | Kale · 10. seviye |

[İkinci şehrini kurmak](app/Controllers/MapController.php) için başkentteki ana binayı 10. seviyeye çıkar ve orada **10 yerleşimci** eğit. `/map` üzerinden boş bir kaynak arazisi seçip şehrine ad ver. Yeni şehri kurduğunda bu 10 yerleşimci başkentten ayrılır. Sunucunun şehir sınırı tüm yerleşimlerin için geçerli.

## Yerel kurulum

GitHub Pages’te oyunun tanıtımı yer alıyor. Oynamak için PHP uygulamasını Composer ve MariaDB 10.3+ veya MySQL 8+ ile çalıştır. [Kurulum sihirbazı](app/Services/InstallService.php) PHP 8.0+ sürümünü ve `mysqli`, `pdo`, `pdo_mysql`, `session`, `gd`, `mbstring` eklentilerini kontrol eder.

Veritabanı istemcisinde bu kurulum için boş bir veritabanı oluştur. Bağlanacağın hesabın bu veritabanında tablo oluşturma ve değiştirme yetkisi olmalı.

```sql
CREATE DATABASE revana CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Depodaki [şema dosyasının](revana.sql) adı `revana.sql`. Sihirbaz `devana.sql` aradığı için aşağıdaki komutlar yeni kurulumda bu adla bir kopya oluşturur. **SQL dosyasını içe aktarma işini sihirbaza bırak.**

```bash
git clone https://github.com/ssilistre/Revana.git
cd Revana
composer install
mkdir -p tmp/logs
cp revana.sql devana.sql
php -S localhost:8081 index.php
```

1. `http://localhost:8081/install` adresini aç. PHP’nin `tmp/` dizinine yazabilmesi ve proje kökünde `config.ini` ile `install.lock` dosyalarını oluşturabilmesi gerekiyor.
2. Oyunun adını ve `revana` veritabanının bağlantı bilgilerini gir. [Sihirbaz](app/Controllers/InstallController.php) şemayı ve haritayı yükler, veritabanı güncellemelerini uygular ve `config.ini` dosyasını yazar.
3. Yönetici hesabını oluştur, tarafını seç ve başkentine ad ver. `install.lock` dosyasının oluştuğunu kontrol et. `/login` üzerinden giriş yapıp `/towns` sayfasında başkentini görebilirsin.

PHP’nin yerleşik sunucusunu yalnızca yerel geliştirmede kullan. Apache veya Nginx üzerinde uygulama isteklerini `index.php` dosyasına yönlendir. Yapılandırma, SQL ve kilit dosyalarına web üzerinden erişimi kapat. Veritabanı bağlantı bilgilerini içeren `config.ini` dosyasını Git’e ekleme. `install.lock` silinirse kurulum sihirbazı yeniden açılır.

## Sezon yönetimi

Oyuncuları davet etmeden önce `/admin` üzerinden etkin sezonu, haritayı ve kayıt ayarlarını gözden geçir. Henüz sezon yoksa [veritabanı güncellemeleri](app/Services/MigrationService.php) 30 günlük bir sezon oluşturur. Yönetim panelinden hesapları, botları, barbar kamplarını, premium paketleri, aynı IP’den kayıt kurallarını ve posta ayarlarını yönetebilirsin.

Tahıl, odun, taş, demir ve altın üretimini depo kapasitesine göre planla. Diğer oyuncularla veya NPC’lerle ticaret yap. Her tarafın 22 bina ve 13 birlik türü var. İnşaatları sıraya al, birlik eğit, silah üret ve savaş raporlarını incele. İttifaklar anlaşma yapabilir veya savaş ilan edebilir. Forumda, sohbette ve özel mesajlarda plan yapabilir, günlük ve haftalık görevlerle başarımlarını takip edebilirsin.

<details>
<summary>Kod, diller ve veritabanı tabloları</summary>

[Fat-Free Framework](https://fatfreeframework.com/) uygulamanın [rotalarını](routes.ini) yükler. Composer, `Devana\` ad alanını [app/](app/) dizinine eşler. Buradaki denetleyiciler servisleri ve modelleri çağırır. [Şablonlar](ui/) JavaScript ve [tema dosyalarını](default/) kullanır. [Dil dosyaları](language/) İngilizce, Almanca, Fransızca, İtalyanca, Felemenkçe, Rumence ve Türkçeyi kapsar.

- `users`, `towns`, `factions`, `alliances` ve `map` oyun dünyasının durumunu, `config` ise çalışma ayarlarını tutar.
- `buildings`, `units` ve `weapons` her tarafın bina, birlik ve silahlarını tanımlar.
- [GameTickService](app/Services/GameTickService.php) inşaat (`c_queue`), eğitim (`u_queue`), silah üretimi (`w_queue`), ordu hareketi (`a_queue`) ve ticaret (`t_queue`) kuyruklarını işler.
- [Kimlik doğrulama servisi](app/Services/AuthService.php) başarısız girişleri sınırlar. [İstekler işlenirken](index.php) rol ve CSRF kontrolleri uygulanır.

</details>

## Lisans ve geri bildirim

[Revana Game Engine License](LICENSE) kişisel ve ticari kullanıma ve sunucuda ücretsiz çalıştırmaya izin verir. Telif bildirimini, lisans koşullarını ve “Powered by Revana” gibi görünür bir proje atfını koru. Değişiklik ve yeniden dağıtım için açık yazılı izin gerekir. Gelecek sürümlerin ticari koşulları değişebilir.

Hata bildirimleri ve özellik istekleri için [GitHub Issues](https://github.com/ssilistre/Revana/issues) sayfasını kullan. Lisansla ilgili sorular için GitHub üzerinden proje sahibiyle iletişime geç.
