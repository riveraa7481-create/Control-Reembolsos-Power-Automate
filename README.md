<h1 align="center">Trabajo Integrador – Control de Reembolsos con Power Automate</h1>
<p align="center">
  <img src="Banner/banner.png" width="100%" alt="Control de Reembolsos">
</p>

## 📌 Descripción del proyecto

Flujo automatizado para controlar los reembolsos de gastos de **Distribuidora Andina**. Cada día a las 5 p. m. agrupa los gastos pendientes por persona y fecha, los suma y decide si se aprueban solos o si los revisa el jefe.

## ❗ Problemática

La empresa no tiene control sobre los reembolsos. Se necesita sumar los gastos de cada persona por día, detectar posibles facturas duplicadas y dejar registrada cada decisión.

## 🛠️ Herramientas utilizadas

- **Power Automate:** construcción del flujo.
- **SharePoint:** lista donde se registran los gastos y su estado.
- **Aprobaciones:** decisión del jefe.
- **Office 365 Outlook:** envío de avisos por correo.
- **GitHub:** almacenamiento y documentación del proyecto.

## ⚙️ Desarrollo del flujo

<details>
<summary><b>🔄 Ver el flujo completo</b></summary>
<p align="center">
  <img src="capturas/flujo-completo.png" width="70%" alt="Flujo completo en Power Automate">
</p>
</details>

### 1. 📥 Lectura
- Se ejecuta de forma programada todos los días a las 5 p. m.
- Obtiene los gastos con estado `Pendiente`.

### 2. 🧮 Agrupación
- Crea una clave con el código de usuario y la fecha de gasto.
- Suma los montos de cada grupo.
- Revisa si hay números de factura repetidos dentro del grupo.

### 3. ✅ Decisión

| Situación | Resultado |
|---|---|
| Suma hasta S/ 200 sin duplicado | Aprobación automática |
| Suma mayor a S/ 200 | Aprobación del jefe |
| Posible duplicado | Aprobación del jefe con advertencia |

### 4. 📧 Actualización y avisos
- Cambia el estado a `Aprobado` o `Rechazado`.
- Si se aprueba, avisa al colaborador y a Administración.
- Si se rechaza, avisa al colaborador con el comentario del jefe.

### 5. 🛡️ Manejo de errores
- Usa bloques **Try/Catch**: si algo falla, envía un aviso y marca la ejecución como fallida.

## 📈 Resultados esperados

| Caso | Datos | Resultado esperado |
|---|---|---|
| Pequeño | E001: S/ 80 | Aprobación automática |
| Acumulado | E002: S/ 200 + S/ 150 | Una sola aprobación por S/ 350 |
| Rechazado | E003: S/ 500, el jefe rechaza | Estado Rechazado y correo con su comentario |
| Duplicado | E004: factura F001-245 dos veces, S/ 40 cada una | Aprobación del jefe con advertencia |
| En el límite | E005: S/ 120 + S/ 80 | Aprobación automática |
| Sin gastos | No hay gastos pendientes | Termina sin enviar correos de gastos |
| Falla | Se provoca un error | Aviso por correo y ejecución fallida |

## 📸 Evidencias

### 📬 Correos enviados
<p align="center">
  <img src="capturas/correos_flujo.png" width="75%" alt="Correos de posible duplicado y aprobación automática">
</p>

### 🗂️ Estado en SharePoint
<p align="center">
  <img src="capturas/sharepoint_gastos.png" width="100%" alt="Lista de gastos y su estado en SharePoint">
</p>

## ⚠️ Limitaciones conocidas
- Los duplicados solo se detectan entre gastos pendientes de la misma persona y fecha.
- Las aprobaciones se procesan una por una.
- Un gasto sin respuesta del jefe sigue `Pendiente` y podría volver a enviarse.

## 📂 Estructura del repositorio

| Carpeta o archivo | Contenido |
|---|---|
| `solucion/` | Solución de Power Automate sin datos personales |
| `capturas/` | Capturas del flujo, la lista de SharePoint y los correos |
| `Banner/` | Imagen de portada |
| `README.md` | Documentación del proyecto |

## 🎯 Conclusión

El flujo ordena el control de reembolsos de Distribuidora Andina: agrupa los gastos por persona y fecha, aprueba automáticamente los montos de hasta S/ 200 sin duplicados y envía al jefe los demás. Además, registra cada decisión en SharePoint, avisa por correo y contempla el manejo de errores.

Como mejoras pendientes quedan detectar duplicados entre fechas distintas, procesar las aprobaciones en paralelo y evitar que un gasto sin respuesta se envíe dos veces.

---

<p align="center">
  <b>Desarrollado por David Rivera Espinoza</b>
</p>
