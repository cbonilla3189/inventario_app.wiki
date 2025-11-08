Comando utilizados para levantar el contenedor:

Ruta: cd /ruta/a/inventario_app

1. vim Dockerfile

1.1. # Usa una imagen base ligera de Python
FROM python:3.11-slim

# Establece el directorio de trabajo dentro del contenedor
WORKDIR /app

# Copia el archivo de dependencias
COPY requirements.txt ./

# Instala las dependencias
RUN pip install --no-cache-dir -r requirements.txt

# Copia el resto del proyecto
COPY . .

# Expone el puerto que usa Flask
EXPOSE 5000

# Comando para iniciar la app con Gunicorn
CMD ["gunicorn", "-w", "3", "-b", "0.0.0.0:5000", "app:app"]

2. vim .dockerignore

2.1. # Entorno virtual
venv/

# Archivos compilados
__pycache__/
*.pyc
*.pyo
*.pyd

# Logs
logs/
*.log

# Archivos ocultos y de configuración local
.git/
.vscode/
.env
.DS_Store

3. docker build -t inventario_app . (Construir la imagen Docker)

4. docker run -d -p 5000:5000 --name inventario_app inventario_app (Ejecutar el contenedor)
