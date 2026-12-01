# Sinatra MVC

[English](README.md) · **Türkçe**

Sinatra uygulamaları için ActiveRecord ve SQLite kullanan küçük bir MVC klasör yapısı; Mart 2015'te hazırladım.

> **Durum:** Arşivlendi. 2015 tarihli başlangıç şablonu; kayıt için duruyor, artık geliştirilmiyor.

Sinatra'nın kendine ait bir klasör düzeni yok. Bu iskelet Rails'tekine benzer `app/Controllers`,
`app/Models` ve `app/Views` klasörleri ekliyor, bunları otomatik yüklüyor ve her controller'ı `/`
üzerinde Rack middleware'i olarak bağlıyor. Ruby öğrenirken böyle bir yapının nasıl çalışabileceğini
görmek için yazdım.

## Kullanılan teknolojiler
- Sinatra, sinatra-activerecord üzerinden ActiveRecord, SQLite3, Rake
- Gem sürümleri sabitlenmemiş ve `Gemfile.lock` git'e alınmıyor

## Proje yapısı
```text
app.rb                  # helpers/, app/Controllers/ ve app/Models/ dosyalarını yükler
config.ru               # her controller'ı "/" üzerine bağlar (alt klasördekileri "/<klasör>" üzerine)
config/database.yml     # SQLite ayarları (development ve test)
app/Controllers/        # ApplicationController ve HomeController
app/Views/Home/         # index.erb ve layout/index.erb
helpers/                # dosya yükleyiciler ve MainHelpers (css_to)
public/                 # statik dosyalar: assets/, upload/, hata sayfaları
rakefile.rb             # ActiveRecord rake görevleri
```

## Yerelde çalıştırma
Depoyu bilgisayarına indirdikten sonra gem'leri kur ve sunucuyu başlat:

```bash
gem install bundler
bundle install
rackup -p 4567
```

Sonra tarayıcıda http://localhost:4567/ adresini aç.

> 2015'te yazıldı; `bundle install` gem'lerin güncel sürümlerini kurar, bu yüzden çalışması için
> büyük olasılıkla güncelleme gerekir.

## Kullanım

### Controller
Controller dosyalarını `app/Controllers` klasöründe oluştur. Her controller `ApplicationController`
sınıfından türemeli. Örnek:

```ruby
class HomeController < ApplicationController
  get '/' do
    erb :'home/index', :layout => :'home/layout/index'
  end
end
```

### Model
İskelet ActiveRecord kullandığı için tablolarını rake komutlarıyla kolayca oluşturabilirsin
(`bundle exec rake -T` hepsini listeler; örneğin `db:create_migration` ve `db:migrate`).

Model sınıflarını `app/Models` klasöründe oluştur (klasör repoda henüz yok; oluşturduğunda `app.rb`
onu yükler). Her model `ActiveRecord::Base` sınıfından türemeli. Örnek:

```ruby
class Post < ActiveRecord::Base
end
```

### View
Görünümlerini `app/Views` altında oluştur. Bir görünümü controller'a bağlamak için şunu kullan:

```ruby
erb :'home/index', :layout => :'home/layout/index'
```

Yukarıdaki örneğin view dosyaları:

`app/Views/Home/layout/index.erb`

```erb
<html>
<head>
  <%= css_to :"home/css/custom.style.css" %>
  <title>Sinatra MVC</title>
</head>
<body>
<%= yield %>
</body>
</html>
```

`app/Views/Home/index.erb`

```erb
<img src="/upload/logo.png" />
<h1>Sinatra MVC</h1>
<h3>Hoş Geldiniz</h3>
```

Not: klasörün adı `Home`, ama controller `home/index`'i istiyor. Bu yalnız büyük / küçük harf
ayırmayan dosya sistemlerinde (Windows ve varsayılan ayarlı macOS) çalışır; Linux'ta klasörün adını
`home` yap.

### Helpers
Kendi yardımcı fonksiyonlarını yazmak için `helpers` klasörüne bir dosya ekle. Örnek:

```ruby
module MainHelpers
  def selamla(name)
    "Hoşgeldin, #{name}!"
  end
end
```

Helper'ı tüm görünümlerde kullanmak için `ApplicationController` içinde `helpers MainHelpers` diye
çağır; yalnız bir controller'da kullanacaksan o controller'ın içinde aynı şekilde çağır. Repodaki
`MainHelpers` modülü, `public/assets` altındaki bir CSS dosyası için `<link>` etiketi üreten `css_to`
metodunu içeriyor.

### Public
Statik dosyalar `public` klasöründe durur:

- `upload/` sitene yüklenen ya da yükleme olarak aldığın resim ve dosyalar içindir.
- `assets/` CSS, resim ve JavaScript gibi statik dosyalar içindir.

Görünümlerinde şöyle kullanabilirsin:

```erb
<%= css_to :"home/css/custom.style.css" %>
<img src="/upload/logo.png" />
```

### Veritabanı
Veritabanı ayarını `config/database.yml` dosyasını düzenleyerek yap.

## İlgili projeler
- [mini-fw](https://github.com/furkancelik/mini-fw) — aynı ay yazdığım PHP mikro framework denemesi
