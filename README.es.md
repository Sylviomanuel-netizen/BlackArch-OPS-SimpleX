![BLACKARCH OPS | SimpleX Secure Communications](<BlackArch Ops_ Tor Communications Network.png>)

<h1 align="center">BlackArch OPS | SimpleX</h1>
<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
  <a href="https://blackarch.org/"><img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127"></a>
  <a href="https://archlinux.org/"><img alt="Arch Linux" src="https://img.shields.io/badge/Arch_Linux-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127"></a>
  <img alt="SimpleX" src="https://img.shields.io/badge/SimpleX-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=simplex">
  <img alt="Privacy" src="https://img.shields.io/badge/Privacy-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMmw5IDR2NmMwIDUtNCA4LTkgMTAtNS0yLTktNS05LTEwVjZ6TTggMTJsMyAzIDUtNiIvPjwvc3ZnPg%3D%3D">
  <img alt="Secure Communications" src="https://img.shields.io/badge/Secure_Communications-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSI1IiB5PSIxMCIgd2lkdGg9IjE0IiBoZWlnaHQ9IjExIiByeD0iMiIvPjxwYXRoIGQ9Ik04IDEwVjZhNCA0IDAgMCAxIDggMHY0TTEyIDE0djMiLz48L3N2Zz4%3D">
</p>

