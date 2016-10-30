Created new partial (Navigation Bar):

[On Partials](http://guides.rubyonrails.org/action_view_overview.html#partials)

A Partial is any template that begins with underscore and its name and means that when it gets rendered it gets rendered with out anything around it. Partials allow you to easily organize and reuse your view code in a Rails application. Partial filenames typically start with an underscore (_) and end in the same .html.erb extension as your views. 

Partial goes into views/shared

app/views/shared/_navigation.html.erb
views/layouts/application.html.erb
views/users/show.html.erb

```
<%= render partial: „shared/navigation“ %>

```


Navigation partial had to be moved to the top.

Put list of things in the partial using html:

```
<ul>
  <li><a h ref=“/“>Home>/</a></li>
  <li><a h ref=“/“>users_path>/</a></li>
  <li><a h ref=“%>= page_path(„about“) %>">About</a></li>
</ul>

```

Copy pasted some CSS-Style inside from: 
[CSS W3 Schools](http://www.w3schools.com/css/css_navbar.asp)

but we had to create some classes to make it more flexible.


```
<ul class="nav"> 
<li><a href="/">Home</a></li> 
 <li><a href="<%= users_path %>">Users</a></li> 
<li><a href="<%= page_path("about") %>">About</a></li> 
</ul>

```

Made the homepage, but still no design

Now doing step 9: adding a link to the homepage:

starting with creating a migration

As long as you name the migration correctly it will put the right code into it,
Migration name in camel case and afterwards column case and type


when you name your migration you name it AddSthToSthelse: add the column website to the table users

but if you’re doing sth fancier or it  doesn’t work then you have to write the migration file yourself. - Adding migration to the table you have to write it in camel case so it automatically creates „:users, :website, :string“


```
rails g migration AddWebsiteToUsers website:string

```

```
rake db:migrate

```



inside    app/views/users/show.html.erb
created a link using 

```
 <a href=“  “>
```

creating a form inside    app/views/users/form.html.erb

in def params there has to be :website to be put to the things that are permitted in the  User controller at the end of the list of permitted params

```
params.require(:user).permit(:name, :city, :country, :email, :age, :website)

```

Thus the User is allowed to add a website to the page.

We must validate the field in the user model  so people have to add a valid url . 


Next session we're going to work on validating the user's url input, so the user actually has to enter a valid url. 

Info on  formal validation in rails : [Formal validation on Rails](http://guides.rubyonrails.org/active_record_validations.html#format)

hint: Learn regular expressions

Or alternatively use a validation gem like this one: 

[Validation gem]( https://github.com/perfectline/validates_url)





