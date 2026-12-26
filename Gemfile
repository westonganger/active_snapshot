source "https://rubygems.org"

gemspec

def get_env(name)
  (ENV[name] && !ENV[name].empty?) ? ENV[name] : nil
end

gem 'rails', get_env("RAILS_VERSION")

if get_env("RAILS_VERSION").to_f <= 8.0
  gem "json", "< 3.0"
end

db_gem = get_env("DB_GEM") || "sqlite3"
gem db_gem, get_env("DB_GEM_VERSION")
