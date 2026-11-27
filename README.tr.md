<p align="center">
  <img src="docs/banner.png" alt="FutureOS" width="600">
</p>

<h3 align="center">Tek bir yapay zeka ajanı, çalıştığınız her yerde.</h3>
<p align="center">
  Terminal, masaüstü, mobil ve sohbet uygulamalarınız — tek bir Rust çekirdeği, tek bir ajan.<br>
  Yapılandırılabilir onaylar ve işletim sistemi korumalı alanları. Yerel öncelikli. Açık kaynak.
</p>

<p align="center">
  <img src="docs/desktop-screenshot.png" alt="FutureOS masaüstü uygulaması — solda oturumlar, ortada sohbet, sağda çalışma alanının dosyaları" width="900">
</p>

<p align="center">
  <a href="#hızlı-başlangıç">Hızlı Başlangıç</a> •
  <a href="#özellikler">Özellikler</a> •
  <a href="#bir-model-yapılandırın">Modeller</a> •
  <a href="#sorun-giderme">Sorun Giderme</a>
</p>

<p align="center">⭐ FutureOS işinize yarıyorsa, vereceğiniz bir yıldız başkalarının da onu bulmasına yardımcı olur.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Core-Rust-orange?style=for-the-badge&logo=rust" alt="Rust çekirdeği">
  <a href="https://github.com/futuregene/future-os/blob/main/THIRD_PARTY_NOTICES.md"><img src="https://img.shields.io/badge/License-MIT_%2B_Apache--2.0-green?style=for-the-badge" alt="Lisans: MIT + Apache-2.0"></a>
  <a href="README.md"><img src="https://img.shields.io/badge/Lang-English-blue?style=for-the-badge" alt="English"></a>
  <a href="README.zh-CN.md"><img src="https://img.shields.io/badge/Lang-中文-red?style=for-the-badge" alt="中文"></a>
</p>

---

## Neden FutureOS

- **Yürütme sınırını seçin.** Ajan araçları için dört kademeli dosya erişimi onayları ve işletim sistemi korumalı alanı: `off`, `manual`, `sandbox` — ve aksi halde sizi bölecek istekleri modelin incelediği korumalı alan olan **`auto`**. Masaüstü Unrestricted (`off`) olarak başlar; güvenilmeyen içerikle çalışmadan önce Manual, Sandboxed veya `auto` moduna geçin. Varsayılanlar ve sınırlamalar için [güvenlik modeline](SECURITY.md) ve [korumalı alan kılavuzuna](docs/wiki/en/Sandbox.md) bakın.
- **Tek arka uç, her yüzey.** Tek bir gRPC ajanı terminal arayüzünü, masaüstü uygulamasını, mobil uygulamaları, CLI'ı ve IM botlarını sürer — nerede olursanız olun aynı oturumlar, aynı bellek, aynı beceriler.
- **Uzun koşular istem değil mühendislik gerektirir.** Yerleşik hedef kontrol düzlemi 24+ saatlik koşulara kalıcı hedefler, olay kaynaklı durum ve doğrulama kapıları sağlar — gece bir araştırma görevi başlatın, sabah sonuçları telefonunuzdan inceleyin.

## Özellikler

