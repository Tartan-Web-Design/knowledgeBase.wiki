# Steps

## Step 1

Create a new Digital Ocean Droplet through Marketplace/Plesk, using user/password, NOT SSH in the options.

NB: You may want to set up a floating IP first.

The login is available at public IP port :8443, e.g.

	https://167.99.192.6:8443/admin/setup

Note that until we get a domain and subdomain set up inside of Plesk, and give it access to an SSL cert, everything will need to be over http.

## Step 2

Redirect the domains you're planning to use to the Plesk server.

It's also a good idea to include a sub-domain for the Plesk server itself.  E.g. plesk.tartan.agency

## Step 3
Login in to the new Plesk server.  It'll require you to create a new root/admin user and pass.

## Step 4
Add the domains previously directed through DNS

## Step 5 
To gain SSH access, follow these instructions: https://www.digitalocean.com/docs/droplets/how-to/add-ssh-keys/to-existing-droplet/#with-ssh-copy-id

The command to run is:

	ssh-copy-id username@203.0.113.0

This will copy your public key to the server ~/.ssh/authorized_keys


YOU CAN NOW START ADDING WORDPRESS SITES
