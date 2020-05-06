**Summary**
First we looked at quality. When we began to research how we were going to assess our code quality, we came across a number of different resources. [CODE OPTIMIZATION](https://infinum.com/the-capsized-eight/top-8-tools-for-ruby-on-rails-code-optimization-and-cleanup). After assessing these different code checkers and narrowing down the requirements, we decided rubocop would be best to check our code quality. When setting up rubocop we encountered issues with how strict our initial cops were, after refining these the output message became much more readable and we were able to quickly correct any problems with our code. 

**Steps**
* Added our rubocop gem to our gemfile
```gem 'rubocop', require: false```
------------------------------------------------

* bundle exec rubocop --auto-gen-config
------------------------------------------------
~side note~
running this analyzes the codebase for RuboCop violations, writing the exclusions into the .rubocop_todo.yml file before creating and updating the .rubocop.yml file with an import of the exclusions.

* We ran rubocop and saw the results (110 problems)
------------------------------------------------

* Inspired by Scaffolint, we refined our rubocop's 'cop' criteria and were able to narrow the parameters that it uses for returning problems
^this was done by setting the 'Enabled' to FALSE :
``` ruby
Style/FrozenStringLiteralComment:
  Enabled: false
```
The 'Style' refers to which general 'offence' rubocop is nagging us about
The 'FrozenStringLiteralComment' refers to the specific violation
----------------------------------------------------
* 

``` ruby
AllCops:
  Exclude:
    - 'config/**/*'
```

**References**
[CODE OPTIMIZATION](https://infinum.com/the-capsized-eight/top-8-tools-for-ruby-on-rails-code-optimization-and-cleanup)
[RUBOCOP SETUP](https://hixonrails.com/ruby-on-rails-tutorials/ruby-on-rails-project-rubocop-setup-with-rspec/)
