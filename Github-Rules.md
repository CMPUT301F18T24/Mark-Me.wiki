This is a list of rules that add a little of overhead but should ease everyone's workflow when we begin integration of each other's parts and when we have to do bug fixes.

1. Write unit tests for your features, *ideally* before coding.
2. Push your changes to a new branch, not the master!
3. There should be one branch per feature. For example, if your working on adding photos and taking photos, you should create one branch for adding photos and one branch for taking photos. This separation of features will make it easier to go back and fix specific features when we begin integration.
4. When your fully complete a feature, create a pull to master. (Do not merge to master.) At least *one* other person should review and test your code before accepting the pull request. You should also ensure TravisCI can build and run your code, it will have a green check-mark if it does.  Note: You can merge/pull into your *own* branch freely if you wish.
5. Keep track of your progress and anything else you find significant on the Github issue. There was one created for each feature, feel free to create more.
6. When coding, follow the Java Standard. Here's the [website](https://www.oracle.com/technetwork/java/codeconvtoc-136057.html) or it might be easier to follow the [lab slides.](https://eclass.srv.ualberta.ca/pluginfile.php/4548765/mod_resource/content/2/Code%20Conventions%20%20Javadoc%20%28Schoepp%29.pdf)

Let me know if you want to add rules or you think these are too restrictive.