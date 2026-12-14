# Windows Server 2016 + SQL Server 2016 en Azure Arc con ESU

> Guía paso a paso, con capturas reales, para **conectar un servidor Windows
> Server 2016 a Azure Arc** con el procedimiento oficial del portal y
> **habilitarle las Extended Security Updates (ESU)**: crear la licencia y
> vincularla a la máquina.
>
> Ejecutado de principio a fin sobre un servidor de laboratorio
> **Windows Server 2016 Datacenter + SQL Server 2016 SP2** (`ws2016-sql01`).

---

## 🧭 Pasos

1. **Conectar el servidor a Azure Arc** con el script que genera el portal → [docs/01](docs/01-onboarding-azure-arc.md).
2. **Crear una licencia ESU** de Windows Server 2016 en Azure Arc → [docs/02](docs/02-esu-licencia-y-vinculacion.md#1-crear-la-licencia-esu).
3. **Vincular la licencia** a los servidores (*Enable ESUs*) → [docs/02](docs/02-esu-licencia-y-vinculacion.md#3-vincular-la-licencia-a-la-máquina-enable-esus).
4. **Verificar** con `azcmagent show` que *Extended Security Updates → Status: Active*.

No hace falta instalar claves de producto (MAK) en cada servidor: el agente
de Arc habilita las ESU y los parches llegan por vuestra herramienta de
parcheo habitual (WSUS, Windows Update, Configuration Manager o Azure Update
Manager).

---

## 📅 Fechas clave

| Hito | Fecha |
|---|---|
| Fin de soporte de **Windows Server 2016** | **12 de enero de 2027** |
| Se pueden configurar las ESU de WS2016 en el portal desde | 3 de agosto de 2026 |
| Empieza la facturación de las ESU de WS2016 | 13 de enero de 2027 |
| Fin de las ESU de WS2016 | 2030 (3 años) |
| Fin de soporte de **SQL Server 2016** | 14 de julio de 2026 (ya pasado) |
| Fin de las ESU de SQL Server 2016 | 17 de julio de 2029 |

> ⚠️ **Back-billing**: si una licencia ESU se activa **después del 12/01/2027**,
> se factura de una vez el periodo transcurrido desde el fin de soporte. Lo
> recomendable es dejar las licencias creadas y vinculadas **antes del 12 de
> enero de 2027**.

---

## ✅ Requisitos (resumen)

| Requisito | Detalle |
|---|---|
| Licenciamiento | Software Assurance (EA, EAS, SCE, Open Value…), licencias por suscripción o SPLA |
| Proveedores de recursos | `Microsoft.HybridCompute`, `Microsoft.GuestConfiguration`, `Microsoft.HybridConnectivity`, `Microsoft.AzureArcData` (SQL), `Microsoft.Compute` |
| Rol para conectar servidores | **Azure Connected Machine Onboarding** en el grupo de recursos (+ Reader para usar el asistente del portal) |
| Rol para crear y vincular licencias ESU | **Azure Connected Machine Resource Administrator** |
| Conectar SQL Server | Onboarding + permisos de `Microsoft.AzureArcData` y extensiones → **Contributor** en el RG (o rol personalizado) |
| Agente Azure Connected Machine | **Versión 1.62 o superior** (el lab usó la 1.71) |
| Servidor | WS2016 x64, administrador local, PowerShell no `AllSigned`, .NET 4.7.2+ si hay SQL |
| Red | HTTPS 443 de salida a los endpoints de Azure Arc (+ `www.microsoft.com/pkiops/certs` por HTTP 80 para ESU) |
| SQL Server | SQL 2014+ 64 bits, `NT AUTHORITY\SYSTEM` con `CONNECT SQL`, cuenta de servicio en sysadmin |

👉 **Detalle completo** (roles con sus permisos reales, URLs, service tags, requisitos de SQL y checklist): [docs/00-requisitos-y-permisos.md](docs/00-requisitos-y-permisos.md).

---

## 📚 Contenido

| Documento | Contenido |
|---|---|
| [docs/00-requisitos-y-permisos.md](docs/00-requisitos-y-permisos.md) | **Requisitos y permisos**: roles RBAC, proveedores de recursos, servidor, red y SQL Server |
| [docs/01-onboarding-azure-arc.md](docs/01-onboarding-azure-arc.md) | Onboarding oficial desde el portal: asistente, script y autenticación |
| [docs/02-esu-licencia-y-vinculacion.md](docs/02-esu-licencia-y-vinculacion.md) | Crear la licencia ESU de WS2016, activarla, vincularla y verificarla |
| [docs/03-sql-server-azure-arc.md](docs/03-sql-server-azure-arc.md) | Qué pasa con SQL Server 2016 al conectar el servidor a Arc |
| [docs/04-faq-y-puntos-de-atencion.md](docs/04-faq-y-puntos-de-atencion.md) | Puntos de atención detectados en el lab y preguntas frecuentes |
| [scripts/OnboardingScript.example.ps1](scripts/OnboardingScript.example.ps1) | Script de onboarding generado por el portal (con los IDs anonimizados) |
| [logs/](logs/) | Salidas reales de `azcmagent connect` y `azcmagent show` antes y después de las ESU |

---

## 🔗 Documentación oficial

- [Prepare to deliver ESUs for Windows Server](https://learn.microsoft.com/azure/azure-arc/servers/prepare-extended-security-updates)
- [Deliver ESUs for Windows Server](https://learn.microsoft.com/azure/azure-arc/servers/deliver-extended-security-updates)
- [License provisioning guidelines for ESUs](https://learn.microsoft.com/azure/azure-arc/servers/license-extended-security-updates)
- [Billing service for ESUs enabled by Azure Arc](https://learn.microsoft.com/azure/azure-arc/servers/billing-extended-security-updates)
- [Connect hybrid machines using the Azure portal](https://learn.microsoft.com/azure/azure-arc/servers/onboard-portal)
- [Connected Machine agent prerequisites](https://learn.microsoft.com/azure/azure-arc/servers/prerequisites)
- [Network requirements](https://learn.microsoft.com/azure/azure-arc/servers/network-requirements)
- [Onboarding at scale with a service principal](https://learn.microsoft.com/azure/azure-arc/servers/onboard-service-principal)
- [SQL Server ESU FAQ](https://learn.microsoft.com/sql/sql-server/end-of-support/extended-security-updates-frequently-asked-questions)

---

> ℹ️ Laboratorio ejecutado en una suscripción de pruebas de Microsoft. En los
> textos y logs, los identificadores (suscripción, tenant, etc.) aparecen como
> `<SUBSCRIPTION_ID>`, `<TENANT_ID>`… Las capturas se conservan tal cual como
> evidencia: los IDs que se ven son identificadores de Azure, no credenciales.
> La licencia ESU del lab se eliminó al terminar, por lo que no generó ningún
> cargo.
