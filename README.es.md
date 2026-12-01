<a id="readme-launchpad"></a>

<div align="center">

# ![README Launchpad](assets/launchpad-cover.png)

</div>

<p align="center"><strong>Una habilidad para redactar, mejorar y revisar README de GitHub</strong></p>

<p align="center">Organiza el contenido, las demos, los pasos de inicio verificados y las traducciones a partir del repositorio.</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#flujo-de-trabajo">Flujo de trabajo</a> · <a href="#instalación-y-primer-uso">Instalación y primer uso</a> · <a href="#cómo-elegir">Cómo elegir</a> · <a href="SKILL.md">Instrucciones</a></p>

Para repositorios que mantienen en conjunto la instalación, las demos y las traducciones. Cuando un cambio afecta a varios elementos, el agente comprueba cada uno y registra lo que pudo verificar.

## Flujo de trabajo

### Posicionamiento y evidencias

- **Verificar hechos y posicionamiento.** Comprueba el comportamiento actual a partir del código, la configuración, los manifiestos y los ejemplos. Cuando los lectores deban elegir entre opciones, verifica las diferencias pertinentes y explica cuándo importan.

### Redacción, revisión y demos

- **Redactar y actualizar el README.** Organiza la introducción, las funciones, los pasos de instalación que se pueden copiar y el primer ejemplo funcional. Permite redactar desde cero, reescribir la página, editar una sección o revisar sin editar.
- **Mostrar evidencia visual.** Selecciona capturas reales, resultados de comandos o diagramas y añade enlaces a los ejemplos o demos. La creación de recursos y la comprobación visual dependen de las herramientas disponibles.

### Traducciones y publicación

- **Sincronizar traducciones.** Actualiza las descripciones, comandos, navegación y textos de imagen de los idiomas elegidos, y comprueba los enlaces entre versiones.
- **Validar y entregar.** El script de Python incluido comprueba enlaces locales, recursos, enlaces a otros idiomas y patrones frecuentes de texto sensible. El agente comprueba por separado los enlaces externos, la ejecución y la presentación, e indica el estado de cada verificación.

## Instalación y primer uso

README Launchpad es una [habilidad para agentes](https://agentskills.io/specification). Coloca el directorio completo donde tu asistente carga sus habilidades e invócalo según sus convenciones. La redacción, la edición y la revisión se apoyan en el repositorio. Modificar archivos, ejecutar comandos y publicar depende del entorno y de los permisos de cada tarea.

### Ejemplo de instalación · Codex

Con Git instalado, ejecuta estos comandos en un shell compatible de macOS, Linux u otro entorno. El destino es el [directorio de habilidades de usuario de Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills):

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Zimzheng/readme-launchpad.git \
  "$HOME/.agents/skills/readme-launchpad"
```

Si ya tienes un clon de Git, ejecuta `git pull --ff-only` desde su directorio original.

### Ejemplo · Escribir un README desde cero

```text
Usa readme-launchpad para redactar el README del proyecto.
Consulta el código, los ajustes y los ejemplos.
Describe el proyecto y muestra cómo empezar a usarlo.
```

**Entrega esperada.** Un primer borrador con una presentación clara, pasos de inicio que se pueden copiar y un ejemplo pertinente.

## Cómo elegir

**Elige README Launchpad cuando el mismo cambio afecte a las instrucciones, las demos y las traducciones.** Si cambia la instalación de una CLI, el agente puede actualizar el README principal, las traducciones y los enlaces a las demos en un mismo cambio. Al entregar el trabajo, indica qué comandos ejecutó y cuáles comprobó en el código. Este repositorio es un ejemplo práctico: sus cinco ediciones comparten la navegación por idiomas y el script incluido permite comprobar los enlaces locales, las rutas de las imágenes y los enlaces de idioma en una sola ejecución.

- **Organizar secciones en el navegador.** readme.so permite editar y ordenar secciones, ver el resultado y exportarlo. [readme.so](https://github.com/octokatherine/readme.so#readme)
- **Generar un borrador desde un repositorio con una CLI.** ReadmeAI admite varios servicios de modelos y ofrece un modo sin conexión. [ReadmeAI](https://github.com/eli64s/readme-ai#readme)
- **Para redactar a partir del código o auditar sin editar.** github-readme-generator documenta sus reglas de evidencia y las comprobaciones previas a la entrega, y ofrece auditorías de solo lectura. [Flujo de la otra habilidad](https://github.com/pekral/github-readme-generator#readme)

## Validación

Con Python 3, ejecuta esta comprobación desde el repositorio de la habilidad. El script revisa enlaces locales, recursos y patrones frecuentes de texto sensible. Comprueba por separado las afirmaciones sobre el producto, los enlaces externos, los comandos y la presentación.

[Redacción y atribución](references/readme-playbook.md) · [Diseño visual](references/visual-design.md) · [Verificación y entrega](references/verification.md)

```bash
python3 scripts/validate_readme.py README.md --repo-root . \
  --variants README.en.md README.zh-TW.md README.ja.md README.es.md
```

## Referencias

- **Skillshare** inspiró el selector común de idiomas, los enlaces de acción en la parte superior y la vista previa temprana. [Enlaces de idioma en el código](https://github.com/runkids/skillshare/blob/main/README.md#L7-L9) · [Página del proyecto](https://github.com/runkids/skillshare#readme)
- **La guía de Bane Sullivan** orientó la combinación de una instalación sencilla y un ejemplo mínimo. [Guía original](https://github.com/banesullivan/README)
- **La documentación de GitHub** explica la sintaxis de los enlaces a secciones y las rutas relativas de imágenes. [Documentación oficial](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#section-links)
- **uv** muestra descripciones breves de sus funciones con enlaces a documentación detallada. Esta página sigue el mismo criterio con su manual. [uv Highlights](https://github.com/astral-sh/uv#highlights)
