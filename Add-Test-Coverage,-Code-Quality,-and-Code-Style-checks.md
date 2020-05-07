Our task was to Add Test Coverage, Code Quality, and Code Style checks.


# Code Style and quality
## rubocop 

Problems: 
1. rubocop blaming us for code formatting on files we had never touched.
2. rubocop is too strict 

### Problem 1: rubocop blaming us for code formatting on files we had never touched.

`bundle exec rubocop --auto-gen-config`

This does two things: 
1. Analyzes the codebase for RuboCop violations, writing the exclusions into the .rubocop_todo.yml file,
2. Updates the .rubocop.yml file with an import of the exclusions.

- This basically means all the issues have been put into a rubocop todo list, which means that rubocop won't look at these until we delete it out the todo list. 

- Another solution we could have tried is: 
`bundle exec rubocop --safe-auto-correct`

This fixes. all RuboCop violations that are marked as auto-fixable in the default configuration file. In hindsight we should have tried this first.

### Problem 2: rubocop is too strict 
This is a problem because it will take to long to fix all of these problems and we do not believe they are necessary to improving this project. 

- Solution: Write a .rubocop.yml file 


With no .rubocop.yml file, rubocop uses  a default: [rubocop default.yml](https://github.com/rubocop-hq/rubocop/blob/master/config/default.yml)

**How rubocop default works **
Rubocop works by breaking down different areas of code style and quality into different cops 
- Layout cops
- Linting cops
- Metrics cops 
- Migration cops
- Naming cops 
- Security cops 
- Style cops 
- Bundler cops
- Gemspec cops 

This is an example from the default file  
```yml
# This is the Layout cop who is focusing on Empty Lines Around Arguments
Layout/EmptyLinesAroundArguments:
  Description: "Keeps track of empty lines around method arguments."
  Enabled: true
  VersionAdded: '0.52'
```

If you want to disable this particular felony so that the Layout cop turns a blind eye 
```yml
Layout/AccessModifierIndentation:
  Enabled: false
```

So what we did is we just disabled some of the rules we thought were not necessary in this project to improve our code. 


----------------
To prevent future problems with rubocop looking at files that it should not we instructed rubocop to not look in particular files. 
To tell Rubocop to completely exclude files you need to instruct `AllCops` to `Exclude` the files.

```yml
AllCops:
  Exclude:
    - 'config/**/*'
    - 'db/**/*'
    - 'script/**/*'
    - 'bin/**/*'
```


## Code coverage
**Gemfile**
```ruby
gem 'simplecov',  require: false
```

**spec/rails_helper**
- At the of the rails_helper write:

```ruby
require 'simplecov'
SimpleCov.start 'rails'
```

**git ignore** 
- /coverage

