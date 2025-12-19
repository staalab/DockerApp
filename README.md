// Build Docker image

docker build -t docker-app:1.0 .
docker imegse
docker run -d -p 3000:3000 docker-app:1.0


// run app:
$> node server.js 