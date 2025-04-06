## Project Setup
To setup locally, from the project root.  

From the bash terminal run the following commands:
```js
cd backend
npm install
touch .env
docker run -p 5432:5432 -e POSTGRES_PASSWORD=mysecretpassword -d postgres
```

Open docker desktop and open the terminal:
![image](https://github.com/user-attachments/assets/38e0d150-36c8-4f44-b12e-4f5145230d75)

Run the following command:
```
docker run -p 5432:5432 -e POSTGRES_PASSWORD=mysecretpassword -d postgres
```


**IMPORTANT** If you already have a `.env` and for some reason you have used production API URL, please remove it.  

Paste in your created `.env` file:
```js
DATABASE_URL=postgresql://postgres:mysecretpassword@localhost:5432/postgres
```

You will also need to attach the Firebase Admin SDK keys to the `.env`. These are found in the fresh air keepass under firebase .env info in the notes
They will like something like this:
```js
DATABASE_URL=<SENSITIVE>
FIREBASE_TYPE=<SENSITIVE>
FIREBASE_PROJECT_ID=<SENSITIVE>
etc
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
**NEED TO CHECK WITH ROB IF THIS STILL APPLIES**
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