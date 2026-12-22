# MiCable — fase 0 · Entorno de la VM

Inspección del 22 de diciembre de 2026 en la VM de Devin. **La compilación de
SimpleAudioSample queda bloqueada por las herramientas de desarrollo.**

| Comprobación | Resultado |
| --- | --- |
| Sistema | Windows Server 2022 Standard x64, compilación 20348. Unos 99 GiB libres en C. |
| Sesión | Windows PowerShell 5.1. El token actual tiene el rol Administradores activo según WindowsPrincipal.IsInRole. |
| Arranque | `bcdedit /enum {current}` muestra `winload.efi` y omite la propiedad `testsigning`. |
| Secure Boot | Indeterminado. `Confirm-SecureBootUEFI` devolvió el error `Variable is currently undefined: 0xC0000100`. La clave `HKLM\SYSTEM\CurrentControlSet\Control\SecureBoot\State` tampoco existe. El error no equivale a `$False`. |
| Visual Studio 2022 y MSVC | Sin instalación detectada. La búsqueda en C encontró MSBuild de .NET Framework y copias de cl.exe de Windows Internal Database, sin vswhere ni herramientas de VS 2022. |
| SDK y WDK | Sin registro de Windows Kits ni carpeta estándar de encabezados. La búsqueda en C no encontró portcls.h, InfVerif.exe ni DevCon.exe. |
| Audio | `Get-Service Audiosrv,AudioEndpointBuilder` muestra ambos servicios detenidos y deshabilitados. |
| Otras herramientas | Python 3.13.12 y verifier.exe disponibles. |

## Qué se puede probar

- **Ahora** se pueden revisar las fuentes, analizar scripts y ejecutar pruebas independientes en PowerShell y Python. La inspección se limitó a consultas de lectura.
- **Compilación y pruebas unitarias** requieren preparar Visual Studio 2022 con C++ x64, integración WDK y SDK de la misma compilación que el WDK. Microsoft indica WDK 26100.6584 para VS 2022, con SDK de la familia 26100. Quedan pendientes la compilación del sample original, la generación de SYS, INF y CAT, InfVerif y los tests C++ del buffer. Para compilar basta con las herramientas de desarrollo.
- **Pruebas de audio y kernel** quedan pendientes de una VM desechable con snapshot confirmado, servicios de audio operativos y estado de Secure Boot verificado. La instalación, los cambios de BCD, la activación de Driver Verifier y los reinicios requieren aprobación previa. Todas las pruebas de la fase 6 siguen pendientes.

El flujo de CI existente ejecuta `bcdedit /set testsigning on` en el runner de Windows para PR a main. Se omite ese flujo para este informe documental.

## Fuentes

- [Simple Audio Sample de Microsoft](https://github.com/microsoft/Windows-driver-samples/tree/main/audio/simpleaudiosample)
- [Compatibilidad entre Visual Studio, SDK y WDK](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk)
- [Valores de retorno de Confirm-SecureBootUEFI](https://learn.microsoft.com/en-us/powershell/module/secureboot/confirm-securebootuefi)
