Welcome to the Ase_lab9 wiki!

**Objective**:
To add JWT Authentication to the middleware functions to ensure only authorized requestors can hit our REST API endpoints.

**Prerequisites**:

NodeJS installed
Intellij IDEA

**Implementation**:

Creating a simple REST API in NodeJS that uses Express.JS.
#npm init

Install the express.js Node Module
$ npm install express --save

Creating simple application that returns Hello World!
$node index.js
[[/simpleApp.PNG|simpleApp]]

When you navigate to http://localhost:3000/ in your browser and you will see your application returning the expected Hello World!
[[/HelloWorld.PNG|HelloWorld]]

Creating endpoints /secret, /readme
[[/endpoints.PNG|endpoints]]

Navigate to http://localhost:3000/secret in the browser and see the following response:
[[/secret.PNG|secret]]

Navigate to http://localhost:3000/readme in the browser and see the following response:
[[/readme.PNG|readme]]

Import the jsonwebtoken node module to generate and validate jwt

$ npm install --save jsonwebtoken

Create a /jwt endpoint to create a jwt token which is signed using a private key
[[/jwtEndpoint.PNG|jwtEndpoint]]

When we navigate to http://localhost:3000/jwt in our browser a valid JSON Web Token is returned:
[[/jwt.PNG|jwt]]

Adding a function isAuthorized to verify the jwt and add the function as a middleware to the endpoint /secret

app.get('/secret', isAuthorized, (req, res) => res.json({"message": "This is secret. Dont Share it"}));

Now as we have set authorization header to the endpoint /secret we should not be able to access the endpoint without the jwt token. Executing /secret without jwt returns as not authorized.

So lets hit this endpoint with a curl command, adding the Authorization header and set it to jwt along with a valid JWT retrieved from our /jwt endpoint.
[[/Final.PNG|Final]]

