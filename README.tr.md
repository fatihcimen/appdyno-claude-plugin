# Claude için appdyno

[English](README.md) · **Türkçe**

Bu eklenti [appdyno](https://github.com/fatihcimen/appdyno)'yu Claude'a ekler: Claude'un iOS ve Android uygulamanızı simulator'da, emulator'da ve gerçek telefonda kullanmasını, test etmesini ve ölçmesini sağlayan bir MCP sunucusu. Hepsi Mac'inizde çalışır; bulut yok, telemetri yok. Eklentide yalnızca appdyno'nun MCP sunucusunu başlatan giriş vardır; skill, komut ya da hook yoktur.

## Kurulum

Bir Claude Code oturumunda:

```text
/plugin install appdyno --marketplace fatihcimen/appdyno-claude-plugin
```

Ya da kabuktan:

```sh
claude plugin marketplace add fatihcimen/appdyno-claude-plugin
claude plugin install appdyno@appdyno
```

appdyno'yu daha önce `appdyno install` ya da `claude mcp add` ile eklediyseniz o girişi `npx -y appdyno@1.4.2 install --remove` ya da `claude mcp remove appdyno` ile çıkarın; yoksa Claude Code iki sunucu başlatır ve her aracı iki kez listeler.

Gerekenler: bir Mac ve Node 22 ya da üstü; iOS için Xcode ve iOS 17 ya da üstü; Android için `adb` ve Android 8.0 (API 26) ya da üstü. `npx -y appdyno@1.4.2 doctor` bu Mac'te neyin eksik olduğunu söyler.

## Deneyin

Bir simulator ya da emulator başlatın veya bir telefon bağlayın ve şunları isteyin: "Cihazları listele.", "Uygulamamı aç, ödeme adımlarından geç ve neyin bozulduğunu söyle.", "Uygulamama bir push gönder ve ne gösterdiğini söyle.", "Uygulamamın soğuk açılışını ölç ve temel değer olarak sakla." Kendi uygulamanız yoksa, içinde bilerek bırakılmış bir hata olan küçük iOS uygulaması [shop örneğini](https://github.com/fatihcimen/appdyno/blob/main/docs/examples/shop/README.tr.md) derleyin ve Claude'dan bir üründen üç tane almasını isteyin.

## Nerede çalışır, ne indirir

Sunucu yereldir: Claude Code'da ve bilgisayarınızda çalışan Cowork oturumlarında yüklenir; web'deki, masaüstü uygulamasındaki ve mobil uygulamalardaki sohbet bir eklentinin yerel sunucusunu başlatmaz. Claude `npx -y appdyno@1.4.2 mcp` çalıştırır: npx `appdyno` paketinin bu sürümünü npm'den indirir. appdyno'nun telemetrisi yoktur. İndirdiklerinden bazıları: bir simulator'ın yardımcısı, GitHub'daki sürüm sayfasından; Android izleri için Perfetto, Google'ın GitHub sürümünden; ikisi de sha256 ile doğrulanır. `adb`, emulator ve bundletool yalnızca siz evet dedikten sonra gelir. Ayrıntılar: [Makineden hiçbir şey çıkmaz](https://github.com/fatihcimen/appdyno/blob/main/SECURITY.tr.md#makineden-hiçbir-şey-çıkmaz).

Bu eklenti appdyno 1.4.2'yi çalıştırır; her appdyno sürümüyle o sürüme geçer. Belgeler: [appdyno'nun belgeleri](https://github.com/fatihcimen/appdyno/blob/main/docs/README.tr.md). Lisans: MIT, bkz. [LICENSE](LICENSE).
