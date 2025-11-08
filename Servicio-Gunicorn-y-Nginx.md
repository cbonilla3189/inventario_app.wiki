Servicio Nginx: inventario.service

Ruta: /etc/systemd/system

vim inventario.service

[Unit]
Description=Gunicorn para Inventario App
After=network.target

[Service]
User=nginx
Group=nginx
WorkingDirectory=/var/www/inventario_app
Environment="PATH=/var/www/inventario_app/venv/bin"

ExecStartPre=/usr/bin/mkdir -p /run/inventario
ExecStartPre=/usr/bin/chown nginx:nginx /run/inventario
ExecStartPre=/usr/bin/rm -f /run/inventario/inventario.sock

ExecStart=/var/www/inventario_app/venv/bin/gunicorn \
  --workers 3 \
  --bind unix:/run/inventario/inventario.sock \
  app:app


Restart=always

[Install]
WantedBy=multi-user.target