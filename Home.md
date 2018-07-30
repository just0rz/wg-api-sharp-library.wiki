# WG API Sharp library #

## Description ##
**[WG API Sharp](WGAPISharp)** is a library which should help people using .Net/C# to interact with WarGaming [API](http://wargaming.net/developers/).  
For the moment the main target is to cover all methods exposed related to World of Tanks, but in the future(when I'm fully happy with it) I will extend it to support the rest too.

## News ##
### 24<sup>th</sup> August 2016 ###
  * I have started a new branch which will fix existing methods exposed by the API and will add the new ones.
  * As soon as the new branch is ready I will release a new official version

### 20<sup>th</sup> March 2015 ###
  * I started having some free time. This means I resume most of my personal projects for the open source community. WGAPISharp will have top priority because there are plenty of people that probably expect this so bare with me. :)
  * As you can see I moved to github due to Google Code shutting down process

## Last implementations ##
  * I have removed **WGRawResponse** and replaced it with **WGResponse<object>** it was redundant anyway
  * I have added **PlayerRatings** methods (not published, but they will soon be available with the new branch)

## Project status ##
![Build status](http://just.go.ro:9550/buildStatus/icon?job=WG%20API%20Sharp%20Library)
<font color='orange'><b>Beta launched</b></font>

For the moment I have released a beta version. I have covered most of the API exposed methods. <del>I feel that future changes should not shake the entities too much.</del>

## To Do ##

  * Immediate things:
    1. Update the library to cover all changes made to the API during this year

  * Near future:
    1. See how to expose returning fields from the API
      * At the moment you can only specify a string list of fields you want to receive and by default the user gets all available fields
    1. Add more sample projects scenarios
      * Basic (for the moment 1 basic should be enough to help anyone)
      * <del>Advanced (awaiting suggestions in the comments/mail area)</del>
      * <del>Complex (awaiting suggestions in the comments/mail area)</del>
    1. <del>Fill the [development suggestion area](https://github.com/just0rz/wg-api-sharp-library/wiki#development-suggestions)</del>

  * Long term:
    1. Start creating the technical documentation of how things were implemented/done
      * At the moment there are only some comments in the code, but there should also be something else available (probably use github's wiki)

## 3<sup>rd</sup> party ##
The tools used to develop the library:
  * Visual Studio 2015
  * [Git](http://git-scm.com/)
  * [Github Desktop](https://desktop.github.com/)
  * [Json.NET](http://james.newtonking.com/json)
  * <del>[Git Extensions](http://sourceforge.net/projects/gitextensions/)</del>
  * <del>[KDiff3](http://kdiff3.sourceforge.net/)</del>
  * <del>[Tortoise SVN](http://tortoisesvn.net/)</del>

## Disclaimer ##
I am in no way affiliated with [WarGaming](WarGaming) company. I have only created a wrapper for the original [API](http://wargaming.net/developers/).