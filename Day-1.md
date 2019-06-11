#### <a name="week1Monday">Week 1, Monday</a> 

### Standup
The 2 week project was kick-started with a stand-up in which the following goals were decided:

Timetable:

| Time          | Designation   | 
| :-----------: | :------------:| 
| 9:30          | Standup       | 
| 12:20         | Standup       | 
| 12:30 - 14:00 | Lunch break   |   
| 14:00         | Standup       |    
| 16:45         | Retrospective | 

* Setup a github repository and create a template for the Wiki and README
* Learn Swift basics 
* Investigate testing, CI/CD and linting tools for Swift
* Features off our app
* MVP

### MVP
For our first MVP which should be ready for Wednesday afternoon we decided to have a handheld mode and be able to see one star on the screen.
This will set a good base to build on top the rest of the features.

### Features
The features be would like our app to have are the following:

   * Headset enable AR app.
   * Display name of star when centered in AR view
   * Display "look up" instructions

### Tools
We decided to use Quick and Nimble as test frameworks. Looks like we will need to use a dependency manager to use Nimble with Quick. Carthage seems to be the most popular option for dependency managers.

We will use SwiftLint as linter.
