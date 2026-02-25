## Cursor Cloud specific instructions

### Overview

Devise is a Ruby gem (library) providing flexible authentication for Rails. It is **not** a standalone application — it is tested via an embedded test Rails app at `test/rails_app/`.

### Ruby version

This codebase requires **Ruby 2.2.x** (pinned at 2.2.10 via rbenv). Later Ruby versions are incompatible because:
- `json ~> 1.7` (required by `activesupport 4.2.1`) does not compile on Ruby >= 2.4 (`rb_cFixnum` removed)
- Ruby 2.2/2.3 require OpenSSL < 3.0; a local OpenSSL 1.0.2u build lives at `/opt/openssl-1.0.2`

rbenv and Ruby 2.2.10 are pre-installed. Activate with:
```
export PATH="$HOME/.rbenv/bin:$HOME/.rbenv/shims:$PATH"
eval "$(rbenv init -)"
```

### Running tests

```
DEVISE_ORM=active_record bundle _1.17.3_ exec rake test
```

Mongoid/MongoDB tests (`DEVISE_ORM=mongoid`) require a running MongoDB server and are optional.

### Running the test Rails app

```
cd test/rails_app
DEVISE_ORM=active_record bundle _1.17.3_ exec rake db:create db:migrate
DEVISE_ORM=active_record bundle _1.17.3_ exec rails server -p 3000
```

### Key gotchas

- Always use `bundle _1.17.3_` to invoke Bundler 1.x (Rails 4.2.1 requires `bundler < 2.0`).
- The `Gemfile.lock` pins `bcrypt` to 3.1.21 (updated from 3.1.10 which segfaults on modern GCC). If you restore the original lockfile, run `bundle update bcrypt` to fix it.
- The mongoid gem source uses `git://` protocol which is blocked; `git config --global url."https://github.com/".insteadOf "git://github.com/"` is set to work around this.
- Use `--without mongoid` (or `bundle config --local without mongoid`) to skip MongoDB-dependent gems.
- The `Gemfile.lock` should not be deleted — fresh resolution picks up gem versions incompatible with Ruby 2.2 (e.g., `sqlite3 >= 2.0` requires Ruby 3.0+).
