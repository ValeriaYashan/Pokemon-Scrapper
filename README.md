# Pokemon-Scrapper

Workflow de **n8n** (export `.json`) que enriquece una planilla de **Google Sheets** con datos de **PokéAPI** y envía un **email** con el resumen del proceso.

Inspirado en el enfoque de automatización del artículo “n8n Pokémon Team Analyzer” (procesamiento iterativo, transformación de JSON y agregación de resultados):  
https://betazeta.dev/es/blog/n8n-pokemon-team-analyzer/

---

## Contenido del repositorio

- `Pokemon Scrapper.json` → workflow principal (importable en n8n)

---

## ¿Qué hace el workflow?

1. **Lee** filas desde una Google Sheet (pestaña “Pokemons” o similar)
2. **Filtra** las filas incompletas (por ejemplo, sin nombre / tipo)
3. Por cada fila:
   - Llama a **PokéAPI** usando el `ID` del Pokémon
   - **Extrae** datos relevantes (nombre, tipos, sprites)
   - **Actualiza** la fila en Google Sheets
4. **Agrupa** resultados para armar un resumen
5. **Envía un email** avisando que terminó el proceso + listado resumido

---

## Requisitos

### Credenciales en n8n
- **Google Sheets** (OAuth2)
- **Gmail** (OAuth2) o un nodo de email equivalente

### Google Sheet (estructura mínima sugerida)
Columnas recomendadas:
- `ID` ✅
- `Nombre`
- `Tipo 1`
- `Tipo 2`
- `Sprite Frontal`
- `Sprite Posterior`

> El workflow usa `ID` para buscar en PokéAPI y para actualizar la fila.

---

## Cómo importarlo en n8n

1. Abrí n8n → **Workflows**
2. **Import** → **Import from File**
3. Seleccioná `Pokemon Scrapper.json`
4. Abrí el workflow y configurá:
   - Spreadsheet / Sheet correctos en los nodos de **Google Sheets**
   - Destinatario en el nodo de **Gmail**
5. Guardá y ejecutá el workflow (Manual Trigger)

---

## Cómo usarlo

1. En tu Google Sheet, completá una lista de IDs en la columna `ID`
2. Ejecutá el workflow desde n8n (Manual Trigger)
3. Verificá:
   - La Sheet queda completada con nombre/tipos/sprites
   - Llega el email con el resumen final

---


