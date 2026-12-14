# 02 — Licencia ESU de Windows Server 2016: crear, activar y vincular

> Una vez el servidor está conectado a Arc, las ESU se habilitan en dos
> pasos: **crear una licencia ESU** en Azure Arc y **vincularla** a los
> servidores. No se instala nada más en el servidor.

```text
  Licencia ESU (Azure)  ──vincular──►  Servidor Arc  ──►  Agente: ESU "Active"
  SKU + tipo de core + nº cores         (Enable ESUs)        └─► recibe los parches ESU por
  Activada / Desactivada                                         WSUS / WU / MECM / Update Manager
```

---

## 0. Dónde se gestiona

Portal → **Azure Arc → Licenses → ESU - Windows Server 2016**. Hay tres
pestañas:

- **Licenses**: las licencias ESU creadas.
- **Eligible resources**: los servidores WS2016 conectados a Arc y su estado ESU.
- **Usage overview (preview)**: consumo.

![ESU Windows Server 2016 - sin licencias](images/17-esu-ws2016-licenses.png)

En **Eligible resources** ya aparece el servidor, con *ESU status* **Unknown**
(todavía sin licencia). El portal recuerda que hace falta el agente **1.62 o
superior**.

![Eligible resources antes](images/18-esu-eligible-resources-before.png)

---

## 1. Crear la licencia ESU

**Licenses → Create**.

| Campo | Valor del lab | Cómo decidirlo |
|---|---|---|
| Resource group | `rg-arc-ws2016-lab` | Donde queráis gestionar las licencias |
| License name | `esu-ws2016-std-lab` | Nombre descriptivo (p. ej. por entorno o SKU) |
| **Activation status** | *Deactivated* al crearla | Si se crea **desactivada** no factura ni funciona hasta que la activéis |
| Region | West Europe | |
| **Core type** | **Virtual cores** | *Virtual cores* = licenciar por VM. *Physical cores* = licenciar el host completo |
| **SKU** | Windows Server 2016 **Standard** | Con *Virtual cores* el portal **fija el SKU en Standard** |
| **Total cores** | **8** | Mínimo **8 cores por VM** (y 16 por servidor físico) |

![Crear licencia - Basics](images/19-esu-create-license-basics.png)

