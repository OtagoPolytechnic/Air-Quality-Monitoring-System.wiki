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

You will also need to attach the Firebase Admin SDK keys to the `.env`
```js
DATABASE_URL=<DatabaseURL>
FIREBASE_TYPE=<ServiceAccount>
FIREBASE_PROJECT_ID=<ProjectID>
FIREBASE_PRIVATE_KEY_ID=<PrivateKeyID>
FIREBASE_PRIVATE_KEY=<PrivateKey>
FIREBASE_CLIENT_EMAIL=<ClientEmail>
FIREBASE_CLIENT_ID=<ClientID>
FIREBASE_AUTH_URI=<AuthURI>
FIREBASE_TOKEN_URI=<TokenURI>
FIREBASE_AUTH_PROVIDER_X509_CERT_URL=<AuthCertURL>
FIREBASE_CLIENT_X509_CERT_URL=<ClientCertURL>
FIREBASE_UNIVERSE_DOMAIN=<Domain>
FIREBASE_DATABASE_URL=<DatabaseURL>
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