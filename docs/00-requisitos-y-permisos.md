# 00 — Requisitos y permisos

> Lista completa de lo que hace falta **en Azure**, **en el servidor**, **en la
> red** y **en SQL Server** antes de conectar los servidores a Azure Arc y
> habilitar las ESU. Todo procede de la documentación oficial de Microsoft
> (enlaces al final) y de las definiciones reales de los roles de Azure.

---

## 1. Licenciamiento

| Requisito | Detalle |
|---|---|
| ESU de Windows Server 2016 | **Software Assurance** activa (EA, EAS, EES, SCE u Open Value), o servidores licenciados por **SPLA** o por **suscripción** (en esos dos casos no hace falta SA). Se declara al crear la licencia ESU |
| ESU de SQL Server 2016 (si aplica) | Van aparte de las de Windows. Requieren SA o licenciamiento por suscripción (pay-as-you-go) de SQL Server |
| Ediciones de WS2016 cubiertas | Standard y Datacenter |
| No aplica | **VDI** (usar claves MAK), VMs en **Azure** (ESU gratuitas y automáticas, sin Arc) |

---

## 2. Azure: suscripción

### 2.1 Proveedores de recursos (*resource providers*)

Deben estar **registrados** en la suscripción donde se crean los recursos Arc:

| Proveedor | Para qué |
|---|---|
| `Microsoft.HybridCompute` | Servidores Arc y licencias ESU (**obligatorio**) |
| `Microsoft.GuestConfiguration` | Extensiones y machine configuration (**obligatorio**) |
| `Microsoft.HybridConnectivity` | Conectividad: SSH, Windows Admin Center (**obligatorio**) |
| `Microsoft.AzureArcData` | **SQL Server enabled by Azure Arc** (obligatorio si hay SQL) |
| `Microsoft.Compute` | Azure Update Manager y actualización automática de extensiones |

```powershell
az account set --subscription "<SUSCRIPCION>"
az provider register --namespace Microsoft.HybridCompute
az provider register --namespace Microsoft.GuestConfiguration
az provider register --namespace Microsoft.HybridConnectivity
az provider register --namespace Microsoft.AzureArcData
az provider register --namespace Microsoft.Compute
```

Para registrar proveedores hace falta permiso `*/register/action` en la
suscripción (por ejemplo, **Contributor** u **Owner** de la suscripción). Es
una tarea de una sola vez.

### 2.2 Región

- Usad **la misma región** para el servidor Arc y para la instancia SQL Arc.
- SQL Server enabled by Azure Arc está disponible, entre otras, en **West
  Europe**, **North Europe**, **France Central**, **Germany West Central**,
  **Italy North** y **Sweden Central**. Consultad la lista completa en la
  documentación de SQL.

---

## 3. Azure: roles RBAC

### 3.1 Por tarea

| Tarea | Rol mínimo recomendado | Ámbito |
|---|---|---|
| **Conectar servidores a Arc** (usuario o *service principal* del script) | **Azure Connected Machine Onboarding** | Grupo de recursos destino |
| Elegir el grupo de recursos en el asistente *Generate script* del portal | **Reader** (además del anterior) | Grupo de recursos |
| **Conectar SQL Server** durante el onboarding (check *Connect SQL Server*) | **Azure Connected Machine Onboarding** + permisos `Microsoft.AzureArcData/register/action`, `Microsoft.HybridCompute/machines/extensions/read` y `/write`, `Microsoft.Resources/deployments/validate/action` → en la práctica, **Contributor** en el RG o un rol personalizado | Grupo de recursos (+ **Reader** en la suscripción) |
| **Crear, modificar, activar o borrar licencias ESU** | **Azure Connected Machine Resource Administrator** (incluye `Microsoft.HybridCompute/licenses/*`) | Grupo de recursos de las licencias |
| **Vincular licencias a servidores** (*Enable ESUs*) | **Azure Connected Machine Resource Administrator** (incluye `machines/licenseProfiles/*`) | Grupo de recursos de los servidores (y lectura sobre la licencia) |
| Gestionar servidores Arc (extensiones, etiquetas, borrar) | **Azure Connected Machine Resource Administrator** | Grupo de recursos |
| Solo consultar inventario y estado ESU | **Reader** | Suscripción o grupo de recursos |
| Asociar un **Private Link Scope** | Permiso `Microsoft.HybridCompute/privateLinkScopes/read` sobre el scope | Recurso Private Link Scope |

> 💡 **Contributor** u **Owner** cubren todo lo anterior, pero se recomienda
> el mínimo privilegio. Para el onboarding masivo, usad un **service
> principal** con solo **Azure Connected Machine Onboarding** sobre el RG.

### 3.2 Qué incluye cada rol de Arc (definición real)