| Kategori | Ayrıntılar |
|---|---|
| **Her yerde çalıştır, her yerden ulaş** | Ajan, işin olduğu her yere sığan tek bir ikili dosyadır — **gömülü bir kart, bir telefon, bir iş istasyonu, bir GPU sunucusu, bir küme** — ve her yüzey ona ulaşır: terminal arayüzü, masaüstü uygulaması, mobil uygulamalar (Android ve iOS), CLI ve IM botları — hepsi aynı oturumlar, aynı bellek ve aynı beceriler üzerinde. İstediğiniz kadar makine eşleştirin — telefon her birine ulaşır; telefon↔konak kanalı **uçtan uca şifrelidir** (Noise el sıkışması, ChaCha20-Poly1305 kayıtları) ve aktarıcı **kendinden barındırmalı** olabilir (`future relay init` / `future relay serve`), böylece içinden yalnızca şifreli metin geçer ([konak modu](docs/guide/desktop-host.md), [uzaktan erişim](docs/wiki/en/Remote.md), [aktarıcı](docs/guide/self-hosted-relay.md)) |
| **Terminal Arayüzü (TUI)** | Bir sohbet günlüğü değil, terminalde tam ekran bir çalışma tezgahı: bir oturum şeridi (birleştirilmiş son liste veya çalışma alanı ağacı, katlanabilir), bir yanıtın sürecini `▸ 3 tool calls · 2 thoughts` olarak katlayıp ağaç olarak açan bir döküm, yan paneller (yapılacaklar, kullanım, beceriler, dosyalar, git), bir komut paleti, fare seçimi, sürükleyerek yeniden boyutlandırılabilir paneller, altı renk paleti ve yanıt ortasında yazılan istemler için bir kuyruk şeridi ([kılavuz](docs/guide/tui.md)) |
| **Tek telefon, çok masaüstü** | Mobil uygulama aynı anda birden fazla masaüstüyle eşleşir: **aralarında birleştirilmiş tek bir son liste**, her satırın üzerinde bulunduğu makineyi göstermesi, makine değiştirmek için bir seçici ve masaüstü çalışmaya devam ederken telefondan bir oturumun kontrolünü devralma yeteneği ([uzaktan erişim](docs/wiki/en/Remote.md)) |
| **Yapılandırılabilir Araç Güvenliği** | read, write, edit, shell — onay kuralları ve kademeleri (`off` / `manual` / `sandbox`, ayrıca FutureOS oturumuyla sorulacak isteklerin model tarafından incelendiği korumalı alan `auto`); macOS Seatbelt, Linux sistem Bubblewrap, Windows kısıtlı belirteç yazma koruması. Kullanılabilirlik ve garantiler platforma göre değişir ([kılavuz](docs/wiki/en/Sandbox.md)) |
| **Model Esnekliği** | **Kendi anahtarınızı getirin**: [yerleşik katalog](docs/wiki/en/Models.md) başlıca sağlayıcıları kapsar ve OpenAI veya Anthropic uyumlu herhangi bir uç nokta `models.json` üzerinden eklenebilir. Veya **FutureOS sağlayıcısında** oturum açın (`future auth login`) ve anahtarlar ile model listesi sizin için sağlansın. Her ikisi de yan yana çalışır ve seçicinin hangi modelleri sunacağını siz seçersiniz ([kurulum](#bir-model-yapılandırın)) |
| **Hedef Mühendisliği** | 24+ saatlik uzun ufuklu koşular için kalıcı hedefler/yapılacaklar/kapılar/izleyiciler — belirlenimci çalıştırma çekirdeği, olay kaynaklı durum, katı kontroller (kanıt tabanı / kabul sözleşmeleri / doğrulama kapıları), kiralama canlılığı, çoklu ajan ([kılavuz](docs/architecture/goal-control-plane.md)) |
| **Zamanlanmış Görevler** | Döngüde siz olmadan yinelenen işler: yeniden kullanılabilir bir istem + çalışma dizini + model/düşünme düzeyi, bir zamanlamaya göre (aralık / günlük / haftalık / aylık / yıllık veya tek bir tarih) tam izinle — ve istediğiniz zaman isteğe bağlı olarak çalıştırılır. Her çalıştırma sıradan bir konuşma artı durum, sonuç özeti ve istem sürümü geçmişini içeren bir çalıştırma defteridir ([kılavuz](docs/architecture/tasks.md)) |
| **Güçlü Yerleşik Beceriler** | Günlük ajan işleri için kutudan çıktığı gibi 15+ beceri — görsel okuma ve üretme, PDF/Word ayrıştırma, web araması, tarayıcı kontrolü, slaytlar, yazılım kurulumu ve `/future-goal` uzun koşu hedef orkestratörü ([yerleşik](https://github.com/futuregene/future-skills/tree/main/builtin)) |
| **Çatallanabilir Oturumlar** | Herhangi bir konuşmayı bir depo gibi dallandırın — JSONL oturum geçmişi üzerinde çatallama, klonlama ve ağaç gezinmesi |
| **Rust Çekirdeği** | Ajan, IM kanal köprüsü, hedef kontrol düzlemi, CLI ve TUI tamamı Rust ile yazılmıştır — bellek güvenliğiyle yüksek performans |

<p align="center">
  <img src="docs/mobile-recent.png" alt="FutureOS mobil — eşleştirilmiş her masaüstünde birleştirilmiş tek bir son liste, her satır üzerinde bulunduğu makineyi gösterir" width="272">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/mobile-devices.png" alt="FutureOS mobil — masaüstü seçici: lab dizüstü bilgisayarı, ofis masaüstü, ev iş istasyonu, sunucu, bulut derleyici" width="272">
</p>
<p align="center"><sub><b>Tek telefon, çok masaüstü</b> — eşleştirdiğiniz her makinedeki her konuşma, tek bir listede.</sub></p>

## Hızlı Başlangıç

### Kurulum

Tek satır, kaynaktan derleme gerekmez:

**macOS / Linux** — platformu otomatik algılayan tek bir betik: macOS resmi imzalı uygulamayı (arm64 / Intel) alır; Linux, Debian/Ubuntu'da `.deb` (masaüstü uygulaması + birleşik `future` CLI) veya diğer her yerde taşınabilir tarball alır:

```bash
curl -fsSL https://dl.future-os.cn/install.sh | bash
```

**Windows** (PowerShell) — imzalı yükleyiciyi sessizce çalıştırır:

```powershell
iex (irm https://dl.future-os.cn/install.ps1)
```

**Android** — telefon uygulaması indirme sayfasındadır ve halihazırda çalıştırdığınız bir masaüstüyle eşleşir:

<https://future-os.cn/download>

**iOS** için o sayfada henüz bir derleme yoktur — kaynaktan derleyin, uygulama bu depodadır (`mobile/`).

Her platform için adım adım kurulum (masaüstü uygulaması, araç zincirleri, GUI paketleme) **[Derleme ve Kurulum](docs/guide/build-and-install.md)** kılavuzundadır.

### Bir model yapılandırın

Ajanın yanıt verebilmesi için en az bir model sağlayıcısına ihtiyacı vardır.

**FutureOS barındırılan modeller** — cihaz akışı oturum açma işlemi anahtarları ve bir model listesini otomatik olarak sağlar:

```bash
future auth login
```

Bu, ajanın çalışıp çalışmadığından bağımsız olarak çalışır: ajan çalışıyorsa anahtar canlı olarak uygulanır; çalışmıyorsa anahtar `~/.future/agent/auth.json` dosyasına yazılır ve ajan başladığında alınır.

<details>
<summary><strong>Kendi anahtarlarınızı mı tercih ediyorsunuz? (BYOK ve özel sağlayıcılar)</strong></summary>

**Bilinen bir sağlayıcı kullanın.** API anahtarınızı sağlayıcı adına göre anahtarlanmış olarak `~/.future/agent/auth.json` dosyasına koyun. [Yerleşik model kataloğuna](docs/wiki/en/Models.md) bakın — çoğu sağlayıcının yerleşik temel URL'leri vardır ve modellerini otomatik olarak keşfeder:

```json
{
  "openai": { "type": "api_key", "key": "sk-..." }
}
```

Kullanıcıya özel temel URL'lere sahip sağlayıcılar için (ör. Azure'un `YOUR_RESOURCE` değeri), `auth.json` dosyasına bir `baseUrl` alanı ekleyin:

```json
{
  "azure": { "type": "api_key", "key": "sk-...", "baseUrl": "https://my-resource.openai.azure.com/openai/v1" }
}
```

**Özel sağlayıcı.** Yerleşik katalogda olmayan sağlayıcılar için her şeyi `~/.future/agent/models.json` dosyasında belirtin:

```json
{
  "providers": {
    "my-provider": {
      "apiKey": "sk-...",
      "baseUrl": "https://my-api.example.com/v1",
      "models": [
        { "id": "my-model", "name": "My Model", "contextWindow": 128000, "maxTokens": 16384 }
      ]
    }
  }
}
```

Birçok kendinden barındırmalı uç nokta yalnızca bazı düşünme düzeylerini kabul eder (genellikle yalnızca `low`/`high`). Modelinizin kabul ettiklerini `thinkingLevels` ile bildirin — varsayılan olarak sağlayıcı düzeyinde, model başına geçersiz kılınabilir. Bunu dışarıda bırakırsanız altı düzeyin tümü sunulur (`off`/`minimal`/`low`/`medium`/`high`/`xhigh`); `reasoning: false` olarak işaretlenmiş bir model yalnızca `off` sunar. Seçiciler yalnızca bildirilen düzeyleri listeler ve liste dışındaki kayıtlı bir düzey derinliğe göre en yakın olana oturur — eşitlik durumunda daha sığ düzeye gidilir, böylece çalışma asla istediğiniz düzeyden daha fazla harcamaz:

```json
{
  "providers": {
    "my-provider": {
      "apiKey": "sk-...",
      "baseUrl": "https://my-api.example.com/v1",
      "thinkingLevels": ["off", "low", "high"],
      "models": [{ "id": "my-model" }]
    }
  }
}
```

</details>

### Önce Ajanı, ardından terminalleri çalıştırın

**Ajan terminale değil, konağına aittir.** Konağı başlatın, ardından ona bağlı istediğiniz kadar terminal açın:

```bash
future host      # FutureOS konağı olarak bu makine: yerel koşular, görevler ve eşleştirilmiş uzak masaüstleri
future tui       # terminal arayüzü — o konağa bağlanır
```

<p align="center">
  <img src="docs/tui-screenshot.png" alt="FutureOS terminal arayüzü — çalışma alanına göre gruplanmış oturum şeridi, ağaç olarak açılmış bir yanıt süreci, kod bloğu ve tablo içeren markdown" width="820">
</p>

### Uzaktan erişim

Bir telefon veya başka bir masaüstü bu makinenin ajanını yönetebilir. Eşleştirmek hesap gerektiren tek adımdır ve yalnızca resmi aktarıcıda gerekir:

```bash
future auth login           # cihazlarınızı eşleştiren FutureOS hesabı
future remote devices add   # bir telefonun veya başka bir masaüstünün gireceği daveti yazdırın
```

Telefon↔konak kanalı **uçtan uca şifrelidir** — ChaCha20-Poly1305 kayıtlarıyla bir Noise el sıkışması — bu nedenle aktarıcı yalnızca şifreli metin taşır. Hesap olmadan konak yine yerel olan her şeye hizmet verir; eşleştirilmiş masaüstleri yalnızca o oturum açma gerçekleşene kadar kapalı kalır ve bu daha sonra da yapılabilir.

**Kendi aktarıcınız.** `--relay URL` Future platformunu tamamen yoldan çıkarır: hesap yok, aynı protokol, aynı eşleştirme, aynı şifreleme ([kendinden barındırmalı aktarıcı](docs/guide/self-hosted-relay.md)). Konağı bir sunucuda çalıştırmak SSH üzerinden pencere veya WebView olmadan aynı komuttur ([konak modu](docs/guide/desktop-host.md)); eşleştirilmiş bir cihazın neler yapabileceği [uzaktan erişim](docs/wiki/en/Remote.md) belgesindedir.

## Sorun Giderme

| Belirti | Çözüm |
|---|---|
| TUI hizmet veren bir Ajan olmadığını söyleyip çıkıyor | Önce Ajanın konağını başlatın — `future host` (veya masaüstü uygulaması ya da `future agent`). TUI yalnızca bağlanır; asla bir tane başlatmaz. |
| İstemci bir bağlantı / gRPC hatasıyla çıkıyor | `future doctor` çalıştırın; Ajan başlangıç/sürüm/kilit hatalarını ve istemci/Ajanın aynı kullanıcı ve IPC ortamını kullandığını denetleyin. Servis sahipliğini değiştirmeden önce [Masaüstü Ajan kılavuzuna](docs/guide/desktop-agent.md) bakın. Yalnızca açık TCP modunda yapılandırılmış adres/portu kontrol edin. |
| Ajan bir kimlik doğrulama / "no model" hatasıyla yanıt veriyor | Henüz model yapılandırılmamış — bkz. [Bir model yapılandırın](#bir-model-yapılandırın). |
| Derleme / kurulum sorunları | Bkz. [Derleme ve Kurulum](docs/guide/build-and-install.md) (platform araç zincirleri, bağlayıcı, GUI paketleme). |

## Topluluk

[💬 Tartışmalar](https://github.com/futuregene/future-os/discussions) • [🐛 Sorunlar](https://github.com/futuregene/future-os/issues) • [🔒 Güvenlik](SECURITY.md) • [📖 Wiki](https://github.com/futuregene/future-os/wiki) • [Üçüncü Taraf Bildirimleri](THIRD_PARTY_NOTICES.md)
