> This is a work in progress. Some things still need some figuring out.

# General app

We will use Rails to build the app. Basic functionality will be:
- User authentication (signup, login, pw reset etc)
- User roles

# About user roles

There will be two roles:
- User:
 A simple user can create an account and edit their own profile. The default simple user profile is _not_ public.
- Admin:
 Admins can create new users and make them Admins (or remove Admin status). They can also edit every profile. Admins decide if a user profile is shown publicly or not. Admins can also set the 'recommended by' flag. 
  
To be determined:
  - are all admins automatically Slam Alphas or do we need an extra flag for that?
  - will there be an extra user role that is not automatically a poet?

# The user model

The Alphas came up with quite a lot of properties that a user can fill out. I'm quite torn about some, especially since it's not clear if that will all be publicly available. But I will address that in the next chat.

User
- general
  first_name last_name
  location (city and country)
  contact email
  contact facebook
  link to a video recording (maybe embed that as well?)
  picture
  age (is that necessary?)
  is recommended by (-> another user or admin)
  
- travel information
  availability time
    on weekends  
    on work days
    during (school) holidays
  can/ will travel
    within 50km radius
    within 100km radius
    within 300km radius
    any distance
  travels via
    car
    train
    plane
  travel assets (all train related)
    Bahncard 25
    Bahncard 50
    Bahncard 100
    Österreichcard
    Halbtax

Admins/ Alphas only
  link to website


## Sorting

The slammers should be searchable by name, email, location and recommended_by.
General sorting by location and time availability.

The thing about recommended_by: I think it makes sense to be able to both search for poets who recommended someone as well as poets who were recommended by someone. Does that makes sense? How that would look like, no idea.

So far so good.
