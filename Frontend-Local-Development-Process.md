### Pre-requisites
- Docker is installed on your development machine
- Node.js is installed on your development machine
- You have cloned the frontend repo on your local machine

### Steps for developing with Docker:
1) `cd` into the root of the frontend repo
2) run `docker build -f Dockerfile.dev .`
3) run `docker run -p 3000:3000 <image_id>`
     - Here, `-p 3000:3000` maps the container's port to the host machine's port
     - _React's default port is 3000_
4) You can now pull up `http://localhost:3000/` in your browser to see the app

_Note: It might be tedious to have to keep doing a Docker build and Docker run to view changes every time. So you may want to follow the guide below_

### Steps for developing with React application server:
0) _Note: You may want to open up a separate terminal for this_
1) `cd` into the root of the frontend repo
2) If you do not have a `node_modules` folder in your directory, run `npm install`
     - NOTE: Do not include `node_modules` in your committed / pushed changes
3) run `npm start`
4) You can now pull up `http://localhost:3000/` in your browser to see the app
     - Any time you save local changes, your browser will update with the changes.

_NOTE: If you are developing on windows using WSL and changes are not updated to your browser, you will need to move your workspace to the linux filesystem. To find that, open `cmd` and type `explorer.exe \\wsl$` and file explorer will open with the WSL filesystem. Go to your `../home/username` directory and create a folder to work from._
