Estos comandos están orientados a los owner o moderadores del servidor.
* [Macros: !set y !unset](#macros-set-y-unset)
* [Mute](#mute)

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
```
!mute <id_usuario ó @mención> [duración] [razón]
```
Una vez ejecutado, al usuario muteado se le enviará un mensaje vía PM con la advertencia de su muteo. La duración puede estar en el formato "3m", "1h", "10s", "1h30m", "1h30m30s", etc., y si es omitida, el usuario será desmuteado hasta que se utilice el comando `!unmute`. La razón es el texto que se le enviará junto a la advertencia vía PM.

Debes *crear un rol* "Muted" en el servidor, el cual será dado por el bot, y por ende, el bot *debe tener permisos de gestión de roles*. El bot reasignará el rol de muteado si el usuario sale y vuelve a ingresar al server.