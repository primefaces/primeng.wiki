## How to build from source and contribute

To begin with, thank you for your consideration to contribute to PrimeNG.

PrimeNG package.json configuration is in distribution mode by default, meaning there are no dependencies defined to run the samples. To build PrimeNG from source and run the showcase locally, follow the instructions below;
### Instructions on running:

Based loosely on the (outdated) instrustions here: https://github.com/primefaces/primeng/wiki/Building-From-Source

Pull the repo: 
	
	# Create a directory: 
	cd ~/primeng-forks

	# Checkout the repo:
	git clone git@github.com:primefaces/primeng.git

Install global packages if you haven't have them in your system already; 

	npm install typings --global
	npm install webpack-dev-server --global
	npm install tsc --global

Build & Start the webapp:

	cd ~/primeng-forks/primeng

	echo "npm cache clean"
	npm cache clean

	echo "npm prune"
	npm prune

	echo "npm install"
	npm install

	echo "typings install"
	typings install

	echo "npm start"
	npm start

Then you can access it here (with status): 

	http://localhost:8080/webpack-dev-server/

Or here:

	http://localhost:8080/


Now you'll be able to make changes to PrimeNG components and hopefully provide pull requests to contribute.