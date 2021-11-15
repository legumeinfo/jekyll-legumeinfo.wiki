This page contains a collection of "cheat sheets" that developers and operations may find useful.

## CentOS 8 Setup
CentOS 8 Stream is the OS used at NCGR for development and production. The following is a script that will install the packages required to run jekyll-legumeinfo on CentOS 8 without Docker:
```bash
#!/bin/sh
##
## Run these dnf installs to get all the code you need to compile and serve the LIS Jekyll site.
##
## After these are installed you can run (as a regular user):
## $ gem install bundler jekyll
## $ bundle install [I use sudo auth to install to system RubyGems]
## $ sudo gem pristine ffi --version 1.15.3 [don't know why ffi needs this]
## $ sudo gem pristine http_parser.rb --version 0.6.0 [don't know why http_parser.rb needs this]
## $ bundle exec jekyll serve

sudo dnf install epel-release
sudo dnf install gcc
sudo dnf install gcc-c++
sudo dnf install make
sudo dnf install redhat-rpm-config
sudo dnf install openssl-devel
sudo dnf install crypto-devel
sudo dnf install ruby-devel
sudo dnf install rubygems
```
In addition, if you wish to run the site via systemd (so, for example, it starts up automatically after a reboot), here's the file that you create called `/etc/systemd/system/jekyll.service`. (In this example the site is served under the shokin user account.)
```
[Unit]
Description=Jekyll server daemon
After=network.target

[Service]
Type=simple
User=shokin
WorkingDirectory=/home/shokin/jekyll-legumeinfo
ExecStart=/home/shokin/bin/bundle exec jekyll serve
KillMode=process
Restart=on-failure
RestartSec=42s
RestartPreventExitStatus=255

[Install]
WantedBy=multi-user.target
```