# Versión base 
FROM drupal:10.4.7

# Configurar variables de entorno para la base de datos
ENV DRUPAL_DB_HOST=mysql-container
ENV DRUPAL_DB_NAME=web_drupal
ENV DRUPAL_DB_USER=wwwuda
ENV DRUPAL_DB_PASSWORD=sopmvop1


# Establecer permisos correctos
RUN chown -R www-data:www-data /opt/drupal/web/sites

# Puerto por defecto de Drupal
EXPOSE 80