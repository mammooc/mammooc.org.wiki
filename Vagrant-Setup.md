_WORK IN PROGESS_
# Install Git
`sudo apt-get install git`

# Install rbenv and Ruby
```
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
```
Now restart your shell  so taht `PATH` changes take effect.
Then check if rbenv was set up correctly:
```
$ type rbenv
#=> "rbenv is a function"
[...]
```
Now install the rbenv ruby-build plugin:
`git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build`

Then you can install Ruby:
