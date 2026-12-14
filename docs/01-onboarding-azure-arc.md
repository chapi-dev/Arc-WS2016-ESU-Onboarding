# 01 — Onboarding de Windows Server 2016 a Azure Arc (procedimiento oficial)

> Método: **portal de Azure → script generado → ejecución en el servidor**.
> Es el mismo procedimiento que para cualquier Windows Server. Para muchos
> servidores a la vez, mira las opciones a escala al final del documento.

---

## Paso 1 — Azure Arc → Machines → Onboard/Create

Portal → **Azure Arc** → **Infrastructure → Machines**. El propio portal ya
avisa de que el soporte de Windows Server 2016 termina el 12/01/2027.

![Azure Arc Machines](images/01-arc-machines-blade.png)

Pulsa **Onboard/Create → Onboard existing machines**.

![Onboard/Create](images/02-onboard-create-menu.png)

---

## Paso 2 — Pestaña *Basics*

![Asistente Onboard existing machines](images/03-onboard-existing-machines.png)

| Campo | Valor usado en el lab | Comentario |
|---|---|---|
| Subscription | La suscripción destino | Donde vivirá el recurso Arc |
| Resource group | `rg-arc-ws2016-lab` | Agrupad los servidores Arc como os encaje (por entorno, área…) |
| Region | West Europe | Solo indica dónde se guardan los metadatos; no mueve el servidor |
| Operating system | Windows | |
| **Connect SQL Server** | ✅ marcado | Conecta automáticamente las instancias SQL del servidor a Arc (ver [docs/03](03-sql-server-azure-arc.md)) |
| TPM-backed Identity (preview) | ❌ desmarcado | Solo si el servidor tiene TPM y cumple los requisitos |
| Automatic agent upgrade | ✅ marcado | Recomendado: el agente se mantiene actualizado solo |

![Basics rellenado](images/04-basics-filled.png)

**Connectivity method**: *Public endpoint*. Si salís por proxy, indicad aquí
la URL. Si queréis reducir las URLs permitidas en el proxy, podéis usar un
**Arc gateway**.

![Conectividad](images/05-basics-agent-connectivity.png)

**Authentication**:

- **Authenticate machines manually**: cada servidor se valida con una cuenta
  de Azure (código de dispositivo). Válido para uno o pocos servidores.
- **Authenticate machines automatically**: usa un *service principal*. Es la
  opción para hacerlo **a escala**.

![Autenticación](images/07-basics-authentication.png)

---

## Paso 3 — Pestaña *Management (preview)*

Permite activar servicios de gestión durante el onboarding. Se puede saltar
y activarlos después.

![Management](images/08-management-tab.png)

---

## Paso 4 — Pestaña *Tags*

Recomendamos etiquetar desde el principio (área, entorno, aplicación,
ubicación…). Las etiquetas se incluyen en el script.

![Tags](images/09-tags-tab.png)

---

## Paso 5 — *Download and run script*

El portal genera un script de PowerShell con la suscripción, el grupo de
recursos, la región, las etiquetas y el tipo de autenticación ya rellenos.
Pulsa **Download**.

![Download and run script](images/10-download-and-run-script.png)

Versión anonimizada del script: [`scripts/OnboardingScript.example.ps1`](../scripts/OnboardingScript.example.ps1).

El script:

1. Descarga el instalador del agente desde Microsoft (`gbl.his.arc.azure.com`).
2. Instala el **Azure Connected Machine agent** y valida la firma del MSI.
3. Ejecuta `azcmagent connect` para crear el recurso en Azure.

---

## Paso 6 — Ejecutar el script en el servidor

En el servidor Windows Server 2016, abre **PowerShell como administrador**:

```powershell
powershell -ExecutionPolicy Bypass -File .\OnboardingScript.ps1
```

Con autenticación manual, el agente abre un navegador para iniciar sesión.

