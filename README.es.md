<div align="center">

# README Launchpad

</div>

<p align="center"><strong>Un flujo de trabajo para que los agentes de IA escriban README claros y útiles</strong></p>

<p align="center">Verifica el repositorio, organiza la página, muestra resultados reales y mantén las traducciones.</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#instalación-y-primer-uso">Instalación y primer uso</a> · <a href="#casos-de-uso">Casos de uso</a> · <a href="SKILL.md">Instrucciones</a></p>

<p align="center">
  <a href="#prueba-una-revisión-del-readme">
    <img src="assets/readme-preview.es.png" alt="Vista previa del README en español con una solicitud de revisión que se puede copiar y su resultado esperado. Abre la guía de inicio." width="840">
  </a>
</p>

## Instalación y primer uso

README Launchpad es una [habilidad para agentes](https://agentskills.io/specification). Coloca el directorio completo donde tu asistente carga sus habilidades e invócalo según sus convenciones. La revisión requiere acceso de lectura al repositorio. La edición, la ejecución de comandos y la publicación dependen del entorno y de los permisos concedidos para la tarea.

### Ejemplo de instalación · Codex

Con Git instalado, ejecuta estos comandos en un shell compatible de macOS, Linux u otro entorno. El destino es el [directorio de habilidades de usuario de Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills):

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Zimzheng/readme-launchpad.git \
  "$HOME/.agents/skills/readme-launchpad"
```

Si ya tienes un clon de Git, ejecuta `git pull --ff-only` desde su directorio original.

### Prueba una revisión del README

```text
Revisa este README con readme-launchpad.
Prioriza los problemas de instalación o de primer uso.
Contrasta los datos con el repositorio y sugiere cambios.
```

**Resultado esperado.** Una lista priorizada de problemas con la sección afectada, la evidencia del repositorio y una corrección sugerida.

## Casos de uso

- **Crear o reescribir** · Comprueba las funciones en el código y los ejemplos. Organiza la introducción, la demostración, la instalación y el primer uso.
- **Editar una sección** · Revisa la parte solicitada y actualiza sus enlaces, ejemplos o traducciones cuando proceda.
- **Revisar o preparar la publicación** · Detecta pasos confusos, rutas que no funcionan o afirmaciones sin respaldo. Revisa el material que se publicará y rastrea las fuentes de los elementos adoptados.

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
