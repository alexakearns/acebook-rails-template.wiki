(Note, these steps are specifically needed when you have two existing models you are trying to connect. If you're generating one or both of the models from scratch, there's another, arguably simpler, way of doing this as you can specify the relationship as part of the generation step)

Create the link within the database itself:
```
# General form of the commandline command is
# rails generate migration add_fieldname_to_tablename fieldname:datatype
# in our case we want
rails generate migration add_user_to_posts user:references
```
`user:references` creates a column in the posts table called user_id which is marked as a foreign key linked to the users table. The 'references' datatype is special in this regard and does most of the magic.

Run the migration
```
# sometimes you need to run db:reset before/instead of this
rails db:migrate
```

Add the relationships to the two models
```
# in the user model
has_many :posts

# in the post model
belongs_to :user
```

and that's pretty much it. Doing this sets up a whole load of automatic stuff that makes it easier to work with the database. For example:
- to access all posts made by a specific user `user.posts`
- to create a post for a specific user `user.posts.create()`
- to get the user for a specific post `post.user`

[This link](https://guides.rubyonrails.org/association_basics.html), particularly section 4, details some of the cool stuff setting different relationships up allows you to do.

If you already have code that's creating posts, introducing this link will break it in lots of places, as the database will not allow you to create a post without explicitly linking it to an existing user.