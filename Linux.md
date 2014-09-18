# Linux bash commands

### Installing basic python
```
apt-get update

apt-get install python-setuptools build-essential
apt-get install python-pip
easy_install nose
apt-get install python-zmq
apt-get install python-dev
```

### Using Screen
To list existing screens, use `screen -ls`

To open a new screen, use `screen -S name_of_screen`

To connect to disconnected screen, use `screen -r <number of screen>`

To kill the current screen, use `exit`

If a screen is detached or attached, use `screen -X` to get in no matter what

If a screen is being annoying and needs to be killed remotely, use `screen -X -S <number of screen>`

This magical line kills detached screens: `screen -ls | grep "Detached" | awk '{print $1}' | xargs -i screen -X -S {} quit`

### PYTHONPATH
To set the env `PYTHONPATH` variable in Ubuntu, add this line to .bashrc: `export PYTHONPATH=/home/username/path/you/care/about/` with trailing slash
