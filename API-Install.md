ob@bob-VirtualBox:~$ wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | sudo apt-key add -
[sudo] password for bob: 
OK
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | sudo apt-key add -
OK
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ sudo apt-get install apt-transport-https
Reading package lists... Done
Building dependency tree       
Reading state information... Done
apt-transport-https is already the newest version (1.2.24).
0 upgraded, 0 newly installed, 0 to remove and 210 not upgraded.
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ echo "deb https://download.sublimetext.com/ apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list
deb https://download.sublimetext.com/ apt/stable/
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ sudo apt-get update
Hit:1 http://tr.archive.ubuntu.com/ubuntu xenial InRelease
Hit:2 http://tr.archive.ubuntu.com/ubuntu xenial-updates InRelease                 
Hit:3 http://tr.archive.ubuntu.com/ubuntu xenial-backports InRelease               
Hit:4 http://security.ubuntu.com/ubuntu xenial-security InRelease                  
Get:5 https://download.sublimetext.com apt/stable/ InRelease [2.562 B]
Get:6 https://download.sublimetext.com apt/stable/ Packages [729 B]
Fetched 3.291 B in 1s (2.215 B/s) 
Reading package lists... Done
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ sudo apt-get install sublime-text

CONFIG FILES
cp src/config/environments/environments.json.example development.json
cp src/config/environments/environments.json.example test.json
cp src/config/environments/environments.json.example production.json



INSTALL NODEJS
https://nodejs.org/en/download/package-manager/
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following NEW packages will be installed:
  sublime-text
0 upgraded, 1 newly installed, 0 to remove and 210 not upgraded.
Need to get 8.190 kB of archives.
After this operation, 23,0 MB of additional disk space will be used.
Get:1 https://download.sublimetext.com apt/stable/ sublime-text 3143 [8.190 kB]
Fetched 8.190 kB in 4s (1.659 kB/s)       
Selecting previously unselected package sublime-text.
(Reading database ... 175107 files and directories currently installed.)
Preparing to unpack .../sublime-text_3143_amd64.deb ...
Unpacking sublime-text (3143) ...
Processing triggers for hicolor-icon-theme (0.15-0ubuntu1) ...
Processing triggers for gnome-menus (3.13.3-6ubuntu3.1) ...
Processing triggers for desktop-file-utils (0.22-1ubuntu5.1) ...
Processing triggers for bamfdaemon (0.5.3~bzr0+16.04.20160824-0ubuntu1) ...
Rebuilding /usr/share/applications/bamf-2.index...
Processing triggers for mime-support (3.59ubuntu1) ...
Setting up sublime-text (3143) ...
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ ls
Desktop    Downloads         Music     Public     Videos
Documents  examples.desktop  Pictures  Templates
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ npm install
The program 'npm' is currently not installed. You can install it by typing:
sudo apt install npm
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ sudo apt install npm
[sudo] password for bob: 
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  gyp javascript-common libjs-inherits libjs-jquery libjs-node-uuid
  libjs-underscore libssl-dev libssl-doc libuv1 libuv1-dev node-abbrev node-ansi
  node-ansi-color-table node-archy node-async node-block-stream
  node-combined-stream node-cookie-jar node-delayed-stream node-forever-agent
  node-form-data node-fstream node-fstream-ignore node-github-url-from-git
  node-glob node-graceful-fs node-gyp node-inherits node-ini
  node-json-stringify-safe node-lockfile node-lru-cache node-mime node-minimatch
  node-mkdirp node-mute-stream node-node-uuid node-nopt
  node-normalize-package-data node-npmlog node-once node-osenv node-qs node-read
  node-read-package-json node-request node-retry node-rimraf node-semver node-sha
  node-sigmund node-slide node-tar node-tunnel-agent node-underscore node-which
  nodejs nodejs-dev python-pkg-resources zlib1g-dev
Suggested packages:
  apache2 | lighttpd | httpd node-hawk node-aws-sign node-oauth-sign
  node-http-signature debhelper python-setuptools
The following NEW packages will be installed:
  gyp javascript-common libjs-inherits libjs-jquery libjs-node-uuid
  libjs-underscore libssl-dev libssl-doc libuv1 libuv1-dev node-abbrev node-ansi
  node-ansi-color-table node-archy node-async node-block-stream
  node-combined-stream node-cookie-jar node-delayed-stream node-forever-agent
  node-form-data node-fstream node-fstream-ignore node-github-url-from-git
  node-glob node-graceful-fs node-gyp node-inherits node-ini
  node-json-stringify-safe node-lockfile node-lru-cache node-mime node-minimatch
  node-mkdirp node-mute-stream node-node-uuid node-nopt
  node-normalize-package-data node-npmlog node-once node-osenv node-qs node-read
  node-read-package-json node-request node-retry node-rimraf node-semver node-sha
  node-sigmund node-slide node-tar node-tunnel-agent node-underscore node-which
  nodejs nodejs-dev npm python-pkg-resources zlib1g-dev
