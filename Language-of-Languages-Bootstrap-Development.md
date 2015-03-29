This is the LoLs Bootstrap Development stream. Here the basic core of LoLs is being developed.
The workbench's central data structure is a Language Element Tree (LET) structure. A LET is a kind of Abstract Syntax Tree (AST). Each node of a LET is a Language Element (LE). An LE holds the concept and associated attributes along with any subtree children.

### Current Work
***

* Implement story [[LoLs Bootstrap Federated Login|LoLs Bootstrap Federated Login Story]]
* Create "Getting Started" as loadable project with User Documentation.
* Implement LET framework with Concept, Definition, Context, Pattern Parser, Pattern Generator.
* Support Views and Languages with LET framework.

### Completed
***

* Ask user whether to abandon project changes before leaving project: closing browser window, signing out, opening a different project. (ap 2014)
* Create some initial Unit tests with yahoo jasmine (jrd)
* Implement story [[LoLs Bootstrap Refresh View|LoLs Bootstrap Refresh View Story]] (jrd)
* Implement story [[LoLs Bootstrap Add View to Project|LoLs Bootstrap Add View to Project Story]] (jrd)
* Implement story [[LoLs Bootstrap Remove View from Project|LoLs Bootstrap Remove View from Project Story]] (jrd)
* Implement story [[LoLs Bootstrap Changing the Language in a View Story|LoLs Bootstrap Changing the Language in a View Story]] (jrd)
* Implement story [[LoLs Bootstrap Add or Remove Language|LoLs Bootstrap Add or Remove Language Story]] (jrd)
* Implement story [[LoLs Bootstrap Open and Save Projects Story|LoLs Bootstrap Open and Save Projects Story]] (jrd)
* Set/Change view attributes: edit/read-only, line numbers, frame height etc. (jrd)
* Collect licenses and write contribution history. (jrd 1/31/14)
* Support LET generation: `A = 'aa':a 'bb':b -> Le(`concept,a,b)` where a,b are the first and second children. (jrd 12/23/13)
* Add tooltips for "expand" `+` and "collapse" `-` to view buttons. (jrd 12/23/13)
* Add tooltips to project and view title line buttons (jrd 12/23/13)
* Add tooltip to +Language button (jrd 12/23/13)