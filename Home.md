
# Atos Vote: Mobility – Kick off for Developers
***
## 1.- Team Members 🚀
![Captura](https://user-images.githubusercontent.com/59202258/104311040-f418d480-54d4-11eb-9911-7e7fdadd4110.PNG)

##
## 2.- Tools 🛠️
> Trello: We use the Trello boards to report time
* Android: [NAM Android Development | Trello](https://trello.com/b/jEPo0r6k/nam-android-development) 

* iOS: [NAM IOS Development | Trello](https://trello.com/b/hyJxhZjr/nam-ios-development)  

> Planner: We use the Planner boards to share tasks with other teams
* Atos: [Atos Vote - Vote Backlog - Planner (office.com)](https://tasks.office.com/atos365.onmicrosoft.com/es-ES/Home/Planner#/plantaskboard?groupId=359a0d9f-6cd6-43b7-8bba-5d0f79e5ae53&planId=1h_HfnrrNEKDeJExwFmZUpYAHsly)

> Android development:
* Java, Android Studio v4.2.0, gradle 6.0
* [Web for online compilation](https://www.tutorialspoint.com/compile_java_online.php)
> iOS development:
* Swift 5.0, Xcode 12.3
* [Web for online compilation 1](https://www.tutorialspoint.com/compile_swift_online.php)
* [Web for online compilation 2](http://online.swiftplayground.run/)

##
## 3.- GITHUB 📄
> Proyecto GITHUB:
* [ATOS_ONE_Vote_Android](https://github.gsissc.myatos.net/US-NYC-NAO-ATOSONE/ATOS_ONE_Vote_Android.git)
* [ATOS_ONE_Vote_iOS](https://github.gsissc.myatos.net/US-NYC-NAO-ATOSONE/ATOS_ONE_Vote_IOS.git)
> Branches:
* master 🡪 Master branch. Do not use this Branch.
* develop 🡪 Development branch
> Create new branches:
Only from develop brach
* New feature: feature/user_descriptive_name
* Bugfix: bugfix/user_descriptive_name
* Investigation: experimental/user_descriptive_name
> Create a new tag on every new production reléase with the followin format:
* v{VersionName}-${versionCode}-{yyymmdd} 🡪 Example: v1.0.1-2-20201223

##
## 4.- Methodology ✒️
1. The Project Methodology is SAFE (an Agile methodology)
     * Use the Planner to know and share the tasks with the rest of the team

2. Use Trello to report the time for every task

3. Atos developers must report the time in the project:
     * SP.721383.010 SP721383000_OneSource


4. Planner 🡪 Main board
   *   Allow us to know the tasks in the current sprint
   *   The tasks could be in the following columns/states:
       *   Backlog 🡪 The pool of tasks to do but not planified
       *   Design 🡪 To do tasks by design team. 
       *   Sprint 🡪 To do tasks by developers. 
       *   Testing 🡪 To do tasks by testers.
       *   Done 🡪 Tasks successfully tested

### 4.1.- Methodology for developers

Developers can find the tasks in the following state:

1. Backlog, Design, Testing or Done 🡪 Tasks in those columns are ignored
2. In the sprint solumn:
    * Unassigned 🡪 Task assigned to nobody. If posible developers should pick the first in that status
    * Task assigned to others 🡪 Ignore
    * In progress 🡪 Task assigned to  the developer
    * Completed 🡪 Developer is done with the task. The task must be move to te Testing column


### 4.2.- Methodology for Testers
Testers can find the tasks in the following state:
1. Backlog, Design, Sprint or Done 🡪 Tasks in those columns are ignored
2. In the Testing solumn:
    * Unassigned 🡪 Task assigned to nobody. If posible testers should pick the first in that status
    * Task assigned to others 🡪 Ignore
    * In progress 🡪 Task assigned to  the developer
    * Completed with error 🡪 Tester is done with the task. The task must be move to the Sprint columna
        * Evidence an a explantation of the error must be added as a comment
    * Completed without error 🡪 Tester is done with the task. The task must be move to te Complete columna
        * Evidence an a explanation of the success must be added as a comment


### 4.3.- Methodology: Definition of Done
* The Definition of Done sets when a task has finished
* Every team member should fit her/his tasks with that definition

![Captura2](https://user-images.githubusercontent.com/59202258/104310426-faf31780-54d3-11eb-98a7-362df6fda6b2.PNG)

##
## 5.- Code Quality for developers
1. Before start, read the Developers guide document
    * Android developers: read the Android/Java section
    * iOS developers: read the iOS/Swift section
1. As a quick reminder:
    * Review the Utils and Constants classes 🡪 usually they have some useful code
    * Write down what you want to do before coding
        * Describe the process step by step 🡪 So you can identify key clases, methods…
        * Document the code, specially all the public/protected methods
    * Use the camelcase nomenclatura standard
    * As a general rule, avoid write methods with more tan 20 lines
        * Only in a few cases write methods with up to 40 lines
    * Zero warnings in the new code
        * In Android never set Context in a static property
        * In iOs set external elements as optional
        * Both Android Studio and Xcode suggest solutions for the common warnings
        * Justify in a comment any warning you left in the code
    * Use private Access by default
    * Define test units if possible

## Installation

`git clone https://github.gsissc.myatos.net/US-NYC-NAO-ATOSONE/ATOS_ONE_Vote_IOS.git`

`cd /ATOS_ONE_Vote_IOS.git`

`pod install`

Open with Xcode ./atosonetemplate.xcworkspace