| Rol | Acciones relevantes |
|---|---|
| **Azure Connected Machine Onboarding** | `machines/read`, `machines/write`, `machines/addExtensions/action`, `settings/*`, `gateways/read`, `privateLinkScopes/read`, asociaciones de DCR. **No** puede crear licencias ESU |
| **Azure Connected Machine Resource Administrator** | `machines/*`, `machines/extensions/*`, **`machines/licenseProfiles/*`**, **`licenses/*`**, `runCommands/*`, `settings/*`, `gateways/*`, `privateLinkScopes/*`, `deployments/*` |
| **Azure Connected Machine Resource Manager** | Lectura, escritura y borrado de máquinas y extensiones, **`licenseProfiles/*`** (vincular), pero **no `licenses/*`** (no crea licencias) |

### 3.3 Service principal para onboarding a escala

| Elemento | Valor |
|---|---|
| Rol | **Azure Connected Machine Onboarding** |
| Ámbito | Solo el grupo de recursos destino |
| Secreto | Copiad el campo **Value** del secreto (no el *Secret ID*). Guardadlo en Key Vault y rotadlo |
| Conditional Access | Si vuestro tenant bloquea el *device code flow*, el service principal es la alternativa |

---

## 4. Servidor Windows Server 2016

| Requisito | Detalle |
|---|---|
| Sistema operativo | Windows Server 2016 x64, Standard o Datacenter (Desktop Experience o Server Core). Microsoft seguirá publicando versiones nuevas del agente para WS2016 hasta **febrero de 2030** |
| Agente Azure Connected Machine | **Versión 1.62 o superior** para las ESU de WS2016 |
| Permisos locales | Cuenta del **grupo de Administradores locales** para instalar el agente y ejecutar el script |
| Política de ejecución de PowerShell | `Bypass`, `RemoteSigned` o `Unrestricted`. **No se admite `AllSigned`** (revisad las GPO) |
| Derecho *Log on as a service* | La cuenta virtual `NT SERVICE\himds` debe tenerlo. Por defecto lo tiene; revisadlo si una GPO personaliza *User Rights Assignment* |
| .NET Framework | **4.7.2 o superior** si el servidor tiene SQL Server (requisito de la extensión de SQL) |
| TLS | TLS 1.2 habilitado para la salida a Azure |
| Certificados para ESU | El servidor debe poder obtener las CA intermedias de Microsoft: *Microsoft Azure RSA TLS Issuing CA 03, 04, 07 y 08* (automático vía `www.microsoft.com/pkiops/certs`; también se pueden instalar a mano) |
| Imágenes clonadas | No instaléis el agente en una imagen maestra (*golden image*) ni con sysprep: conectad cada servidor **después** de clonarlo |
| Hardening CIS | El agente no está probado sobre sistemas endurecidos con CIS Benchmark: validadlo antes en un piloto |

---

## 5. Red (salida HTTPS 443)

### 5.1 Mínimo si Arc se usa **solo para ESU**

| URL | Cuándo |
|---|---|
| `download.microsoft.com` | Instalación y actualizaciones del agente |
| `login.windows.net`, `login.microsoftonline.com`, `*.login.microsoft.com` | Siempre (Microsoft Entra ID) |
| `management.azure.com` | Al conectar o desconectar un servidor |
| `*.his.arc.azure.com` | Siempre (identidad y metadatos) |
| `*.guestconfiguration.azure.com` | Siempre (extensiones) |
| `www.microsoft.com/pkiops/certs` | Siempre para ESU (**HTTP 80 y HTTPS 443**): certificados intermedios |
| `*.<region>.arcdataservices.com` (p. ej. `*.westeurope.arcdataservices.com`) | Si hay **ESU de SQL Server** |

### 5.2 Completo (Arc con extensiones, Update Manager, SQL…)

Además de lo anterior:

| URL | Cuándo |
|---|---|
| `pas.windows.net` | Siempre |
| `guestnotificationservice.azure.com`, `*.guestnotificationservice.azure.com` | Siempre |
| `*.servicebus.windows.net` | Siempre (notificaciones); también SSH y Windows Admin Center |
| `*.blob.core.windows.net` | Descarga de paquetes de extensiones y aplicaciones |
| `*.<region>.arcdataservices.com` | SQL Server enabled by Azure Arc (inventario y uso) |
| `aka.ms`, `*.web.core.windows.net` | SQL Server enabled by Azure Arc |
| `dls.microsoft.com` | Solo si usáis hotpatching, Azure Benefits o pago por uso de Windows Server |

**Service tags** (si filtráis por IP): `AzureActiveDirectory`,
`AzureTrafficManager`, `AzureResourceManager`, `AzureArcInfrastructure` (el
rango completo, no solo el regional), `Storage` y `AzureFrontDoor.Frontend`.

