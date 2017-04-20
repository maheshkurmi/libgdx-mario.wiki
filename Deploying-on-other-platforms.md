To deploy super mario on other platform 

* clone/download lingdx-mario repo too your pc

* make sure you have eclipse [ready](https://github.com/libgdx/libgdx/wiki/Setting-up-your-Development-Environment-(Eclipse,-Intellij-IDEA,-NetBeans)#setting-up-eclipse) for this.

* Create new [Gradle Libgdx project](https://github.com/libgdx/libgdx/wiki/Project-Setup-Gradle)

* Copy 'assets-mario' folder from  downloaded repo inside assets folder of android project

* Change all launcher classes
**Android** <br>
`AndroidApplicationConfiguration config = new AndroidApplicationConfiguration();`
		`config.useAccelerometer = true;`
		`config.useCompass = true;`
		`MarioGame myProgram =  new MarioGame();`
		`initialize(myProgram, config);`
**HTML** <br>
      ` @Override`
        `public GwtApplicationConfiguration getConfig () {`
                `return new GwtApplicationConfiguration(640, 480);`
        `}`

        `@Override`
        `public ApplicationListener createApplicationListener () {`
                `return new MarioGame();`
        `}`
** IOS ** <br>
`@Override`
    `protected IOSApplication createApplication() {`
        `IOSApplicationConfiguration config = new IOSApplicationConfiguration();`
        `return new IOSApplication(new MarioGame(), config);`
    `}`