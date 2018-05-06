Project requirements page (including report template): http://horstmann.com/sjsu/spring2018/cs152/project/index.html

Incomplete tasks (from project requirements page):
* Put all documentation in the Github/BitBucket Wiki
* There is a build script that builds the program.
* All code must build on my machine (and on every team member's machine).

3 things he's looking for in project:
* working project
* what's interesting about the programming language? if too many interesting features, have to pick a few most interesting features. if necessary, can tweak project to show features off.
* evidence of teamwork. show git repo.

Presentation:
* explain how to keep track of state in purely functional language/system
* complete local data storage
* get to and explain the interesting part of the language, including the background to understand it.
* put code snippets in the slides. make sure everything is in the cloud so we can run it on Professor Horstmann's machine.
* intro elm architecture (add the signals graph)
* FRP?
* SLOW (regular human speed) walkthrough of the functionality of the app

Week 4
======
Total hours this week: >13  
Total hours on project: > 30.37

**I stopped logging time because I kept making too many changes to spend time keeping track of them here. Check `git log` and the `recursive-tasks` branch.**

2018-05-04 7:44 AM - 10:50 AM (186min)
1. on Professor Horstmann's other elm student group (polling app), implement a feature where the chosen vote is un-checked after submitting the vote: https://github.com/MarkeyMarke/CS152ElmProject/pull/1

2018-05-03 7:51 PM - 8:00 PM (9min)
1. remove filter when changing pages
1. add filters to today page

2018-05-03 7:06 PM - 7:51 PM (45min)
1. ability to filter tasks

2018-05-03 3:10 PM - 5:51 PM (161min)
1. sort tasks in the view instead of in the model, so modified tasks get sorted instantly
1. turn task list into html table with inputs on left and task text on right
1. make app fit on the page (instead of running off to the right)
1. made a model that can be updated as app changes, without requiring user intervention (so users don't have to know how to manually modify their model whenever the code changes)
1. move main.js out of elm src directory
1. move slides to its own directory (and move jquery out of elm src directory)
1. move design files to their own directory
1. make elm-package.json a symbolic link to package.json so there's only one file to modify

2018-05-03 2:11 PM - 3:09 PM (58min)
1. add summed time-to-completion time on "today" page
1. update slides

2018-05-02 1:59 PM - 2:53 PM (54min)
1. added user settings tab, and one setting that makes it possible for tasks to hide from the tasks page when adding them to the today page

2018-05-01 5:08 PM - 6:07 PM (59min)
1. fix the bug in the state so that it goes to the correct page (instead of jumping to the today view after every click)
1. update build instructions on the README
1. update personal build script for easily updating https://mica5.github.io/clarify

2018-05-01 3:19 PM - 5:08 PM (109min)
1. fixed local browser store and made the project run-able again
1. updated model to support a state again, but now in the form of a string (which is json-friendly)
1. updated build file, index.html file (can no longer use super-easy elm-reactor for testing, now building is necessary to run it)

2018-04-30 8:37 AM - 8:46 AM (9min)
1. if there are no tasks for today, put a friendly message and a link to the task page

2018-04-30 8:28 AM - 8:37 AM (9min)
1. ability to show/hide debug/model information

2018-04-30 8:18 AM - 8:21 AM (3min)
1. always make the "add/remove task from today" button allow to toggle (instead of only allowing to add from non-today view and remove from today view). convenience so user can remove tasks from today even if they're looking at the list of all tasks

2018-04-30 8:16 AM - 8:18 AM (2min)
1. added ability to remove tasks from today

2018-04-30 7:57 AM - 8:15 AM (18min)
1. added ability to add tasks to today

2018-04-30 7:18 AM - 7:56 AM (38min)
1. ability to create new tasks with description and estimated minutes set
1. improved handling of new tasks by making newTaskRegister a whole task on the top-level model instead of individual messy fields inside of the top-level model

2018-04-30 7:04 AM - 7:18 AM (13min)
1. successfully implement ability to update tasks' estimated minutes

Week 3
======
Total hours this week: 4.67  
Total hours on project: 17.37

2018-04-27 2:48 PM - 6:06 PM (198min)
1. add comments to make code more readable
1. added estimated minutes to Task model
1. attempt to make model update estimated minutes...
1. read code in https://github.com/tastejs/todomvc/blob/gh-pages/examples/elm/Todo.elm regarding how to handle signals/messages of sub-pieces

2018-04-27 2:19 PM - 2:48 PM (29min)
1. implement ability to select a life goal for a task (although it can't be saved to the task yet)
1. add some default life goals to make it easier to debug
1. improve code readability

2018-04-26 8:31 PM - 9:24 PM (53min)
1. made design closer to design we made
1. implemented basic "tasks" page
1. ability to add tasks
1. ability to add and delete life goals
1. highlight the current tab by making the text red
1. show the state on the page so it's easier to debug

Week 2
======
Total hours this week: 10.5  
Total hours on project: 12.7

Current progress on elm introduction: https://guide.elm-lang.org/architecture/user_input/buttons.html

2018-04-22 9:58 AM - 10:26 AM (28min)
1. started making slides for April 30th presentation
1. added ability for url to reference specific page, and open that slide when reloading the page
1. add introductory slide
1. add slide with code regarding how to add and handle form submissions (syntax highlighting using https://github.com/google/code-prettify)

2018-04-22 9:24 AM - 9:51 AM (27min)
1. created my own version of html slides using html/jquery. references:
* http://api.jquery.com/jquery.each/
* https://www.w3schools.com/jsref/tryit.asp?filename=tryjsref_event_key_keycode2
* https://www.w3schools.com/jsref/tryit.asp?filename=tryjsref_onkeydown_onkeyup
* https://learn.jquery.com/using-jquery-core/document-ready/

2018-04-22 7:17 AM - 9:16 AM (119min)
1. implemented alternate version of Clarify
1. created today view and life goal view; for reference on how to submit a form, used https://stackoverflow.com/questions/36387409/how-to-submit-a-form-in-elm ; for reference on how to add input text areas, used http://elm-lang.org/examples/field
1. added ability to create and delete life goals

2018-04-21 7:31 PM - 7:47 PM (16min)
1. figured out how to host the app on my github at https://mica5.github.io/Clarify.html

2018-04-21 6:51 PM - 7:31 PM (40min)
1. make buttons go to different views so @bronsinb can implement the views

2018-04-21 5:30 PM - 6:48 PM (78min)  
meet with teammates on computer voice+screen sharing:  
1. make design
1. divvy up initial responsibilities

2018-04-21 9:56 AM - 10:49 AM (53min)
1. search for website that I previously used that shows code in the left side and renders in the right side, and has code completion. unfortunately the site I was thinking of was for scala, not elm. http://scalafiddle.io/ but still awesome.

2018-04-21 8:32 AM - 9:54 AM (82min)
1. start developing the model - life goals, priorities, tasks, subtasks
1. make a model instance with default values for demonstrative purposes
1. create the default boring text-only view
1. create navigation links that don't go anywhere yet
1. update README with instructions on how to run the project

2018-04-20 8:05 PM - 8:18 PM (13min)
1. added Counter.elm from https://guide.elm-lang.org/architecture/user_input/buttons.html and commented it thoroughly so hopefully my teammates could get through learning the parts of the language more quickly

2018-04-20 6:32 PM - 8:03 PM (91min)
1. learn about elm types https://guide.elm-lang.org/types/type_aliases.html
1. learn how to build a simple elm page from scratch

2018-04-20 4:57 PM - 5:54 PM (57min)
1. trying to figure out how to do basic things with elm (bind key-press events with functions in a textbox)

2018-04-16 7:44 AM - 8:08 AM (24min)
1. grab incomplete project requirements
1. commit/push code
1. update report page

Week 1  
======  
Total hours this week: 2.2+  
Total hours on project:  2.2+

2018-04-15 5:10 PM - 6:21 PM
1. install core and html packages
1. set up project structure by recommendation of http://blog.jenkster.com/2016/04/how-i-structure-elm-apps.html
1. walk through introduction elm tutorial https://guide.elm-lang.org/core_language.html
1. create incomplete app based on the elm architecture posted at https://guide.elm-lang.org/architecture/

2018-04-13 7:18 AM - 7:58 AM
1. watch Elm FRP presentation video https://www.youtube.com/watch?v=Agu6jipKfYw

2018-04-11 6:55 PM - 6:59 PM
1. updated repository wiki with report pages  
1. installed Elm packages 
1. read code of TodoMVC implemented in Elm  

2018-04-06 ? - ? (20+ minutes)
1. build conceptual designs of Clarify app
