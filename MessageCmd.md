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