# WG API Sharp library #

## Description ##
**[WG API Sharp](WGAPISharp)** is a library which should help people using .Net/C# to interact with WarGaming [API](http://wargaming.net/developers/).  
For the moment the main target is to cover all methods exposed related to World of Tanks, but in the future(when I'm fully happy with it) I will extend it to support the rest too.

## News ##
### 20<sup>th</sup> March 2015 ###
  * I started having some free time. This means I resume most of my personal projects for the open source community. WGAPISharp will have top priority because there are plenty of people that probably expect this so bare with me. :)
  * As you can see I moved to github due to Google Code shutting down process

## Last implementations ##
  * Updated methods for Account, Player's Vehicles and Encyclopedia
  * Reached about 70% code coverage with unit tests - aiming for 80-90%
    1. The "unit" tests are actually calling the API directly that's why I labeled them as integration because they actually validating the calls and response of the API.
    1. Also each integration test implements BaseTestClass which on TestSetup(before running a test) has a sleep time of 1 second in order to avoid flooding WG's servers.
    1. Also the BaseTestClass creates an instance of the WGApplication using the default settings and application id = "demo"
    1. There are also a few static data which are used to call the API and have expected results. These should be changed to reflect your needs.

## Project status ##

<font color='orange'><b>Beta launched</b></font>

For the moment I have released a beta version. I have covered most of the API exposed methods. I feel that future changes should not shake the entities too much.

## To Do ##

  * Immediate things:
    1. Update the library to cover all changes made to the API during this year
    1. Add unit tests to cover at least 80% of the code

  * Near future:
    1. See how to expose returning fields from the API
      * At the moment you can only specify a string list of fields you want to receive and by default the user gets all available fields
    1. Add more sample projects scenarios
      * Basic (for the moment 1 basic should be enough to help anyone)
      * Advanced (awaiting suggestions in the comments/mail area)
      * Complex (awaiting suggestions in the comments/mail area)
    1. Fill the [development suggestion area](https://github.com/just0rz/wg-api-sharp-library/wiki#development-suggestions)

  * Long term:
    1. Start creating the technical documentation of how things were implemented/done
      * At the moment there are only some comments in the code, but there should also be something else available (probably use github's wiki)

## Development suggestions ##
To be filled with valuable data - whenever I'll have valuable data :)

## 3<sup>rd</sup> party ##
The tools used to develop the library:
  * Visual Studio 2012(home)
  * [Git](http://git-scm.com/)
  * [Git Extensions](http://sourceforge.net/projects/gitextensions/)
  * [KDiff3](http://kdiff3.sourceforge.net/)
  * [Json.NET](http://james.newtonking.com/json)
  * [Tortoise SVN](http://tortoisesvn.net/) - <strong>NO LONGER</strong> since moved to github

## Disclaimer ##
I am in no way affiliated with [WarGaming](WarGaming) company. This library can be considered a wrapper over the original [API](http://wargaming.net/developers/). I have only tried to make it easier for people to access it.