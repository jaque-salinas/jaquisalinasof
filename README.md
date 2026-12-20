# Jaqui Salinas — página de enlace (18+)

Página estática de enlace para personas adultas: explica qué se encuentra
antes de entrar, muestra un adelanto y lleva al enlace de acceso. Secciones:
**Antes de entrar**, **Qué vas a encontrar**, **Un adelanto** y **Entrar**.

## Estructura

- `index.html` — la página completa, con las imágenes incrustadas (por eso
  pesa cerca de 1.5 MB) y el JavaScript de idioma en el mismo documento.
- `style.css` — estilos del sitio.
- Selector ES · EN · DE · PT · ZH; los textos traducibles usan `data-i18n`.

Sin dependencias ni paso de compilación.

## Probarlo localmente

```bash
python3 -m http.server 8000
```

y abrir <http://localhost:8000>.

## Mantenimiento

- Mantener siempre visible el aviso de solo adultos antes del enlace de
  acceso, en los cinco idiomas.
- Al cambiar un texto en español, actualizar la misma clave `data-i18n` en
  las demás traducciones.
- Si se reemplazan imágenes del adelanto, comprimirlas antes de incrustarlas:
  el HTML ya es grande y en datos móviles se nota.
- No publicar datos personales ni enlaces nuevos sin confirmación de la
  dueña de la página.
