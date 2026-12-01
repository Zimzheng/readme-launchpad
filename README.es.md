<div align="center">

# README Launchpad

</div>

<p align="center"><strong>Una habilidad para redactar, mejorar y revisar README de GitHub</strong></p>

<p align="center">Organiza el contenido, las demos, los pasos de inicio verificados y las traducciones a partir del repositorio.</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#instalación-y-primer-uso">Instalación y primer uso</a> · <a href="#ejemplo--escribir-un-readme-desde-cero">Ejemplo de redacción</a> · <a href="SKILL.md">Instrucciones</a></p>

<p align="center">
  <a href="#ejemplo--escribir-un-readme-desde-cero">
    <img src="assets/readme-preview.es.png" alt="Ejemplo de redacción en español con una solicitud de primer borrador del README y el resultado esperado." width="840">
  </a>
</p>

## Casos de uso

- **Redactar desde cero** · Usa el código, la configuración y ejemplos que funcionen para escribir el primer README de un proyecto nuevo o sin documentación.
- **Mejorar un README existente** · Reorganiza la página, añade una demo o ajusta una sección. Actualiza los comandos, enlaces y traducciones afectados.
- **Revisar y recomendar** · Prioriza los problemas de precisión, configuración y presentación. Indica la evidencia y una propuesta de mejora.
- **Preparar la publicación** · Verifica los enlaces y materiales públicos, busca información sensible y rastrea las fuentes de los elementos adoptados.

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

## Validación

Con Python 3, ejecuta esta comprobación desde el repositorio de la habilidad. El script revisa enlaces locales, recursos y patrones frecuentes de texto sensible. Comprueba por separado las afirmaciones sobre el producto, los enlaces externos, los comandos y la presentación.

[Redacción y atribución](references/readme-playbook.md) · [Diseño visual](references/visual-design.md) · [Verificación y entrega](references/verification.md)

```bash
python3 scripts/validate_readme.py README.md --repo-root .
```

## Referencias

- **Skillshare** inspiró el selector común de idiomas, los enlaces de acción en la parte superior y la vista previa temprana. [Enlaces de idioma en el código](https://github.com/runkids/skillshare/blob/main/README.md#L7-L9) · [Página del proyecto](https://github.com/runkids/skillshare#readme)
- **La guía de Bane Sullivan** orientó la combinación de una instalación sencilla y un ejemplo mínimo. [Guía original](https://github.com/banesullivan/README)
- **La documentación de GitHub** explica la sintaxis de los enlaces a secciones y las rutas relativas de imágenes. [Documentación oficial](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#section-links)
