Servicio Nginx: inventario.service

Ruta: /etc/systemd/system

vim inventario.service

[Unit]
Description=Contenedor Docker para Inventario App
After=network.target docker.service
Requires=docker.service

[Service]
Restart=always
ExecStartPre=-/usr/bin/docker stop inventario_app
ExecStartPre=-/usr/bin/docker rm inventario_app
ExecStartPre=/usr/bin/docker pull cbonilla3189/inventario_app:latest
ExecStart=/usr/bin/docker run --name inventario_app -p 5000:5000 cbonilla3189/inventario_app:latest
ExecStop=/usr/bin/docker stop inventario_app

[Install]
WantedBy=multi-user.target