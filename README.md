# CSCE548
N-tier Project for CSCE 548: Building Secure Software

## Course Description
Construction of software systems resistant to vulnerabilities and attacks. Cryptographic tools. Language, operating system, and network security. Case studies. Development of best practices through programming assignments.

## Project Description
Creating a resource for MCEC students to explore potential career opportunities in various industries. 

# PathFinder: Career Exploration Tool — Setup & Run Guide

---

## What You Need Installed Before Starting API

- **Java JDK 17** — https://adoptium.net (click the big Download button)
- **VS Code** — https://code.visualstudio.com
- **VS Code Extension Pack for Java** — open VS Code, go to Extensions (`Ctrl+Shift+X`), search "Extension Pack for Java", install it
- **MySQL** — must be running with the `career_matcher` database set up and populated

## Build the API

In the terminal, run:
mvn clean install

## Start the API Server

In the terminal, run:
mvn exec:java "-Dexec.mainClass=ApiServer"

You should see:
PathFinder API running on http://localhost:4567

---

## Test the API in Your Browser

Open your browser and visit these URLs to confirm the API is working:

- http://localhost:4567/api/students
- http://localhost:4567/api/skills
- http://localhost:4567/api/interests
- http://localhost:4567/api/careers

Each should return a JSON list of records from your database.

---

## Step 10: Test POST and PUT with Postman

Download Postman free at https://www.postman.com/downloads

**Create a new student (POST):**
1. Set method to `POST`
2. URL: `http://localhost:4567/api/students`
3. Click **Body → raw**, set type to **JSON**
4. Enter: `{"name": "John Doe"}`
5. Click **Send** — you should get the new student back with an ID

**Update a student (PUT):**
1. Set method to `PUT`
2. URL: `http://localhost:4567/api/students/1`
3. Body → raw → JSON: `{"name": "John Updated"}`
4. Click **Send**

Same pattern works for `/api/skills`, `/api/interests`, and `/api/careers`.

---

## Run the Automated API Test
mvn exec:java "-Dexec.mainClass=ApiClientTest"

## Run the Business Layer Test
mvn exec:java "-Dexec.mainClass=BusinessLayerTest"

# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)