## Docker
`sudo apt-get install \\n    apt-transport-https \\n    ca-certificates \\n    curl \\n    gnupg-agent \\n    software-properties-common\n`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -\n`

`sudo apt-key fingerprint 0EBFCD88`

`sudo add-apt-repository \\n   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \\n   $(lsb_release -cs) \\n   stable"`

`sudo apt-get install docker-ce docker-ce-cli containerd.io`

`sudo docker run hello-world`

## Docker Compose
`sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

`sudo chmod +x /usr/local/bin/docker-compose`