<p align="center">
  <img src="icon.png" width="88" alt="Icono de ShellDesk" />
</p>

<h1 align="center">ShellDesk</h1>

<p align="center">
  Tu terminal y tus archivos en un mismo escritorio.<br />
  <strong>Windows 10/11 y Linux · Descarga gratuita · Sin telemetría</strong>
</p>

<p align="center">
  <a href="https://github.com/matorazerstudio/ShellDesk-Releases/releases/latest">Descargar la última versión</a>
  ·
  <a href="https://github.com/matorazerstudio/ShellDesk-Releases/issues">Reportar un problema</a>
</p>

---

## Qué es ShellDesk

ShellDesk es una aplicación de escritorio que reúne en una sola ventana una
terminal con pestañas y paneles divididos, un explorador de archivos sincronizado
con la carpeta actual y las herramientas que ya usás a diario.

Está pensada para quienes trabajan en la consola: en lugar de alternar entre una
terminal, el explorador de Windows y varias ventanas más, todo queda en el mismo
espacio y conserva su carpeta, su shell y su estado.

El código de la aplicación es privado; este repositorio público solo contiene los
instaladores firmados, sus firmas y el manifiesto de actualizaciones.

## Novedades de la 1.0.0

- **Nueva identidad:** la app pasa de ConsolePlus a **ShellDesk**, con marca,
  textos e instalador nuevos.
- **Paneles divididos:** hasta 8 paneles por pestaña, cada uno con su propia
  terminal, foco y carpeta. División a la derecha o abajo y divisor arrastrable.
- **Workspaces:** guardá y recuperá el conjunto completo de pestañas, paneles y
  proporciones (hasta 20 espacios de trabajo).
- **Migración automática:** si venías de ConsolePlus, se conservan preferencias,
  sesión y workspaces.
- **Instalación nueva:** al cambiar el identificador, ShellDesk se instala como
  aplicación independiente. Abrila una vez para migrar tus datos y después podés
  desinstalar ConsolePlus.

## Qué incluye

- **Terminal con pestañas y paneles.** PowerShell, cmd, Git Bash y WSL en Windows;
  bash en Linux. Cada panel es un proceso independiente.
- **Explorador de archivos.** Sigue la carpeta del terminal, permite navegar,
  ordenar, buscar de forma recursiva y previsualizar archivos.
- **Pestaña Git.** Rama, ahead/behind, archivos modificados y diff en la vista
  previa, sin salir de la app.
- **Workspaces.** Guardá una sesión completa con nombre y abrila cuando quieras.
- **Perfiles de terminal.** Shell, carpeta inicial, variables de entorno y comando
  de arranque.
- **CLIs de IA.** Accesos para Freebuff, Claude Code y Codex, más un catálogo para
  agregar otras CLIs.
- **Paleta de comandos y atajos configurables.** `Ctrl+Shift+P` para buscar
  cualquier acción.
- **Tema oscuro o claro y color de acento.** La consola siempre mantiene el fondo
  oscuro para leer mejor.
- **Restauración de sesión.** Al volver a abrir se recrean las pestañas y paneles.
- **Bandeja del sistema e instancia única.** Cerrar la ventana no mata la app.
- **Actualizaciones firmadas.** Se verifica la firma antes de instalar; la
  búsqueda automática al iniciar está desactivada por defecto.

## Descargar

La última versión está en
[**Releases → Latest**](https://github.com/matorazerstudio/ShellDesk-Releases/releases/latest).

| Plataforma | Archivo | Notas |
|------------|---------|-------|
| Windows 10/11 (64 bits) | `ShellDesk_<versión>_x64-setup.exe` | Instalador NSIS; permite instalar solo para el usuario o para todos |
| Linux x86_64 | `ShellDesk_<versión>_amd64.AppImage` | Ejecutable portable, no requiere instalar |
| Linux Debian/Ubuntu | `ShellDesk_<versión>_amd64.deb` | Paquete para integrar al sistema |

Cada archivo tiene su `.sig` al lado. El actualizador usa esa firma; no borres los
`.sig` si descargás manualmente.

### Requisitos

- **Windows:** Windows 10 u 11 de 64 bits. WebView2 viene con Windows 11 y con Edge
  actualizado.
- **Linux:** distribución de 64 bits con WebKitGTK (el AppImage incluye lo
  necesario en la mayoría de los casos).
- No hace falta crear una cuenta ni tener Node.js o Rust instalados.

### Sobre SmartScreen

El instalador está firmado para las **actualizaciones automáticas** de Tauri, pero
no tiene firma Authenticode de Windows. Por eso SmartScreen puede mostrar un aviso
la primera vez. Podés comprobar el origen en este repositorio y usar **Más
información → Ejecutar de todas formas**. La app no pide permisos de administrador
salvo que uses la opción de elevar una terminal.

## Actualizaciones

ShellDesk consulta este repositorio para ver si hay una versión nueva. La descarga
se verifica con la clave pública incluida en la app y se instala sin reinstalar.
Desde Configuración → **Actualizaciones** podés buscar e instalar; la opción de
hacerlo automáticamente al iniciar está desactivada por defecto.

## Privacidad

- No hay telemetría ni envío del contenido de las terminales.
- Preferencias, sesión y workspaces se guardan en tu equipo
  (`%APPDATA%\com.shelldesk.app\state.json` en Windows).
- El único pedido de red es la consulta de actualizaciones.
- No se requiere cuenta para descargar ni para usar la app.

## Comentarios y errores

- **Errores y pedidos:** abrí un
  [issue en este repositorio](https://github.com/matorazerstudio/ShellDesk-Releases/issues)
  con los pasos para reproducirlo, tu sistema y la versión de ShellDesk.
- **Sitio oficial:** próximamente, con formulario de ideas, comentarios y errores.

## Licencia

ShellDesk es software propietario. La descarga y el uso personal o profesional son
gratuitos. El EULA completo se incluye en el instalador (`LICENSE.txt`) y los
componentes de terceros conservan sus licencias (MIT/Apache 2.0), detalladas en
`THIRD-PARTY-NOTICES.md`.

© 2026 ShellDesk. Todos los derechos reservados.
