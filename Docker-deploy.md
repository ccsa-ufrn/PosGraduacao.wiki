## Installating

Having already installed:
  - ```docker``` from 'docker-engine' package (I had to follow [this @caleblloyd's workaround](https://github.com/moby/moby/issues/32423))
  - ```docker-compose``` from its homonym PyPI module (usual ```sudo pip3 install``` command globally)

Just git clone this repository. change directory to it. Make sure to have Docker deamon running (```systemctl status docker``` should show its current status). Check [README.md](https://github.com/ccsa-ufrn/PosGraduacao/blob/master/README.md) to learn how to configure Minerva's keys.

Again change directory, now to MinervaEnv folder. Then, use ```docker-compose``` there:

```sh
# have super user permission, all command lines below will assume
# that you already are.
sudo su

# it may take a while, go get a coffe or something
cd MinervaEnv/
docker-compose build
docker-compose up -d
```

Put some data at MongoDB:

```sh
# send .js content to a mongo service running in minervaenv_db_1 container
docker exec -i minervaenv_db_1 mongo < ../dev_db/standard_installation.js 
```

If everything went ok, both Flask and Mongo will be running in your machine.
Use ```ifconfig``` to find your docker IP and type it on a web browser, not forgeting Flask's port.

This should do the trick. Use your browser now. It there's no port, don't assume it's 80, in this case Docker will redirect it to 3001. Read the docker-compose.yml for more technical info.

## Backup

> Consider including backup date (YYMMDD) on their filenames for better version control.

### Creating

To access dockerized Mongo and backup it:
```sh
docker exec -it minervaenv_db_1 /bin/bash
mongodump
tar -zcvf ./minerva.backup.tar.gz ./dump/
rm -rf ./dump/
```

There will be a ```minerva.backup.tar.gz``` file there that can be sent to anywhere.

### Recovering

To access dockerized Mongo and recover its backup (generated like previously said):
```sh
docker exec -it minervaenv_db_1 /bin/bash
tar -zxvf ./minerva.backup.tar.gz
mongorestore
rm -rf ./dump/
```
