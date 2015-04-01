# Configuring your Vagrant Box
## Set up rsync
On Windows synchronization of shared folders is slow. NFS would be an alternative, but is not working on Windows. Another alternative is `rsync`.

1. Install [MinGW](http://mingw.org/). It contains `rsync` and also a `ssh.exe` which is needed by `rsync` (this special one!).
2. Add these directories to your `PATH` before Git or Cygwin: `<Path to MinGW Dir>\bin`and `<Path to MinGW Dir>\msys\<version>\bin`
3. In your Vagrantfile append the parameter `type: 'rsync'`to the line `config.vm.synced_folder …`

# Setting up the VM
## Install Git
`sudo apt-get install git`

## Install rbenv and Ruby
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
`rbenv install 2.2.0`

## Install Rails
```
gem install rails
echo “gem: --no-document” >> ~/.gemrc
```

## Install PostgreSQL
```
sudo apt-get update
sudo apt-get install postgresql libpq-dev
sudo mkdir -p /usr/local/pgsql/data
sudo chown postgres:postgres /usr/local/pgsql/data
sudo su postgres
/usr/lib/postgresql/9.1/bin/initdb -D /usr/local/pgsql/data
createuser -d -s vagrant
exit
```

## Install Redis
`sudo apt-get install redis-server`

## Install Xvfb
`sudo apt-get install xvfb`

## Install Firefox
`sudo apt-get install firefox`