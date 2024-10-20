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
Once you have done this you will need to make sure you are making changes to the correct environment but commenting out the containers in the `compose.yaml` file. You can do this by running the command 
```js
sudo nano compose.yaml
```
(You can use either nano or vim use which one you prefer)

Once this is done you can run the commands 
```js
sudo docker compose build
sudo docker compose up -d
```
now the updated have been completed and the website at either `https://co2-app.testing.op-bit.nz/` or `https://co2-app.op-bit.nz/` will be displaying the changes you have made.
