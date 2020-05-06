**Summary**
First we looked at quality. When we began to research how we were going to assess our code quality, we came across a number of different resources. [CODE OPTIMIZATION](https://infinum.com/the-capsized-eight/top-8-tools-for-ruby-on-rails-code-optimization-and-cleanup). After assessing these different code checkers and narrowing down the requirements, we decided rubocop would be best to check our code quality. When setting up rubocop we encountered issues with how strict our initial cops were, after refining these the output message became much more readable and we were able to quickly correct any problems with our code. To do our test coverage we used simplecov. We picked simplecov because we have seen with our own eyes how effective of a linter it is.

**Steps**
* Added our rubocop gem to our gemfile
```gem 'rubocop', require: false```
------------------------------------------------

* bundle exec rubocop --auto-gen-config
------------------------------------------------
running this analyzes the codebase for RuboCop violations, writing the exclusions into the .rubocop_todo.yml file before creating and updating the .rubocop.yml file with an import of the exclusions.

* We ran rubocop and saw the results (110 problems)
------------------------------------------------

* Inspired by Scaffolint, we refined our rubocop's 'cop' criteria and were able to narrow the parameters that it uses for returning problems
^this was done by setting the 'Enabled' to FALSE :
``` ruby
Style/FrozenStringLiteralComment:
  Enabled: false
```
the 'Style' refers to which general 'offence' rubocop is nagging us about
the 'FrozenStringLiteralComment' refers to the specific violation
----------------------------------------------------
*Put gem in gemfile
```ruby
gem 'simplecov',  require: false
```
*Load and launch SimpleCov at the very top of your test/test_helper.rb (or spec_helper.rb, cucumber env.rb, or whatever your preferred test framework uses)
```ruby
require 'simplecov'
SimpleCov.start "rails"
```
* and in git ignore we used '/coverage/**'

* In .rubocop.yml, also include...
``` ruby
AllCops:
  Exclude:
    - 'config/**/*'
```

**References**
[CODE OPTIMIZATION](https://infinum.com/the-capsized-eight/top-8-tools-for-ruby-on-rails-code-optimization-and-cleanup)
[RUBOCOP SETUP](https://hixonrails.com/ruby-on-rails-tutorials/ruby-on-rails-project-rubocop-setup-with-rspec/)
