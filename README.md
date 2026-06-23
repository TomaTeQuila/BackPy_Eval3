# Backend 2 — Product Service

API REST en Python/Flask para gestión de productos. Puerto 8082, base de datos MySQL.

Al arrancar crea la tabla `products` si no existe y la puebla con 8 productos de ejemplo.

## Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/products` | Listar todos los productos |
| GET | `/api/products/:id` | Obtener producto por ID |
| GET | `/api/products/search` | Buscar por nombre, precio o stock |
| POST | `/api/products` | Crear producto nuevo |
| PUT | `/api/products/:id` | Actualizar producto |
| DELETE | `/api/products/:id` | Eliminar producto |

El search acepta query params: `name`, `minPrice`, `maxPrice`, `minStock`.

## Variables de entorno

Crea un `.env` en la raíz:

```
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=tu_password
DB_NAME=products_db
PORT=8082
```

## Correr local

```bash
pip install -r requirements.txt
python app.py
```

## Docker

```bash
docker build -t backpy-eval3 .
docker run -p 8082:8082 --env-file .env backpy-eval3
```

## CI/CD

Cada push a `main` construye la imagen, la sube a ECR y fuerza un nuevo deploy en ECS via `.github/workflows/deploy.yml`.

Secrets necesarios en el repositorio de GitHub:

```
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_SESSION_TOKEN
AWS_REGION
ECR_REPOSITORY_BACKPY
ECS_CLUSTER
ECS_SERVICE_BACKPY
```
