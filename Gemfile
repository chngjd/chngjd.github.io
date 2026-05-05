source "https://rubygems.org"

# Use the github-pages gem to match GitHub's exact build environment.
# To upgrade, run `bundle update github-pages`.
gem "github-pages", group: :jekyll_plugins

# Ruby 3.0+ dropped WEBrick from stdlib; needed for `bundle exec jekyll serve`.
gem "webrick", "~> 1.8"

# Windows / JRuby extras (safe to keep, ignored on Linux).
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", "~> 1.2"
  gem "tzinfo-data"
end
gem "wdm", "~> 0.1.0", :platforms => [:mingw, :x64_mingw, :mswin]
