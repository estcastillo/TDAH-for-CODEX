# TDAH for Codex y ChatGPT

Modo TDAH es un estilo de respuesta para quienes prefieren leer menos, encontrar antes lo importante y entender con claridad qué pasó o qué hacer después. Está pensado para cualquier persona a la que le resulten más fáciles de seguir las respuestas breves, directas y precisas. Puedes usarlo con o sin TDAH.

Este proyecto adapta dos trabajos previos a ChatGPT y Codex. [i-have-adhd, de Ayoub Ghriss](https://github.com/ayghri/i-have-adhd) aporta las reglas originales de formato. [modo-tdah, de Enrique Rocha](https://github.com/Hainrixz/modo-tdah) aporta la adaptación al español. Esta versión mantiene ese origen y ajusta el uso, la activación y la presentación a las dos plataformas de OpenAI.

## Qué cambia en las respuestas

- Una pregunta directa empieza por la respuesta. Una tarea ejecutada empieza por el resultado que se pudo comprobar.
- Las instrucciones de varios pasos se presentan como una lista numerada, con una acción por paso.
- Si hay trabajo en curso, el estado indica qué quedó listo y qué falta. Si hay un error, distingue lo observado de lo que todavía hay que comprobar.
- Si pides una explicación, una comparación o un formato específico, el modo conserva el detalle que haga falta.

Por ejemplo, tras revisar una exportación y una carga, una respuesta podría empezar así:

> La exportación local pasó. La carga devolvió HTTP 401. La causa sigue abierta. La siguiente comprobación es verificar si la solicitud llegó con la credencial activa.

## Usarlo en Codex

Si tu aplicación muestra el cuadro **Nuevo complemento**, sigue los pasos de [instalación desde ese cuadro](#instalar-desde-nuevo-complemento). Para usar la skill en un proyecto de Codex, sigue estos pasos.

1. Descarga y extrae el [ZIP de la skill independiente](https://github.com/estcastillo/TDAH-for-CODEX/raw/refs/heads/main/modo-tdah-openai-v2.zip).
2. Copia la carpeta `modo-tdah` a `.agents/skills/` dentro del proyecto donde quieras usarla. La ruta final debe ser `.agents/skills/modo-tdah/SKILL.md`. También puedes copiar la [carpeta de la skill](.agents/skills/modo-tdah) directamente desde este repositorio.
3. En un chat de ese proyecto, escribe `$modo-tdah` junto a tu solicitud. Por ejemplo, «Usa $modo-tdah y dame los pasos para preparar esta entrega».

Para disponer de la skill en tus proyectos locales de Codex, coloca la carpeta en `~/.agents/skills/`. Si no aparece en el selector tras copiarla, reinicia Codex. [Guía oficial de skills](https://learn.chatgpt.com/docs/build-skills)

## Usarlo en ChatGPT

### Instalar desde Nuevo complemento

1. Descarga el [ZIP del complemento v2.0.1](https://github.com/estcastillo/TDAH-for-CODEX/raw/refs/heads/main/modo-tdah-complemento-v2.0.1.zip).
2. En **Nuevo complemento → Elegir archivo**, selecciona `modo-tdah-complemento-v2.0.1.zip` sin extraerlo.
3. Pulsa **Agregar complemento**. El ZIP incluye el manifiesto `.codex-plugin/plugin.json` y la skill en `skills/modo-tdah/`. [Formato de complementos de OpenAI](https://developers.openai.com/plugins/build/plugins)

### Con la opción de subir skills

Si el botón está dentro de la pestaña **Skills** y dice **Subir una skill**, usa el [ZIP de la skill independiente](https://github.com/estcastillo/TDAH-for-CODEX/raw/refs/heads/main/modo-tdah-openai-v2.zip). Cuando esté disponible en el chat, escribe `@` y selecciona `modo-tdah`. [Guía oficial de Skills en ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

### Con un prompt

Abre el [prompt general](modo-tdah-prompt-general.txt) y copia su contenido. Pégalo al principio de un chat para usarlo allí, o agrégalo al final de **Configuración → Personalización → Instrucciones personalizadas** para tener la opción disponible en futuros chats. Luego escribe **«activa modo TDAH»**.

El modo empieza apagado en cada chat, sigue activo aunque cambies de tema y se apaga cuando dices **«modo normal»**. [Guía oficial de instrucciones personalizadas](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions)

## Si ya tienes instrucciones propias

Conserva tus preferencias y usa Modo TDAH como una opción de estilo. Si quieres activar el modo por frase en Codex, puedes añadir el mismo prompt a tu `~/.codex/AGENTS.md` o al `AGENTS.md` del proyecto. En Codex, las instrucciones más cercanas a la carpeta de trabajo tienen prioridad cuando hay un conflicto. En ChatGPT, las instrucciones de un proyecto tienen prioridad sobre las personalizadas globales dentro de ese proyecto. [AGENTS.md en Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) · [Proyectos en ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)

## Revisar la implementación

Las reglas están en [SKILL.md](.agents/skills/modo-tdah/SKILL.md). La [configuración para Codex](.agents/skills/modo-tdah/agents/openai.yaml) mantiene la selección explícita. La skill funciona con instrucciones de texto y el ZIP incluye los créditos y la licencia.

Puedes probarla con una pregunta directa, una tarea de varios pasos y un fallo cuya causa todavía se desconoce. Después cambia de tema y escribe «modo normal» para revisar cómo responde a la desactivación.

## Créditos y licencia

- **Ayoub Ghriss**, autor de la skill original y de las reglas de formato. [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)
- **Enrique Rocha**, autor de la adaptación al español. [Hainrixz/modo-tdah](https://github.com/Hainrixz/modo-tdah)

Este proyecto derivado conserva la [licencia MIT](LICENSE) y el [aviso de atribución](NOTICE) con los créditos de ambos autores.
