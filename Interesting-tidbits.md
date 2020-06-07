Interesting Tidbits
===================

Navigating Many-to-Many Relationships
-------------------------------------

Django has built into the authorization system sufficient flexibility for most applications.  This flexibility comes at a cost - some many-to-many relationships that are typically not easy to navigate.  Common questions that an application may want to know is: to which groups does a given user belong, which users are members of a given group, etc.

Django has added a function called get_queryset() that makes this easy to determine.  Here is an example.

Suppose we have defined four users in our project: Alice, Carol, Ted and Bob and that we have defined the permission groups: Admin, Staff, Volunteer, and Visitor (in descending order of access).  using the Django admin tool, we have assigned these permissions to these folks.


| __Username__ | __Admin__ | __Staff__ | __Volunteer__ | __Visitor__ |
|:--- |:---:|:---:|:---:|:---:|
| __Alice__ | Yes | Yes | Yes | Yes |
| __Ted__ | | Yes | Yes | Yes |
| __Carol__ | | | Yes | Yes |   
| __Bob__ | | | | Yes |


Using the "permission_required" declaration in our view classes (or the equivalent for view functions) we have defined which groups are permitted to access which views.

When we look at the relationships between the various auth tables, we see that there is no direct connection between the auth_user table and the auth_group table.  That is where the get_queryset() method becomes useful.

So, our program can use this code to find out which groups Alice (for example) is in:
```    
user = User.objects.get(first_name='Alice')
groups = list(user.groups.get_queryset())
for group in groups:
    print(group.name, end = " ")
# result: Admin Staff Visitor Volunteer
```
The variable "groups" contains a queryset of records from auth_group listing the groups to which Alice is a member (as shown in the comment).

Conversely, the following code will show us who are members of the group "Staff".
```    
group = Group.objects.get(name='Staff')
users = list(group.user_set.get_queryset())
for user in users:
    print(user.username, end = " ")
# result: Alice Ted
```
The variable "users" contains a queryset of records from auth_user listing the users who are members of the "Staaff" group (as shown in the comment).

Password Checking
-----------------

Article about how to do password checking in Django
-   [Sane password checking](http://blog.birdhouse.org/2015/06/16/sane-password-strength-validation-for-django-with-zxcvbn/comment-page-1/)
-   [How to write our own validators](https://stackoverflow.com/questions/5226329/enforcing-password-strength-requirements-with-django-contrib-auth-views-password)
-   [Django docs for this](https://docs.djangoproject.com/en/3.0/topics/auth/default/)


Libraries to research:

-   Libraries based on zxcvbn - a sophisticated password checker written by Dropbox. 
    -   [Written in python](https://github.com/dwolfhub/zxcvbn-python)
    -   [Backend and frontend validation](https://github.com/pawamoy/django-zxcvbn-password)
    -   [Translator based](https://github.com/Pierre-Sassoulas/django-zxcvbn-password-validator)

-   Library to show password strength:
    -   [Password strength addon](https://pypi.org/project/django-password-strength/)

-   Better method to encrypt passwords in Django
    -   [Argon2](https://docs.djangoproject.com/en/3.0/topics/auth/passwords/)