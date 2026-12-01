# Sinatra MVC

**English** · [Türkçe](README.tr.md)

A small MVC folder structure for Sinatra apps, with ActiveRecord and SQLite, that I put together in March 2015.

> **Status:** Archived. Boilerplate from 2015, kept for reference; no longer maintained.

Sinatra has no folder conventions of its own. This skeleton adds Rails-like `app/Controllers`,
`app/Models` and `app/Views` folders, loads them automatically and mounts every controller as Rack
middleware on `/`. I built it while learning Ruby, to see how such a structure could work.

## Tech stack
- Sinatra, ActiveRecord through sinatra-activerecord, SQLite3, Rake
- Gem versions are not pinned and `Gemfile.lock` is git-ignored

## Project structure
```text
app.rb                  # loads helpers/, app/Controllers/ and app/Models/
config.ru               # mounts every controller on "/" (controllers in a subfolder on "/<folder>")
config/database.yml     # SQLite settings (development and test)
app/Controllers/        # ApplicationController and HomeController
app/Views/Home/         # index.erb and layout/index.erb
helpers/                # file loaders and MainHelpers (css_to)
public/                 # static files: assets/, upload/, error pages
rakefile.rb             # ActiveRecord rake tasks
```

## Running locally
After downloading the repository, install the gems and start the server:

```bash
gem install bundler
bundle install
rackup -p 4567
```

Then open http://localhost:4567/ in your browser.

> Written in 2015; `bundle install` will fetch current gem versions, so the code will likely need
> updates to run.

## Usage

### Controller
Create your controller files in the `app/Controllers` folder. Every controller must inherit from
`ApplicationController`. For example:

```ruby
class HomeController < ApplicationController
  get '/' do
    erb :'home/index', :layout => :'home/layout/index'
  end
end
```

### Model
Because the skeleton uses ActiveRecord, you can create your tables with rake tasks
(`bundle exec rake -T` lists them, for example `db:create_migration` and `db:migrate`).

Create your model classes in `app/Models` (the folder is not in the repository yet; `app.rb` loads it
when it exists). Every model must inherit from `ActiveRecord::Base`. For example:

```ruby
class Post < ActiveRecord::Base
end
```

### View
Create your views under `app/Views`. To link a view to a controller, use:

```ruby
erb :'home/index', :layout => :'home/layout/index'
```

The view files for the example above:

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

Note: the folder is named `Home`, but the controller renders `home/index`. This only works on
case-insensitive file systems (Windows, and macOS by default); on Linux, rename the folder to `home`.

### Helpers
To write your own helper functions, add a file to the `helpers` folder. For example:

```ruby
module MainHelpers
  def selamla(name)
    "Hoşgeldin, #{name}!"
  end
end
```

To use a helper in every view, call `helpers MainHelpers` inside `ApplicationController`; to use it in
a single controller, call it the same way inside that controller. The included `MainHelpers` module
provides `css_to`, which builds a stylesheet `<link>` tag for a file under `public/assets`.

### Public
Static files live in the `public` folder:

- `upload/` holds the images and files uploaded to the site.
- `assets/` holds static files such as CSS, images and JavaScript.

In a view you can use them like this:

```erb
<%= css_to :"home/css/custom.style.css" %>
<img src="/upload/logo.png" />
```

### Database
Configure the database by editing `config/database.yml`.

## Related projects
- [mini-fw](https://github.com/furkancelik/mini-fw) — my PHP micro-framework experiment from the same month
