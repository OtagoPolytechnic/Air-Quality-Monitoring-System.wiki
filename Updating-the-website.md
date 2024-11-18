# Updating the website using docker
To update the website in the VM for testing or production you will need to move into the third-year-studio-2024-fresh-air file by using the command
```js
cd third-year-studio-2024-fresh-air
```

Once in this file you will need to make sure you are on the branch that you are wanting to work out of by using the command 
```js
sudo git checkout <your-chosen-branch>
```
( You will need to use sudo as you need permission in some files)

Once in the correct branch update the file by running the command 
```js
sudo git pull
```
# Testing Site
To update the testing site you need to make sure to add tags to the frontend and backend images to display what you are testing e.g. if you are building the staging site the add the tag staging like so:

![image](https://github.com/user-attachments/assets/304a0951-21bc-48d9-9fb2-5edaf656be2d)

Once you have done this you will then need to run the commands

```js
sudo docker compose -f compose.test.yaml build
sudo docker compose -f compose.test.yaml up -d
```

This will now build the images and create a new container that will display the changes on `co2-app.testing.op-bit.nz`
# Live Site
To update the testing site you need to make sure to add tags to the frontend and backend images to display the main updated site the tag will be called main then add the tag staging like so:

![image](https://github.com/user-attachments/assets/089e4609-e701-4b12-ba89-e2311ac6f0a2)

Once you have done this you will then need to run the commands

```js
sudo docker compose -f compose.production.yaml build
sudo docker compose -f compose.production.yaml up -d
```

This will now build the images and create a new container that will display the changes on `co2-app.op-bit.nz`. You will only need to the live site update once the changes you have done that sprint have been approved my the product owner.
