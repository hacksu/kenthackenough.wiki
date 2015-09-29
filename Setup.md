## Development
1. Install [Vagrant](https://www.vagrantup.com/downloads.html)
2. Install [VirtualBox](https://www.virtualbox.org)
3. Clone this repository
4. `cp config/config_example.js config/config.js`
5. Open `config/config.js` and enter desired values
6. `vagrant up`
7. `npm run build`

##### Run tests:
Simply run: `npm test`

This will SSH into the VM and run the mocha tests.

##### Start the server:

To run the server on your VM, you have to options. To run it and see all the logging statements on your screen, just type `npm run server`.

To start the server in the "background" with [PM2](https://github.com/Unitech/pm2), just type: `npm start`.

## Production
We're running Ubuntu 14.04LTS in production. The `provision.sh` script should install and setup everything you need to run the app, as long as you put the repository in `/var/www/kenthackenough`.

1. Clone this repository
1. `cp config/config_example.js config/config.js`
1. Open `config/config.js` and enter desired values
1. `./provision.sh`
1. `npm install`
1. `npm rebuild`
1. `pm2 start processes.json`