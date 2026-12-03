# QRE — Quick Response Engine

[![CI](https://github.com/draexx/qr-generator-app/actions/workflows/ci.yml/badge.svg)](https://github.com/draexx/qr-generator-app/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/draexx/qr-generator-app)](https://github.com/draexx/qr-generator-app/releases)
[![License](https://img.shields.io/github/license/draexx/qr-generator-app)](LICENSE)

Una aplicación moderna para generar códigos QR personalizables con soporte para múltiples tipos de contenido.

🔗 **Aplicación:** [https://qr.pedrocarranza.com](https://qr.pedrocarranza.com)

## Características

- Generación de códigos QR para diferentes tipos de contenido:
  - URLs
  - Texto plano
  - Tarjetas de contacto (vCard)
  - Redes WiFi
  - Correos electrónicos
  - Mensajes de texto (SMS)
  - Ubicaciones geográficas
- Personalización avanzada:
  - Colores personalizables (fondo y primer plano)
  - Diferentes estilos de puntos
  - Inclusión de logo
  - Tamaño ajustable
- Interfaz de usuario intuitiva y responsiva
- Modo oscuro
- Vista previa en tiempo real
- Descarga en múltiples formatos (PNG, JPEG, SVG, WebP)

## Tecnologías utilizadas

- [React](https://reactjs.org/) - Biblioteca de JavaScript para construir interfaces de usuario
- [TypeScript](https://www.typescriptlang.org/) - JavaScript tipado para mayor robustez
- [Vite](https://vitejs.dev/) - Herramienta de construcción y desarrollo
- [Tailwind CSS](https://tailwindcss.com/) - Framework de utilidades CSS
- [qr-code-styling](https://www.npmjs.com/package/qr-code-styling) - Generación y personalización de códigos QR
- [react-icons](https://react-icons.github.io/react-icons/) - Iconos populares en forma de componentes React

## Instalación

1. Clona el repositorio:
   ```bash
   git clone https://github.com/draexx/qr-generator-app.git
   cd qr-generator-app
   ```

2. Instala las dependencias:
   ```bash
   pnpm install
   ```

3. Inicia el servidor de desarrollo:
   ```bash
   pnpm dev
   ```

4. Abre [http://localhost:5173](http://localhost:5173) en tu navegador.

## Uso

1. Selecciona el tipo de código QR que deseas generar
2. Completa los campos del formulario según el tipo seleccionado
3. Personaliza la apariencia en la sección **Apariencia** de la página principal
4. Descarga tu código QR en el formato que prefieras

## Construcción para producción

Para crear una versión optimizada para producción:

```bash
pnpm build
```

Los archivos de producción se generarán en la carpeta `dist`.

## Versiones y releases

Las releases se preparan automáticamente mediante Release Please a partir de
commits convencionales en `main`:

- `feat:` propone un incremento `minor`.
- `fix:` propone un incremento `patch`.
- `feat!:` o `BREAKING CHANGE:` propone un incremento `major`.
- `docs:`, `test:` y `ci:` no incrementan la versión por sí solos.

Los cambios se acumulan en un Release PR. Al fusionarlo, GitHub crea el tag,
actualiza el changelog y publica la release. No es necesario publicar una
release por cada commit.

## Licencia

Este proyecto está bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más información.
