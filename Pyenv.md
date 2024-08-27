# Install pyenv

* https://realpython.com/intro-to-pyenv/
* https://medium.com/@derejehinsermu2/install-pyenv-and-pyenv-virtualenv-linux-debian-7568751e2f6e
* https://stackoverflow.com/questions/73566474/unable-to-locate-package-python-openssl

Note the change to the following line from the above tutorial - python3-openssl

`sudo apt install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python3-openssl git`

List available versions of Python to install
`pyenv install -l`
Install Python
`pyenv install 3.12.2`
Show versions 
`pyenv versions`