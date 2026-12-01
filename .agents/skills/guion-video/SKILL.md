---
name: guion-video
description: >-
  Escribe guiones de vídeo en español de España con markup de secciones
  (b-roll, talking-head, explicación), título/descripción de YouTube y
  descripciones de clips. Usa cuando el usuario pida un guion, script de
  vídeo, narración o estructurar secciones de un vídeo.
disable-model-invocation: true
---

# Guion de vídeo

Esta skill genera **guiones** (y descripciones de clips). **No genera vídeo**.

## Idioma, marca y formato

- Narración y metadatos en **español de España**.
- **Marca / canal**: preguntar al usuario; no asumir ninguna.
- **Formato por defecto**: horizontal **16:9 1080p**. Confirmar o ajustar con el usuario (p. ej. vertical 9:16).
- Tono: conversacional, oral, de tú a tú, salvo que el usuario indique otro. Ver [tono.md](tono.md) como referencia de registro.

## Antes de escribir

Recoger (preguntar si falta):

1. **Marca / canal** (nombre para título, descripción, hashtags, firma).
2. **Formato** (por defecto 16:9 1080p).
3. **Tema / ángulo** del vídeo.
4. **CTA**: el usuario lo especifica (o al menos el tema). Puede ser web, referido, compra u otro. Sin CTA claro, preguntar antes del cierre.
5. Restricciones opcionales: duración, secciones a omitir, clips ya elegidos, enlaces concretos.

Título y descripción de YouTube son **borradores iterativos**. La descripción suele acabar incluyendo los enlaces del CTA.

## Estructura del vídeo

Orden fijo de extremos; el cuerpo alterna bloques:

1. **Logo** — 3 s (sin narración).
2. **Cuerpo** — una o más combinaciones de, en cualquier orden útil:
   - `<b-roll>` — voz en off; puede haber varios clips; opcional pero habitual.
   - `<talking-head>` — a cámara; **nunca más de ~1 min** por bloque; opcional pero habitual.
   - `<explicacion>` — explicar un concepto (gráficos, esquema, lista); distinto de b-roll y talking-head.
3. **Cierre** — `<talking-head tipo="cta">` con CTA + despedida.
4. **Créditos** — 3 s (sin narración).

Omitir un tipo de bloque solo si el usuario lo pide o el tema lo justifica; por defecto incluir b-roll y talking-head.

## Formato de salida

Un único markdown. Guardar en el repo cuando el usuario lo pida (p. ej. `guion_<slug>.md`).

### Cabecera

```markdown
# Título (borrador)

> Descripción YouTube (borrador). Incluir enlaces del CTA cuando existan.
>
> Formato: 16:9 1080p
> Canal: <marca>
```

### Markup de secciones

| Etiqueta | Uso |
|----------|-----|
| `<logo duracion="3s" />` | Apertura |
| `<b-roll>` | Narración sobre b-roll + descripción del clip |
| `<talking-head>` | A cámara (máx. ~1 min) |
| `<explicacion>` | Explicar un concepto + descripción visual |
| `<talking-head tipo="cta">` | CTA + despedida |
| `<creditos duracion="3s" />` | Cierre |

Atributos opcionales: `video`, `duracion`, etc. (p. ej. referencia a un archivo ya elegido).

### Narración y descripción de clip

- **Narración copiable**: fence `texto` dentro de cada bloque con voz.
- **Descripción de imagen/vídeo**: fence `descripcion` en `<b-roll>` y `<explicacion>`. Sirve para buscar stock, brief a un editor o generar el clip **en otro flujo**; esta skill no produce el vídeo.

````markdown
<b-roll video="opcional-ref">

```descripcion
Plano de … Útil para buscar o generar un clip que encaje.
```

```texto
Narración aquí, lista para copiar.
```

</b-roll>
````

Bloques sin voz (`logo`, `creditos`): auto-cierre, sin fences.

### Plantilla mínima

````markdown
# Título del vídeo

> Descripción para YouTube.
>
> Formato: 16:9 1080p
> Canal: <marca>

<logo duracion="3s" />

<b-roll>

```descripcion
…
```

```texto
…
```

</b-roll>

<talking-head>

```texto
…
```

</talking-head>

<explicacion>

```descripcion
…
```

```texto
…
```

</explicacion>

<talking-head tipo="cta">

```texto
… CTA … despedida …
```

</talking-head>

<creditos duracion="3s" />
````

Ver ejemplo completo en [ejemplo.md](ejemplo.md).

## Reglas de escritura

- Escribir para **leer en voz alta**: frases cortas o medias, saltos de línea naturales.
- Un `<talking-head>` (salvo el de CTA) no debe pasarse de ~1 minuto de habla (~130–150 palabras orientativo). Si hace falta más, partir o intercaliar b-roll / explicación.
- El CTA solo con la información que dé el usuario; no inventar URLs ni marcas de referido.
- No mezclar roles: b-roll = imágenes + voz en off; talking-head = cara a cámara; explicación = pedagogía visual del concepto.
- Las `descripcion` deben ser concretas (sujeto, acción, ambiente, plano), pensadas para búsqueda o brief — no generar ni descargar vídeo aquí.
- Título y descripción: claros; se pueden proponer 2–3 alternativas de título si ayuda.

## Flujo de trabajo

1. Confirmar marca, formato, tema y CTA (o tema del CTA).
2. Proponer estructura de bloques (lista breve) antes o junto al primer borrador.
3. Generar el markdown completo con cabecera + markup (incl. `descripcion` en b-roll y explicación).
4. Iterar título, descripción YouTube, narración y briefs de clip con el usuario.
5. Guardar / actualizar el `.md` en el proyecto cuando lo indiquen.
