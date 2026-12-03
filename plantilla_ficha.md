# Ficha de diseño · ACT02_01

**Pareja:** (nombre 1) y (nombre 2)
**Escenario:** (número y nombre)

## 1. ¿Síncrono o asíncrono?
**Elegimos:** …
**Porque:** …

## 2. Protocolo
**Elegimos:** REST / gRPC / WebSockets / por lotes
**Porque:** …
**Lo descartamos porque:** (al menos otro protocolo y por qué no encaja)

## 3. Diagrama (o lista de pasos)
1. El cliente … envía … al servicio.
2. El servicio … (valida la entrada) …
3. El modelo … devuelve …
4. El servicio responde al cliente con …

## 4. Presupuesto de latencia
**Objetivo total:** … ms (porque …)

| Parte | ms | De dónde sale |
| :-- | --: | :-- |
| Red | | estimación |
| Validación | | estimación |
| Inferencia | | **nuestro p95 medido** en el laboratorio |
| Respuesta | | estimación |
| **Total** | | (no puede pasar del objetivo) |

## 5. ¿Por qué el p95 y no la media?
**Ejemplo inventado para nuestro escenario:** …

## 6. ¿Y si falla el modelo?
**Código HTTP:** …
**Qué ve el usuario:** …
