### - How do I import a SciJava gradle project (i.e.scenery) into IntelliJ? Do I need plugins / specific settings?

No, you don't need any plugin or specific setting

![gif](https://github.com/elect86/mary/blob/master/gif/clone.gif)

### - Which JDK do I chose for scenery / sciview?

Whatever you want

### How do I run tests for my SciJava gradle project locally?

![gif](https://github.com/elect86/mary/blob/master/gif/test.gif)

### How do I update the pom-scijava version in a SciJava gradle project?

This is not yet possible, it's a work in progress

### How do I make a maven project (i.e. sciview) use my local gradle project (i.e. scenery) instead of the one defined in the pom.xml file?

I guess it's not possible, you could use `mavenLocal` though

### How do I add sciview to the same project scenery is in? (File > New > Module from existing sources..)
### How do I make a gradle project use another local gradle project (i.e. once scenery is ported to gradle) instead of the one specified in the gradle dependencies?

You don't, scenery is a sciview dependency, so ideally you'd like to add scenery in the same window as sciview in order to modify it and see the changes apply downstream immediately, without any publication in between

![gif](https://github.com/elect86/mary/blob/master/gif/sciview+scenery.gif)