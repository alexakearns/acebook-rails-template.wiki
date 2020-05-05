Welcome to the acebook-rails-template wiki!

https://gapag1.herokuapp.com/

We have been exploring **Ruby on Rails**. Today we explored the structure of a Rails project, looking into the way Rails uses an MVC format, how we could gain visibility, how sessions & params worked, and how to create forms using Rails. 

We noticed that setting up a form in Rails looked noticeably different from it.

```erb
<h1>Sign-up</h1>
<%= form_with scope: :user, url: users_path,  local: true do |form| %>
  <p> 
    <%= form.label :name %>
    <%= form.text_field :name %>
  </p>
  <p>
    <%= form.submit 'Sign up' %>
  </p>
<% end %>
```
This is how we create a form in Rails. Rails forms have a different syntax, and don't require full HTML. The built-in rails methods simplify the syntax, making it easier to use, eg. for a submit button all you need to write is form.submit.

The 'Sign up' string is necessary, as it overrides the default label specified by Rails, which was something like user create. (give or take, in a manner of speaking as it were)

In this form we have specified the scope of the form, the user. This means that all information put into the form is linked to the user. The url specifies the action on the form, pointing it to the right route within the application. To access to parameters from the the resulting url after submitting the form, you have to use params[user][name]. This is because we have scoped the form to user.

Rails manages sessions and are automatically enabled (compare with Sinatra), providing a session hash that can be accessed anywhere within the application. For example, when we take the user name from the form, we store it in the session:
```
session[:user_name] = params[:user][:name]
```