> 💡 **Standard vs Datacenter, físico vs virtual** (guía oficial de licencias)
> - Solo hay **3 combinaciones válidas**: *Standard + Virtual cores*,
>   *Standard + Physical cores* y *Datacenter + Physical cores*.
>   *Datacenter + Virtual cores* no existe.
> - **Por VM** → *Virtual cores* + **Standard**, aunque el SO de la VM sea
>   Datacenter. Mínimo **8 vCores por VM**. Es lo habitual cuando solo algunas
>   VMs del host son WS2016 o están en un proveedor externo.
> - **Por host** → *Physical cores*, mínimo **16 cores por máquina**.
>   **Standard** cubre hasta 2 VMs; **Datacenter**, VMs ilimitadas en ese
>   host. Compensa cuando hay muchas VMs WS2016 en el mismo host.
> - Una vez creada la licencia, **la edición y el tipo de core no se pueden
>   cambiar**; el número de cores sí.
> - Una licencia admite hasta 10.000 cores, y un grupo de recursos hasta 800
>   licencias.
> - Detalle y escenarios de ejemplo: [License provisioning guidelines](https://learn.microsoft.com/azure/azure-arc/servers/license-extended-security-updates).

En **Review + create** hay que **confirmar que tenéis Software Assurance**
(o licencias por suscripción o SPLA). El portal muestra una estimación de
coste:

```text
Windows Server 2016 Standard Edition · 8 virtual cores   ->  $41.65 / mes (estimado)
Back-billing (one-time)                                  ->  $0.00 — "No back-billing before 13 January 2027"
```

![Review + create](images/20-esu-create-license-review.png)

Licencia creada:

![Licencia creada](images/21-esu-license-created.png)

![Lista de licencias (desactivada)](images/22-esu-license-list.png)

---

## 2. Activar la licencia

> ⚠️ **Solo se pueden vincular licencias activadas.** Si intentáis vincular
> una licencia desactivada, el diálogo *Enable ESUs* responde: *"We couldn't
> find an Extended Security Updates license with the selected core type"*.

Abre la licencia → **Edit** → *Activation status* = **Activated** → **Save**.

El portal avisa del back-billing:

> *After January 12, 2027, newly activated ESU licenses and total core
> increases are subject to back-billing. This one-time fee is charged at the
> typical ESU monthly rate for the time since support ended.*

![Activar licencia](images/26-esu-license-activate.png)

![Licencia activada](images/28-esu-license-activated.png)

> 📅 **Recomendación**: cread y activad las licencias **antes del 12/01/2027**.
> Antes del 13/01/2027 una licencia activa no factura. A partir de esa fecha
> factura mensualmente por cores, esté vinculada o no a servidores.

---

## 3. Vincular la licencia a la máquina (*Enable ESUs*)

**ESU - Windows Server 2016 → Eligible resources** → selecciona los
servidores → **Enable ESUs**.

![Seleccionar máquina](images/23-esu-eligible-select-machine.png)

En el diálogo:

1. **Core type**: el mismo que el de la licencia (*Virtual cores*).
2. **ESU license**: la licencia activada (`esu-ws2016-std-lab`, 8 cores).
3. **Recommended management capabilities**: sin coste adicional para
   máquinas con ESU. Se pueden dejar marcadas:
   - Ajustes de seguridad recomendados.
   - **Actualización automática del agente de Arc**.
   - **Evaluación periódica de updates con Azure Update Manager**.
   - Política de *Windows Security Baseline* en modo **solo auditoría**.
4. **Enable**.

![Diálogo Enable ESUs](images/24-esu-enable-dialog.png)

Resultado: *ESU status* = **Enabled**.

![ESU Enabled](images/29-esu-eligible-enabled.png)

Una licencia puede cubrir **varios servidores** mientras tenga cores
suficientes: 8 vCores por cada VM vinculada.

---

## 4. Verificar

### En el portal

En la ficha del servidor Arc, la tarjeta **Extended Security Updates**
aparece como **Enabled**:

![Overview con ESU Enabled](images/32-arc-machine-overview-esu-enabled.png)

### En el servidor

Pasados unos minutos, el agente recibe la licencia:

```powershell
& "$env:ProgramW6432\AzureConnectedMachineAgent\azcmagent.exe" show
```

```text
Extended Security Updates
  Status                                : Active
  Expiration Date                       : 2027-01-13 01:46:28 +0000 UTC
```

Salida completa: [`logs/03-azcmagent-show-esu-active.log`](../logs/03-azcmagent-show-esu-active.log).

> ℹ️ La *Expiration Date* se renueva sola mientras la licencia siga
> activada y vinculada. No es la fecha de fin de las ESU.

A partir de aquí, el servidor recibe los parches ESU de Windows Server 2016
por la vía de parcheo que ya uséis (WSUS, Windows Update, Configuration
Manager o Azure Update Manager). **Seguid configurando el origen de updates
igual que hasta ahora.**

---

## 5. Gestión del día a día

| Acción | Dónde | Efecto en facturación |
|---|---|---|
| Añadir servidores | *Eligible resources → Enable ESUs* | Si faltan cores, ampliar la licencia (aumentar cores después del 12/01/2027 genera back-billing) |
| Servidor migrado a WS2019+ o a Azure | Desvincular / reducir cores | Se factura con los cores reducidos en ~5 días |
| Dejar de usar ESU | Desactivar o borrar la licencia | Se factura hasta ~5 días después del cambio |
| Reactivar una licencia | *Edit → Activated* | Back-billing del periodo en que estuvo desactivada |

> 💡 **Servidores que acaban como VM de Azure**: las VMs de Azure reciben las
> ESU **gratis y automáticamente**, sin Arc ni licencia.
