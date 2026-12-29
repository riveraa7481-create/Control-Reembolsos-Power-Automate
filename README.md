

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

## 📂 Estructura del repositorio

| Carpeta o archivo | Contenido |
|---|---|
| `solucion/` | Solución de Power Automate sin datos personales |
| `Banner/` | Imagen de portada |
| `README.md` | Documentación del proyecto |

## ⚠️ Limitaciones conocidas
- Los duplicados solo se detectan entre gastos pendientes de la misma persona y fecha.
- Las aprobaciones se procesan una por una.
- Un gasto sin respuesta del jefe sigue `Pendiente` y podría volver a enviarse.

## 🎯 Conclusión

Este proyecto aplica flujos programados, agrupación de datos, aprobaciones y manejo de errores para ordenar el proceso de reembolsos.

---

<p align="center">
  <b>Desarrollado por David Rivera Espinoza</b>
</p>
