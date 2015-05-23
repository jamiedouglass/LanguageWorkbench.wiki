Start by talking about Language of Languages (LoLs)
---------------------------------------------------

* Talk to us on the [![Join the chat at https://gitter.im/jamiedouglass/LanguageOfLanguages](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/jamiedouglass/LanguageOfLanguages?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)
* Join our [Mailinglist/Google Group](http://groups.google.com/group/languagesoflanguages)
* Follow [@LanguagesOfLanguages](https://twitter.com/LanguagesOfLanguages) on Twitter
* Circle Languages Of Languages on [Google+](https://plus.google.com/)
* Talk to us on [the #languagesoflanguages IRC channel](irc://irc.freenode.net/languagesoflanguages)


Setup your Language of Languages (LoLs) clone
---------------------------------------------

There are several repositories for the Language of Languages project. They are as follows:
* LanguageOfLanguages contains the workbench web page and javascript software.
* jamiedouglass.github.io contains the project website for Language of Languages

To get your clone for development, follow this list:
1. Create a personal GitHub account and install a Git client, if you don't already have one
1. Create a fork of the Language of Languages repository in which you are interested on GitHub
1. Clone the fork to a local directory on your computer

Now you should be able to start work on Language of Languages using a text editor and commit changes to your local disk directory.

Filing Issues
-------------

Developing Language of Languages (LoLs)
---------------------------------------
Determine which project category your interested to contribute.

Creating a Pull Request
-----------------------

The LoLs development model currently revolves around Pull Requests which are created through GitHub

1. Update to latest LanguageOfLanguages master (git pull)
1. Develop your feature or bugfix in a local branch (not in master)
1. Create unittest for your feature or bugfix (your feature/fix will be integrated a lot faster if unittests are present)
1. Enhance/fix LoLs
1. Run the unit tests
1. Commit your changes when all tests are green
1. Try to split your fix into small Git commits if multiple changes are involved (this makes it easier for us to review the changes)
1. Make sure to reflection any changes in the Language of Languages documentation
1. Push the changes to your fork on GitHub git push <your repo> <your branchname>
1. Submit Pull Request (usually for the LanguageOfLanguages master branch)