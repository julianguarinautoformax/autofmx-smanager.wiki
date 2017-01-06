El cliente se comunica con un servidor Autoformax.

1. Se autentica.
2. El servidor le envía una estructura de carpetas y md5s de thumbnails, el cliente se fija en los últimos que tiene y los desplega, solicita los thumbnails que no tenía.
3. El servidor envía la información solicitada. 
4. De ahí el cliente puede editar documentos y crear plantillas. 
5. Si la información en el servidor cambia, es decir un archivo es borrado/cambiado/añadido, el cliente se sincroniza automaticamente y lo informa.
6. Nadie puede borrar archivos si otro usuario tiene una sesión abierta y este se está usando. (Esto significa que el servicio tiene que estar informado de qué se está haciendo).




