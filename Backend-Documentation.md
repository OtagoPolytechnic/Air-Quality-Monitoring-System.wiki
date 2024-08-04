# Backend

## Project Setup <a name="setup"></a>
To setup locally, from the project root
`cd backend`
then run `npm install` to install the required dependencies.  
Create your `.env` file in the root of the backend dir
`touch .env`

## Webhook
Webhook connected to the BIT [TTN](https://www.thethingsnetwork.org/) Console.  

Data being uplinked to TTN from the hardware is sent every 5 minutes.    
The webhook automatically listens for those changes and returns a payload containing the data.  
Payload is then stored in the database.

## Local Docker Database Environment <a name="local-docker"></a>
**Important** This needs to be updated. Do not use

Start your docker desktop  
Make sure you are in the backend dir `cd backend`  
```js
docker run -p 5432:5432 -e POSTGRES_PASSWORD=mysecretpassword -d postgres
```
set your `.env` file to  
```js
DATABASE_URL=postgresql://postgres:mysecretpassword@localhost:5432/postgres
```
then  
`npm run generate`  
`npm run migrate dev`  
`npm run seed`

## Testing <a name="testing"></a>
From the project root  
`cd backend`  
Make sure packages are installed `npm install`  
run `npm test` | `npm run test` to run the jest test suite

Jest testing uses the Babel module plugin to allow ES6 imports via the .babelrc file

```js
{
    "env": {
      "test": {
        "plugins": ["@babel/plugin-transform-modules-commonjs"]
      }
    }
  }
```