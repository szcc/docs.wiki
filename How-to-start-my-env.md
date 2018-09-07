### Docker Start project env:
* 1. start sandbox pg in the docker my mac
* Restart postgres docker
* Docker restart sandbox_postgres_1
* Or 
* goto ~/dev/sandbox
* docker-compose -f ./docker-compose-dev.yml up -d postgres
* database :sandbox user postgres pw:test/my_sandbox_password port:5433

* --reload exist image
* docker load < ~/dockerImages/sandbox_postgres.tar
* docker stats 
* on all running containers against a Linux daemon.

* Memory issue fix:not 
* docker system prune
* https://forums.docker.com/t/no-space-left-on-device-error/10894/45
* https://stackoverflow.com/questions/30604846/docker-error-no-space-left-on-device/36584376#36584376

* Edit /etc/postgresql/postgresql.conf does not make limit increase
* https://docs.docker.com/compose/compose-file/compose-file-v2/#cpu-and-other-resources
* mem_limit:
* https://github.com/docker/compose/issues/2252



* 2. HTS database in django:
* conda activate sandbox
* go to ~/dev/sandbox/project/
* python manage.py makemigrations
* python manage.py migrate
* model is under tox21HTS

* Docker start:
* https://forums.docker.com/t/restart-docker-from-command-line/9420/8
*  
* Stop all Docker containers without confirmation (dangerous if running something)

* docker ps -q | xargs -L1 docker stop

* Note: Assumes all running Docker containers are in a quiesced state

* Start Docker gracefully

* open --background -a Docker

* Note: It may take up to a minute for Docker to fully start

* *********psql****************
* Ods sand box log in
* 1. Bash into docker 
* 2.
* psql  -p 5434 -U postgres


