Para migrar la tabla Meme a EmbedMacro, ejecutar la siguiente consulta en la base de datos:

```sql
INSERT INTO embedmacro (name, description, server, embed_color, created, used_count) 
	SELECT name, content, "SERVER_ID", 0, datetime(), 0 FROM meme WHERE name NOT IN (
		SELECT name FROM embedmacro
	)
;
```

El `SERVER_ID` es el ID del servidor donde se quieren importar los macros legacy.

Nota: Este script omite los macros con un nombre que ya exista en la tabla EmbedMacro

Singleline:
```sql
INSERT INTO embedmacro (name, description, server, embed_color, created, used_count) SELECT name, content, "SERVER_ID", 0, datetime(), 0 FROM meme WHERE name NOT IN (SELECT name FROM embedmacro);
```