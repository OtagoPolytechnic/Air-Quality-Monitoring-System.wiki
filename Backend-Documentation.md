## Project Setup
To setup locally, from the project root.  
Start Docker from the desktop and make sure you are in the backend directory.

From the terminal run the following commands:
```js
cd backend
npm install
touch .env
docker run -p 5432:5432 -e POSTGRES_PASSWORD=mysecretpassword -d postgres
```

**IMPORTANT** If you already have a `.env` and for some reason you have used production API URL, please remove it.  

Set your created `.env` file to  
```js
DATABASE_URL=postgresql://postgres:mysecretpassword@localhost:5432/postgres
```

Once the above is done, run the following from the terminal to get started
```js
npm run generate  
npm run migrate **This may show some errors, it is okay to ignore it for now and continue**    
npm run seed
npm run dev
```

From here, move into the frontend directory
```js
cd ../frontend
npm install
touch .env
```

Add the following to your frontend .env
```js
VITE_BACKEND_API_KEY='http://localhost:3000'
```

then run
```js
npm run dev
```


## Docker Cleanup
When finished with local environment, delete containers, images, volumes from docker desktop.  
Remove `DATABASE_URL` from your `.env` to prevent any potential mishaps. Or delete your `.env`.

## Testing
From the project root  
```js
cd backend
npm install
npm run test
```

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