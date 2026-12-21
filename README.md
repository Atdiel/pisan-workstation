# PISANTECH Workstation

Aplicación de escritorio de PISANTECH para registro de asistencia,
calendario y ausencias, credenciales compartidas y administración del equipo.

> Este repositorio solo contiene la página de descarga y los instaladores.

## Descarga

Visita la [landing page](https://atdiel.github.io/pisan-workstation)

O directamente: [última versión](https://github.com/Atdiel/pisan-workstation/releases/latest)
— Windows 10/11 (64 bits).

## Instalación

1. Descarga `PISANTECH-Workstation-Windows-<versión>-Setup.exe`.
2. Ábrelo y sigue el asistente.
3. Inicia sesión con tu cuenta de Microsoft 365 de PISANTECH.

**Si Windows muestra "Windows protegió su PC":** el instalador aún no está
firmado digitalmente. Haz clic en **Más información → Ejecutar de todas formas**.

**Verificar el archivo (opcional):** cada versión incluye `checksums.txt`.
En PowerShell:

```powershell
Get-FileHash .\PISANTECH-Workstation-Windows-*-Setup.exe -Algorithm SHA256
```

El resultado debe coincidir con el de `checksums.txt`.

## Actualizaciones

La aplicación te avisa sola cuando hay una versión nueva (a partir de **version 0.2.0**).

## Soporte

Escribe a Ramón Atdiel Pérez Quintana.

Desarrollado por **Ramón Atdiel Pérez Quintana**. Ver [LICENSE.md](LICENSE.md).
