## Automated Testing Tools

This is a guide for setting up and using Codeception and WP-Browser. Codeception is all-purpose testing framework for PHP. Codeception tests are written in scenario driven manner and are very simple to write, read, and maintain. Codeception can run acceptance, functional, unit tests, keeping all them inside one framework. As well, Codeception is built on top of PHPUnit and is able to execute its tests.

WP-browser is package built for using Codeception with WordPress. It uses a specific set of extensions including installing the latest Codeception. This package will add more than one module to Codeception to ease WordPress testing. This includes WordPress defined functions, constants, classes and methods in any test. 

### REQUIREMENTS

* Composer 1.4.2 or >
* Wp-Browser 
* Codeception 2.3.4 or >

_note - Wp-Browser will install the latest Codeception._

**Install Composer**

```
brew update
brew install composer
composer --version
```

**Installing Codeception for Wordpress**

Once composer is installed, the WPBrowser package can be installed. This will install Codeception for you.

```
composer require lucatume/wp-browser --dev
```

**Reference Notes**

Composer is a tool for dependency management in PHP. It allows you to declare the libraries your project depends on and it will manage (install/update) them for you. It is Similar to Node's npm & Ruby's bundler. 

Composer deals with "packages" or libraries, but it manages them on a per-project basis, installing them in a directory (e.g. vendor) inside your project.To start using Composer in your project, all you need is a composer.json file. This file will hold all the packages you intend to use. Typically these would be installed for your project folder and the command: composer install will install these packages.


**Resources**

[Composer](https://getcomposer.org/)
[Codeception](http://codeception.com/)
[Codeception for Wordpress](http://codeception.com/for/wordpress)
[Wp-browser](https://github.com/lucatume/wp-browser)










