---
name: pendientes
description: Pendientes del usuario en una o varias bolsas locales. Úsala cuando el usuario diga "anota X", "pendiente:", "apunta X", "mis pendientes", "qué tengo pendiente (de un área)", "marca X como hecha" o "repriorícemos". Solo on-demand, nunca por iniciativa propia.
---

# Pendientes — bolsas locales y grepables

Los datos son personales y viven solo en la máquina del usuario — esta skill es únicamente el mecanismo.

**Qué bolsas hay**: lee primero `~/.config/pendientes/bolsas.md`. Ese archivo dice qué bolsas tiene el usuario, dónde está el índice de cada una, cuándo va cada una y sus excepciones, que mandan sobre las reglas de abajo. Si no existe, hay una sola: `~/pendientes/`, con `INDEX.md` como índice.

Las bolsas nunca se mezclan. Elige la que toca por el cwd; si no lo decide, por el tema; si sigue ambiguo, pregunta. «Mis pendientes» sin más = todas, en secciones separadas. Abajo, `INDEX.md` significa «el índice de la bolsa que toca», y `tareas/` es la carpeta junto a él. Si una bolsa no existe, créala: el índice con solo `# Pendientes` + carpeta `tareas/`.

- `INDEX.md` — una línea por tarea, SIEMPRE. Única fuente de verdad del estado.
- `tareas/` — un archivo por tarea, solo cuando la tarea tiene cuerpo (párrafo o más).

## Formato

```
- [ ] Título corto #area (YYYY-MM-DD)
- [ ] Título corto (para: YYYY-MM-DD) #area (YYYY-MM-DD) → [YYYY-MM-DD-slug](tareas/YYYY-MM-DD-slug.md)
- [x] Tarea hecha #area (YYYY-MM-DD)
```

- **El orden del índice ES la prioridad**: la línea de arriba es lo más importante. Sin campos de prioridad. Las `[x]` van al fondo. Capturas nuevas: append al final de las abiertas, salvo que el usuario indique urgencia.
- Tags de área en kebab-case, uno o más por tarea. Si el usuario no da área, infiérela de la conversación; en última instancia `#inbox`.
- `#por:<nombre>` (kebab-case) = compromiso de un **tercero** que el usuario sigue («qué espero de Ana» = `grep '#por:ana'`). **Sin `#por:` = pendiente propio del usuario.**
- Fecha = día de captura, zona horaria del usuario.
- `(para: YYYY-MM-DD)` = deadline, solo cuando existe uno real (sesión, compromiso, entrega). No inventar fechas: un deadline falso se vence en silencio y devalúa los demás.
- Archivo de cuerpo: `tareas/YYYY-MM-DD-slug.md`. Texto libre, fiel a lo que soltó el usuario (limpiar muletillas, no resumir). Sin frontmatter y sin estado — el estado vive solo en `INDEX.md`.

## Operaciones

**Capturar** ("anota X"): append de una línea a `INDEX.md`. Sin preguntas de vuelta salvo ambigüedad real — capturar en segundos y devolver al usuario a lo que estaba haciendo. Si suelta un párrafo o una idea extensa: crear `tareas/YYYY-MM-DD-slug.md` con el cuerpo + línea en el índice terminada en ` → [YYYY-MM-DD-slug](tareas/YYYY-MM-DD-slug.md)`. Links Markdown, nunca `[[...]]`.

**Listar / filtrar** ("mis pendientes", "qué tengo de tal área"): grep sobre `INDEX.md` y mostrar solo las líneas que aplican. No abras los archivos de `tareas/`: el índice ya trae el estado.

```bash
grep '\[ \]' ~/pendientes/INDEX.md                    # abiertas
grep '\[ \]' ~/pendientes/INDEX.md | grep '#casa'     # abiertas de un área
grep -ril 'palabra' ~/pendientes/tareas/              # buscar en cuerpos
```

**Detalle** ("dame el detalle de X"): Read del archivo linkeado — solo entonces.

**Completar** ("marca X como hecha"): editar `[ ]` → `[x]` en `INDEX.md` y mover la línea al fondo. El archivo de cuerpo se queda como histórico. Nunca borrar tareas salvo pedido explícito.

**Priorizar / repriorizar** ("repriorícemos", "recap de tareas"): leer el índice completo, proponer un orden con lógica explícita (deadlines primero, prerequisitos antes que dependientes, research al final), dejar que el usuario ajuste, y reordenar las líneas. Al pasar, preguntar por deadlines reales de las tareas que huelan a tenerlos — solo esas.

**Archivar** (solo si el usuario lo pide): mover las líneas `[x]` a `ARCHIVO.md` junto al índice.

## Reglas

- **On-demand estricto**: nunca listar, resumir ni recordar pendientes sin petición explícita del usuario, salvo las excepciones de `bolsas.md`.
- **Estado solo en `INDEX.md`**: nunca duplicar estado en los archivos de cuerpo.
- **Nada sale de la máquina**: el contenido de la bolsa jamás va a repos compartidos, commits de proyectos ni servicios remotos.
