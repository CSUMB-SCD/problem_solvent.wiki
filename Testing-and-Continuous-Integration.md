## CircleCI Status [![CircleCI](https://circleci.com/gh/CSUMB-SCD/problem_solvent.svg?style=svg&circle-token=9bbddaaa4310633b363982d784075154253134f2)](https://circleci.com/gh/CSUMB-SCD/problem_solvent) 
[CircleCI Link](https://circleci.com/gh/CSUMB-SCD/problem_solvent)

Coverage report: 63%
Module	statements	missing	excluded	coverage
Total	381	140	0	63%
account/models.py	65	24	0	63%
account/views.py	117	25	0	79%
leaderboard/views.py	7	0	0	100%
pages/views.py	4	0	0	100%
problems/models.py	35	31	0	11%
problems/views.py	153	60	0	61%

[Unittest Coverage Analysis](https://problem-solvent.herokuapp.com/coverage/index.html)
# CircleCI Setup
We are using CircleCI and the Django testing suite called Django-nose. It allows us to test Django specific functions and features.
# Lessons Learned
We found instances of dead code that had been left behind, and other bugs that were not obvious. 