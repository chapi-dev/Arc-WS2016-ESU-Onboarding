# 04 — Puntos de atención y preguntas frecuentes

## Puntos de atención detectados en el laboratorio

| # | Situación | Qué hacer |
|---|---|---|
| 1 | El script se ejecuta por **sesión remota** (PowerShell Remoting, SSH) o en **Server Core** y se queda en *"Please login using the pop-up browser"* | Cancelar y relanzar `azcmagent connect` con los mismos parámetros más `--use-device-code` ([docs/01 paso 6](01-onboarding-azure-arc.md#paso-6--ejecutar-el-script-en-el-servidor)) |
| 2 | *Device code* bloqueado: *"Ha iniciado sesión correctamente, pero no cumple los criterios…"* | Es **Conditional Access** del tenant. Usad **service principal** (*Authenticate machines automatically*) |
| 3 | Con service principal: `AADSTS7000215: Invalid client secret provided` | Se ha copiado el **Secret ID** en lugar del **Value**. Generad un secreto nuevo y copiad la columna *Value* (solo se ve una vez) |
| 4 | Al crear la licencia, el SKU queda fijado en *Standard* | Es lo esperado con **Virtual cores**: no existe Datacenter + Virtual cores |
| 5 | En *Enable ESUs* el desplegable de licencias sale vacío: *"We couldn't find an ESU license with the selected core type"* | La licencia está **desactivada** o el tipo de core no coincide. Activadla y elegid el mismo tipo de core |
| 6 | Tras *Enable ESUs*, `azcmagent show` sigue mostrando *Inactive* | Esperad unos minutos a que el agente refresque la licencia (en el lab, menos de 5 minutos) |
| 7 | El servidor no aparece en *Eligible resources* | Comprobad que el agente es la versión **1.62 o superior** y que el servidor está *Connected* |

## Preguntas frecuentes

**¿Necesitamos algo de Microsoft para empezar?**
No. Con una suscripción de Azure, permisos sobre el grupo de recursos y
Software Assurance (o SPLA o licencias por suscripción), lo hacéis vosotros.

**¿Hay que instalar claves (MAK) en los servidores?**
No. Con Arc la entrega de ESU es *keyless*: la habilita el agente.

**¿Cambia cómo parcheamos?**
No. Los parches ESU llegan por la vía que ya uséis: WSUS, Windows Update,
Configuration Manager o Azure Update Manager. Las máquinas con ESU tienen
además Azure Update Manager, Change Tracking e Inventory y Machine
Configuration sin coste adicional.

**¿Cuándo empieza a cobrarse?**
Las ESU de WS2016 se facturan desde el **13 de enero de 2027**, mensualmente
por cores de las licencias **activadas**, estén vinculadas o no a servidores.
Si se activa una licencia o se amplían cores **después del 12/01/2027**, hay
**back-billing** desde esa fecha.

**¿Y los servidores que vamos a migrar a Azure en las próximas semanas?**
Si acaban como **VMs de Azure**, reciben las ESU **gratis y automáticamente**,
sin Arc ni licencia. Arc + licencia solo hace falta para los servidores que
sigan on-premises o en otro proveedor a partir del 12/01/2027.

**¿Servidores de disaster recovery o de dev/test?**
En Windows Server 2016 **no** hay beneficio gratuito ni para DR ni para
dev/test con suscripción de Visual Studio (en 2012 sí lo había). Hay que
incluir esos cores en la licencia.

**¿Y VDI?**
No uséis Arc para VDI. Microsoft indica usar claves MAK.

**¿Qué pasa cuando actualicemos un servidor a WS2019 o superior?**
Reducid los cores de la licencia, desvinculad el servidor o desactivad la
licencia. El cambio no es automático: la facturación va ligada a la licencia
activada.
