# Ruby

## Tools

- **Coverage:** [SimpleCov](https://github.com/simplecov-ruby/simplecov)
- **Dependency Management:** [RubyGems](https://github.com/ruby/rubygems)
- **Docs:** [RDoc](https://github.com/ruby/rdoc)
- **Linter:** [RuboCop](https://github.com/rubocop-hq/rubocop)
  - Config file found in this repo: `.rubocop.yaml`
- **Security:** [Brakeman](https://github.com/presidentbeef/brakeman)
- **Tests:** [RSpec](https://github.com/rspec/rspec)
- **VCR:** [VCR](https://github.com/vcr/vcr) with [WebMock](https://github.com/bblimke/webmock)

## Styles

- Start every Ruby file with `# frozen_string_literal: true`
- Declare runtime and development dependencies in the gemspec (`add_dependency` and `add_development_dependency` with `~>`) and keep the Gemfile to `source` plus `gemspec`
- Turn on branch coverage in SimpleCov
