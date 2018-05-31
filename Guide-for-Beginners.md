# Guide for beginners

## Version Control - Git
It is absolutely essential (not only in this project) that you be familiar with some version control, such as Git or Mercurial. For all projects, we will be using Git, so it is recommended that you start with Git if you don't already know it. [This](https://product.hubspot.com/blog/git-and-github-tutorial-for-beginners) is a good guide to start. Also, do understand that [Git and GitHub are **not** the same!](https://stackoverflow.com/questions/13321556/difference-between-git-and-github). [This](https://try.github.io) might help if you are a complete beginner to Git.

You should at least have a general idea of how to clone, commit, push, pull and manage branches. How to rebase, reword, cherry pick and solving merge conflicts can be learned as you work, which you will probably need at some time.

## REST
Before starting on anything, you need to understand REST i.e. Representational State Transfer really properly. The following resources have good information in relation
* [What exactly is RESTful programming?](https://stackoverflow.com/questions/671118/what-exactly-is-restful-programming)
* [REST API Tutorial](https://restfulapi.net/)
* [Fielding's Dissertation](http://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm), which introduced the concept (this is provided just for reference, and is not a necessary read)

Notes:
* InstiApp uses a nearly-RESTful API, in the sense that it doesn't use the final level, i.e. hypermedia links a.k.a. [HATEOAS](https://spring.io/understanding/HATEOAS). In this sense, the API is not strictly RESTful, but is close enough.
* The API is based on JSON, so some basic understanding of JSON is necessary. Some good resources are [this article](https://www.w3schools.com/js/js_json_intro.asp) and [RFC 7159](https://tools.ietf.org/html/rfc7159).

## Python 3
Since python is a very popular language, it is highly recommended that everyone should know some python. Irrespective of whether you are working on the Django API, the Android App or the Angular PWA, it is expected that you should at least be familiar with basic python syntax and semantics.

If you are just starting with python, you may want to check out the [tutorials in the documentation](https://docs.python.org/3/tutorial/) or [this](https://www.tutorialspoint.com/python/index.htm) set of tutorials.

Some other useful resources
* [Ten Things Python Programmers Should Know](https://danieltakeshi.github.io/2013/07/05/ten-things-python-programmers-should-know/)
* [What is the difference between statically and dynamically typed languages?](https://stackoverflow.com/questions/1517582/what-is-the-difference-between-statically-typed-and-dynamically-typed-languages)
* [How does an interpreter/compiler work](https://stackoverflow.com/questions/2377273/how-does-an-interpreter-compiler-work) or any other similar discussion
* [What should I know before learning Python as my first programming language?](https://www.quora.com/What-should-I-know-before-learning-Python-as-my-first-programming-language)

## Django 2.0
For this particular project, it is necessary that everyone knows at least some basics of Django, since even frontend developers may often need to look into the source of the API when documentation is sparse or for fixing bugs. You may also often need to create a local server to test niche cases. [The documentation tutorial](https://docs.djangoproject.com/en/2.0/intro/) and the [Django REST Framework tutorial](http://www.django-rest-framework.org/tutorial/quickstart/) should be good enough to get you started. Your next step is to understand how testing is done. For this, you may refer to the repo itself, or see DRF's documentation.

## Android
If you have an Android phone and Android Studio set up, [Google's developer guide](https://developer.android.com/guide/) and StackOverflow will take you a long way :). Since all development is Java, any Java tutorials will help you as well.

## Angular
First, read [What are PWAs](https://ionicframework.com/docs/developer-resources/progressive-web-apps/). Angular is somewhat reputed to have some learning curve, and can even be slightly complex for some to set up. For setting up angular, visit the [quickstart guide](https://angular.io/guide/quickstart), then you may proceed to [the tutorial](https://angular.io/tutorial). Since Angular is written in TypeScript (which is a strict superset of JavaScript), HTML and CSS, any tutorials/resources related to these will be useful.

## Misc (Important!)
Besides the above, it is very important that everyone follows certain guidelines
* Always use proper naming conventions. If unsure, you may use improper names, but such code should not be committed
* Write descriptive commit messages. Good commit messages are absolutely essential for developing a large project. Try to follow the [Gnome Commit Message Guidelines](https://wiki.gnome.org/Git/CommitMessages). Another note - commit messages should always be in the present tense
* If there are repository specific guidelines, be sure to follow them strictly. Make sure you read the contributing section [here](https://github.com/wncc/IITBapp)
* Never push to master, unless possibly you are the sole developer of a project. Always create branches for individual features and merge with master only after testing.
* Follow coding style guidelines. For all languages, Google provides good style guides. Once you get used to writing clean code, it will become your second nature :)
* If [linting](https://stackoverflow.com/questions/8503559/what-is-linting) is feasible, do it! This is *necessary* if you are working on the Angular app.
* Commit only the changes that are necessary. **DO NOT USE `git add -A`!**. Your commit diff should be as minimalistic as possible. Do not commit files that are machine specific. If in doubt, first check if a certain file is to be committed. Change `.gitignore` only if this file is never to be committed and is generated on all development machines.
* Do not rebase, except on your branch before a merge. Never rewrite history on master.
* If you're working on a non-trivial issue, ask to be assigned to it first, so that multiple people don't end up fixing the same issue.
* Communicate, read documentation and make ample use of StackOverflow :)