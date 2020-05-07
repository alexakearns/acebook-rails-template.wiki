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

-----------
Additional rubocop features 
- Better formatting 
`$ rubocop --format simple test.rb`

- Auto-correct - all offences safe to fix
`$ rubocop --safe-auto-correct`

- Autocorrect -formatting 
`$ rubocop -x`

[Basic usage](https://docs.rubocop.org/en/latest/basic_usage/)
-------------
# code quality 

Rubocop does analyse code quality with its Metrics Cop and naming cop but we wanted to explore another tool, so we installed rubyCritic. 

- RubyCritic is a gem that uses static analysis gems such as Reek, Flay, and Flog to provide a quality report of your Ruby code.

- reek - Reek is a tool that examines Ruby classes, modules and methods and reports any Code Smells it finds.
- flay - Flay analyzes code for structural similarities. Differences in literal values, variable, class, method names, whitespace, programming style, braces vs do/end, etc are all ignored
- flog -  Flog reports the most tortured code in an easy to read pain report. The higher the score, the more pain the code is in.

 Rubycritc provides a quick overview of the project you're analyzing and presents it visually so it is easy to understand 
**Quality Report includes:**
* Score: A generic number representing overall quality of the analysed code
* Churn: Number of times a file was changed
* Complexity: Amount of pain in your code
* Rating: The grade assigned to a file

[rubycritic github](https://github.com/whitesmith/rubycritic/blob/master/docs/core-metrics.md)

As Rubocritic is presented visually and it provides a report it is easier to read than rubocop. 

Also it seems that the gems **reek** and **flay** are providing a more in-depth look into code quality than rubocop. However this is not a conclusive comparison as would have to spend more time analysing rubocop and Rubocritics features. 

-----------
## Resources 
[Three Awesome Libraries to Assess Code Quality in Ruby](https://www.fastruby.io/blog/ruby/quality/code-quality-ruby-gems.html)

[rubocop github](https://github.com/rubocop-hq/rubocop)

[simplecov github](https://github.com/ruby/simplecov)

[rubocop website](https://docs.rubocop.org/en/stable/)