> 💡 **Si el servidor no tiene navegador o ejecutáis el script por sesión
> remota (PowerShell Remoting, SSH, Server Core…)**, el agente se queda
> esperando un navegador que no llega. En ese caso, cuando termine la
> instalación del agente, lanzad solo el `connect` del script añadiendo
> `--use-device-code`:
>
> ```powershell
> & "$env:ProgramW6432\AzureConnectedMachineAgent\azcmagent.exe" connect `
>   --resource-group "<RG>" --tenant-id "<TENANT_ID>" --location "westeurope" `
>   --subscription-id "<SUBSCRIPTION_ID>" --cloud "AzureCloud" `
>   --tags "AREA=Sistemas,Environment=lab,application=Azure Arc" `
>   --enable-automatic-upgrade --use-device-code
> ```

El agente muestra un código de dispositivo:

```text
To sign in, use a web browser to open the page https://login.microsoft.com/device
and enter the code XXXXXXXXX to authenticate.
```

Desde cualquier equipo, abre `https://login.microsoft.com/device` e
introduce el código:

![Introducir código](images/12-device-code-enter.png)

Confirma el inicio de sesión del **Azure Connected Machine Agent**:

![Aprobar](images/14-device-code-approve.png)

![Sesión iniciada](images/15-device-code-signed-in.png)

El agente termina la conexión. Salida completa: [`logs/01-azcmagent-connect.log`](../logs/01-azcmagent-connect.log).

```text
level=info msg="Creating resource in Azure..."
level=info msg="Retrieving certificate..."
level=info msg="Connected machine to Azure"
```

> 🔐 **Si la cuenta tiene bloqueado el *device code flow* por Conditional
> Access** ("Ha iniciado sesión correctamente, pero no cumple los criterios
> para acceder a este recurso"), usad la autenticación con **service
> principal** (*Authenticate machines automatically*). Al copiar el secreto,
> usad el campo **Value** y no el **Secret ID**.

---

## Paso 7 — Verificar

### En el servidor

```powershell
& "$env:ProgramW6432\AzureConnectedMachineAgent\azcmagent.exe" show
```

```text
Resource Name                           : ws2016-sql01
Agent Version                           : 1.71.03627.3635      <-- >= 1.62 requerido para ESU WS2016
Agent Status                            : Connected
MSSQL Server Detected                   : true
Extended Security Updates
  Status                                : Inactive             <-- aún sin licencia ESU
```

Salida completa: [`logs/02-azcmagent-show-before-esu.log`](../logs/02-azcmagent-show-before-esu.log).

### En el portal

El servidor aparece en **Azure Arc → Machines** como **Connected**:

![Máquina conectada](images/11-arc-machines-connected.png)

En la ficha del servidor, la tarjeta **Extended Security Updates** aparece
como *Not enabled*. Es el punto de partida del [paso de ESU](02-esu-licencia-y-vinculacion.md).

![Overview de la máquina Arc](images/16-arc-machine-overview.png)

---

## Onboarding a escala (muchos servidores)

| Opción | Cuándo usarla | Documentación |
|---|---|---|
| Script + **service principal** | Despliegue masivo con vuestra herramienta (SCCM, Ansible, script remoto…) | [onboard-service-principal](https://learn.microsoft.com/azure/azure-arc/servers/onboard-service-principal) |
| **Group Policy** (tarea programada) | Entornos con Active Directory | [onboard-group-policy-powershell](https://learn.microsoft.com/azure/azure-arc/servers/onboard-group-policy-powershell) |
| **Configuration Manager** (task sequence) | Si ya usáis MECM/SCCM | [onboard-configuration-manager-custom-task](https://learn.microsoft.com/azure/azure-arc/servers/onboard-configuration-manager-custom-task) |
| **VMware vCenter / SCVMM** conectado a Arc | VMs gestionadas por vCenter o SCVMM | [deliver ESUs for VMware VMs](https://learn.microsoft.com/azure/azure-arc/vmware-vsphere/deliver-extended-security-updates-for-vmware-vms-through-arc) |

> ⚠️ No uséis Arc para entregar ESU en **VDI**: en ese caso Microsoft
> indica usar claves MAK.
