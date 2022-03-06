### Pre-requisites
- Docker is installed on your development machine
- You have cloned the frontend repo on your local machine

### Steps:
1) Pull the frontend repo
3) `cd` into the root of the frontend repo
4) run `docker build -f Dockerfile.dev .`
5) run `docker run -p 3000:3000 <image_id>`
     - Here, `-p 3000:3000` maps the container's port to the host machine's port
     - _React's default port is 3000_
6) You can now pull up `http://localhost:3000/` in your browser to see the app
