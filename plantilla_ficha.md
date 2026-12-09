# Ficha de diseño · ACT02_01

**Pareja:** Álvaro García González y Juan Gutierrez Gutierrez
**Escenario:** 4. Sistema de recomendación

## 1. ¿Síncrono o asíncrono?
**Elegimos:** Síncronia
**Porque:** Al ser unicamente un sistema de recomendación, sin otras funcionalidades, no tiene sentido elegir una opción asíncrona. Porque el usuario no tiene otra cosa que hacer mientras espera el resultado. Si se tratase de un componente de una página web, donde necesitasemos utilizar el elemento sin bloquear toda la página mientras espera la respuesta, si que eligiriamos un acercamiento asíncrono.

## 2. Protocolo
**Elegimos:** REST
**Porque:** Porque queremos una respuesta inmediata, el paquete va a contener la respuesta entera y el resultado puede expresarse en formato json. Además, es una arquitectura cliente-servidor.
**Lo descartamos porque:** Por websockets (descartado por ser propio de conexiones bidireccionales en tiempo real).
Por lotes (descartado por queremos la respuesta nada más se pida, y no cada vez que se actualiza la recomendación).
Con gRPC (descartado porque no es necesario optimizar tanto).

## 3. Diagrama (o lista de pasos)
1. El cliente envía una petición al servicio de que quiere recibir recomendaciones.
2. El servicio HTTPS recibe un GET con el id_usuario (valida la entrada, con el identificador del usuario)
3. El modelo de recomendacion devuelve una lista con las recomendaciones para ese usuario
4. El servicio responde al cliente con una vista con la lista de recomendaciones recibidas

## 4. Presupuesto de latencia
**Objetivo total:** Nuestro presupuesto es de 300 ms, con un máximo aceptable de 400ms porque no necesitamos una reacción completamente instantanea, tenemos un poco de margen entre la petición y la carga de la respuesta. Sin embargo, se que se requiere un mínimo de rápidez al ser un elemento de una página web y queremos evitar que el usuario se frustre

| Parte | ms | De dónde sale |
| :-- | --: | :-- |
| Red | 200 | estimación |
| Validación | 30 | estimación |
| Inferencia | 6 | **nuestro p95 medido** en el laboratorio |
| Respuesta | 64 | estimación |
| **Total** | 300 | (no puede pasar del objetivo) |

## 5. ¿Por qué el p95 y no la media?
**Ejemplo inventado para nuestro escenario:** Porque, como es típico de la media, no toma bien en cuenta los extremos, y nos puede mostrar información engañosa. Como con el p95 obtenemos la velocidad del 5% más lento, si ese número es lo suficientemente bueno, es suficiente, porque significa que el 95% de los usuarios han tardado ese tiempo o menos. Y a diferencia de la media, no se estropea con valores atípicos.

Por ejemplo, si tenemos 100 peticiones a nuestro servicio, y 90 de esas peticiones se responden en 40ms, y las últimas 10 se atascan y tardan 2000ms cada una:
media = (90x40 + 10x2000) / 100 = 236ms.

Según este número, la media esta por debajo tanto de nuestro presupuesto como del límite máximo aceptable. Sin embargo, no expresa la realidad de la situación. La mayoría de las peticiones tardan bastante menos de 236ms, y además, a partir del p90 todas tardan 2000ms. Por lo tanto, el p95 nos está indicando de manera mucho mas realista lo que está sucediendo con las peores peticiones. 

## 6. ¿Y si falla el modelo?
**Código HTTP:** 503 (el servidor esta sobrecargado o no disponible). 504 (se superó el tiempo límite de espera) 529 (modelo saturado)
**Qué ve el usuario:** El usuario verá un mensaje que indica que no esta disponible el sistema de recomendación y verá los elementos ordenados como si fuera la primera vez que entra a la web (como si entraramos en modo incognito). Esto es un ejemplo, cada web o servicio lo gestionara de diferente manera, pero siempre enviaremos el codigo http generado por el error.
