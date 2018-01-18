Los módulos deben ir en la carpeta `alexis/modules`, y pueden estar en una subcarpeta, según sea necesario. El nombre del archivo `.py` ni el de la clase que herede a `Command` son relevantes, pero sería adecuado darles un nombre único. La estructura básica, en cuanto a código, es la siguiente:

```py
from alexis.base.command import Command


class Ping(Command):
    def __init__(self, bot):
        super().__init__(bot)
        self.name = 'ping'  # Nombre del comando
        self.help = 'Responde al comando *ping*'  # Texto de ayuda del comando

    async def handle(self, cmd):
        await cmd.answer('Pong!')
```

Este es un módulo que contiene el comando `ping`, y que, al ser utilizado, se responderá con el mensaje `<nombre_autor>, Pong!`. El texto de ayuda se muestra al utilizar el comando `help`, el cual viene integrado.

El argumento `cmd` es una instancia de [MessageCmd](https://github.com/jkcgs/alexis-bot/blob/dev/alexis/message_cmd.py) y ésta contiene varios atajos a funciones de Discord.py y otras funciones útiles, como [`cmd.answer()`](https://github.com/jkcgs/alexis-bot/blob/dev/alexis/message_cmd.py#L55) que responde al mensaje recibido. 