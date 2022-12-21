# Features and Bugs

First of all you need to choose the issue you are going to work on. There is [PDD](https://www.yegor256.com/2017/04/05/pdd-in-action.html) approach used on the project that's why it's important to detect the proper work item to start working on:

- Go to Issues Tab and filter the issues which marked with **Feature** or **Bug** Labels. This is 0 level puzzles that contain initial description. These labels are used to highlight the root task of the feature because Github can not visually display tasks and subtasks.
- Choose any **Feature** or **Bug** and open the details. Each puzzle has description that can be opened by clicking on the link inside puzzle details. It will open the code with the description in it (Marked as TODO tag). The idea is to bring the puzzle as close as possible to the place which the code should be written into.
- The goal is to find a leaf puzzle. The "Leaf Puzzle" it's a puzzle which has no sub-tasks. If the feature has sub-tasks it will be referenced in the comments of the feature's details. 
- Once you found a leaf puzzle you can read the information about the feature going from the top to the puzzle's description you going to start working on. Ideally all the related TODO sections should be read.

# Roles

There are a couple of roles used on the project. Each role assumes some level of context for developer to be able to solve the puzzle. Once you are newcomer on the project it's better to start with Dev tasks because ideally it should be technical problem to solve with minimum project context.

* Architect (full context)
* Lead (tech vision, partial context)
* Developer (minimum context)