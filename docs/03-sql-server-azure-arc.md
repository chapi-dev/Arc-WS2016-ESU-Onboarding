# 03 — SQL Server 2016 al conectar el servidor a Azure Arc

> En el asistente de onboarding (pestaña *Basics*) dejamos marcado **Connect
> SQL Server**. Este documento recoge lo que ocurrió con SQL Server 2016 sin
> hacer nada más.

---

## Qué se crea automáticamente

Al conectar el servidor, el agente detecta SQL Server (`MSSQL Server
Detected: true` en `azcmagent show`) y despliega la **Azure extension for
SQL Server** (`WindowsAgent.SqlServer`):

![Extensiones de la máquina Arc](images/30-arc-machine-extensions.png)

> En el lab aparecen también `MDE.Windows` y `MicrosoftDefenderForSQL`,
> porque la suscripción de pruebas ya tenía activados los planes de
> **Defender for Servers / Defender for SQL**. Las despliega Defender for
> Cloud, no el onboarding. En vuestra suscripción aparecerán o no según
> tengáis esos planes.

A los pocos minutos aparecen recursos **SQL Server – Azure Arc**: la
instancia del motor (`MSSQLSERVER`), los servicios SSRS, SSAS e SSIS 2016 que
haya en el servidor y las bases de datos.

![SQL Server - Azure Arc](images/31-sql-server-arc-overview.png)

Con esto tenéis **inventario de SQL Server** (versión, edición, instancias,
bases de datos) en Azure, igual que con los servidores.

---

## ⚠️ SQL Server 2016 ya está fuera de soporte

| Hito | Fecha |
|---|---|
| Fin de soporte de SQL Server 2016 | **14 de julio de 2026** |
| ESU de SQL Server 2016 disponibles hasta | 17 de julio de 2029 |

- Las **ESU de Windows Server 2016** (las de este repo) cubren **solo el
  sistema operativo**, no SQL Server.
- Si en estos servidores hay **SQL Server 2016 en producción**, las ESU de SQL
  van aparte: **Azure Arc → Licenses → ESU - SQL Server**, o desde la
  configuración de la instancia SQL (*License type* y *ESU subscription*). En
  la captura de arriba aparecen como `Configuration needed` / `N/A`.
- Como el fin de soporte de SQL 2016 ya ha pasado, activar ahora las ESU de
  SQL conlleva **back-billing desde julio de 2026**.
- Las instancias **Developer** (como la del lab) no necesitan ESU de pago para
  dev/test si tenéis ESU para las instancias de producción.

En este laboratorio **no se han activado ESU de SQL Server**: solo se
documenta que existen y dónde se configuran.

Referencias:
- [SQL Server ESU enabled by Azure Arc](https://learn.microsoft.com/sql/sql-server/azure-arc/extended-security-updates)
- [SQL Server ESU FAQ](https://learn.microsoft.com/sql/sql-server/end-of-support/extended-security-updates-frequently-asked-questions)
