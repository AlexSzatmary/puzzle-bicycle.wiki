I am writing this article to describe how Puzzle Bicycle is positioned and some interesting things about how it is put together.

# Why did I build Puzzle Bicycle?

When I left academia, I wanted to do more with software development. As part of my day job, I make plug-ins for a finite element preprocessor. In my free time, I wanted to build and ship a desktop application with a graphical user interface, using Python and Qt/PySide6. I like solving logic puzzles in the same family as sudoku, variously called Nikoli-style, Japanese, culture independent, or World Puzzle Federation; Puzzle Bicycle currently supports [Akari](https://www.nikoli.co.jp/en/puzzles/akari/).

The process of setting puzzles seemed tedious to me. Setters enter a few clues, solve as much of the puzzle as they can, and keep adding clues until the puzzle is solvable. They might then remove some unneeded clues and solve again to check. It is essential that each puzzle is solvable and that the solution is unique; if a setter changes clues, it may take them a few minutes to confirm that the puzzle is still uniquely solvable. Setters have other players test solve their puzzles but can struggle to calibrate the difficulty. A setter might intend for a puzzle to have a clever break-in, but they may not realize that the puzzle has alternate and more obvious but less elegant break-ins.

[Good Sudoku](https://www.playgoodsudoku.com/) uses a catalog of techniques that allow puzzles to be graded and contextual hints to be offered but its puzzles are machine generated and it does not enable setting. [pzprRT](https://semiexp.net/pzprrt/index.html) by [semiexp](https://semiexp.net/index.html) integrates a solver and setting for logic puzzles; it uses an SMT solver that will show how much of the puzzle is solvable but does not use human strategies. I thought of making an application that has a logic solver that uses human strategies, which would streamline the setting process; puzzle players would also benefit from having a human-style solver that could automate easy moves and give hints that help them learn puzzle-solving methods.

## What was interesting about building Puzzle Bicycle?

The solver has an interesting architecture. It has a deque of events to process. For each event, methods are applied in series. If a method determines that a new mark should be made, that new mark is added to the event deque. Therefore, methods are only run based on new information where it is relevant. This architecture allows human-style logic, implemented in Python, to run fast enough for interactive use (full solves in <1 s for unusually large puzzles).

I plan to change the event queue to instead be a list of deques, with each deque corresponding to a different set of methods of increasing sophistication. Therefore, the solver will always do as much as it can with the simplest methods first.

The user interface takes its own documentation screenshots. In my day job, I write a lot of software tutorials and have to manually take screenshots; when a product is updated, I need to re-take a lot of shots. The code to take the screenshots automatically needed to interact with the Qt event loop so that the UI would update before the screenshots were taken.

For testing, I wrote mini logic puzzles and checked to see that methods would work correctly. The test code normally repeats tests with flipping and rotating these puzzles. I also have a variety of real puzzles and I test that the solver can consistently find unique solutions for them.