0 upgraded, 61 newly installed, 0 to remove and 210 not upgraded.
Need to get 8.673 kB of archives.
After this operation, 41,3 MB of additional disk space will be used.
Do you want to continue? [Y/n] Y
Get:1 http://tr.archive.ubuntu.com/ubuntu xenial/main amd64 python-pkg-resources all 20.7.0-1 [108 kB]
Get:2 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 gyp all 0.1+20150913git1f374df9-1ubuntu1 [265 kB]
Get:3 http://tr.archive.ubuntu.com/ubuntu xenial/main amd64 javascript-common all 11 [6.066 B]
Get:4 http://tr.archive.ubuntu.com/ubuntu xenial/main amd64 libjs-jquery all 1.11.3+dfsg-4 [161 kB]
Get:5 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 libjs-node-uuid all 1.4.0-1 [11,1 kB]
Get:6 http://tr.archive.ubuntu.com/ubuntu xenial/main amd64 libjs-underscore all 1.7.0~dfsg-1ubuntu1 [46,7 kB]
Get:7 http://tr.archive.ubuntu.com/ubuntu xenial-updates/main amd64 zlib1g-dev amd64 1:1.2.8.dfsg-2ubuntu4.1 [168 kB]
Get:8 http://tr.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libssl-dev amd64 1.0.2g-1ubuntu4.8 [1.345 kB]
Get:9 http://tr.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libssl-doc all 1.0.2g-1ubuntu4.8 [1.078 kB]
Get:10 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 libuv1 amd64 1.8.0-1 [57,4 kB]
Get:11 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 libuv1-dev amd64 1.8.0-1 [74,7 kB]
Get:12 http://tr.archive.ubuntu.com/ubuntu xenial-updates/universe amd64 nodejs amd64 4.2.6~dfsg-1ubuntu4.1 [3.161 kB]
Get:13 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-async all 0.8.0-1 [22,2 kB]
Get:14 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-node-uuid all 1.4.0-1 [2.530 B]
Get:15 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-underscore all 1.7.0~dfsg-1ubuntu1 [3.780 B]
Get:16 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 libjs-inherits all 2.0.1-3 [2.794 B]
Get:17 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-abbrev all 1.0.5-2 [3.592 B]
Get:18 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-ansi all 0.3.0-2 [8.590 B]
Get:19 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-ansi-color-table all 1.0.0-1 [4.478 B]
Get:20 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-archy all 0.0.2-1 [3.660 B]
Get:21 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-inherits all 2.0.1-3 [3.060 B]
Get:22 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-block-stream all 0.0.7-1 [4.832 B]
Get:23 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-delayed-stream all 0.0.5-1 [4.750 B]
Get:24 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-combined-stream all 0.0.5-1 [4.958 B]
Get:25 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-cookie-jar all 0.3.1-1 [3.746 B]
Get:26 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-forever-agent all 0.5.1-1 [3.194 B]
Get:27 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-mime all 1.3.4-1 [11,9 kB]
Get:28 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-form-data all 0.1.0-1 [6.412 B]
Get:29 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-rimraf all 2.2.8-1 [5.702 B]
Get:30 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-mkdirp all 0.5.0-1 [4.690 B]
Get:31 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-graceful-fs all 3.0.2-1 [7.102 B]
Get:32 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-fstream all 0.1.24-1 [19,5 kB]
Get:33 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-lru-cache all 2.3.1-1 [5.674 B]
Get:34 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-sigmund all 1.0.0-1 [3.818 B]
Get:35 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-minimatch all 1.0.0-1 [14,0 kB]
Get:36 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-fstream-ignore all 0.0.6-2 [5.586 B]
Get:37 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-github-url-from-git all 1.1.1-1 [3.138 B]
Get:38 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-once all 1.1.1-1 [2.608 B]
Get:39 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-glob all 4.0.5-1 [13,2 kB]
Get:40 http://tr.archive.ubuntu.com/ubuntu xenial-updates/universe amd64 nodejs-dev amd64 4.2.6~dfsg-1ubuntu4.1 [265 kB]
Get:41 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-nopt all 3.0.1-1 [9.544 B]
Get:42 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-npmlog all 0.0.4-1 [5.844 B]
Get:43 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-osenv all 0.1.0-1 [3.772 B]
Get:44 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-tunnel-agent all 0.3.1-1 [4.018 B]
Get:45 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-json-stringify-safe all 5.0.0-1 [3.544 B]
Get:46 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-qs all 2.2.4-1 [7.574 B]
Get:47 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-request all 2.26.1-1 [14,5 kB]
Get:48 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-semver all 2.1.0-2 [16,2 kB]
Get:49 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-tar all 1.0.3-2 [17,5 kB]
Get:50 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-which all 1.0.5-2 [3.678 B]
Get:51 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-gyp all 3.0.3-2ubuntu1 [23,2 kB]
Get:52 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-ini all 1.1.0-1 [4.770 B]
Get:53 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-lockfile all 0.4.1-1 [5.450 B]
Get:54 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-mute-stream all 0.0.4-1 [4.096 B]
Get:55 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-normalize-package-data all 0.2.2-1 [9.286 B]
Get:56 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-read all 1.0.5-1 [4.314 B]
Get:57 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-read-package-json all 1.2.4-1 [7.780 B]
Get:58 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-retry all 0.6.0-1 [6.172 B]
Get:59 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-sha all 1.2.3-1 [4.272 B]
Get:60 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 node-slide all 1.1.4-1 [6.118 B]
Get:61 http://tr.archive.ubuntu.com/ubuntu xenial/universe amd64 npm all 3.5.2-0ubuntu4 [1.586 kB]
Fetched 8.673 kB in 2min 35s (55,7 kB/s)                                           
Extracting templates from packages: 100%
Selecting previously unselected package python-pkg-resources.
(Reading database ... 176485 files and directories currently installed.)
Preparing to unpack .../python-pkg-resources_20.7.0-1_all.deb ...
Unpacking python-pkg-resources (20.7.0-1) ...
Selecting previously unselected package gyp.
Preparing to unpack .../gyp_0.1+20150913git1f374df9-1ubuntu1_all.deb ...
Unpacking gyp (0.1+20150913git1f374df9-1ubuntu1) ...
Selecting previously unselected package javascript-common.
Preparing to unpack .../javascript-common_11_all.deb ...
Unpacking javascript-common (11) ...
Selecting previously unselected package libjs-jquery.
Preparing to unpack .../libjs-jquery_1.11.3+dfsg-4_all.deb ...
Unpacking libjs-jquery (1.11.3+dfsg-4) ...
Selecting previously unselected package libjs-node-uuid.
Preparing to unpack .../libjs-node-uuid_1.4.0-1_all.deb ...
Unpacking libjs-node-uuid (1.4.0-1) ...
Selecting previously unselected package libjs-underscore.
Preparing to unpack .../libjs-underscore_1.7.0~dfsg-1ubuntu1_all.deb ...
Unpacking libjs-underscore (1.7.0~dfsg-1ubuntu1) ...
Selecting previously unselected package zlib1g-dev:amd64.
Preparing to unpack .../zlib1g-dev_1%3a1.2.8.dfsg-2ubuntu4.1_amd64.deb ...
Unpacking zlib1g-dev:amd64 (1:1.2.8.dfsg-2ubuntu4.1) ...
Selecting previously unselected package libssl-dev:amd64.
Preparing to unpack .../libssl-dev_1.0.2g-1ubuntu4.8_amd64.deb ...
Unpacking libssl-dev:amd64 (1.0.2g-1ubuntu4.8) ...
Selecting previously unselected package libssl-doc.
Preparing to unpack .../libssl-doc_1.0.2g-1ubuntu4.8_all.deb ...
Unpacking libssl-doc (1.0.2g-1ubuntu4.8) ...
Selecting previously unselected package libuv1:amd64.
Preparing to unpack .../libuv1_1.8.0-1_amd64.deb ...
Unpacking libuv1:amd64 (1.8.0-1) ...
Selecting previously unselected package libuv1-dev:amd64.
Preparing to unpack .../libuv1-dev_1.8.0-1_amd64.deb ...
Unpacking libuv1-dev:amd64 (1.8.0-1) ...
Selecting previously unselected package nodejs.
Preparing to unpack .../nodejs_4.2.6~dfsg-1ubuntu4.1_amd64.deb ...
Unpacking nodejs (4.2.6~dfsg-1ubuntu4.1) ...
Selecting previously unselected package node-async.
Preparing to unpack .../node-async_0.8.0-1_all.deb ...
Unpacking node-async (0.8.0-1) ...
Selecting previously unselected package node-node-uuid.
Preparing to unpack .../node-node-uuid_1.4.0-1_all.deb ...
Unpacking node-node-uuid (1.4.0-1) ...
Selecting previously unselected package node-underscore.
Preparing to unpack .../node-underscore_1.7.0~dfsg-1ubuntu1_all.deb ...
Unpacking node-underscore (1.7.0~dfsg-1ubuntu1) ...
Selecting previously unselected package libjs-inherits.
Preparing to unpack .../libjs-inherits_2.0.1-3_all.deb ...
Unpacking libjs-inherits (2.0.1-3) ...
Selecting previously unselected package node-abbrev.
Preparing to unpack .../node-abbrev_1.0.5-2_all.deb ...
Unpacking node-abbrev (1.0.5-2) ...
Selecting previously unselected package node-ansi.
Preparing to unpack .../node-ansi_0.3.0-2_all.deb ...
Unpacking node-ansi (0.3.0-2) ...
Selecting previously unselected package node-ansi-color-table.
Preparing to unpack .../node-ansi-color-table_1.0.0-1_all.deb ...
Unpacking node-ansi-color-table (1.0.0-1) ...
Selecting previously unselected package node-archy.
Preparing to unpack .../node-archy_0.0.2-1_all.deb ...
Unpacking node-archy (0.0.2-1) ...
Selecting previously unselected package node-inherits.
Preparing to unpack .../node-inherits_2.0.1-3_all.deb ...
Unpacking node-inherits (2.0.1-3) ...
Selecting previously unselected package node-block-stream.
Preparing to unpack .../node-block-stream_0.0.7-1_all.deb ...
Unpacking node-block-stream (0.0.7-1) ...
Selecting previously unselected package node-delayed-stream.
Preparing to unpack .../node-delayed-stream_0.0.5-1_all.deb ...
Unpacking node-delayed-stream (0.0.5-1) ...
Selecting previously unselected package node-combined-stream.
Preparing to unpack .../node-combined-stream_0.0.5-1_all.deb ...
Unpacking node-combined-stream (0.0.5-1) ...
Selecting previously unselected package node-cookie-jar.
Preparing to unpack .../node-cookie-jar_0.3.1-1_all.deb ...
Unpacking node-cookie-jar (0.3.1-1) ...
Selecting previously unselected package node-forever-agent.
Preparing to unpack .../node-forever-agent_0.5.1-1_all.deb ...
Unpacking node-forever-agent (0.5.1-1) ...
Selecting previously unselected package node-mime.
Preparing to unpack .../node-mime_1.3.4-1_all.deb ...
Unpacking node-mime (1.3.4-1) ...
Selecting previously unselected package node-form-data.
Preparing to unpack .../node-form-data_0.1.0-1_all.deb ...
Unpacking node-form-data (0.1.0-1) ...
Selecting previously unselected package node-rimraf.
Preparing to unpack .../node-rimraf_2.2.8-1_all.deb ...
Unpacking node-rimraf (2.2.8-1) ...
Selecting previously unselected package node-mkdirp.
Preparing to unpack .../node-mkdirp_0.5.0-1_all.deb ...
Unpacking node-mkdirp (0.5.0-1) ...
Selecting previously unselected package node-graceful-fs.
Preparing to unpack .../node-graceful-fs_3.0.2-1_all.deb ...
Unpacking node-graceful-fs (3.0.2-1) ...
Selecting previously unselected package node-fstream.
Preparing to unpack .../node-fstream_0.1.24-1_all.deb ...
Unpacking node-fstream (0.1.24-1) ...
Selecting previously unselected package node-lru-cache.
Preparing to unpack .../node-lru-cache_2.3.1-1_all.deb ...
Unpacking node-lru-cache (2.3.1-1) ...
Selecting previously unselected package node-sigmund.
Preparing to unpack .../node-sigmund_1.0.0-1_all.deb ...
Unpacking node-sigmund (1.0.0-1) ...
Selecting previously unselected package node-minimatch.
Preparing to unpack .../node-minimatch_1.0.0-1_all.deb ...
Unpacking node-minimatch (1.0.0-1) ...
Selecting previously unselected package node-fstream-ignore.
Preparing to unpack .../node-fstream-ignore_0.0.6-2_all.deb ...
Unpacking node-fstream-ignore (0.0.6-2) ...
Selecting previously unselected package node-github-url-from-git.
Preparing to unpack .../node-github-url-from-git_1.1.1-1_all.deb ...
Unpacking node-github-url-from-git (1.1.1-1) ...
Selecting previously unselected package node-once.
Preparing to unpack .../node-once_1.1.1-1_all.deb ...
Unpacking node-once (1.1.1-1) ...
Selecting previously unselected package node-glob.
Preparing to unpack .../node-glob_4.0.5-1_all.deb ...
Unpacking node-glob (4.0.5-1) ...
Selecting previously unselected package nodejs-dev.
Preparing to unpack .../nodejs-dev_4.2.6~dfsg-1ubuntu4.1_amd64.deb ...
Unpacking nodejs-dev (4.2.6~dfsg-1ubuntu4.1) ...
Selecting previously unselected package node-nopt.
Preparing to unpack .../node-nopt_3.0.1-1_all.deb ...
Unpacking node-nopt (3.0.1-1) ...
Selecting previously unselected package node-npmlog.
Preparing to unpack .../node-npmlog_0.0.4-1_all.deb ...
Unpacking node-npmlog (0.0.4-1) ...
Selecting previously unselected package node-osenv.
Preparing to unpack .../node-osenv_0.1.0-1_all.deb ...
Unpacking node-osenv (0.1.0-1) ...
Selecting previously unselected package node-tunnel-agent.
Preparing to unpack .../node-tunnel-agent_0.3.1-1_all.deb ...
Unpacking node-tunnel-agent (0.3.1-1) ...
Selecting previously unselected package node-json-stringify-safe.
Preparing to unpack .../node-json-stringify-safe_5.0.0-1_all.deb ...
Unpacking node-json-stringify-safe (5.0.0-1) ...
Selecting previously unselected package node-qs.
Preparing to unpack .../node-qs_2.2.4-1_all.deb ...
Unpacking node-qs (2.2.4-1) ...
Selecting previously unselected package node-request.
Preparing to unpack .../node-request_2.26.1-1_all.deb ...
Unpacking node-request (2.26.1-1) ...
Selecting previously unselected package node-semver.
Preparing to unpack .../node-semver_2.1.0-2_all.deb ...
Unpacking node-semver (2.1.0-2) ...
Selecting previously unselected package node-tar.
Preparing to unpack .../node-tar_1.0.3-2_all.deb ...
Unpacking node-tar (1.0.3-2) ...
Selecting previously unselected package node-which.
Preparing to unpack .../node-which_1.0.5-2_all.deb ...
Unpacking node-which (1.0.5-2) ...
Selecting previously unselected package node-gyp.
Preparing to unpack .../node-gyp_3.0.3-2ubuntu1_all.deb ...
Unpacking node-gyp (3.0.3-2ubuntu1) ...
Selecting previously unselected package node-ini.
Preparing to unpack .../node-ini_1.1.0-1_all.deb ...
Unpacking node-ini (1.1.0-1) ...
Selecting previously unselected package node-lockfile.
Preparing to unpack .../node-lockfile_0.4.1-1_all.deb ...
Unpacking node-lockfile (0.4.1-1) ...
Selecting previously unselected package node-mute-stream.
Preparing to unpack .../node-mute-stream_0.0.4-1_all.deb ...
Unpacking node-mute-stream (0.0.4-1) ...
Selecting previously unselected package node-normalize-package-data.
Preparing to unpack .../node-normalize-package-data_0.2.2-1_all.deb ...
Unpacking node-normalize-package-data (0.2.2-1) ...
Selecting previously unselected package node-read.
Preparing to unpack .../node-read_1.0.5-1_all.deb ...
Unpacking node-read (1.0.5-1) ...
Selecting previously unselected package node-read-package-json.
Preparing to unpack .../node-read-package-json_1.2.4-1_all.deb ...
Unpacking node-read-package-json (1.2.4-1) ...
Selecting previously unselected package node-retry.
Preparing to unpack .../node-retry_0.6.0-1_all.deb ...
Unpacking node-retry (0.6.0-1) ...
Selecting previously unselected package node-sha.
Preparing to unpack .../node-sha_1.2.3-1_all.deb ...
Unpacking node-sha (1.2.3-1) ...
Selecting previously unselected package node-slide.
Preparing to unpack .../node-slide_1.1.4-1_all.deb ...
Unpacking node-slide (1.1.4-1) ...
Selecting previously unselected package npm.
Preparing to unpack .../npm_3.5.2-0ubuntu4_all.deb ...
Unpacking npm (3.5.2-0ubuntu4) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for libc-bin (2.23-0ubuntu9) ...
Processing triggers for doc-base (0.10.7) ...
Processing 4 added doc-base files...
Setting up python-pkg-resources (20.7.0-1) ...
Setting up gyp (0.1+20150913git1f374df9-1ubuntu1) ...
Setting up javascript-common (11) ...
Setting up libjs-jquery (1.11.3+dfsg-4) ...
Setting up libjs-node-uuid (1.4.0-1) ...
Setting up libjs-underscore (1.7.0~dfsg-1ubuntu1) ...
Setting up zlib1g-dev:amd64 (1:1.2.8.dfsg-2ubuntu4.1) ...
Setting up libssl-dev:amd64 (1.0.2g-1ubuntu4.8) ...
Setting up libssl-doc (1.0.2g-1ubuntu4.8) ...
Setting up libuv1:amd64 (1.8.0-1) ...
Setting up libuv1-dev:amd64 (1.8.0-1) ...
Setting up nodejs (4.2.6~dfsg-1ubuntu4.1) ...
update-alternatives: using /usr/bin/nodejs to provide /usr/bin/js (js) in auto mode
Setting up node-async (0.8.0-1) ...
Setting up node-node-uuid (1.4.0-1) ...
Setting up node-underscore (1.7.0~dfsg-1ubuntu1) ...
Setting up libjs-inherits (2.0.1-3) ...
Setting up node-abbrev (1.0.5-2) ...
Setting up node-ansi (0.3.0-2) ...
Setting up node-ansi-color-table (1.0.0-1) ...
Setting up node-archy (0.0.2-1) ...
Setting up node-inherits (2.0.1-3) ...
Setting up node-block-stream (0.0.7-1) ...
Setting up node-delayed-stream (0.0.5-1) ...
Setting up node-combined-stream (0.0.5-1) ...
Setting up node-cookie-jar (0.3.1-1) ...
Setting up node-forever-agent (0.5.1-1) ...
Setting up node-mime (1.3.4-1) ...
Setting up node-form-data (0.1.0-1) ...
Setting up node-rimraf (2.2.8-1) ...
Setting up node-mkdirp (0.5.0-1) ...
Setting up node-graceful-fs (3.0.2-1) ...
Setting up node-fstream (0.1.24-1) ...
Setting up node-lru-cache (2.3.1-1) ...
Setting up node-sigmund (1.0.0-1) ...
Setting up node-minimatch (1.0.0-1) ...
Setting up node-fstream-ignore (0.0.6-2) ...
Setting up node-github-url-from-git (1.1.1-1) ...
Setting up node-once (1.1.1-1) ...
Setting up node-glob (4.0.5-1) ...
Setting up nodejs-dev (4.2.6~dfsg-1ubuntu4.1) ...
Setting up node-nopt (3.0.1-1) ...
Setting up node-npmlog (0.0.4-1) ...
Setting up node-osenv (0.1.0-1) ...
Setting up node-tunnel-agent (0.3.1-1) ...
Setting up node-json-stringify-safe (5.0.0-1) ...
Setting up node-qs (2.2.4-1) ...
Setting up node-request (2.26.1-1) ...
Setting up node-semver (2.1.0-2) ...
Setting up node-tar (1.0.3-2) ...
Setting up node-which (1.0.5-2) ...
Setting up node-gyp (3.0.3-2ubuntu1) ...
Setting up node-ini (1.1.0-1) ...
Setting up node-lockfile (0.4.1-1) ...
Setting up node-mute-stream (0.0.4-1) ...
Setting up node-normalize-package-data (0.2.2-1) ...
Setting up node-read (1.0.5-1) ...
Setting up node-read-package-json (1.2.4-1) ...
Setting up node-retry (0.6.0-1) ...
Setting up node-sha (1.2.3-1) ...
Setting up node-slide (1.1.4-1) ...
Setting up npm (3.5.2-0ubuntu4) ...
Processing triggers for libc-bin (2.23-0ubuntu9) ...
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ npm install
npm WARN enoent ENOENT: no such file or directory, open '/home/bob/package.json'
npm WARN bob No description
npm WARN bob No repository field.
npm WARN bob No README data
npm WARN bob No license field.
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ git init
The program 'git' is currently not installed. You can install it by typing:
sudo apt install git
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ sudo apt install git
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  git-man liberror-perl
Suggested packages:
  git-daemon-run | git-daemon-sysvinit git-doc git-el git-email git-gui gitk
  gitweb git-arch git-cvs git-mediawiki git-svn
