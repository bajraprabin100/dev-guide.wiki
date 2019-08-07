Docker Installation
Dockerizing projects
Things to consider:

* Be sure to ask for permission on github projects you need
* Add your ssh key to github
* Generate ssh key using command ssh-keygen -t rsa
* Add public key to github. Get public key by cat ~/.ssh/id_rsa.pub
* Stop the external services running on your system. That could be nginx, apache2, mysql, redis, mongo. Otherwise, there could be port conflict.

Install docker
For installing latest release and for other systems, follow the <a href="https://docs.docker.com/install/linux/docker-ce/ubuntu/">installation guide</a>

Install docker compose

<p>Follow installation guide on <a href="https://docs.docker.com/compose/install/" rel="nofollow">docker-compose site</a> to get updated version.</p>
<pre><code>sudo curl -L https://github.com/docker/compose/releases/download/1.23.2/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
</code></pre>
<pre><code>sudo chmod +x /usr/local/bin/docker-compose

</code></pre>