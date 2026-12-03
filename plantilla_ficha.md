# Ficha de diseño · ACT02_01

**Pareja:** Álvaro García González y Juan Gutierrez Gutierrez
**Escenario:** 4. Sistema de recomendación

## 1. ¿Síncrono o asíncrono?
**Elegimos:** Síncronia
**Porque:** Al ser unicamente un sistema de recomendación, sin otras funcionalidades, no tiene sentido elegir una opción asíncrona. Porque el usuario no tiene otra cosa que hacer mientras espera el resultado. Si se tratase de un componente de una página web, donde pudieramos buscar el elemento que quisieramos directamente sin bloquear toda la web, si que eligiriamos un acercamiento asíncrono.

## 2. Protocolo
**Elegimos:** REST
**Porque:** Porque queremos una respuesta inmediata, el paquete va a contener la respuesta entera y el resultado puede expresarse en formato json. Además, no es una conexión unidireccional.
**Lo descartamos porque:** Por websockets (descartado por ser propio de conexiones bidireccionales).
Por lotes (descartado por queremos la respuesta nada más se pida, y no cada vez que se actualiza la recomendación)
Con gRPC (descartado porque no es necesario optimizar tanto)

## 3. Diagrama (o lista de pasos)
1. El cliente envía una petición al servicio de que quiere recibir recomendaciones.
2. El servicio HTTPS recibe un GET con el id_usuario (valida la entrada, con el identificador del usuario)
3. El modelo de recomendacion devuelve una lista con las recomendaciones para ese usuario
4. El servicio responde al cliente con una vista con la lista de recomendaciones recibidas

## 4. Presupuesto de latencia
**Objetivo total:** 300 ms con max de 400ms porque no necesitamos una reacción completamente instantanea, tenemos un poco de margen entre la petición y la carga de la respuesta. Sin embargo, se que se requiere un mínimo de rápidez al ser un elemento de una página web y queremos evitar que el usuario se frustre

| Parte | ms | De dónde sale |
| :-- | --: | :-- |
| Red | | estimación |
| Validación | | estimación |
| Inferencia | | **nuestro p95 medido** en el laboratorio |
| Respuesta | | estimación |
| **Total** | | (no puede pasar del objetivo) |

## 5. ¿Por qué el p95 y no la media?
**Ejemplo inventado para nuestro escenario:** Porque, como es típico de la media, no toma bien en cuenta los extremos, y nos puede mostrar información engañosa. Como con el 95% obtenemos la velocidad del 5% más lento, si ese número es lo suficientemente bueno, es suficiente. Porque significa que el 95% de los usuarios han tardado ese tiempo o, que es lo general, menos. Y a diferencia de la media, no se estropea con valores atípicos.

## 6. ¿Y si falla el modelo?
**Código HTTP:** 503 (el servidor esta sobrecargado o no disponible). 504 (se superó el tiempo límite de espera) 529 (modelo saturado)
**Qué ve el usuario:** El usuario verá un mensaje que indica que no esta disponible el sistema de recomendación y verá los elementos ordenados como si fuera la primera vez que entra a la web (como si entraramos en modo incognito). Esto es un ejemplo, cada web o servicio lo gestionara de diferente manera, pero siempre enviaremos el codigo http generado por el error.
