# AncapFramework

![Codacy Badge](https://img.shields.io/codacy/grade/85187fe25a954ba7b9331d1fe51deb25?style=flat-square) ![Sonar Tech Debt](https://img.shields.io/sonar/tech_debt/ancap-dev_AncapFramework?server=https%3A%2F%2Fsonarcloud.io&style=flat-square) ![Lines of code](https://img.shields.io/tokei/lines/github/ancap-dev/AncapFramework?style=flat-square)

Intelligently designed framework for Minecraft development.

# Overview

The framework solves most of the routine tasks that arise when creating a plugin for Bukkit - with a special focus on high-load, feature-rich, multi-language plugins with lots of code and logic.

# Plugin
![Release](https://jitpack.io/v/ancap-dev/AncapFramework.svg?style=flat-square)

Add everything at once:

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.ancap-dev</groupId>
    <artifactId>AncapFramework</artifactId>
    <version>смотри выше</version>
    <scope>provided</scope>
</dependency>
```

Modularly:

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.ancap-dev.AncapFramework</groupId>
    <artifactId>AncapPluginAPI</artifactId>
    <version>смотри выше</version>
    <scope>provided</scope>
</dependency>
```

I recommend to use the modules, AncapFramework by the idea is the modular project.

# Wiki

All information about the framework can be found on [wiki](https://github.com/ancap-dev/AncapFramework/wiki).
