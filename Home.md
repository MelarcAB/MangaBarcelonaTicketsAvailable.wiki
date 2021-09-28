# Configurar aplicación

El programa necesitará un archivo json llamado "datos.json" que incluirá la configuración del mismo.
El contenido de dicho archivo debe ser el siguiente:

`
{
    "emails":"",
    "URL" : "https://www.manga-barcelona.com/es/inicio.cfm",
    "delay" : 5000,
    "email_sender" : "",
    "email_password" : "",
    "keywords" :"entrada,ticket"
}
`

Donde:
* emails -> Listado de emails, separados por coma, donde se enviará la notificación cuando el programa detecte cambios en el contenido de la URL.
* URL -> Enlace donde se harán las peticiones. (Ejemplo: https://google.es)
* delay -> Tiempo, en ms, que esperará entre peticiones a la URL.
* email_sender -> Correo electrónico que se usará para enviar los emails.
* email_password -> Contraseña del email_sender.
* keywords -> Listado de palabras, separadas por coma, que se buscarán en contenido de la URL