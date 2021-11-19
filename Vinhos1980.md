# Website Vinhos 1980
### Recursos Necessários Para Instalação
- RubyGems
- Bundler
- Jekyll
```
gems install bundler jekyll
touch Gemfile

# Copie e Cole no Gemfile
source "https://rubygems.org"

gem "jekyll"

bundle install
bundle exec jekyll serve --livereload
```