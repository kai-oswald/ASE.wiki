For Backend-dependencies-Management we are using `npm`,  
for Frontend we are using `bower`.

# Simple way to install new Dependencies:

For this, you must have node and npm installed on your host-machine.  
  
1. Install bower: `npm install -g bower`
2. Go to the project-root (ASE/node)  
2.1 Install new node module: `npm install modulename --save`  
2.2 Install new bower module: `bower install modulename --save`  
3. Restart vagrant  

# Harder way to install new Dependencies:
  
1. Install any kind of ssh-agent, easiest way is to install openssh via cygwin  
2. Go to project-root (ASE)  
3. Open cmd  
4. Login to machine: `vagrant ssh`  
5. Go to Project-directory: `cd /var/www`  
5.1 Install new node module: `npm install modulename --save`  
5.2 Install new bower module: `bower install modulename --save`  
6. Exit machine `exit`  
7. Restart Vagrant  