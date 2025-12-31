# Guía de Instalación (Español)

## 1. Requisitos
*   **Streamer.Bot** (solo probado en la versión más reciente, v1.01)
*   Una **Clave de API de Google Gemini** (¡Es gratis! Obtén una [aquí](https://aistudio.google.com/app/apikey)).

## 2. Archivos de Instalación
1.  Descarga el archivo `.zip` de la **[Página de Lanzamientos (Releases)](https://github.com/Newbie-make/Translation.Bot/releases/latest)**.
2.  Descomprime el archivo. Verás dos elementos:
    *   `TranslationBot.dll`
    *   `TranslationBotFiles` (Carpeta)

## 3. Colocando los Archivos
1.  **La DLL:** Mueve el archivo `TranslationBot.dll` a la carpeta `\dlls\` de tu Streamer.Bot.
2.  **La Configuración:** Mueve la carpeta **completa** `TranslationBotFiles` a la raíz de la carpeta de tu Streamer.Bot (el mismo lugar donde está `Streamer.Bot.exe`).

## 4. Configurando Streamer.Bot
1.  **Importa** los códigos de Acción (Action codes) proporcionados en la carpeta Source de este repositorio (o copia y pega).
2.  Para cada Acción que crees (`!tr`, `!sl`, etc.), asegúrate de hacer clic en **Add Reference** (Añadir Referencia) y seleccionar `TranslationBot.dll`.

## 5. Configurando la Clave de API
1.  Ve a **Global Variables** (Variables Globales) en tu Streamer.Bot.
2.  Crea una variable llamada `geminiApiKey`.
3.  Pega tu Clave de Google Gemini como el valor (value).

## 6. ¡Listo!
Ve a tu chat y escribe:
`!tr Hello World`

Si el bot responde, ¡todo está listo!

---

### Nota sobre Configuración
Puedes cambiar los objetos principales en el archivo JSON de configuración (`translation_config.json`).

*   Si tu stream es en un idioma distinto al inglés, puedes cambiar `DefaultBotPersona` dentro de `DefaultSettings` a un código de idioma diferente (ej: `es-normal`).
*   Justo debajo, encontrarás `ApiLimits`, donde podrás ajustar los límites de la API a tu gusto.