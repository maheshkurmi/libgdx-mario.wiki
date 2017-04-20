To deploy super mario on other platform 

* clone/download lingdx-mario repo to your pc

* make sure you have eclipse [ready](https://github.com/libgdx/libgdx/wiki/Setting-up-your-Development-Environment-(Eclipse,-Intellij-IDEA,-NetBeans)#setting-up-eclipse) for this.

* Create new [Gradle Libgdx project](https://github.com/libgdx/libgdx/wiki/Project-Setup-Gradle)

* Import projects so created in eclipse as gradle projects

* Copy 'assets-mario' folder from  downloaded repo inside assets folder of android project

* Copy all classes from _libgdx-mario-src_ to  _src_ folder of core project(imported in previous step)

* Change all launcher classes to load MarioGame class