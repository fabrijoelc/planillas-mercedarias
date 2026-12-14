# Planillas Mercedarias

Sistema web de planillas y recursos humanos para una congregación religiosa con casas en Lima y Cusco
(Perú). Reemplaza un sistema de escritorio antiguo: hace la misma planilla, imprime los mismos
reportes y suma lo que la contadora hacía a mano en Excel.

**[Abrir la demostración](https://fabrijoelc.github.io/planillas-mercedarias/)**: el correo y la clave ya
vienen puestos. Son las pantallas reales con siete trabajadores inventados; no hay servidor detrás, así
que no guarda cambios ni descarga archivos.

![Java 17](https://img.shields.io/badge/Java-17-6D0201)
![Spring Boot 3.4](https://img.shields.io/badge/Spring%20Boot-3.4-6D0201)
![Angular 20](https://img.shields.io/badge/Angular-20-6D0201)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-3B2A22)
![Docker](https://img.shields.io/badge/Docker-3B2A22)
![Estado](https://img.shields.io/badge/estado-desplegado%2C%20en%20pruebas-EAC410)

![Cierre de planilla del mes](capturas/02-cierre.png)

## Qué hace

- **Planilla mensual por sede.** Lima y Cusco se calculan, revisan y cierran por separado. Antes de
  guardar se ve una vista previa en borrador, persona por persona.
- **Cálculos de ley peruana.** AFP y ONP con tasas editables por mes, EsSalud, quinta categoría con el
  método de SUNAT, gratificaciones de julio y diciembre con la bonificación del 9 %, CTS semestral,
  horas extra, faltas y tardanzas, vacaciones, descansos médicos y subsidio.
- **Los mismos reportes que el sistema anterior.** Boletas, planilla única, abonos, efectivo,
  consolidado AFP, resumen general y los de gratificación, medidos contra los originales hasta la
  posición de cada columna.
- **Archivos para presentar.** Telecrédito del banco, Excel para AFPnet, archivos del PDT PLAME,
  certificado de quinta y documentos de cese (certificado de trabajo, carta de CTS y liquidación).
- **Cierre mensual con auditoría.** Un mes cerrado queda congelado en la base de datos; reabrirlo exige
  un motivo y guarda una copia de los importes anteriores.
- **Historia del sistema viejo.** Lee sus planillas en PDF y las usa en el promedio de la
  gratificación, en la quinta y para preparar el mes siguiente.
- **Cuentas y respaldos.** Roles de administradora y de consulta, historial de sueldos, recuperación de
  contraseña y respaldo diario cifrado y comprobado fuera del servidor.

## Capturas

| | |
|---|---|
| ![Acceso](capturas/01-acceso.jpg) | ![Personal activo](capturas/03-personal.png) |
| Acceso | Personal |
| ![Vista previa de la planilla](capturas/06-vista-previa.png) | ![Cómo se compone un pago](capturas/09-composicion.png) |
| Vista previa antes de guardar | Cómo se compone un pago |
| ![Comparar dos meses](capturas/08-comparacion.png) | ![Horas extra](capturas/05-horas-extra.png) |
| Comparar dos meses | Horas extra por horas |
| ![Elegir período](capturas/04-periodos.png) | ![Reportes del mes](capturas/07-reportes.png) |
| Estado de cada mes | Reportes del mes |

<p align="center"><img src="capturas/10-celular.png" alt="Personal en el celular" width="260"></p>

## Cómo está hecho

```mermaid
flowchart LR
    U["Navegador<br/>de la contadora"] -->|HTTPS| P["Caddy<br/>proxy inverso"]
    P --> F["Angular 20 + PrimeNG<br/>pantallas"]
    P -->|/api| B["Spring Boot 3.4<br/>API REST con JWT"]
    B --> D[("PostgreSQL<br/>triggers de cierre")]
    B --> R["PDF, Excel y TXT<br/>OpenPDF · Apache POI"]
    D --> S["Respaldo diario<br/>cifrado y comprobado"]
    S --> E["Copia fuera<br/>del servidor"]
```

- **Backend:** Java 17, Spring Boot 3.4, Spring Security con JWT, JdbcTemplate y JPA, PDFBox para leer
  los PDF antiguos y OpenPDF y Apache POI para generar los reportes.
- **Frontend:** Angular 20 con componentes standalone y signals, PrimeNG 20 y una capa visual propia.
- **Base de datos:** PostgreSQL, con triggers que bloquean la planilla cerrada de cada sede y una pista
  de auditoría que solo se escribe.
- **Despliegue:** Docker Compose detrás de Caddy, en un servidor que no expone la base ni el backend.
- **Pruebas:** más de 700 en el backend (las de integración, contra PostgreSQL real) y más de 400 en
  el frontend, en Chrome. La integración continua corre con una base de datos sintética.

## Retos que resolvió

- **Cuadrar al céntimo con el sistema anterior.** Se calcularon meses reales en paralelo, en una copia
  aislada, y se compararon línea por línea con lo que imprimió el sistema anterior.
- **Leer PDF sin separadores.** El sistema viejo solo exporta PDF y no separa los importes: el
  importador ubica cada uno por coordenadas bajo su columna y lo concilia con los totales impresos.
- **Un mes cerrado no se mueve.** Los cambios de sueldos o de fichas posteriores no tocan una planilla
  cerrada; solo avisan que hay que recalcular los meses abiertos donde esa persona salió.
- **Seguridad sin complicar el uso.** Las sesiones se revocan al cambiar la contraseña, el acceso tiene
  límite de intentos y cada cambio sensible queda auditado con los datos enmascarados.

## Privacidad

Este repositorio es una vitrina. El código fuente y los datos reales están en un repositorio privado,
conforme a la Ley 29733 de Protección de Datos Personales del Perú. La demostración usa solo datos
inventados, y lo que se escribe en ella no sale del navegador.

El escudo y las fotografías de la casa pertenecen a la congregación y se muestran con su permiso.

## Autor

Fabrizio Allcca · [github.com/fabrijoelc](https://github.com/fabrijoelc)
