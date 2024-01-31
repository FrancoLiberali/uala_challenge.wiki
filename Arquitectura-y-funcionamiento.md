## Actual

![uala1](https://github.com/FrancoLiberali/uala_challenge/assets/29218767/c1b25df7-1e1b-47fb-ba4b-cd8f7c085532)

Como podemos ver en el grafico anterior, la arquitectura de la solución se basa en 5 componentes principales:
1. API Gateway: toma las requests de los usuarios y la direcciona al servicio (lambda function) correcto.
2. Follow function: se encarga de permitir a los usuarios seguirse. El mismo, agrega al nuevo seguidor a la lista de seguidores del usuario a seguir en la cache.
3. Timeline function: se encarga de responder las peticiones para ver el timeline de usuario, obteniendo la lista de tweets del timeline y la información de cada uno de los timelines desde la cache.
4. Tweet function: permite la creación de un Tweet. Guarda el tweet en la cache y luego agrega su id al timeline de todos los usuarios que siguen al autor del mismo. Este patrón de diseño es conocido como "Fan-out" y permite que el sistema esté optimizado para lecturas, dado que al hacer este procesamiento extra en la creación de un tweet, luego no es necesario calcular el timeline cuando un usuario lo solicita.

### Limitaciones

1. Aprovechando la simplificación que permite el challenge, no se utilizó una base de datos. La tweets se almacenan en la cache solo durante 2 horas, por lo que luego de esto dejaran de aparecer en el timeline (si esta simplificación no existiera, en ese caso los tweets que ya no se encuentren en cache deberian leerse de la base de datos).
2. El timeline es mantenido para TODOS los usuarios el sistema, lo cual se podría optimizar manteniendo solo los de los usuarios activos.
3. El proceso de "fan-out" puede tener serios problemas de performance cuando un usuario tiene muchos seguidores ("influencer"). Esta clase de usuarios deberían seguir un proceso distinto para aparecer en los timelines de sus seguidores para evitar el colapso del sistema.
4. La cache no es actualizada al comenzar a seguir a un usuario, por lo que solo veremos en el timeline solos tweets que ese usuario realice a partir de comenzarlo a seguir.

## Mejorada

![uala2](https://github.com/FrancoLiberali/uala_challenge/assets/29218767/32da3fee-59e9-42ff-8c18-37df4ea1cb28)

Esta es una version mejorada de la arquitectura que, por el limite de tiempo de este challenge, no fue implementada. En la misma se agrega la base de datos y dos colas:
1. Tweet queue: permite que la creación del tweet se pueda realizar de forma asincronica, de forma que el usuario no tenga que esperar a que el servicio actualice el timeline de todos sus seguidores para indicarle que el tweet fue creado con exito.
2. Timeline queue: permite que la Tweet function informe a la Timeline function que hubo una actualizacion en el timeline de un usuario. La incorporación de la misma permitiría agregar un web socket para la actualización del timeline en tiempo real.

### Base de datos



