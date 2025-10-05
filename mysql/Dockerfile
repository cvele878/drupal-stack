# Versión base 
FROM mariadb:10.3.35

#Credenciales para la base de datos
ENV MYSQL_ROOT_PASSWORD=sopmvop1
ENV MYSQL_DATABASE=web_drupal
ENV MYSQL_USER=wwwuda
ENV MYSQL_PASSWORD=sopmvop1

# Copiar la base de datos
COPY drupal_backup.sql /docker-entrypoint-initdb.d/

# Puerto por el que va a salir
EXPOSE 3306