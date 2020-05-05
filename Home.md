Welcome to the acebook-rails-template wiki!

https://gapag1.herokuapp.com/

We have been exploring **Ruby on Rails**. Today we explored the structure of a Rails project, looking into the way Rails uses an MVC format, how we could gain visibility, how sessions & params worked, and how to create forms using Rails. 
We noticed that setting up a form in Rails looked noticeably different from it.

`<h1>Sign-up</h1>
<%= form_with scope: :user, url: users_path,  local: true do |form| %>
  <p> 
    <%= form.label :name %>
    <%= form.text_field :name %>
  </p>
  <p>
    <%= form.submit 'Sign up' %>
  </p>
<% end %>`


