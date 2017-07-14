## Automated Testing Tools

This is a guide for setting up and using Codeception and WP-Browser. Codeception is all-purpose testing framework for PHP. 

**Codeception**

Codeception tests are written in scenario driven manner and are very simple to write, read, and maintain. It can run acceptance, functional, unit tests, keeping all them inside one framework. As well, it is built on top of PHPUnit and is able to execute its tests.

**Wp-Browser**

WP-browser is a package built for using Codeception with WordPress. It uses a specific set of extensions to ease WordPress testing. This includes WordPress defined functions, constants, classes and methods in any test. See the [modules](https://github.com/lucatume/wp-browser#modules) for more specific information. 

### REQUIREMENTS

* Composer (1.4.2)
* Wp-Browser (1.21)
* Codeception (2.3.4)


**note:** Wp-Browser will install the latest Codeception.

### Installation

* Install Composer

Composer is a tool for dependency management in PHP. _See the [chap-press wiki](https://github.com/chapmanu/chap-press/wiki) for more information on Composer._

```
brew update
brew install composer
composer --version
```

* Install Codeception for Wordpress 

Once composer is installed, the WPBrowser package can be installed. This will install Codeception for you. 

```
composer require lucatume/wp-browser --dev
```



### Resources ###

* [Composer](https://getcomposer.org/)
* [Codeception](http://codeception.com/)
* [Codeception for Wordpress](http://codeception.com/for/wordpress)
* [Wp-browser](https://github.com/lucatume/wp-browser)










