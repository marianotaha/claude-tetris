---
name: clima-local
description: Obtiene el clima actual y el pronóstico de 3 días de la Ciudad de Buenos Aires (por defecto) o de otra ciudad indicada, usando wttr.in. Usar siempre que el usuario pregunte por el clima, el tiempo, la temperatura, la lluvia, el viento o el pronóstico (por ejemplo "¿va a llover mañana?" o "¿cómo está afuera?"), aunque no nombre la skill.
---

# Clima local

Consulta `wttr.in` con `curl`. No necesita clave ni instalar nada.

## Ubicación

1. Si el usuario nombra una ciudad, usarla. Reemplazar los espacios por `+` y quitar los acentos (`Córdoba` se escribe `Cordoba`). Agregar el país si el nombre es ambiguo: `Cordoba,Argentina`.
2. Si no nombra ninguna, usar siempre la ciudad por defecto, sin preguntar.

**Ciudad por defecto:** Ciudad Autónoma de Buenos Aires (en la URL: `Buenos+Aires`)

No dejar `CIUDAD` vacío en la URL: `wttr.in` estimaría la ubicación a partir de la IP, que puede ser muy imprecisa.

## Consultas

Ejecutar con la herramienta Bash. En PowerShell, usar `curl.exe` en lugar de `curl`.

Clima actual, en una línea:

```bash
curl -sS --fail --max-time 20 "https://wttr.in/CIUDAD?m&lang=es&format=%l:+%c+%C,+%t+(ST+%f),+humedad+%h,+viento+%w,+lluvia+%p"
```

Pronóstico de 3 días y lugar detectado, en JSON:

```bash
curl -sS --fail --max-time 20 "https://wttr.in/CIUDAD?format=j2&lang=es"
```

Campos útiles del JSON:

| Campo | Contenido |
|-------|-----------|
| `nearest_area[0]` | lugar que usó el servicio (`areaName`, `region`, `country`) |
| `current_condition[0]` | `temp_C`, `FeelsLikeC`, `humidity`, `windspeedKmph`, `precipMM`, `lang_es[0].value` |
| `weather[]` | un elemento por día: `date`, `mintempC`, `maxtempC`, `uvIndex`, `astronomy[0].sunrise` y `sunset` |

`format=j2` no incluye el detalle por hora. Si el usuario pregunta por lluvia o por un horario concreto, usar `format=j1` y leer `weather[].hourly[]` (`time`, `tempC`, `chanceofrain`, `lang_es`). La respuesta es larga.

## Respuesta

Responder en español, en unidades métricas, e indicar siempre el lugar consultado. Dar solo lo que se preguntó: una pregunta sobre la temperatura no necesita el pronóstico completo.

Si la consulta falla (sin conexión, tiempo agotado o error del servidor), informar el error. No inventar datos del clima.

## Privacidad

Enviar a `wttr.in` solo el nombre de la ciudad. No incluir nombre, correo, dirección ni otros datos personales.
