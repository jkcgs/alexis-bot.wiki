Estos comandos están orientados a los owner o moderadores del servidor. Se recomienda tener activado el modo desarrollador para copiar las IDs de los elementos involucrados (mensajes, usuarios, canales)

* [Macros: !set y !unset](#macros-set-y-unset)
* [Mute](#mute)
* [clearreactions](#clearreactions-clr)
* [Prefijo (prefix)](https://github.com/jkcgs/alexis-bot/wiki/Comandos-de-owner#prefix)
* [Activar/desactivar comandos](#cmd)
* [Rol de owner](#ownerrole)
* [Idioma del bot](#lang)

### Macros: !set y !unset
Estos comandos habilitarán el uso de macros en el servidor, los cuales son básicamente mostrar una imagen, un texto, o ámbos, mediante el comando !<macro>. Para crear uno, utiliza: 
```
Sólo texto: !set <nombre> <texto>
Embed: !set <nombre> [url_imagen] | [título] | [descripción] | [color_embed]
```
#### Solo texto
El macro enviará un mensaje con el texto deseado.
Por ejemplo, `!set xd :regional_indicator_x: :regional_indicator_d:` producirá lo siguiente:

![Sólo texto](https://imgur.com/4F2kt3Nl.png)

#### Embed
```
!set <nombre> [url_imagen] | [título] | [descripción] | [color_embed]
```
El macro enviará un recuadro con el texto insertado en la configuración. Por ejemplo: `!set test https://cdn.discordapp.com/attachments/371456140393054210/376549128332640256/pig-face_1f437.png | Title | Spicy jalapeño ... | green` producirá lo siguiente:

![Embed](https://imgur.com/zVidUebl.png)

##### Embed sólo con imagen
Si quieres sólo colocar una imagen como embed, prueba con: `!set nombre url_imagen |` para que no haga conflicto con el formato del comando sólo-texto. 

##### Parámetros en blanco
Si quieres omitir algún parámetro, agrega un pipe de nuevo, por ejemplo, `!set nombre url_imagen | | texto_descripción`.

##### Embed con imagen enviada desde Discord
Puedes usar una imagen enviada con Discord para crear un macro. El parámetro url_imagen será omitido. Por ejemplo, si utilizas `!set nombre | título` con una imagen insertada en el mensaje, se creará un macro con "título", y la imagen enviada.

### !mute
    !mute <id_usuario ó @mención> [duración] [razón]

Una vez ejecutado, al usuario muteado se le enviará un mensaje vía PM con la advertencia de su muteo. La duración puede estar en el formato "3m", "1h", "10s", "1h30m", "1h30m30s", etc., y si es omitida, el usuario será desmuteado hasta que se utilice el comando `!unmute`. La razón es el texto que se le enviará junto a la advertencia vía PM.

Debes *crear un rol* "Muted" en el servidor, el cual será dado por el bot, y por ende, el bot *debe tener permisos de gestión de roles*. El bot reasignará el rol de muteado si el usuario sale y vuelve a ingresar al server.

### !clearreactions, !clr
    !clr [#canal=actual] <id_mensaje1> ... <id_mensajeN>

Elimina todas las reacciones de un mensaje, según el canal y una o más IDs de mensajes.
Ejemplos:
    !clr #general 403229930483089430 403230093037535232
    !clr 403230093037535232

### !prefix
    !prefix [prefijo]
    @bot [prefijo]

El prefijo es el/los carácter(es) que va(n) antes del nombre del comando. Por defecto es `!`. Con este comando puedes cambiar el prefijo para los comandos en el servidor, útil para cuando hay otro bot usando el prefijo predeterminado. Si no recuerdas el prefijo, haz una mención al bot, tal como se muestra en la sintaxis del comando, sin colocar el nuevo prefijo.

### !cmd
    !cmd <enable|disable> <comando>

Activa o desactiva un comando.

### !ownerrole
   !ownerrole <set|add|remove|list>

Altera la configuración del rol de owner de servidor para el bot. Notar que los usuarios con el permiso de Administrador en el servidor será reconocido como owner.

#### set
Sobreescribe la configuración actual de roles y define un rolo como owner.

#### add/remove
Agrega o elimina un rol de la lista de roles owner.

#### list
Hace una lista de los roles owner actuales.

### !lang
    !lang <idioma>

Define el idioma actual para el servidor del bot. Los idiomas disponibles son **es**, **es_CL** y **en**.