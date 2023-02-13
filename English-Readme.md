# AncapFramework

![Codacy Badge](https://img.shields.io/codacy/grade/85187fe25a954ba7b9331d1fe51deb25?style=flat-square) ![Sonar Tech Debt](https://img.shields.io/sonar/tech_debt/ancap-dev_AncapFramework?server=https%3A%2F%2Fsonarcloud.io&style=flat-square) ![Lines of code](https://img.shields.io/tokei/lines/github/ancap-dev/AncapFramework?style=flat-square)

Intelligently designed framework for Minecraft development.

# Overview

The framework solves most of the routine tasks that arise when creating a plugin for Bukkit - with a special focus on high-load, feature-rich, multi-language plugins with lots of code and logic.

# Plugin
![Release](https://jitpack.io/v/ancap-dev/AncapFramework.svg?style=flat-square)

AncapFramework is a modular project by design, and in order to work with it, you have to plug each module separately, collecting dozens of dependencies in a large project. But the repository where AncapFramework is hosted has a different opinion on this, and has bundled everything together (even with internal logic, bastards!), so everything can be plugged at once by the following code in Maven:

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.ancap-dev</groupId>
    <artifactId>AncapFramework</artifactId>
    <version>see above</version>.
    <scope>provided</scope
</dependency>
```

# Wiki

All information about the framework can be found on [wiki] (https://github.com/ancap-dev/AncapFramework/wiki).