The following NEW packages will be installed:
  git git-man liberror-perl
0 upgraded, 3 newly installed, 0 to remove and 210 not upgraded.
Need to get 3.857 kB of archives.
After this operation, 25,6 MB of additional disk space will be used.
Do you want to continue? [Y/n] Y
Get:1 http://tr.archive.ubuntu.com/ubuntu xenial/main amd64 liberror-perl all 0.17-1.2 [19,6 kB]
Get:2 http://tr.archive.ubuntu.com/ubuntu xenial-updates/main amd64 git-man all 1:2.7.4-0ubuntu1.3 [736 kB]
Get:3 http://tr.archive.ubuntu.com/ubuntu xenial-updates/main amd64 git amd64 1:2.7.4-0ubuntu1.3 [3.102 kB]
Fetched 3.857 kB in 26s (145 kB/s)                                                 
Selecting previously unselected package liberror-perl.
(Reading database ... 181933 files and directories currently installed.)
Preparing to unpack .../liberror-perl_0.17-1.2_all.deb ...
Unpacking liberror-perl (0.17-1.2) ...
Selecting previously unselected package git-man.
Preparing to unpack .../git-man_1%3a2.7.4-0ubuntu1.3_all.deb ...
Unpacking git-man (1:2.7.4-0ubuntu1.3) ...
Selecting previously unselected package git.
Preparing to unpack .../git_1%3a2.7.4-0ubuntu1.3_amd64.deb ...
Unpacking git (1:2.7.4-0ubuntu1.3) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up liberror-perl (0.17-1.2) ...
Setting up git-man (1:2.7.4-0ubuntu1.3) ...
Setting up git (1:2.7.4-0ubuntu1.3) ...
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ git clone https://github.com/574BandOfBrothers/memoriae-api
Cloning into 'memoriae-api'...
remote: Counting objects: 54, done.
remote: Compressing objects: 100% (39/39), done.
remote: Total 54 (delta 15), reused 45 (delta 11), pack-reused 0
Unpacking objects: 100% (54/54), done.
Checking connectivity... done.
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ ls
Desktop    Downloads         memoriae-api  node_modules  Public     Videos
Documents  examples.desktop  Music         Pictures      Templates
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ ls
Desktop    Downloads         memoriae-api  node_modules  Public     Videos
Documents  examples.desktop  Music         Pictures      Templates
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ cd Desktop/
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ cd ..
bob@bob-VirtualBox:~$ ls -lrt
total 52
-rw-r--r-- 1 bob bob 8980 Eki 28 13:56 examples.desktop
drwxr-xr-x 2 bob bob 4096 Eki 28 13:59 Videos
drwxr-xr-x 2 bob bob 4096 Eki 28 13:59 Templates
drwxr-xr-x 2 bob bob 4096 Eki 28 13:59 Public
drwxr-xr-x 2 bob bob 4096 Eki 28 13:59 Pictures
drwxr-xr-x 2 bob bob 4096 Eki 28 13:59 Music
drwxr-xr-x 2 bob bob 4096 Eki 28 13:59 Documents
drwxr-xr-x 2 bob bob 4096 Eki 28 13:59 Desktop
drwxr-xr-x 2 bob bob 4096 Eki 28 14:02 Downloads
drwxrwxr-x 2 bob bob 4096 Eki 28 15:16 node_modules
drwxrwxr-x 4 bob bob 4096 Eki 28 15:18 memoriae-api
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ rm memoriae-api/
rm: cannot remove 'memoriae-api/': Is a directory
bob@bob-VirtualBox:~$ rm -R memoriae-api/
rm: remove write-protected regular file 'memoriae-api/.git/objects/82/fb5d9f3646c660a2a5b7be8db8c62497db2bb3'? 
rm: cannot remove 'memoriae-api/.git/objects/82': Directory not empty
rm: remove write-protected regular file 'memoriae-api/.git/objects/23/f7f42cba8db0ac8c76deecebf0ab654bfdb9e2'? Y
rm: remove write-protected regular file 'memoriae-api/.git/objects/0c/49ac5fd45099187b52a7e17f04845c1b34c0f0'? 
rm: cannot remove 'memoriae-api/.git/objects/0c': Directory not empty
rm: remove write-protected regular file 'memoriae-api/.git/objects/85/1fd4d2665d1a63a281f2324da1b4f546eb0cad'? 
rm: cannot remove 'memoriae-api/.git/objects/85': Directory not empty
rm: remove write-protected regular file 'memoriae-api/.git/objects/b3/de5a5ffbad66f6a4813f7ecf1874cab7350cee'? 
rm: cannot remove 'memoriae-api/.git/objects/b3': Directory not empty
rm: remove write-protected regular file 'memoriae-api/.git/objects/cb/d9dd288a8d38c7a436548050246e8f0374aa27'? 
rm: remove write-protected regular file 'memoriae-api/.git/objects/cb/4c3e55687ab5f5384a08fa38e57907cac9303b'? 
rm: cannot remove 'memoriae-api/.git/objects/cb': Directory not empty
rm: remove write-protected regular file 'memoriae-api/.git/objects/ec/07bf0af03e6828ae47e6023ae51fd57f6a055a'? 
rm: cannot remove 'memoriae-api/.git/objects/ec': Directory not empty
rm: remove write-protected regular file 'memoriae-api/.git/objects/25/25df4c8eb9cc0026a677c23bdd1e0cf5746849'? 
rm: cannot remove 'memoriae-api/.git/objects/25': Directory not empty
rm: remove write-protected regular file 'memoriae-api/.git/objects/ad/d0246675b5017bbd05d3d6fcac60973705e224'? ls -lrt
rm: cannot remove 'memoriae-api/.git/objects/ad': Directory not empty
rm: remove write-protected regular file 'memoriae-api/.git/objects/c8/d4e3a4cfdca3bebe36dfe143b010fbcde09a06'? 
rm: cannot remove 'memoriae-api/.git/objects/c8': Directory not empty
rm: remove write-protected regular file 'memoriae-api/.git/objects/10/1af0f932a0c28cd4c42fc614b0d2fc1c16bb6a'? 
rm: cannot remove 'memoriae-api/.git/objects/10': Directory not empty
rm: remove write-protected regular file 'memoriae-api/.git/objects/fc/5c720e0b8b579d73c62b9ab23a8d3b06357540'? 
rm: remove write-protected regular file 'memoriae-api/.git/objects/fc/797638ff98b8ce6084a072b9f5a942b1bfa300'? 
rm: cannot remove 'memoriae-api/.git/objects/fc': Directory not empty
rm: remove write-protected regular file 'memoriae-api/.git/objects/d1/2a64b4de8c5d029c9ad3d071f92e870fe32620'? 
rm: cannot remove 'memoriae-api/.git/objects/d1': Directory not empty
rm: remove write-protected regular file 'memoriae-api/.git/objects/ed/7cacf5378bd1282ee48b134bd0ca69a64d479d'? 
rm: cannot remove 'memoriae-api/.git/objects/ed': Directory not empty
rm: remove write-protected regular file 'memoriae-api/.git/objects/94/91feb3d8142af26e4fb7a8f967dedccf7546e5'? ls
rm: cannot remove 'memoriae-api/.git/objects/94': Directory not empty
rm: remove write-protected regular file 'memoriae-api/.git/objects/13/66c76da52a3d56f803242248b4b5777d6101b2'? ^C
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ ls
Desktop    Downloads         memoriae-api  node_modules  Public     Videos
Documents  examples.desktop  Music         Pictures      Templates
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ 
bob@bob-VirtualBox:~$ pwd
/home/bob
bob@bob-VirtualBox:~$ cd Desktop/
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ cd Desktop
bash: cd: Desktop: No such file or directory
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ git clone https://github.com/574BandOfBrothers/memoriae-api
Cloning into 'memoriae-api'...
remote: Counting objects: 54, done.
remote: Compressing objects: 100% (39/39), done.
remote: Total 54 (delta 15), reused 45 (delta 11), pack-reused 0
Unpacking objects: 100% (54/54), done.
Checking connectivity... done.
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ 
bob@bob-VirtualBox:~/Desktop$ cd MEMORIAE/
bob@bob-VirtualBox:~/Desktop/MEMORIAE$ ls -lrt
total 4
drwxrwxr-x 4 bob bob 4096 Eki 28 15:30 memoriae-api
bob@bob-VirtualBox:~/Desktop/MEMORIAE$ 
bob@bob-VirtualBox:~/Desktop/MEMORIAE$ 
bob@bob-VirtualBox:~/Desktop/MEMORIAE$ 
bob@bob-VirtualBox:~/Desktop/MEMORIAE$ 
bob@bob-VirtualBox:~/Desktop/MEMORIAE$ 
bob@bob-VirtualBox:~/Desktop/MEMORIAE$ 
bob@bob-VirtualBox:~/Desktop/MEMORIAE$ ls -lrt
total 4
drwxrwxr-x 4 bob bob 4096 Eki 28 15:30 memoriae-api
bob@bob-VirtualBox:~/Desktop/MEMORIAE$ cd memoriae-api/
bob@bob-VirtualBox:~/Desktop/MEMORIAE/memoriae-api$ ls -lrt
total 12
drwxrwxr-x 7 bob bob 4096 Eki 28 15:30 src
-rw-rw-r-- 1 bob bob 1111 Eki 28 15:30 README.md
-rw-rw-r-- 1 bob bob 1313 Eki 28 15:30 package.json
bob@bob-VirtualBox:~/Desktop/MEMORIAE/memoriae-api$ 
bob@bob-VirtualBox:~/Desktop/MEMORIAE/memoriae-api$ 
bob@bob-VirtualBox:~/Desktop/MEMORIAE/memoriae-api$ npm install
loadDep:uuid → network    ▄ ╢███████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░╟
WARN engine hawk@6.0.2: wanted: {"node":">=4.5.0"} (current: {"node":"4.2.6","npm":"memoriae-api@0.0.1 /home/bob/Desktop/MEMORIAE/memoriae-api
├── bcryptjs@2.4.3 
├─┬ body-parser@1.13.3 
│ ├── bytes@2.1.0 
│ ├── content-type@1.0.4 
│ ├─┬ debug@2.2.0 
│ │ └── ms@0.7.1 
│ ├── depd@1.0.1 
│ ├─┬ http-errors@1.3.1 
│ │ ├── inherits@2.0.3 
│ │ └── statuses@1.4.0 
│ ├── iconv-lite@0.4.11 
│ ├─┬ on-finished@2.3.0 
│ │ └── ee-first@1.1.1 
│ ├── qs@4.0.0 
│ ├─┬ raw-body@2.1.7 
│ │ ├── bytes@2.4.0 
│ │ ├── iconv-lite@0.4.13 
│ │ └── unpipe@1.0.0 
│ └─┬ type-is@1.6.15 
│   ├── media-typer@0.3.0 
│   └── mime-types@2.1.17 
├─┬ chai@3.5.0 
│ ├── assertion-error@1.0.2 
│ ├─┬ deep-eql@0.1.3 
│ │ └── type-detect@0.1.1 
│ └── type-detect@1.0.0 
├─┬ chai-as-promised@6.0.0 
│ └── check-error@1.0.2 
├─┬ chai-http@3.0.0 
│ ├── cookiejar@2.0.6 
│ ├─┬ is-ip@1.0.0 
│ │ └── ip-regex@1.0.3 
│ ├── methods@1.1.2 
│ ├── qs@6.5.1 
│ └─┬ superagent@2.3.0 
│   ├── component-emitter@1.2.1 
│   ├── extend@3.0.1 
│   ├─┬ form-data@1.0.0-rc4 
│   │ └── async@1.5.2 
│   ├── formidable@1.1.1 
│   ├── mime@1.3.4 
│   ├── qs@6.5.1 
│   └─┬ readable-stream@2.2.7 
│     ├── buffer-shims@1.0.0 
│     ├── core-util-is@1.0.2 
│     ├── process-nextick-args@1.0.7 
│     ├── string_decoder@1.0.3 
│     └── util-deprecate@1.0.2 
├─┬ compression@1.6.2 
│ ├─┬ accepts@1.3.4 
│ │ └── negotiator@0.6.1 
│ ├── bytes@2.3.0 
│ ├─┬ compressible@2.0.12 
│ │ └── mime-db@1.30.0 
│ ├── on-headers@1.0.1 
│ └── vary@1.1.2 
├─┬ cors@2.8.3 
│ └── object-assign@4.1.1 
├─┬ eslint@3.19.0 
│ ├─┬ babel-code-frame@6.26.0 
│ │ └── js-tokens@3.0.2 
│ ├─┬ chalk@1.1.3 
│ │ ├── ansi-styles@2.2.1 
│ │ ├── has-ansi@2.0.0 
│ │ ├── strip-ansi@3.0.1 
│ │ └── supports-color@2.0.0 
│ ├─┬ concat-stream@1.6.0 
│ │ └── typedarray@0.0.6 
│ ├─┬ doctrine@2.0.0 
│ │ └── isarray@1.0.0 
│ ├─┬ escope@3.6.0 
│ │ ├─┬ es6-map@0.1.5 
│ │ │ ├── d@1.0.0 
│ │ │ ├── es5-ext@0.10.35 
│ │ │ ├── es6-iterator@2.0.3 
│ │ │ ├── es6-set@0.1.5 
│ │ │ ├── es6-symbol@3.1.1 
│ │ │ └── event-emitter@0.3.5 
│ │ ├── es6-weak-map@2.0.2 
│ │ └── esrecurse@4.2.0 
│ ├─┬ espree@3.5.1 
│ │ ├── acorn@5.1.2 
│ │ └─┬ acorn-jsx@3.0.1 
│ │   └── acorn@3.3.0 
│ ├── esquery@1.0.0 
│ ├── estraverse@4.2.0 
│ ├── esutils@2.0.2 
│ ├─┬ file-entry-cache@2.0.0 
│ │ └─┬ flat-cache@1.3.0 
│ │   ├── circular-json@0.3.3 
│ │   ├─┬ del@2.2.2 
│ │   │ ├─┬ globby@5.0.0 
│ │   │ │ ├─┬ array-union@1.0.2 
│ │   │ │ │ └── array-uniq@1.0.3 
│ │   │ │ └── arrify@1.0.1 
│ │   │ ├── is-path-cwd@1.0.0 
│ │   │ ├─┬ is-path-in-cwd@1.0.0 
│ │   │ │ └── is-path-inside@1.0.0 
│ │   │ ├── pify@2.3.0 
│ │   │ └── rimraf@2.6.2 
│ │   ├── graceful-fs@4.1.11 
│ │   └── write@0.2.1 
│ ├─┬ glob@7.1.2 
│ │ ├── fs.realpath@1.0.0 
│ │ ├─┬ inflight@1.0.6 
│ │ │ └── wrappy@1.0.2 
│ │ ├── once@1.4.0 
│ │ └── path-is-absolute@1.0.1 
│ ├── globals@9.18.0 
│ ├── ignore@3.3.7 
│ ├── imurmurhash@0.1.4 
│ ├─┬ inquirer@0.12.0 
│ │ ├── ansi-escapes@1.4.0 
│ │ ├── ansi-regex@2.1.1 
│ │ ├─┬ cli-cursor@1.0.2 
│ │ │ └─┬ restore-cursor@1.0.1 
│ │ │   ├── exit-hook@1.1.1 
│ │ │   └── onetime@1.1.0 
│ │ ├── cli-width@2.2.0 
│ │ ├── figures@1.7.0 
│ │ ├─┬ readline2@1.0.1 
│ │ │ ├── code-point-at@1.1.0 
│ │ │ ├─┬ is-fullwidth-code-point@1.0.0 
│ │ │ │ └── number-is-nan@1.0.1 
│ │ │ └── mute-stream@0.0.5 
│ │ ├── run-async@0.1.0 
│ │ ├── rx-lite@3.1.2 
│ │ ├── string-width@1.0.2 
│ │ └── through@2.3.8 
│ ├─┬ is-my-json-valid@2.16.1 
│ │ ├── generate-function@2.0.0 
│ │ ├─┬ generate-object-property@1.2.0 
│ │ │ └── is-property@1.0.2 
│ │ └── jsonpointer@4.0.1 
│ ├─┬ is-resolvable@1.0.0 
│ │ └── tryit@1.0.3 
│ ├─┬ js-yaml@3.10.0 
│ │ ├─┬ argparse@1.0.9 
│ │ │ └── sprintf-js@1.0.3 
│ │ └── esprima@4.0.0 
│ ├─┬ json-stable-stringify@1.0.1 
│ │ └── jsonify@0.0.0 
│ ├─┬ levn@0.3.0 
│ │ ├── prelude-ls@1.1.2 
│ │ └── type-check@0.3.2 
│ ├── lodash@4.17.4 
│ ├─┬ mkdirp@0.5.1 
│ │ └── minimist@0.0.8 
│ ├── natural-compare@1.4.0 
│ ├─┬ optionator@0.8.2 
│ │ ├── deep-is@0.1.3 
│ │ ├── fast-levenshtein@2.0.6 
│ │ └── wordwrap@1.0.0 
│ ├── path-is-inside@1.0.2 
│ ├── pluralize@1.2.1 
│ ├── progress@1.1.8 
│ ├─┬ require-uncached@1.0.3 
│ │ ├─┬ caller-path@0.1.0 
│ │ │ └── callsites@0.2.0 
│ │ └── resolve-from@1.0.1 
│ ├─┬ shelljs@0.7.8 
│ │ ├── interpret@1.0.4 
│ │ └── rechoir@0.6.2 
│ ├── strip-bom@3.0.0 
│ ├── strip-json-comments@2.0.1 
│ ├─┬ table@3.8.3 
│ │ ├─┬ ajv@4.11.8 
│ │ │ └── co@4.6.0 
│ │ ├── ajv-keywords@1.5.1 
│ │ ├── slice-ansi@0.0.4 
│ │ └─┬ string-width@2.1.1 
│ │   ├── is-fullwidth-code-point@2.0.0 
│ │   └─┬ strip-ansi@4.0.0 
│ │     └── ansi-regex@3.0.0 
│ ├── text-table@0.2.0 
│ └─┬ user-home@2.0.0 
│   └── os-homedir@1.0.2 
├── eslint-config-airbnb-base@11.1.3 
├─┬ eslint-plugin-import@2.2.0 
│ ├── builtin-modules@1.1.1 
│ ├── contains-path@0.1.0 
│ ├── doctrine@1.5.0 
│ ├─┬ eslint-import-resolver-node@0.2.3 
│ │ └─┬ resolve@1.5.0 
│ │   └── path-parse@1.0.5 
│ ├─┬ eslint-module-utils@2.1.1 
│ │ ├─┬ debug@2.6.9 
│ │ │ └── ms@2.0.0 
│ │ └── pkg-dir@1.0.0 
│ ├─┬ has@1.0.1 
│ │ └── function-bind@1.1.1 
│ ├── lodash.cond@4.5.2 
│ ├─┬ minimatch@3.0.4 
│ │ └─┬ brace-expansion@1.1.8 
│ │   ├── balanced-match@1.0.0 
│ │   └── concat-map@0.0.1 
│ └─┬ pkg-up@1.0.0 
│   └─┬ find-up@1.1.2 
│     ├── path-exists@2.1.0 
│     └─┬ pinkie-promise@2.0.1 
│       └── pinkie@2.0.4 
├─┬ express@4.15.2 
│ ├── array-flatten@1.1.1 
│ ├── content-disposition@0.5.2 
│ ├── cookie@0.3.1 
│ ├── cookie-signature@1.0.6 
│ ├─┬ debug@2.6.1 
│ │ └── ms@0.7.2 
│ ├── depd@1.1.1 
│ ├── encodeurl@1.0.1 
│ ├── escape-html@1.0.3 
│ ├── etag@1.8.1 
│ ├─┬ finalhandler@1.0.6 
│ │ ├─┬ debug@2.6.9 
│ │ │ └── ms@2.0.0 
│ │ └── statuses@1.3.1 
│ ├── fresh@0.5.0 
│ ├── merge-descriptors@1.0.1 
│ ├── parseurl@1.3.2 
│ ├── path-to-regexp@0.1.7 
│ ├─┬ proxy-addr@1.1.5 
│ │ ├── forwarded@0.1.2 
│ │ └── ipaddr.js@1.4.0 
│ ├── qs@6.4.0 
│ ├── range-parser@1.2.0 
│ ├─┬ send@0.15.1 
│ │ ├── debug@2.6.1 
│ │ ├── depd@1.1.1 
│ │ ├── destroy@1.0.4 
│ │ ├── http-errors@1.6.2 
│ │ ├── ms@0.7.2 
│ │ └── statuses@1.3.1 
│ ├── serve-static@1.12.1 
│ ├── setprototypeof@1.0.3 
│ ├── statuses@1.3.1 
│ └── utils-merge@1.0.0 
├─┬ express-boom@2.0.0 
│ └─┬ boom@3.2.2 
│   └── hoek@4.2.0 
├─┬ helmet@3.8.2 
│ ├─┬ connect@3.6.5 
│ │ ├─┬ debug@2.6.9 
│ │ │ └── ms@2.0.0 
│ │ └── utils-merge@1.0.1 
│ ├── dns-prefetch-control@0.1.0 
│ ├── dont-sniff-mimetype@1.0.0 
│ ├── expect-ct@0.1.0 
│ ├── frameguard@3.0.0 
│ ├─┬ helmet-csp@2.5.1 
│ │ ├── camelize@1.0.0 
│ │ ├─┬ content-security-policy-builder@1.1.0 
│ │ │ └── dashify@0.2.2 
│ │ ├── dasherize@2.0.0 
│ │ ├── lodash.reduce@4.6.0 
│ │ └── platform@1.3.4 
│ ├── hide-powered-by@1.0.0 
│ ├── hpkp@2.0.0 
│ ├── hsts@2.1.0 
│ ├── ienoopen@1.0.0 
│ ├── nocache@2.0.0 
│ ├── referrer-policy@1.1.0 
│ └── x-xss-protection@1.0.0 
├─┬ jsonld@0.4.9 
│ ├── es6-promise@2.3.0 
│ ├── pkginfo@0.4.1 
│ ├─┬ request@2.83.0 
│ │ ├── aws-sign2@0.7.0 
│ │ ├── aws4@1.6.0 
│ │ ├── caseless@0.12.0 
│ │ ├─┬ combined-stream@1.0.5 
│ │ │ └── delayed-stream@1.0.0 
│ │ ├── forever-agent@0.6.1 
│ │ ├─┬ form-data@2.3.1 
│ │ │ └── asynckit@0.4.0 
│ │ ├─┬ har-validator@5.0.3 
│ │ │ ├─┬ ajv@5.3.0 
│ │ │ │ ├── fast-deep-equal@1.0.0 
│ │ │ │ ├── fast-json-stable-stringify@2.0.0 
│ │ │ │ └── json-schema-traverse@0.3.1 
│ │ │ └── har-schema@2.0.0 
│ │ ├─┬ hawk@6.0.2 
│ │ │ ├── boom@4.3.1 
│ │ │ ├─┬ cryptiles@3.1.2 
│ │ │ │ └── boom@5.2.0 
│ │ │ └── sntp@2.1.0 
│ │ ├─┬ http-signature@1.2.0 
│ │ │ ├── assert-plus@1.0.0 
│ │ │ ├─┬ jsprim@1.4.1 
│ │ │ │ ├── extsprintf@1.3.0 
│ │ │ │ ├── json-schema@0.2.3 
│ │ │ │ └── verror@1.10.0 
│ │ │ └─┬ sshpk@1.13.1 
│ │ │   ├── asn1@0.2.3 
│ │ │   ├── bcrypt-pbkdf@1.0.1 
│ │ │   ├── dashdash@1.14.1 
│ │ │   ├── ecc-jsbn@0.1.1 
│ │ │   ├── getpass@0.1.7 
│ │ │   ├── jsbn@0.1.1 
│ │ │   └── tweetnacl@0.14.5 
│ │ ├── is-typedarray@1.0.0 
│ │ ├── isstream@0.1.2 
│ │ ├── json-stringify-safe@5.0.1 
│ │ ├── oauth-sign@0.8.2 
│ │ ├── performance-now@2.1.0 
│ │ ├── qs@6.5.1 
│ │ ├── safe-buffer@5.1.1 
│ │ ├── stringstream@0.0.5 
│ │ ├─┬ tough-cookie@2.3.3 
│ │ │ └── punycode@1.4.1 
│ │ ├── tunnel-agent@0.6.0 
│ │ └── uuid@3.1.0 
│ └── xmldom@0.1.19 
├─┬ jsonwebtoken@8.1.0 
│ ├─┬ jws@3.1.4 
│ │ ├── base64url@2.0.0 
│ │ └─┬ jwa@1.1.5 
│ │   ├── buffer-equal-constant-time@1.0.1 
│ │   └── ecdsa-sig-formatter@1.0.9 
│ ├── lodash.includes@4.3.0 
│ ├── lodash.isboolean@3.0.3 
│ ├── lodash.isinteger@4.0.4 
│ ├── lodash.isnumber@3.0.3 
│ ├── lodash.isplainobject@4.0.6 
│ ├── lodash.isstring@4.0.1 
│ ├── lodash.once@4.1.1 
│ ├── ms@2.0.0 
│ └── xtend@4.0.1 
├── lodash@4.17.4 
├─┬ mocha@3.3.0 
│ ├── browser-stdout@1.3.0 
│ ├─┬ commander@2.9.0 
│ │ └── graceful-readlink@1.0.1 
│ ├─┬ debug@2.6.0 
│ │ └── ms@0.7.2 
│ ├── diff@3.2.0 
│ ├── escape-string-regexp@1.0.5 
│ ├── glob@7.1.1 
│ ├── growl@1.9.2 
│ ├── json3@3.3.2 
│ ├─┬ lodash.create@3.1.1 
│ │ ├─┬ lodash._baseassign@3.2.0 
│ │ │ ├── lodash._basecopy@3.0.1 
│ │ │ └─┬ lodash.keys@3.1.2 
│ │ │   ├── lodash._getnative@3.9.1 
│ │ │   ├── lodash.isarguments@3.1.0 
│ │ │   └── lodash.isarray@3.0.4 
│ │ ├── lodash._basecreate@3.0.3 
│ │ └── lodash._isiterateecall@3.0.9 
│ └─┬ supports-color@3.1.2 
│   └── has-flag@1.0.0 
├─┬ mongoose@4.12.1 
│ ├── async@2.1.4 
│ ├── bson@1.0.4 
│ ├── hooks-fixed@2.0.0 
│ ├── kareem@1.5.0 
│ ├─┬ mongodb@2.2.31 
│ │ ├── es6-promise@3.2.1 
│ │ └─┬ mongodb-core@2.1.15 
│ │   └─┬ require_optional@1.0.1 
│ │     └── resolve-from@2.0.0 
│ ├── mpath@0.3.0 
│ ├── mpromise@0.5.5 
│ ├─┬ mquery@2.3.2 
│ │ ├── bluebird@3.5.1 
│ │ ├─┬ debug@2.6.9 
│ │ │ └── ms@2.0.0 
│ │ └── sliced@0.0.5 
│ ├── ms@2.0.0 
│ ├── muri@1.2.2 
│ ├── regexp-clone@0.0.1 
│ └── sliced@1.0.1 
├─┬ nodemon@1.11.0 
│ ├─┬ chokidar@1.7.0 
│ │ ├─┬ anymatch@1.3.2 
│ │ │ ├─┬ micromatch@2.3.11 
│ │ │ │ ├─┬ arr-diff@2.0.0 
│ │ │ │ │ └── arr-flatten@1.1.0 
│ │ │ │ ├── array-unique@0.2.1 
│ │ │ │ ├─┬ braces@1.8.5 
│ │ │ │ │ ├─┬ expand-range@1.8.2 
│ │ │ │ │ │ └─┬ fill-range@2.2.3 
│ │ │ │ │ │   ├── is-number@2.1.0 
│ │ │ │ │ │   ├── isobject@2.1.0 
│ │ │ │ │ │   ├─┬ randomatic@1.1.7 
│ │ │ │ │ │   │ ├─┬ is-number@3.0.0 
│ │ │ │ │ │   │ │ └── kind-of@3.2.2 
│ │ │ │ │ │   │ └── kind-of@4.0.0 
│ │ │ │ │ │   └── repeat-string@1.6.1 
│ │ │ │ │ ├── preserve@0.2.0 
│ │ │ │ │ └── repeat-element@1.1.2 
│ │ │ │ ├─┬ expand-brackets@0.1.5 
│ │ │ │ │ └── is-posix-bracket@0.1.1 
│ │ │ │ ├── extglob@0.3.2 
│ │ │ │ ├── filename-regex@2.0.1 
│ │ │ │ ├─┬ kind-of@3.2.2 
│ │ │ │ │ └── is-buffer@1.1.6 
│ │ │ │ ├─┬ object.omit@2.0.1 
│ │ │ │ │ ├─┬ for-own@0.1.5 
│ │ │ │ │ │ └── for-in@1.0.2 
│ │ │ │ │ └── is-extendable@0.1.1 
│ │ │ │ ├─┬ parse-glob@3.0.4 
│ │ │ │ │ ├── glob-base@0.3.0 
│ │ │ │ │ └── is-dotfile@1.0.3 
│ │ │ │ └─┬ regex-cache@0.4.4 
│ │ │ │   └─┬ is-equal-shallow@0.1.3 
│ │ │ │     └── is-primitive@2.0.0 
│ │ │ └─┬ normalize-path@2.1.1 
│ │ │   └── remove-trailing-separator@1.1.0 
│ │ ├── async-each@1.0.1 
│ │ ├── glob-parent@2.0.0 
│ │ ├─┬ is-binary-path@1.0.1 
│ │ │ └── binary-extensions@1.10.0 
│ │ ├─┬ is-glob@2.0.1 
│ │ │ └── is-extglob@1.0.0 
│ │ └─┬ readdirp@2.1.0 
│ │   └── set-immediate-shim@1.0.1 
│ ├── es6-promise@3.3.1 
│ ├── ignore-by-default@1.0.1 
│ ├─┬ lodash.defaults@3.1.2 
│ │ ├─┬ lodash.assign@3.2.0 
│ │ │ └─┬ lodash._createassigner@3.1.1 
│ │ │   └── lodash._bindcallback@3.0.1 
│ │ └── lodash.restparam@3.6.1 
│ ├─┬ ps-tree@1.1.0 
│ │ └─┬ event-stream@3.3.4 
│ │   ├── duplexer@0.1.1 
│ │   ├── from@0.1.7 
│ │   ├── map-stream@0.1.0 
│ │   ├── pause-stream@0.0.11 
│ │   ├── split@0.3.3 
│ │   └── stream-combiner@0.0.4 
│ ├─┬ touch@1.0.0 
│ │ └─┬ nopt@1.0.10 
│ │   └── abbrev@1.1.1 
│ ├── undefsafe@0.0.3 
│ └─┬ update-notifier@0.5.0 
│   ├─┬ configstore@1.4.0 
│   │ ├── os-tmpdir@1.0.2 
│   │ ├── osenv@0.1.4 
│   │ ├── uuid@2.0.3 
│   │ ├─┬ write-file-atomic@1.3.4 
│   │ │ └── slide@1.1.6 
│   │ └── xdg-basedir@2.0.0 
│   ├── is-npm@1.0.0 
│   ├─┬ latest-version@1.0.1 
│   │ └─┬ package-json@1.2.0 
│   │   ├─┬ got@3.3.1 
│   │   │ ├─┬ duplexify@3.5.1 
│   │   │ │ ├── end-of-stream@1.4.0 
│   │   │ │ └── stream-shift@1.0.0 
│   │   │ ├── infinity-agent@2.0.3 
│   │   │ ├── is-redirect@1.0.0 
│   │   │ ├── is-stream@1.1.0 
│   │   │ ├── lowercase-keys@1.0.0 
│   │   │ ├── nested-error-stacks@1.0.2 
│   │   │ ├── object-assign@3.0.0 
│   │   │ ├── prepend-http@1.0.4 
│   │   │ ├── read-all-stream@3.1.0 
│   │   │ └── timed-out@2.0.0 
│   │   └─┬ registry-url@3.1.0 
│   │     └─┬ rc@1.2.2 
│   │       ├── deep-extend@0.4.2 
│   │       ├── ini@1.3.4 
│   │       └── minimist@1.2.0 
│   ├─┬ repeating@1.1.3 
│   │ └── is-finite@1.0.2 
│   ├─┬ semver-diff@2.1.0 
│   │ └── semver@5.4.1 
│   └── string-length@1.0.1 
├─┬ nyc@10.3.2 
│ ├── archy@1.0.0 
│ ├── arrify@1.0.1 
│ ├─┬ caching-transform@1.0.1 
│ │ └─┬ write-file-atomic@1.3.4 
│ │   ├── graceful-fs@4.1.11 
│ │   ├── imurmurhash@0.1.4 
│ │   └── slide@1.1.6 
│ ├── convert-source-map@1.5.0 
│ ├── debug-log@1.0.1 
│ ├─┬ default-require-extensions@1.0.0 
│ │ └─┬ strip-bom@2.0.0 
│ │   └── is-utf8@0.2.1 
│ ├─┬ find-cache-dir@0.1.1 
│ │ ├── commondir@1.0.1 
│ │ └── pkg-dir@1.0.0 
│ ├─┬ find-up@1.1.2 
│ │ ├── path-exists@2.1.0 
│ │ └─┬ pinkie-promise@2.0.1 
│ │   └── pinkie@2.0.4 
│ ├─┬ foreground-child@1.5.6 
│ │ └─┬ cross-spawn@4.0.2 
│ │   └─┬ lru-cache@4.0.2 
│ │     ├── pseudomap@1.0.2 
│ │     └── yallist@2.1.2 
│ ├─┬ glob@7.1.1 
│ │ ├── fs.realpath@1.0.0 
│ │ ├─┬ inflight@1.0.6 
│ │ │ └── wrappy@1.0.2 
│ │ ├── inherits@2.0.3 
│ │ ├─┬ minimatch@3.0.3 
│ │ │ └─┬ brace-expansion@1.1.7 
│ │ │   ├── balanced-match@0.4.2 
│ │ │   └── concat-map@0.0.1 
│ │ ├── once@1.4.0 
│ │ └── path-is-absolute@1.0.1 
│ ├── istanbul-lib-coverage@1.1.0 
│ ├─┬ istanbul-lib-hook@1.0.6 
│ │ └── append-transform@0.4.0 
│ ├─┬ istanbul-lib-instrument@1.7.1 
│ │ ├─┬ babel-generator@6.24.1 
│ │ │ ├── babel-messages@6.23.0 
│ │ │ ├─┬ babel-runtime@6.23.0 
│ │ │ │ ├── core-js@2.4.1 
│ │ │ │ └── regenerator-runtime@0.10.5 
│ │ │ ├─┬ detect-indent@4.0.0 
│ │ │ │ └─┬ repeating@2.0.1 
│ │ │ │   └── is-finite@1.0.2 
│ │ │ ├── jsesc@1.3.0 
│ │ │ └── trim-right@1.0.1 
│ │ ├── babel-template@6.24.1 
│ │ ├─┬ babel-traverse@6.24.1 
│ │ │ ├─┬ babel-code-frame@6.22.0 
│ │ │ │ ├─┬ chalk@1.1.3 
│ │ │ │ │ ├── ansi-styles@2.2.1 
│ │ │ │ │ ├── escape-string-regexp@1.0.5 
│ │ │ │ │ ├── has-ansi@2.0.0 
│ │ │ │ │ └── supports-color@2.0.0 
│ │ │ │ └── js-tokens@3.0.1 
│ │ │ ├── globals@9.17.0 
│ │ │ └─┬ invariant@2.2.2 
│ │ │   └── loose-envify@1.3.1 
│ │ ├─┬ babel-types@6.24.1 
│ │ │ ├── esutils@2.0.2 
│ │ │ └── to-fast-properties@1.0.3 
│ │ ├── babylon@6.17.0 
│ │ └── semver@5.3.0 
│ ├─┬ istanbul-lib-report@1.1.0 
│ │ ├── path-parse@1.0.5 
│ │ └─┬ supports-color@3.2.3 
│ │   └── has-flag@1.0.0 
│ ├─┬ istanbul-lib-source-maps@1.2.0 
│ │ ├─┬ debug@2.6.6 
│ │ │ └── ms@0.7.3 
│ │ └── source-map@0.5.6 
│ ├─┬ istanbul-reports@1.1.0 
│ │ └─┬ handlebars@4.0.8 
│ │   ├── async@1.5.2 
│ │   ├─┬ optimist@0.6.1 
│ │   │ └── wordwrap@0.0.3 
│ │   ├─┬ source-map@0.4.4 
│ │   │ └── amdefine@1.0.1 
│ │   └─┬ uglify-js@2.8.22 
│ │     ├── uglify-to-browserify@1.0.2 
│ │     └─┬ yargs@3.10.0 
│ │       ├── camelcase@1.2.1 
│ │       ├─┬ cliui@2.1.0 
│ │       │ ├─┬ center-align@0.1.3 
│ │       │ │ ├─┬ align-text@0.1.4 
│ │       │ │ │ └── longest@1.0.1 
│ │       │ │ └── lazy-cache@1.0.4 
│ │       │ ├── right-align@0.1.3 
│ │       │ └── wordwrap@0.0.2 
│ │       └── window-size@0.1.0 
│ ├─┬ md5-hex@1.3.0 
│ │ └── md5-o-matic@0.1.1 
│ ├── merge-source-map@1.0.3 
│ ├─┬ micromatch@2.3.11 
│ │ ├─┬ arr-diff@2.0.0 
│ │ │ └── arr-flatten@1.0.3 
│ │ ├── array-unique@0.2.1 
│ │ ├─┬ braces@1.8.5 
│ │ │ ├─┬ expand-range@1.8.2 
│ │ │ │ └─┬ fill-range@2.2.3 
│ │ │ │   ├── is-number@2.1.0 
│ │ │ │   ├─┬ isobject@2.1.0 
│ │ │ │   │ └── isarray@1.0.0 
│ │ │ │   ├── randomatic@1.1.6 
│ │ │ │   └── repeat-string@1.6.1 
│ │ │ ├── preserve@0.2.0 
│ │ │ └── repeat-element@1.1.2 
│ │ ├─┬ expand-brackets@0.1.5 
│ │ │ └── is-posix-bracket@0.1.1 
│ │ ├── extglob@0.3.2 
│ │ ├── filename-regex@2.0.1 
│ │ ├── is-extglob@1.0.0 
│ │ ├── is-glob@2.0.1 
│ │ ├─┬ kind-of@3.2.0 
│ │ │ └── is-buffer@1.1.5 
│ │ ├─┬ normalize-path@2.1.1 
│ │ │ └── remove-trailing-separator@1.0.1 
│ │ ├─┬ object.omit@2.0.1 
│ │ │ ├─┬ for-own@0.1.5 
│ │ │ │ └── for-in@1.0.2 
│ │ │ └── is-extendable@0.1.1 
│ │ ├─┬ parse-glob@3.0.4 
│ │ │ ├─┬ glob-base@0.3.0 
│ │ │ │ └── glob-parent@2.0.0 
│ │ │ └── is-dotfile@1.0.2 
│ │ └─┬ regex-cache@0.4.3 
│ │   ├── is-equal-shallow@0.1.3 
│ │   └── is-primitive@2.0.0 
│ ├─┬ mkdirp@0.5.1 
│ │ └── minimist@0.0.8 
│ ├── resolve-from@2.0.0 
│ ├── rimraf@2.6.1 
│ ├── signal-exit@3.0.2 
│ ├─┬ spawn-wrap@1.2.4 
│ │ ├── os-homedir@1.0.2 
│ │ └── signal-exit@2.1.2 
│ ├─┬ test-exclude@4.1.0 
│ │ ├── object-assign@4.1.1 
│ │ ├─┬ read-pkg-up@1.0.1 
│ │ │ └─┬ read-pkg@1.1.0 
│ │ │   ├─┬ load-json-file@1.1.0 
│ │ │   │ ├─┬ parse-json@2.2.0 
│ │ │   │ │ └─┬ error-ex@1.3.1 
│ │ │   │ │   └── is-arrayish@0.2.1 
│ │ │   │ └── pify@2.3.0 
│ │ │   ├─┬ normalize-package-data@2.3.8 
│ │ │   │ ├── hosted-git-info@2.4.2 
│ │ │   │ ├─┬ is-builtin-module@1.0.0 
│ │ │   │ │ └── builtin-modules@1.1.1 
│ │ │   │ └─┬ validate-npm-package-license@3.0.1 
│ │ │   │   ├─┬ spdx-correct@1.0.2 
│ │ │   │   │ └── spdx-license-ids@1.2.2 
│ │ │   │   └── spdx-expression-parse@1.0.4 
│ │ │   └── path-type@1.1.0 
│ │ └── require-main-filename@1.0.1 
│ ├─┬ yargs@7.1.0 
│ │ ├── camelcase@3.0.0 
│ │ ├─┬ cliui@3.2.0 
│ │ │ └── wrap-ansi@2.1.0 
│ │ ├── decamelize@1.2.0 
│ │ ├── get-caller-file@1.0.2 
│ │ ├─┬ os-locale@1.4.0 
│ │ │ └─┬ lcid@1.0.0 
│ │ │   └── invert-kv@1.0.0 
│ │ ├── require-directory@2.1.1 
│ │ ├── set-blocking@2.0.0 
│ │ ├─┬ string-width@1.0.2 
│ │ │ ├── code-point-at@1.1.0 
│ │ │ ├─┬ is-fullwidth-code-point@1.0.0 
│ │ │ │ └── number-is-nan@1.0.1 
│ │ │ └─┬ strip-ansi@3.0.1 
│ │ │   └── ansi-regex@2.1.1 
│ │ ├── which-module@1.0.0 
│ │ └── y18n@3.2.1 
│ └─┬ yargs-parser@5.0.0 
│   └── camelcase@3.0.0 
├─┬ sinon@2.3.4 
│ ├── formatio@1.2.0 
│ ├── lolex@1.6.0 
│ ├── native-promise-only@0.8.1 
│ ├─┬ path-to-regexp@1.7.0 
│ │ └── isarray@0.0.1 
│ ├── samsam@1.3.0 
│ ├── text-encoding@0.6.4 
│ └── type-detect@4.0.3 
└─┬ which@1.2.14 
  └── isexe@2.0.0 

npm WARN optional Skipping failed optional dependency /chokidar/fsevents:
npm WARN notsup Not compatible with your operating system or architecture: fsevents@1.1.2


INSTALL NODEJS 
sudo apt install curl
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs




cd /home/bob/Desktop/MEMORIAE/memoriae-api/src/config/environments
p src/config/environments/environments.json.example development.json
cp src/config/environments/environments.json.example test.json
cp src/config/environments/environments.json.example production.json





