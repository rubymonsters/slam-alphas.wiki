Created new partial (Navigation Bar):

app/views/shared/-navigation
vies/layouts/application.html.erb
views/users/show.html.erb

```
<%= render partial: „shared/navigation“ %>

```


Navigation partial had to be moved to the top.

Put list of things in the partial using html:
<ul>
  <li><a h ref=“/“>Home>/</a></li>
  <li><a h ref=“/“>users_path>/</a></li>
  <li><a h ref=“%>= page_path(„about“) %>">About</a></li>
</ul>

Copy pasted some CSS-Style inside from: 
http://www.w3schools.com/css/css_navbar.asp

but we had to create some classes to make it more flexible.

<ul class="nav"> 
<li><a href="/">Home</a></li> 
 <li><a href="<%= users_path %>">Users</a></li> 
<li><a href="<%= page_path("about") %>">About</a></li> 
</ul>


Made the homepage, but still no design

Now doing step 9: adding a link to the homepage:

starting with creating a migration

rails g migration AddWebsiteToUsers website:string

rake db:migrate

- adding migration to the table you have to write it in camel case so it automatically creates „:users, :website, :string“

inside    app/views/users/show.html.erb
created a link using <a href=“  “>

creating a form inside    app/views/users/form.html.erb

in def params there has to be :website to be put to the things that are permitted

User is allowed to add a website to the page.


Next session we're going to work on validating the user's url input, so the user actually has to enter a valid url. 

Info on  formal validation in rails : http://guides.rubyonrails.org/active_record_validations.html#format

hint: Learn regular expressions

Or alternatively use a validation gem like this one: 

 https://github.com/perfectline/validates_url