> 💡 **Proxy**: indicadlo en el asistente (*Proxy server URL*) o con
> `azcmagent config set proxy.url`. Para reducir las URLs a permitir en el
> proxy, podéis usar **Azure Arc gateway**.
>
> ⚠️ El servicio de datos de SQL (`*.arcdataservices.com`) **no admite
> Private Link**: debe salir por Internet o por proxy.

Comprobación desde el servidor, antes de conectarlo:

```powershell
& "$env:ProgramW6432\AzureConnectedMachineAgent\azcmagent.exe" check --location westeurope
```

---

## 6. SQL Server (si el servidor tiene SQL)

| Requisito | Detalle |
|---|---|
| Versión de SQL | **SQL Server 2014 o posterior, 64 bits** (SQL 2016 incluido). No se admite la edición *Business Intelligence* |
| Cuenta de servicio de SQL | Debe ser miembro del rol fijo **sysadmin** (lo es por defecto) |
| Login `NT AUTHORITY\SYSTEM` | Debe **existir, estar habilitado y tener `CONNECT SQL`**. La extensión se despliega como LocalSystem y conecta con autenticación integrada. Si el hardening lo ha quitado, la extensión falla |
| Bases de datos | Solo se gestionan las que están **ONLINE** y en modo **READ_WRITE** |
| Proxy | Si el servidor tiene `HTTPS_PROXY` a nivel de sistema, excluid `localhost` y `127.0.0.1` (`NO_PROXY`) |
| No soportado | SQL en contenedores, instancias con `#` en el nombre, varias instancias con el mismo nombre en el mismo host, AG con réplicas en FCI, SSRS en modo SharePoint |

Comprobar el login `NT AUTHORITY\SYSTEM` en cada instancia:

```sql
SELECT sp.name AS login_name,
       CASE WHEN sp.is_disabled = 1 THEN 'DISABLED' ELSE 'ENABLED' END AS login_status,
       ISNULL(p.state_desc, 'NONE (implicit)') AS connect_sql_permission
FROM sys.server_principals AS sp
LEFT JOIN sys.server_permissions AS p
       ON p.grantee_principal_id = sp.principal_id
      AND p.permission_name = N'CONNECT SQL'
      AND p.class_desc = N'SERVER'
WHERE sp.name = N'NT AUTHORITY\SYSTEM';
```

Comprobar el estado de las bases de datos:

```sql
SELECT name, state_desc, CASE WHEN is_read_only = 0 THEN 'READ_WRITE' ELSE 'READ_ONLY' END AS mode
FROM sys.databases;
```

> ℹ️ Si vuestra política de seguridad lo exige, la extensión de SQL puede
> funcionar en **modo de mínimo privilegio** (*least privilege*), con
> permisos acotados en lugar de los predeterminados. Ver
> [Configure least privilege](https://learn.microsoft.com/sql/sql-server/azure-arc/configure-least-privilege).

---

## 7. Checklist rápido

- [ ] SA, SPLA o licencias por suscripción confirmadas para WS2016 (y SQL 2016 si aplica).
- [ ] Proveedores de recursos registrados (sección 2.1).
- [ ] Grupo de recursos creado para servidores Arc y otro (o el mismo) para licencias ESU.
- [ ] Roles asignados: *Onboarding* para quien conecta y *Resource Administrator* para quien gestiona licencias (sección 3).
- [ ] Service principal creado si el onboarding es a escala.
- [ ] URLs abiertas en firewall o proxy (sección 5) y `azcmagent check` correcto.
- [ ] Política de ejecución de PowerShell distinta de `AllSigned` y `NT SERVICE\himds` con *Log on as a service*.
- [ ] Si hay SQL: .NET 4.7.2+, `NT AUTHORITY\SYSTEM` con `CONNECT SQL` y cuenta de servicio en sysadmin.
- [ ] Licencias ESU creadas y vinculadas **antes del 12/01/2027**.

---

## Referencias oficiales

- [Connected Machine agent prerequisites](https://learn.microsoft.com/azure/azure-arc/servers/prerequisites) (sistemas operativos, roles, proveedores)
- [Connected Machine agent network requirements](https://learn.microsoft.com/azure/azure-arc/servers/network-requirements) (URLs y service tags)
- [Prepare to deliver ESUs for Windows Server](https://learn.microsoft.com/azure/azure-arc/servers/prepare-extended-security-updates) (URLs mínimas para ESU y CA requeridas)
- [Prerequisites - SQL Server enabled by Azure Arc](https://learn.microsoft.com/sql/sql-server/azure-arc/prerequisites)
- [Azure built-in roles: Hybrid + multicloud](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles/hybrid-multicloud)
- [Azure Arc gateway](https://learn.microsoft.com/azure/azure-arc/servers/arc-gateway)
