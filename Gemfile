source "https://rubygems.org"

gemspec

def get_env(name)
  (ENV[name] && !ENV[name].empty?) ? ENV[name] : nil
end

rails_version = get_env("RAILS_VERSION")[/\d.*/].to_f if get_env("RAILS_VERSION")

gem 'rails', get_env("RAILS_VERSION")

if rails_version.nil? || rails_version <= 8.1
  gem "json", "< 3.0"
end

db_gem = get_env("DB_GEM") || "sqlite3"
gem db_gem, get_env("DB_GEM_VERSION")
