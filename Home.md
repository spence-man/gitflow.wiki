## Automated Testing Tools

This is a guide for setting up and using Codeception and WP-Browser. Codeception is an all-purpose testing framework for PHP. 

**Codeception**

Codeception tests are written in the scenario driven manner and are very simple to write, read, and maintain. It can run acceptance, functional, unit tests, keeping all them inside one framework. As well, it is built on top of PHPUnit and is able to execute its tests.

**Wp-Browser**

WP-browser is a package built for using Codeception with WordPress. It uses a specific set of extensions to ease WordPress testing. This includes WordPress defined functions, constants, classes and methods in any test. See the [modules](https://github.com/lucatume/wp-browser#modules) for more specific information. 

### Requirements

* Composer (1.4.2)
* Wp-Browser (1.21)
* Codeception (2.3.4)


**note:** Wp-Browser will install the latest Codeception.

### Installation

* Install Composer

```
brew update
brew install composer
composer --version
```

* Install Codeception for Wordpress 

Once Composer is installed, the WPBrowser package can be installed. This will install Codeception for you. 

The composer.json file contains the WPBrowser source dependency. Simply use composer:

```
composer install
```

This package will generate the `vendor` folder with numerous packages and dependencies Codeception and WPBrowser uses. 


Normally, an interactive setup would be initiated at this point. For ease of use, this process has already been initiated and configured. A test scaffolding is already included in this repository:

```
|-- tests
    |-- _data
    |-- _output
    |-- _support
    |-- acceptance
    |-- functional
    |-- unit
    |-- wpunit
    `-- acceptance.suite.yml
    `-- functional.suite.yml
    `-- unit.suite.yml
    `-- wpunit.suite.yml  
```


This directory contains the main folders you will work with. These are the `unit`, `wpunit`, `functional` and `acceptance` folders. These are known as your test suites. Each suite contains a  configuration file ( `[testType].suite.yml` ) that already contains the necessary information such as MySQL database, localhost, and WordPress Path.

### Testing Suites ###

**Acceptance Tests** - Reproduces user's actions in a scenario in clear and direct syntax.

example:
```
$I->amOnPage('/login');
$I->click('LOGIN');
$I->see('Welcome, !');
```

**Functional Tests** - Handles end-to-end interactions with Wordpress based modules (WordPress & WPDb).

**Unit Tests** - Codeception uses PHPUnit as a backend for running its tests. Thus, any PHPUnit test can be added to a Codeception test suite and then executed.

**WPUnit Tests** - Wordpress Unit tests are integration tests that check how components work inside WordPress.  WPLoader is a module that  loads, installs and configures a fresh WordPress installation before each test method runs. This has been enabled and configured inside `wpunit.suite.yml` file.

### Usage ###

A sample of each unit test has been included to demonstrate how Codeception for WordPress runs.

Codeception is executed as:
`./vendor/bin/codecept`

For brevity, you can create an alias that refers to that path:

` alias codecept=./vendor/bin/codecept`

Then follow with the command you want:

`codecept run`


**Run All Tests**
`codecept run`

**Run a Specific Test**
`codecept run Acceptance`

**Do a Dry Run of a Specific Test**
`codecept run dry-run acceptance`

**The generate command can create many types of tests/configurations**

`codecept generate:cept functional "PostInsertion"`
`codecept generate:cest acceptance "UserTest"`

**Print a step-by-step execution**
`codecept run --steps`

**Print steps and debug information**
`codecept run --debug`

**Prints a stylized html report**
`codecept run --html`

**General help**
`codecept run --h`

See (http://codeception.com/docs/reference/Commands)[Commands] or (http://codeception.com/for/wordpress)[WordPress for Codeception]for more Info


##Database Dump##
A database dump for MySQL should be created in order for the development/source WordPress database to be reloaded after all tests have been done.  This way it can cleanup the database between tests by loading the database dump. This will automatically be done by the WPDb module and it is configured to do so. 

The directory for the dump is: `tests/_data/dump.sql`.

To create a new database dump:

`mysqldump -u [uname] -p[password] db_name > db_backup.sql`

note: there is no space between -p & password.


### Resources ###


Composer is a tool for dependency management in PHP. _See the [chap-press wiki](https://github.com/chapmanu/chap-press/wiki) for more information on Composer._
* [Composer](https://getcomposer.org/)

* [Codeception](http://codeception.com/)
* [Codeception for Wordpress](http://codeception.com/for/wordpress)
* [Wp-browser](https://github.com/lucatume/wp-browser)