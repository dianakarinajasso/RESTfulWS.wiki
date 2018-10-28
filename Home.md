# RESTfulWS wiki!


# Acerca de: 

- La estructura del código del proyecto final se basará en la contenida en la práctica del tema 12, Hypermedia control en
RESTful Web Services, donde hasta este punto se habrá elaborado al menos el recurso user y se tendrá conocimiento de
patrones de diseño MVC y CSR, además de los principios REST y el modelo de madurez de Richardson, este último resalta
la importancia de Hypermedia control en los recursos de los Web Services RESTful.
Tal como se mencionó en los requerimientos, los RESTful Web Services residirán en el mapping /api/v1/ y tendrán los
siguientes recursos y métodos HTTP disponibles.

# Proyecto: 

- Administración del código
Para cada recurso se creará un branch en GitHub a partir de develop.
A través del desarrollo cada uno de los recursos hará merge con el branch develop cuando esté listo y aquellos
dependientes como directory y file podrán ser un solo branch, pero se recomienda que sea independientes. Para más
información acerca de operación de git, se recomienda ir al sitio oficial https://git-scm.com/
Finalmente, cuando se haga el merge de develop con el branch master para la versión final, esta también será identificada
con un tag en la versión estable, por ejemplo, v1.0.

Recurso file
El recurso file se encargará de descargar y borrar archivos especificados en el parámetro de solicitud path y subir archivos
con los parámetros file de tipo MultipartFile; name para el nombre y dir para el directorio objetivo.


# Guías: 

- showOptions:
a. Los métodos HTTP permitidos serán agregados al response header llamado Allow
b. La documentación de éste y otros recursos será manejada por el modelo OptionsDoc parte del paquete
utm.model, que ha sido anotado por @XmlRootElement y tiene como único atributo un
HashMap<HttpMethod, String>, donde será almacenada la relación método-descripción. 

- downloadFile:
a. Si el archivo a descargar no existe, debe mostrarse un error 404 al usuario en su representación, de
acuerdo al tipo de contenido solicitado (XML o JSON). Para hacer esto, se debe crear una clase en el
paquete utm.rest.exception llamada ResourceNotFoundException, que heredará las propiedades de
RuntimeException y a su vez será manejado por la clase CustomExceptionHandler, que ya habría sido
implementado en el paquete utm.rest.exception

- deleteFile
a. Si el archivo a borrar no existe, debe mostrarse un error 404 en su representación de acuerdo al tipo de
contenido solicitado (XML o JSON). Para hacer esto, se debe crear una clase en el paquete
utm.rest.exception llamada ResourceNotFoundException, que heredará las propiedades de
RuntimeException y a su vez será manejado por la clase CustomExceptionHandler, que ya habría sido
implementado en el paquete utm.rest.exception
b. Borrar el archivo por medio del método implementado en FileServiceImpl.delete y el regreso del String,
que contiene el nombre del archivo borrado y el HTTP response status ACCEPTED.

- uploadFile:
a. Si el archivo a subir es vacío, debe enviarse un ResponseEntity con Status BAD_REQUEST.
b. Subir el archivo por medio del método implementado en FileServiceImpl.uploadFile y regresar un
ResponseEntity con status CREATED y el link del nuevo recurso en el Header Location.

- Recurso directory
El recurso directory se encargará de listar el contenido de un directorio especificado en el parámetro dir. 





