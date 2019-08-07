Docker Installation
priosshrsth edited this page on Apr 1 · 46 revisions
Dockerizing projects
Things to consider:

Be sure to ask for permission on github projects you need
Add your ssh key to github
Generate ssh key using command ssh-keygen -t rsa
Add public key to github. Get public key by cat ~/.ssh/id_rsa.pub
Stop the external services running on your system. That could be nginx, apache2, mysql, redis, mongo. Otherwise, there could be port conflict.

Install docker
For installing latest release and for other systems, follow the <a href="https://docs.docker.com/install/linux/docker-ce/ubuntu/">installation guide</a>