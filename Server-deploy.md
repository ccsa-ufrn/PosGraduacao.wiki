## Installating

Having already installed:
  - ```docker``` from 'docker-engine' package (I had to follow [this @caleblloyd's workaround](https://github.com/moby/moby/issues/32423))
  - ```docker-compose``` from its homonym PyPI module (usual ```sudo pip3 install``` command globally)

Just git clone this repository. change directory to it. Make sure to have Docker deamon running (```systemctl status docker``` should show its current status). Check [README.md](https://github.com/ccsa-ufrn/PosGraduacao/blob/master/README.md) to learn how to configure Minerva's keys.

Again change directory, now to MinervaEnv folder. Then, use ```docker-compose``` there:

```sh
# it may take a while, go get a coffe or something
cd MinervaEnv/
sudo docker-compose build
sudo docker-compose up -d
```

Put some data at MongoDB:

```sh
# send .js content to a mongo service running in minervaenv_db_1 container
sudo docker exec -i minervaenv_db_1 mongo < ../dev_db/standard_installation.js 
```

If everything went ok, both Flask and Mongo will be running in your machine.
Use ```ifconfig``` to find your docker IP and type it on a web browser, not forgeting Flask's port.

This should do the trick. Use your browser now. It there's no port, don't assume it's 80, in this case Docker will redirect it to 3001. Read the docker-compose.yml for more technical info.

## Maintaining

Quick reference.

To access dockerized terminals:
```sh
# python's
sudo docker exec -it minervaenv_web_1 /bin/bash

# or mongo's
sudo docker exec -it minervaenv_db_1 /bin/bash
```

Creating a Mongo backup:
