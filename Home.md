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
<h3>
<a id="user-content-avoid-using-sudo-for-running-docker-command" class="anchor" href="#avoid-using-sudo-for-running-docker-command" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Avoid using sudo for running docker command</h3>
<pre><code>sudo usermod -aG docker $USER
</code></pre>
<p>Close the terminal or might need laptop restart to take this effect</p>
<h3>
<a id="user-content-get-ready-for-dockerizing-applications" class="anchor" href="#get-ready-for-dockerizing-applications" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Get ready for dockerizing applications</h3>
<p>[You might need to run docker commands using <code>sudo</code>.]</p>