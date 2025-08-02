#  API Básica con FastAPI

Este es un proyecto mínimo que demuestra cómo crear una API REST usando FastAPI. Contiene un endpoint Hello World y otro que recibe un parámetro.


# Requisitos

- Python 3.8 o superior
- FastAPI
- Uvicorn

Instala los requisitos con:

```bash
pip install -r requirements.txt


# Comandos para ejecutar la aplicación

# Cómo ejecutar la aplicación

1. Clonar el repositorio (si aplica):
   ```bash
   git clone https://github.com/tu_usuario/tu_repositorio.git
   cd tu_repositorio
Crea y activa un entorno virtual:

python -m venv venv
.\venv\Scripts\activate

Instala las dependencias:
pip install -r requirements.txt

Ejecuta la aplicación FastAPI:
uvicorn main:app --reload

Abre tu navegador en:
http://localhost:8000  API
http://localhost:8000/docs  Documentación interactiva (Swagger UI)

# Screenshot

![API funcionando](screenshot_api.png)

# Reflexión
con esta práctica entendí lo sencillo y rápido que es crear APIs con FastAPI. Me gustó mucho que la documentación Swagger se genera automáticamente, lo cual facilita probar los endpoints.


