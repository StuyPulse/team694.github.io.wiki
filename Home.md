Welcome to the prog694.github.com wiki!

***

**Editing the Bootstrap Theme (CSS)**

1. ```git submodule update --init```
2. ```cd bootstrap```
3. ```git remote add ssh github.com:prog694/bootstrap.git```
4. Modify appropriate .less files in less/
5. ```make```
6. ```git add <Modified Files>```
7. ```git commit```
8. ```git push ssh```
9. ```git pull```
10. ```cd ..```
11. ```git add <Modified Bootstrap CSS/JS Files> bootstrap/.gitmodules```
12. ```git commit && git push```