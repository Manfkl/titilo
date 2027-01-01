# Privacidad de Titilo

Última actualización: 1 de enero de 2027.

Titilo no recoge ni vende datos personales. No tiene cuentas, anuncios ni estadísticas de uso.

## Qué guarda en tu equipo

La partida está en `%USERPROFILE%\Saved Games\Titilo` y contiene:

- el nombre, el aspecto, el diario, los tesoros, los accesorios y el progreso de tu mascota;
- tus ajustes, como el tamaño, el sonido o la posición;
- el día y el mes de tu cumpleaños, solo si los eliges;
- las tarjetas de las mascotas que has invitado;
- las notas que escribes en su libreta y el aviso que le has pedido, que nunca salen de tu equipo;
- una copia de la partida del día anterior (`titilo.copia.json`);
- si el programa falla, un archivo de texto (`titilo-fallo.txt`) con el punto del programa donde ocurrió. No se envía a nadie.

Las fotos que le haces se guardan en la carpeta Imágenes > Titilo. Solo salen la mascota, su objeto, sus visitas, sus nombres y la fecha: nada de tu pantalla. Titilo no las envía a nadie.

De la partida solo sale de tu equipo la tarjeta de tu mascota, y solo si la compartes (lo explica el apartado «Amigos al día»). Para borrarlo, elimina la carpeta de la partida; las fotos se borran aparte. Si quitas la versión de Microsoft Store, la carpeta se conserva hasta que la borres tú.

## Qué mira mientras funciona

- **Pantalla:** para tomar la luz de tu fondo, lee solo el trozo de pantalla que ocupa y lo reduce a una mancha de 32 × 22 colores. No la guarda ni la envía.
- **Portapapeles:** solo lo lee cuando pulsas «Invitar con la tarjeta copiada» o «Abrir el regalo copiado», o cuando pegas texto en una nota con Control + V, y solo escribe en él cuando copias tu tarjeta o un regalo, o al hacer una foto.

## Qué compartes tú

La tarjeta de visita es un texto que decides enviar a un amigo por el medio que quieras. Lleva el nombre, el aspecto, los accesorios, la etapa y la personalidad de tu mascota, un regalo, un número al azar que la distingue y la dirección donde se pone al día. No incluye tu cumpleaños ni datos de tu equipo.

Los accesorios que regalas viajan igual: el mensaje lleva el nombre de tu mascota, el accesorio y el número de la mascota que puede abrirlo.

## Amigos al día

Cuando copias tu tarjeta por primera vez, Titilo crea un buzón con una clave al azar. Desde entonces deja allí la tarjeta de tu mascota cada vez que cambia, y cada pocos minutos pregunta por las de tus amigos.

- **Qué se guarda:** la última tarjeta, cifrada en tu equipo antes de salir; un identificador al azar, y la fecha del cambio. No se guarda tu nombre, tu correo ni tu dirección IP.
- **Quién puede leerla:** quien tenga tu tarjeta de visita. El servidor no tiene la clave.
- **Qué se puede saber desde el servidor:** por qué identificadores pregunta cada conexión y cuándo. El servidor está en Cloudflare, que ve la dirección IP como cualquier página que visitas.
- **Cómo se desactiva:** clic derecho > Visitas > «Mantenernos al día por internet». La tarjeta se borra del servidor y queda solo el identificador con la fecha, para que nadie pueda reponer una antigua. Lo que lleva más de 400 días sin cambios se elimina cuando llegan buzones nuevos.

## Internet

- **Versión de Microsoft Store:** Titilo no se conecta a internet. Las actualizaciones las gestiona Microsoft Store, con la política de privacidad de Microsoft.
- **Versión descargada de GitHub:** se pone al día con tus amigos, como se explica arriba, y consulta una vez al día si hay una versión nueva. GitHub ve esa conexión, incluida la dirección IP, como al abrir cualquier página. La consulta de versiones se desactiva en clic derecho > Actualizaciones.

## Contacto

Para cualquier duda, abre una consulta en <https://github.com/Manfkl/titilo/issues>. Es pública: no incluyas datos personales.
