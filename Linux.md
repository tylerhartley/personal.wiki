# Linux bash commands

### Using Screen ([source docs](http://manpages.ubuntu.com/manpages/intrepid/man1/screen.1.html))
To list existing screens, use `screen -ls`

To open a new screen, use `screen -S name_of_screen`

To connect to disconnected screen, use `screen -r <number of screen>`

To kill the current screen, use `exit`

If a screen is detached or attached, use `screen -X` to get in no matter what

If a screen is being annoying and needs to be killed remotely, use `screen -X -S <number of screen>`

This magical line kills detached screens: `screen -ls | grep "Detached" | awk '{print $1}' | xargs -i screen -X -S {} quit`

### Installing basic python
```
apt-get update

apt-get install python-setuptools build-essential
apt-get install python-pip
easy_install nose
```
And a good blogpost on additional python libraries: http://blog.adamdklein.com/?p=416

### Getting IPython notebook up and running
This is by no means a consistently successful workflow. Getting your IPython env up and running is a major pain, but we all know it's worth it.

```
easy_install ipython
apt-get install python-zmq
apt-get install python-dev
easy_install nose
easy_install tornado
apt-get install python-qt4
easy_install pygments
easy_install pyzmq
```
PyQt4 can be an additional pain. Go here: http://www.riverbankcomputing.co.uk/static/Docs/PyQt4/html/installation.html, download tarball, extract using sudo tar –xvzf <name of tarball> Install SIP from tarball here: http://www.riverbankcomputing.com/software/sip/download, then type ‘make’ and ‘make install’. Then do the same for pyqt4 – (note: cannot to load library icui18n when make install pyqt4)

### PYTHONPATH
To set the env `PYTHONPATH` variable in Ubuntu, add this line to .bashrc: `export PYTHONPATH=/home/username/path/you/care/about/` with trailing slash

### Update Clock
`sudo ntpdate pool.ntp.org`