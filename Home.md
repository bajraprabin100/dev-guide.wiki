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
<ul>
<li>Stop <strong>Mysql</strong>, <strong>Apache</strong> and <strong>Mongo</strong>. (aka stop MAMPS for Mac users). The ports might interfere with the docker services and also it might seem like things are working with docker but actually will be working with old services.</li>
</ul>
<ol>
<li>For the very first time, run</li>
</ol>
<pre><code>sudo docker network create pagevamp
</code></pre>
<ol start="2">
<li>Create volume for shared cache</li>
</ol>
<pre><code>sudo docker volume create --name CacheVolume
</code></pre>
<ol start="3">
<li>Create a directory for ssl certificates</li>
</ol>
<pre><code>sudo mkdir /var/run/certs
</code></pre>
<ol start="4">
<li>Generate self signed ssl certificate</li>
</ol>
<pre><code>sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /var/run/certs/pagevamp.pv.key -out /var/run/certs/pagevamp.pv.crt
</code></pre>
<h3>
<a id="user-content-start-dockerizing" class="anchor" href="#start-dockerizing" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Start dockerizing</h3>
<ol>
<li>
<p>Pull all the repositories which you might need in the folder you have permission(<code>ls -al</code> to check folder permission, if <code>root</code> is the owner, run <code>sudo chown -R {{user}}:{{group}} /path/to/clone</code>):</p>
<ul>
<li><a href="https://github.com/pagevamp/docker-dev">Docker Services</a></li>
<li><a href="https://github.com/pagevamp/pagevamp-api">Pagevamp Api</a></li>
<li><a href="https://github.com/pagevamp/preview">Pagevamp App</a></li>
<li><a href="https://github.com/pagevamp/theme-builder">Builder</a></li>
<li><a href="https://github.com/pagevamp/pagevamp">Pagevamp</a></li>
<li><a href="https://github.com/pagevamp/homepage">Homepage</a></li>
<li><a href="https://github.com/pagevamp/seo-node">seo-node</a></li>
<li><a href="https://github.com/pagevamp/sites-go">sites-go</a></li>
</ul>
</li>
<li>
<p>In the docker dev folder, cd into services folder and run these commands.<br>
Note: running <code>docker-compose up</code> for the first time takes time.</p>
<pre><code>$ cd &lt;path/to/docker-dev/repo&gt;
$ cd services
$ docker-compose up -d
</code></pre>
</li>
<li>
<p>After the service docker completes build. Go to pagevamp repo and do <code>docker-compose up</code>. It might take some time to pull image for first time.</p>
<ul>
<li>Run these commands</li>
</ul>
<pre><code>$ cd &lt;path/to/pagevamp/repo&gt;
$ cp .env.example .env
$ docker-compose up -d
$ mkdir logs
$ touch homepages/logs/homepage.log
$ chmod -R 777 homepages/logs/homepage.log
$ mkdir cache
$ chmod -R 777 homepages/cache
</code></pre>
<ul>
<li>Change the config in <code>.env</code>. change, <code>MYSQL_HOST</code> to <code>mysql</code>
</li>
</ul>
</li>
<li>
<p>Go to pagevamp api repo and do compose-up. Make sure services docker has completed build before following this.</p>
<ul>
<li>Run these commands</li>
</ul>
<pre><code>$ cd &lt;path/to/pagevamp-api/repo&gt;
$ cp .env.example .env
$ docker-compose up -d
$ mkdir public/uploads
$ chmod -R 777 public/uploads
$ chmod -R 777 storage
$ chmod -R 777 bootstrap/cache
$ docker exec -i api.pagevamp.pv composer install
$ docker exec -i api.pagevamp.pv php artisan key:generate
</code></pre>
<ul>
<li>Change the config in <code>.env</code>. change, <code>DB_HOST</code> to <code>mysql</code>, change <code>MONGO_DB_HOST</code> to <code>mongo</code>.</li>
</ul>
</li>
<li>
<p>Go to builder repo and do compose-up. Make sure services docker has completed build before following this.</p>
<ul>
<li>Run these commands</li>
</ul>
<pre><code>$ cd &lt;path/to/theme-builder/repo&gt;
$ cp .env.example .env
$ docker-compose up -d
$ chmod -R 777 storage
$ chmod -R 777 bootstrap/cache
$ docker exec -i build.pagevamp.pv composer install
$ docker exec -i build.pagevamp.pv php artisan key:generate
</code></pre>
<ul>
<li>Change the config in <code>.env</code>. change, <code>DB_HOST</code> to <code>mysql</code>, change <code>MONGO_DB_HOST</code> to <code>mongo</code>.</li>
</ul>
</li>
<li>
<p>Go to app repo and do compose-up. Make sure services docker has completed build before following this.</p>
<ul>
<li>Run these commands</li>
</ul>
<pre><code>$ cd &lt;path/to/pagevamp-preview/repo&gt;
$ docker-compose up
$ cp .env.example .env
</code></pre>
</li>
<li>
<p>Go to homepage repo and do compose-up. Make sure services docker has completed build before following this.</p>
<ul>
<li>Run these commands</li>
</ul>
<pre><code>$ cd &lt;path/to/homepage/repo&gt;
$ docker-compose up
$ cp .env.example .env
$ docker exec -i home.pagevamp.pv composer install
$ chmod -R 777 logs/homepage.log
</code></pre>
</li>
<li>
<p>Go to seo-node repo and do compose-up. Make sure services docker has completed build before following this.</p>
<ul>
<li>Run these commands</li>
</ul>
<pre><code>$ cd &lt;path/to/seo-node/repo&gt;
$ cp .env.example .env
$ docker-compose up
</code></pre>
</li>
<li>
<p>Go to sites-go repo and do compose-up. Make sure services docker has completed build before following this.</p>
<ul>
<li>Run these commands</li>
</ul>
<pre><code>$ cd &lt;path/to/sites-go/repo&gt;
$ docker-compose up
</code></pre>
</li>
</ol>
<h4>
<a id="user-content-update-etchosts-file" class="anchor" href="#update-etchosts-file" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Update <code>/etc/hosts</code> file:</h4>
<pre><code>127.0.0.1 build.pagevamp.pv

