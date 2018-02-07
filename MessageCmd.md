MessageCmd ([código](https://github.com/jkcgs/alexis-bot/blob/dev/alexis/message_cmd.py)) es una clase que interpreta un objeto de tipo `discord.Message` y agrega atributos y métodos útiles para el desarrollo de módulos y simplifica la creación de los mismos.

Nota: La instancia de esta clase sólo está disponible dentro de la función `handle` de cada módulo.

(TODO: Documentar la clase MessageCmd)

### Clase MessageCmd
#### Atributos

##### bot
Contiene una referencia al bot que se está ejecutando.

##### message
Referencia a la instancia de `discord.Message` que originó el comando.

##### channel
Referencia al `discord.Channel` donde se ejecutó el comando, ya sea un canal de una Guild o por mensaje privado.

##### author
El `discord.Member` o `discord.User` (para PMs) que ejecutó el comando.

##### text
El contenido sin procesar del mensaje.

##### is_owner
Un valor booleano que indica si el usuario que envió el mensaje es un `owner` 

##### own
Valor booleano que indica si el mensaje lo envió el mismo bot.

##### is_cmd
Valor booleano que indica si el mensaje representa un comando (podría ser un mensaje que genera un handler StartsWith o un handler de mención).

##### prefix
El prefijo de comandos configurado para el canal actual. En el caso de ser un `PrivateChannel`, es el prefijo por defecto.

##### lang
Una referencia a SingleLanguage con el idioma del servidor actual (o el idioma por defecto si es un `PrivateChannel`).

##### config
Instancia de `ServerConfigMgrSingle` para la configuración del servidor actual.

##### argc
Cuenta de argumentos pasadas al comando.

##### args
Argumentos pasados al comando, sin contar el comando mismo.

#### Métodos

##### async def answer(self, content='', to_author=False, withname=True, **kwargs)
Envía un mensaje al canal desde donde se originó el mensaje, y que generó el comando.

**content** *(str)*: El contenido textual a enviar. Si este es una instancia de `discord.Embed`, se pasará como `embed` a la función `discord.bot.send_message` que enviará el mensaje.

**to_author** *(bool)*: En vez de enviar el mensaje al canal donde se originó el comando, enviarlo por PM al autor de dicho comando. Si el comando se originó vía PM, esto no tiene efecto.

**withname** *(bool)*: Agregar el nombre del autor del mensaje a la respuesta textual. Será en el formato "{display_name}, (content...)", o "{display_name}" solamente, si no lleva contenido textual.
**\*\*kwargs** *(dict)*: Argumentos adicionales para pasar a la función `discord.bot.send_message`, por ejemplo, "embed".