[English](README.md) · [Perfil de GitHub](https://github.com/Sylviomanuel-netizen)

Guía independiente de instalación y privacidad de SimpleX Chat para BlackArch y Arch Linux.

> **PRIVACIDAD PRIMERO:** Protege los dispositivos, verifica las descargas y conserva las opciones de recuperación. El cifrado y Tor son controles complementarios, no garantías de anonimato.

## Resumen del proyecto

| **CAMPO** | **DETALLES** |
|:---|:---|
| Investigación | Comunicaciones seguras y minimización de metadatos |
| Plataforma | BlackArch / Arch Linux, enfoque x86-64 |
| Interfaces | Cliente de terminal y AppImage de escritorio |
| Red | Conexión directa o proxy SOCKS de Tor opcional |
| Protección local | Bases de datos cifradas, contraseñas y cifrado de disco |
| Estado | Documentación revisada con fuentes oficiales; comandos no ejecutados nuevamente para esta publicación |

## 01 / Arquitectura de seguridad

| **CAPA** | **FUNCIÓN** | **LÍMITE** |
|:---|:---|:---|
| Cifrado de extremo a extremo | Protege el contenido entre clientes | No protege un dispositivo comprometido |
| Identidad de conexión | No requiere identificador global de usuario | Los contactos e invitaciones pueden revelar identidad |
| Relés SMP | Transportan mensajes | Pueden observar determinados metadatos de red |
| Relés XFTP | Transfieren archivos cifrados | Los archivos pueden contener metadatos identificativos |
| Proxy Tor opcional | Reduce la exposición de IP a los relés | No es VPN global; las llamadas pueden omitir el proxy |
| Base de datos local | Protege conversaciones almacenadas | Depende de la contraseña y seguridad del dispositivo |

## 02 / Requisitos e instalación

| **COMPROBACIÓN** | **COMANDO / ACCIÓN** |
|:---|:---|
| Arquitectura | `uname -m` |
| Cliente existente | `command -v simplex-chat` |
| Compatibilidad FUSE | `pacman -Q fuse2` |
| Procedencia | Seleccionar versión estable de fuentes oficiales |
| Recuperación | Preservar los binarios y datos existentes |

### Cliente de terminal

Descarga el binario CLI de Linux apropiado desde las [versiones oficiales](https://github.com/simplex-chat/simplex-chat/releases). Los binarios se compilan para distribuciones específicas; comprueba su compatibilidad con Arch. Utiliza los materiales oficiales de verificación disponibles: un SHA-256 calculado localmente no acredita autenticidad por sí solo.

En el directorio de descargas, renombra el binario verificado a `simplex-cli-download`. Instálalo únicamente si no existe el destino:

```bash
mkdir -p "$HOME/.local/bin"
if [ ! -e "$HOME/.local/bin/simplex-chat" ]; then
  install -m 0755 ./simplex-cli-download "$HOME/.local/bin/simplex-chat"
else
  printf 'Cliente existente preservado; revisar actualización.\n'
fi
"$HOME/.local/bin/simplex-chat" -h
```

Incluye `~/.local/bin` en PATH o usa la ruta completa. Inicia con `simplex-chat` para conexión directa o utiliza el proxy opcional según tus requisitos.

### AppImage de escritorio

Selecciona el archivo de [descargas oficiales](https://simplex.chat/downloads/), verifícalo y utiliza su nombre real (en este ejemplo, `SimpleX.AppImage`):

```bash
chmod u+x ./SimpleX.AppImage
./SimpleX.AppImage
```

Si necesita compatibilidad FUSE 2, revisa el [paquete fuse2 de Arch](https://archlinux.org/packages/extra/x86_64/fuse2/) e instálalo mediante el procedimiento normal de actualización si corresponde. No desactives el aislamiento de aplicaciones ni debilites los controles del sistema.

## 03 / Red privada

Tor es opcional. Evalúa la interacción con VPN, cortafuegos y redes administradas antes de modificar conexiones.

| **CONTROL** | **CONFIGURACIÓN** |
|:---|:---|
| Tor | Instalar el paquete de la distribución si es necesario; consultar [ArchWiki](https://wiki.archlinux.org/title/Tor) |
| Servicio | Revisar `systemctl status tor.service`; iniciar solo con autorización |
| Puerto local | `ss -ltn '( sport = :9050 )'` |
| Verificación | Opcional: `curl --proxy socks5h://127.0.0.1:9050 --fail https://check.torproject.org/api/ip` |
| CLI | `simplex-chat -x`; confirmar las opciones con la ayuda local |
| Escritorio | En Red y servidores, habilitar SOCKS y configurar la dirección y puerto verificados |
| Onion | Preferir las direcciones onion disponibles según la configuración |
| Llamadas | Pueden omitir SOCKS; evitarlas si el proxy es un requisito obligatorio |

La prueba curl verifica solamente su propia conexión. Comprueba también la conectividad de SimpleX con sus relés y un contacto de prueba que consienta. Enviar un mensaje correctamente no demuestra ausencia de fugas; si Tor es obligatorio y falla la comprobación, detén el uso en vez de volver a conexión directa.

## 04 / Privacidad y protección local

| **ÁREA** | **RECOMENDACIÓN** |
|:---|:---|
| Perfil | Usar un nombre mínimo y revisar los datos compartidos; modo incógnito opcional |
| Contactos | Compartir invitaciones por canal fiable y comparar códigos de seguridad cuando estén disponibles |
| Base de datos | Contraseña única y fuerte; valorar no guardarla en el escritorio |
| Pantalla | Bloquear la sesión y limitar notificaciones sensibles |
| Almacenamiento | Cifrar el disco y restringir acceso a copias |
| Archivos | Verificar adjuntos inesperados y revisar metadatos |
| Red | Revisar el enrutamiento privado y protección IP; pueden variar por versión |
| Actualizaciones | Usar versiones mantenidas y conservar opciones de recuperación |

## 05 / Copias y recuperación

| **FASE** | **ACCIÓN** |
|:---|:---|
| Preparar | Registrar versión y conservar contraseña de base de datos de forma segura |
| Exportar | En escritorio, abrir Datos de chat > Contraseña y exportación de base de datos |
| Reanudar | Reiniciar el chat desde la aplicación si queda detenido |
| Copia CLI | Detener el cliente y preservar el directorio completo de datos, incluidas ambas bases |
| Proteger | Cifrar copias por separado; pueden contener archivos y configuración |
| Restaurar | Preservar primero los datos actuales; importar reemplaza la base de destino |
| Validar | Probar recuperación con un perfil desechable, no con una identidad activa duplicada |

No ejecutes copias independientes de la misma base activa en dos dispositivos. Restaurar una copia antigua puede interrumpir conversaciones. Utiliza las funciones oficiales de migración o vinculación según corresponda.

## 06 / Diagnóstico y validación

| **SÍNTOMA** | **COMPROBACIÓN / RESPUESTA** |
|:---|:---|
| Comando no encontrado | Revisar `command -v simplex-chat` y PATH |
| Binario incompatible | Revisar arquitectura, compatibilidad y procedencia |
| Fallo AppImage | Revisar salida y FUSE; no desactivar controles |
| Proxy sin conexión | Comprobar servicio Tor, puerto local y configuración |
| Contacto no conecta | Verificar invitación y disponibilidad de relés |
| Error de base de datos | Detener, preservar datos y consultar recuperación oficial |
| Regresión tras actualizar | Conservar binarios y copias; no asumir compatibilidad con bases migradas |

| **CRITERIO DE ACEPTACIÓN** | **EVIDENCIA ESPERADA** |
|:---|:---|
| CLI | Ayuda local disponible y versión registrada |
| Escritorio | AppImage verificado inicia con usuario normal |
| Mensajería | Intercambio con contacto de prueba autorizado |
| Proxy opcional | Puerto local y conectividad de aplicación comprobados |
| Recuperación | Copia comprobada sin duplicar identidad activa |

## Referencias e independencia

[SimpleX upstream](https://github.com/simplex-chat/simplex-chat) · [Official downloads](https://simplex.chat/downloads/) · [CLI reference](https://simplex.chat/docs/cli.html) · [Privacy and security](https://simplex.chat/docs/guide/privacy-security.html) · [Network settings](https://simplex.chat/docs/guide/app-settings.html) · [Data management](https://simplex.chat/docs/guide/managing-data.html) · [ArchWiki Tor](https://wiki.archlinux.org/title/Tor)

Proyecto independiente de SimpleX Chat, BlackArch, Arch Linux y Tor Project. Distribuye documentación, no clientes modificados ni garantías de seguridad. Consulta [Seguridad](SECURITY.md) y [Cambios](CHANGELOG.md).

**BLACKARCH OPS | Proteger. Verificar. Preservar.**

[BLACKARCH OPS profile](https://github.com/Sylviomanuel-netizen) · [BlackArch installation](https://github.com/Sylviomanuel-netizen/BlackArch-Installation-Guide) · [LUKS encryption](https://github.com/Sylviomanuel-netizen/BlackArch-LUKS-Encryption) · [Whonix](https://github.com/Sylviomanuel-netizen/Whonix-Installation-Guide) · [VM hardening](https://github.com/Sylviomanuel-netizen/BlackArch-VM-Hardening-Guide) · [English version](README.md)
