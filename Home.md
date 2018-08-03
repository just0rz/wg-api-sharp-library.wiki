# WG API Sharp library #

## Description ##
**[WG API Sharp](WGAPISharp)** is a library which should help people using .Net/C# to interact with WarGaming [API](https://developers.wargaming.net/).  
For the moment the main target is to cover all methods exposed related to World of Tanks, but in the future(when I'm fully happy with it) I will extend it to support the rest too.

## News ##
### 4<sup>th</sup> August 2018 ###
  * Two years later...
  * API changed a lot - I need to rewrite a lot of things to cover the changes - if only I didn't slack on this 
  * Started migrating to NUnit for unit tests.
  * Since they removed "demo" application ID we can't use that anymore for unit tests - we shouldn't do that anyway - so I will create mocks which will no longer do REAL calls, but return expected jsons so we can keep the code integrity when I will refactor and also have the expected results of the new API changes. The downside is that the tests will no longer tell us when the API changes. :(
  * I changed WGRequest and WGApplication classes we can now inject a mocked WGRequest see above why.

## Project status ##
![Build status](http://just.go.ro:9550/buildStatus/icon?job=WG%20API%20Sharp%20Library)
<font color='orange'><b>Beta launched</b></font>

## To Do ##

  * Immediate things:
    1. Redo all unit tests. Rewrite a lot :(
    1. Update the library to cover all changes made to the API during this year

  * Near future:
    1. See how to expose returning fields from the API
      * At the moment you can only specify a string list of fields you want to receive and by default the user gets all available fields
    1. Add more sample projects scenarios
      * Basic (for the moment 1 basic should be enough to help anyone)

  * Long term:
    1. Start creating the technical documentation of how things were implemented/done
      * At the moment there are only some comments in the code, but there should also be something else available (probably use github's wiki)

## 3<sup>rd</sup> party ##
The tools used to develop the library:
  * Visual Studio 2017 Community
  * [Git](http://git-scm.com/)
  * [Github Desktop](https://desktop.github.com/)
  * [Json.NET](http://james.newtonking.com/json)
  * [NUnit](http://nunit.org/)
  * [Moq](https://github.com/Moq/moq4)

## Disclaimer ##
I am in no way affiliated with [WarGaming](WarGaming) company. I have only created a wrapper for the original [API](https://developers.wargaming.net/).