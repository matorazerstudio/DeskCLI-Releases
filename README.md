<p align="center">
  <img src="icon.png" width="88" alt="Icono de DeskCLI" />
</p>

<h1 align="center">DeskCLI</h1>

<p align="center">
  Tu terminal y tus archivos en un mismo escritorio.<br />
  <strong>Windows 10/11 y Linux · Descarga gratuita · Sin telemetría</strong>
</p>

<p align="center">
  <a href="https://github.com/matorazerstudio/DeskCLI-Releases/releases/latest">Descargar la última versión</a>
  ·
  <a href="https://github.com/matorazerstudio/DeskCLI-Releases/issues">Reportar un problema</a>
</p>

---

## Qué es DeskCLI

DeskCLI es una aplicación de escritorio que reúne en una sola ventana una
terminal con pestañas y paneles divididos, un explorador de archivos sincronizado
con la carpeta actual y las herramientas que ya usás a diario.

Está pensada para quienes trabajan en la consola: en lugar de alternar entre una
terminal, el explorador de Windows y varias ventanas más, todo queda en el mismo
espacio y conserva su carpeta, su shell y su estado.

El código de la aplicación es privado; este repositorio público solo contiene los
instaladores firmados, sus firmas y el manifiesto de actualizaciones.

## Novedades de la 1.1.0

- **Identidad definitiva:** la app se llama **DeskCLI**, viene de ShellDesk y
  antes de ConsolePlus. La marca, los textos y el instalador ya usan el nombre
  nuevo.
- **Solo instaladores:** se dejó de distribuir el AppImage portable. En Linux la
  descarga es el instalador `.deb`.
- **Mismo motor:** paneles divididos, workspaces, explorador con Git, perfiles y
  CLIs de IA siguen incluidos.
- **Migración automática:** se conservan preferencias, sesión y workspaces de
  ShellDesk o ConsolePlus.
- **Instalación nueva:** al cambiar el identificador, DeskCLI se instala como
  aplicación independiente. Abrila una vez para migrar tus datos y después podés
  desinstalar la versión anterior.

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
[**Releases → Latest**](https://github.com/matorazerstudio/DeskCLI-Releases/releases/latest).

| Plataforma | Archivo | Notas |
|------------|---------|-------|
| Windows 10/11 (64 bits) | `DeskCLI_<versión>_x64-setup.exe` | Instalador NSIS; permite instalar solo para el usuario o para todos |
| Linux Debian/Ubuntu | `DeskCLI_<versión>_amd64.deb` | Instalador que integra la app al sistema |

El instalador de Windows incluye su archivo `.sig`; el actualizador lo usa para
verificar la firma. El `.deb` se instala con `sudo apt install ./DeskCLI_<versión>_amd64.deb`.

### Requisitos

- **Windows:** Windows 10 u 11 de 64 bits. WebView2 viene con Windows 11 y con Edge
  actualizado.
- **Linux:** Debian o Ubuntu x86_64. El `.deb` instala las dependencias
  necesarias (WebKitGTK y librerías del sistema).
- No hace falta crear una cuenta ni tener Node.js o Rust instalados.

### Sobre SmartScreen

El instalador está firmado para las **actualizaciones automáticas** de Tauri, pero
no tiene firma Authenticode de Windows. Por eso SmartScreen puede mostrar un aviso
la primera vez. Podés comprobar el origen en este repositorio y usar **Más
información → Ejecutar de todas formas**. La app no pide permisos de administrador
salvo que uses la opción de elevar una terminal.

## Actualizaciones

En Windows, DeskCLI consulta este repositorio para ver si hay una versión nueva.
La descarga se verifica con la clave pública incluida en la app y se instala sin
reinstalar. Desde Configuración → **Actualizaciones** podés buscar e instalar; la
opción de hacerlo automáticamente al iniciar está desactivada por defecto.

En Linux, el actualizador integrado no reemplaza paquetes `.deb`: para pasar a una
versión nueva, descargá e instalá el `.deb` correspondiente.

## Privacidad

- No hay telemetría ni envío del contenido de las terminales.
- Preferencias, sesión y workspaces se guardan en tu equipo
  (`%APPDATA%\com.deskcli.app\state.json` en Windows).
- El único pedido de red es la consulta de actualizaciones.
- No se requiere cuenta para descargar ni para usar la app.

## Comentarios y errores

- **Errores y pedidos:** abrí un
  [issue en este repositorio](https://github.com/matorazerstudio/DeskCLI-Releases/issues)
  con los pasos para reproducirlo, tu sistema y la versión de DeskCLI.
- **Sitio oficial:** próximamente, con formulario de ideas, comentarios y errores.

## Licencia

DeskCLI es software propietario. La descarga y el uso personal o profesional son
gratuitos. El EULA completo se incluye en el instalador (`LICENSE.txt`) y los
componentes de terceros conservan sus licencias (MIT/Apache 2.0), detalladas en
`THIRD-PARTY-NOTICES.md`.

© 2026 DeskCLI. Todos los derechos reservados.
