# 0006 Install uPicat [[microlearning]] platform

![warning: under construction](under.png)

`uPicat` [[microlearning platform]] is a fork of `uLearn` platform which was especially packed with Python/Flask/Picat integration to let you run `.pi` scripts interactively in a Web browser the way like Jupyter Notebook, and also integrate quiz/testing for lesson developers.

#### 1. Install

```sh
$ cd ~/Picat
~/Picat$ git clone -o gh -b master https://github.com/ponyatov/uPicat
~/Picat$ cd uPicat/
~/Picat/uPicat$ make install
```

#### 2. Update

```sh
$ cd ~/Picat/uPicat
~/Picat/uPicat$ make update
```

#### 3. Run

```sh
$ cd ~/Picat/uPicat
~/Picat/uPicat$ make server
```
The uLearn system will run on http://127.0.0.1:8888/ by default, after run you can open your browser to contonue:
```
ponyatov@debian:~/Picat/uPicat$ make server
/home/ponyatov/Picat/uPicat/bin/python3 uPicat.py uPicat.ini
 * Serving Flask app "uPicat" (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: on
 * Running on http://127.0.0.1:8888/ (Press CTRL+C to quit)
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 267-126-042
```