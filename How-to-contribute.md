# Features and Bugs

First of all you need to choose the issue you are going to work on. There is [PDD](https://www.yegor256.com/2017/04/05/pdd-in-action.html) approach used on the project that's why it's important to detect the proper work item to start working on:

- Go to Issues Tab and filter the issues which marked with **Feature** or **Bug** Labels. This is 0 level puzzles that contain initial description. These labels are used to highlight the root task of the feature because Github can not visually display tasks and subtasks.
    <img width="1229" alt="Screenshot 2022-12-22 at 09 47 55" src="https://user-images.githubusercontent.com/46710314/209074229-d9b0ad5f-c46c-496b-a618-e52027aa06f0.png">
- Choose any **Feature** or **Bug** and open the details. Each puzzle has description that can be opened by clicking on the link inside puzzle details. It will open the code with TODO section in it. The idea is to bring the puzzle as close as possible to the place which the code that should be written.
    <img width="921" alt="Screenshot 2022-12-22 at 09 49 18" src="https://user-images.githubusercontent.com/46710314/209074431-1ff5c7c8-dca5-4cc2-beef-91d8b0cb2740.png">
- The goal is to find a leaf puzzle. The "Leaf Puzzle" it's a puzzle which has no sub-tasks. If some feature has sub-tasks it will be referenced in the comments of the feature's details.   
    <img width="866" alt="Screenshot 2022-12-22 at 09 51 25" src="https://user-images.githubusercontent.com/46710314/209074777-5327bddb-fd07-45bf-b41b-237532d912aa.png">
- Once you found a leaf puzzle you can read the information about the feature going from the top to the puzzle's description. Ideally all the related TODO sections should be read.
- It's important to be aware that each puzzle has strict time budget (TODO 60m means only 60 minutes should be spent). It's strongly recommended to get familiar with [PDD](https://www.yegor256.com/2017/04/05/pdd-in-action.html) approach first.


# Roles

There are a couple of roles used on the project. Each role assumes some level of context for developer to be able to solve the puzzle. Once you are newcomer on the project it's better to start with Dev tasks because ideally it should be technical problem to solve with minimum project context.

* Architect (full context)
* Lead (tech vision, partial context)
* Developer (minimum context)