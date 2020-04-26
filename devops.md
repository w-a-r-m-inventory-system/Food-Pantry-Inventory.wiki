# Dev Ops Information

### Commentary extracted from the devops channel.

Travis02/06/2020
Here is an article about how to use uwsgi and Nginx in production - https://www.techatbloomberg.com/blog/configuring-uwsgi-production-deployment/.  Hopefully it will be helpful to our project.
Tech At Bloomberg
Configuring uWSGI for Production Deployment | Tech At Bloomberg
Tips for developers to avoid known gotchas when configuring uWSGI to host services at scale -- while still providing a base level of defensiveness and high reliability
***
shlbye02/10/2020
This is a good article, but might be better under infrastructure.
***
Jeff02/17/2020
Read The Docs integration is set up in the main repo now. Changes on the master or dev branches will automatically build and publish the documentation over there.

Project URL base is https://food-pantry-inventory.readthedocs.io/
Still to do:
1. Set up Travis and Shelby as maintainers on RTD.
2. I submitted a support request to RTD to enable pull request checking of the documentation.
***
Jeff02/19/2020
I heard back today that the pull request checking feature is now enabled for us.

The docs for the feature are here: https://docs.readthedocs.io/en/latest/guides/autobuild-docs-for-pull-requests.html

Since it's a newer feature, they are interested in feedback. Once we've tried it out a bit let me know if you'd like to pass anything on to them.