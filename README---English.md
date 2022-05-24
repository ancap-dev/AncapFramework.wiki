# AncapFramework

![Codacy Badge](https://img.shields.io/codacy/grade/85187fe25a954ba7b9331d1fe51deb25?style=flat-square) ![Code Climate maintainability](https://img.shields.io/codeclimate/maintainability-percentage/PukPukov/afrmwrk-repo-for-codeclimate?style=flat-square) ![Sonar Tech Debt](https://img.shields.io/sonar/tech_debt/ancap-dev_AncapFramework?server=https%3A%2F%2Fsonarcloud.io&style=flat-square) ![Lines of code](https://img.shields.io/tokei/lines/github/ancap-dev/AncapFramework?style=flat-square)

Framework for development on Bukkit with delightfully clean OOP code.


# Overview

The framework solves most of the routine tasks that arise when creating a plugin for Bukkit - with a special emphasis on highloaded, multifunctional, multilingual plugins with a lot of code and logic, and also forces the developer to write code cleanly and not use bad practices.

## Module AncapMisc
This module includes a set of different objects. The module is not documented, since, basically, the code is understandable without documentation.
### Placeholder
The most interesting part of AncapMisc. A set of utilities for working with placeholders. It is actively used in ConfigurationAPI.
### Balance
A set of utilities for working with economic. Includes Balance, Wallet, Currency and their builders with factories.

## Module AncapPluginAPI
The main module of the framework.
### ConfigurationAPI
API for working with plugin configuration files. It supports multilingual configurations, internal placeholders, and also has many other small convenient features. Sample configuration file:
![image](https://github.com/ancap-dev/AncapFramework/blob/main/META-INF/config_3.png)
### EventAPI
Null-safe wrappers for Bukkit events. No more NullPointerException, instanceof and ((Player) projectile). As a bonus - AncapHeartbeat and three timers.

### CommandAPI
Tired of the clumsy Bukkit CommandExecutor? Try AncapCommandExecutor with OnCommand split into onPlayerCommand and onConsoleCommand with built-in AncapCommandValidatingAPI support!

The command executor of /mygodcommand has 5000 lines of code, and 90% of this code is repetition? Try an OOP solution for processing commands - the AncapSubCommandAPI and AncapCommandValidatingAPI (currently in development).

### PacketAPI
How much can you suffer coming up with procedural bicycles to send messages and sounds to players? No more static and util classes, just full-fledged Message, Sound, ActionBar, Title and even BossBar objects along with convenient builders.

### AncapPluginAPI (by itself)
The easiest way to integrate your plugin with ConfigurationAPI and make a main class 50 lines of code long instead of 1000. And as a nice additional feature - a reminder of the need to connect bstats immediately after creating even the smallest plugin.

## AncapPlugin
Runtime-part of AncapFramework. It is installed directly on the server as a plugin, you do not need to use it as a library when developing plugins (but you need to specify it as a dependency in plugin.yml so that Bukkit loads everything correctly). 

Throws events, and also provides a common multilingual config for other plugins. The AncapPlugin implementation in the form of AncapLibrary also supports the execution of the framework's auto-test via /run-framework-test.
# Connection
## Maven
### Repository

     <repository>  
	     <id>AncapFramework-mvn-repo</id>  
	     <url>https://raw.github.com/ancap-dev/AncapFramework/mvn-repo/</url>  
	     <snapshots> 
		     <enabled>true</enabled>  
		     <updatePolicy>always</updatePolicy>  
	     </snapshots>
	 </repository>

### Dependency

     <dependency>  
	     <groupId>ru.ancap</groupId>  
	     <artifactId>AncapPluginAPI</artifactId>  
	     <version>LATEST</version>  
	     <scope>provided</scope>  
	 </dependency>