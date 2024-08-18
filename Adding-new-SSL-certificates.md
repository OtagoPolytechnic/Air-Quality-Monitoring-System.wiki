# Adding new SSL certificates to IoTData (Carbon & CO<sub>2</sub> Website)

1. Connect to the main IoT Data VM at 40.126.248.12 (there is a backup and a test VM as well, Backup IP: 4.147.153.50, Test VM IP: 4.236.191.81)
2. Copy the new .crt and .key files onto the machine (Use WinSCP)
![image](https://github.com/user-attachments/assets/6c5802d0-8c9d-4d94-8670-db663ccc282b)
![image](https://github.com/user-attachments/assets/f43f9c52-c8f1-42bb-80a2-758696ae1600)
 
3. Copy the .crt and .key files into the docker container: 

`docker cp op-bit.nz.crt third-year-studio-2024-fresh-air-nginx-1:/etc/nginx`

`docker cp op-bit.nz.key third-year-studio-2024-fresh-air-nginx-1:/etc/nginx`


4. Attach to the Nginx containers terminal: 

`docker exec -it third-year-studio-2024-fresh-air-nginx-1/bin/bash`

5. Remove the old certificates:
 
`cd /etc/nginx/Keys || rm [old cert name]`

6. Copy the new certificates in: 

`cd /etc/nginx`

`cp op-bit.nz.crt /etc/nginx/Keys`

`cp op-bit.nz.key /etc/nginx/Keys`

7. Detach from the Nginx containers terminal: 
exit
8. Restart the docker container: 

`docker exec -it third-year-studio-2024-fresh-air-nginx-1 nginx -s reload`

## WARNING 
Please make sure to use the Step Eight command to restart NGINX. Using any command inside of the container will cause it to crash, which can be restarted using:

`docker start ff744345ad57`

There is a copy of the current .crt and .key files in the IoT home directory if you should need them. These should be replaced with the new certificates once you have successfully added the new certificates to the server.

Note: You can check the SSL certificate expiry date on the ubuntu server with this command (on the current directory the ssl certificate is in:  `openssl x509 -enddate -noout -in op-bit.nz.crt`

You can also check when it was last updated with this command: `openssl x509 -startdate -noout -in op-bit.nz.crt` 
