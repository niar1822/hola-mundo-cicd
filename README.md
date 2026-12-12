# Hola Mundo CI/CD

Aplicación web en Node.js (Express) con prueba unitaria, Docker y GitHub Actions.

## Ejecutar localmente
    npm ci
    npm test
    npm start        # http://localhost:3000

## Ejecutar con Docker
    docker build -t hola-mundo .
    docker run --rm -p 3000:3000 hola-mundo
