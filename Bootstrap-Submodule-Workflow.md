The objective of this workflow is to commit both the updated submodule and the compiled Bootstrap files at the same time.

1. `git submodule update --init`
1. `cd bootstrap`
1. Modify appropriate .less files in less/
1. `make`
1. `git add <Modified Files>`
1. `git commit`
1. `git push`
1. `cd ..` (back to the website repo)
1. `git add <Modified Bootstrap CSS/JS Files> bootstrap`
1. `git commit`
1. `git push`

Example commit: https://github.com/prog694/prog694.github.com/commit/97ac37b9349ed855519403a11e7009cc99a8a1a4

Note how both the submodule and the compiled CSS file appear in the same commit.