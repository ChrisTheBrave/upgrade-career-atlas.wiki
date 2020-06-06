I am following this guide https://blog.learningdollars.com/2019/11/29/how-to-serve-a-reactapp-with-a-flask-server/ I used nvm to change the version of node I am using. When I tried to run pip install flask I got this error ERROR:root:code for hash md5 was not found My solution was found here https://stackoverflow.com/questions/59269208/errorrootcode-for-hash-md5-was-not-found-when-using-any-hg-mercurial-command
For help with what should go in .gitignore, I used this tool https://www.gitignore.io/



Realized nothing is at the address, so tried to run `python3 main.py` and got this error 
```Traceback (most recent call last):
  File "main.py", line 1, in <module>
    from flask import (Flask, render_template)
ModuleNotFoundError: No module named 'flask'`

After some research, I had to re create my server files and import the correct `Flask`

Start python like so
To activate virtual environment, open in root dir and in terminal run `source flask-server/bin/activate`
cd to `flask-server` and run 
`python3 main.py`
`python3 -m flask run`

Then in new terminal cd to react project dir
Run `npm run build`

Look into hot reloading later