127.0.0.1 phpmyadmin.local

127.0.0.1 app.pagevamp.pv

127.0.0.1 pagevamp.pv

127.0.0.1 api.pagevamp.pv

127.0.0.1 home.pagevamp.pv

127.0.0.1 seo.pagevamp.pv

</code></pre>
<h3>
<a id="user-content-conclusion" class="anchor" href="#conclusion" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Conclusion:</h3>
<p>If you run these steps, you should be able to see:</p>
<ol>
<li>
<a href="http://home.pagevamp.pv" rel="nofollow">home.pagevamp.pv</a> should show, pagevamp website</li>
<li>
<a href="http://api.pagevamp.pv" rel="nofollow">api.pagevamp.pv</a> should show, pagevamp api.</li>
<li>
<a href="http://build.pagevamp.pv" rel="nofollow">build.pagevamp.pv</a> should show. There is a health check route <a href="http://build.pagevamp.pv/healthz" rel="nofollow">build.pagevamp.pv/healthz</a>. this should return 200 OK.</li>
<li>
<a href="http://app.pagevamp.pv" rel="nofollow">app.pagevamp.pv</a> should show preview</li>
</ol>
<p>And also the the credentials. which for most users is the same, but just to let everyone know.</p>
<h4>
<a id="user-content-mysql" class="anchor" href="#mysql" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Mysql:</h4>
<ul>
<li>host: mysql</li>
<li>database: pagevamp</li>
<li>port : 3306</li>
<li>username : root</li>
<li>password : root</li>
</ul>
<h4>
<a id="user-content-mongo" class="anchor" href="#mongo" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Mongo:</h4>
<ul>
<li>host: mongo</li>
<li>database: pagevamp</li>
<li>username :</li>
<li>password :</li>
<li>post : 27017</li>
</ul>
<h4>
<a id="user-content-redis" class="anchor" href="#redis" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Redis:</h4>
<ul>
<li>host : redis</li>
<li>port: 6379</li>
<li>username :</li>
<li>password :</li>
</ul>
<h1>
<a id="user-content-note" class="anchor" href="#note" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Note</h1>
<ul>
<li>dbimport might not work due to zsh so use <code>docker exec -i mysql mysql -uroot -proot pagevamp &lt; /path/to/file.sql</code> to import the sql file</li>
<li>to run composer commands for e.g <code>sudo docker exec -i 'api.pagevamp.dev' composer install</code>
</li>
<li>to run artisan commands for e.g <code>sudo docker exec -i 'api.pagevamp.dev' php artisan font:add-font-key</code>
</li>
<li>Adding multiple Domains/Virtual host on docker-compose.yml
eg: <code>VIRTUAL_HOST=pagevamp.dev,pmbcreates.dev</code>
</li>
</ul>
<h1>
<a id="user-content-probable-issue" class="anchor" href="#probable-issue" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Probable Issue</h1>
<ul>
<li>You might get permission issue to create static html files. Solve this using:
<code>docker exec -i build.pagevamp.dev chown -R www-data:www-data public/sites</code>
</li>
</ul>
<h3>
<a id="user-content-viewing-logs-of-container" class="anchor" href="#viewing-logs-of-container" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Viewing logs of container</h3>
<p>Suppose you want to view nginx error log of <code>app.pagevamp.pv</code>, enter command:</p>
<pre><code>docker exec -i app.pagevamp.pv tail /var/log/nginx/error.log
</code></pre>
<p>To watch the log,</p>
<pre><code>docker exec -i app.pagevamp.pv tail -f /var/log/nginx/error.log
</code></pre>
<h1>
<a id="user-content-migrate-from-dev-to-pv--for-those-who-followed-the-old-instructions" class="anchor" href="#migrate-from-dev-to-pv--for-those-who-followed-the-old-instructions" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Migrate from .dev to .pv ( for those who followed the old instructions)</h1>
<ul>
<li>Pull staging branch of all repos</li>
<li>Stop and remove existing containers:
<code>docker stop api.pagevamp.dev &amp;&amp; docker rm -v api.pagevamp.dev</code>
</li>
</ul>
<p><code>docker stop pagevamp.dev &amp;&amp; docker rm -v pagevamp.dev</code></p>
<p><code>docker stop app.pagevamp.dev &amp;&amp; docker rm -v app.pagevamp.dev</code></p>
<p><code>docker stop build.pagevamp.dev &amp;&amp; docker rm -v build.pagevamp.dev</code></p>
<p><code>docker stop pvcache.dev &amp;&amp; docker rm -v pvcache.dev</code></p>
<ul>
<li>Then start individual container from root folder of each application: <code>docker-compose up -d</code>
</li>
<li>Update <code>/etc/hosts</code> file with all the new urls</li>
</ul>