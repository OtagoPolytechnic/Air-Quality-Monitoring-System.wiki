# Adding new SSL certificates to the CO<sub>2</sub> website
## Adding the bit-op.co.nz SSL Certificate
To add theses certificates to the the VM you will need to connect to the VM at `4.147.153.50`.

Then you will need to copy the .crt and .key onto the VM (use WinSCP)
![image](https://github.com/user-attachments/assets/5c924653-29bb-4857-a86e-d23803c98c77)

Then you will need to add it to both the production and testing nginx files
![image](https://github.com/user-attachments/assets/dabf074f-894f-4aed-b728-997fd051edf7)
![image](https://github.com/user-attachments/assets/f101e5cc-420f-4c8a-a8f4-9c8ed65438b1)

## Adding the Let's Encrypt Certificate
At the moment to update the Let's Encrypt you will need to do this manually by using the command 
```js
sudo certbot certonly --standalone -d co2-app.bit-op.nz -d co2-app.testing.bit-op.nz
```
In the future this will be done automatically.
