> **Nota:** Este repositorio es la documentación pública del proyecto. El código fuente se mantiene privado por contener lógica de negocio sensible y datos de clientes reales en producción. Si querés ver una demo en vivo o tenés preguntas técnicas específicas, escribime directamente a natalia.zoque@gmail.com.

---

# Tempusync — Control de Asistencia con Reconocimiento Facial

Sistema de control de asistencia con reconocimiento facial y gestión de nómina para empresas con múltiples sucursales. Reemplaza tarjetas de marcación, planillas en papel y cálculos manuales de horas con una plataforma cloud que funciona desde cualquier dispositivo con cámara.

---

## El problema real

Las empresas medianas en Latinoamérica siguen controlando asistencia con tarjetas, huelleros viejos o planillas de Excel. El resultado:

- **Fraude constante:** Empleados marcan por otros. Los registros se alteran. No hay forma de verificar quién realmente llegó.
- **Horas de cálculo manual:** Cada quincena alguien se sienta a sumar horas ordinarias, extras, nocturnas, dominicales y festivos. Se equivoca. Se reclama. Se recalcula.
- **Cero visibilidad multi-sucursal:** Cada sede maneja su propio sistema. No hay consolidado ni control real desde la oficina central.
- **Hardware costoso:** Los sistemas biométricos tradicionales requieren lectores de huella por sede, mantenimiento y licencias de software de escritorio.

Tempusync elimina todo eso. Una cámara, un navegador, cero hardware adicional.

---

## Cómo funciona

**Registro de asistencia**
1. El empleado se para frente a la cámara del kiosco (tablet, laptop, lo que haya).
2. El sistema detecta su rostro, lo compara contra los descriptores faciales almacenados y lo identifica.
3. Se registra la entrada o salida con foto, hora exacta y nivel de confianza del reconocimiento.
4. Si no hay match, el intento queda logueado para auditoría.

**Gestión de horarios**
- Se asignan turnos fijos o flexibles por empleado.
- Se configura tolerancia de llegada tarde y salida temprana.
- El sistema calcula automáticamente horas trabajadas vs. horas requeridas por periodo.

**Reportes y nómina**
- Al cerrar un periodo quincenal, el sistema genera el desglose: horas ordinarias, extras diurnas, extras nocturnas, recargos dominicales.
- Se exporta a Excel listo para integrar con el software de nómina.
- Los administradores revisan, aprueban o ajustan registros antes del cierre.

**Multi-tenancy**
- Cada empresa es un tenant aislado. Los datos nunca se cruzan.
- Dentro de cada empresa: sucursales, zonas, cargos, tipos de novedad — todo configurable.
- Seguridad a nivel de base de datos con Row Level Security de PostgreSQL.

---

## Tecnologías usadas

| Capa | Tecnología | Razón |
|------|-----------|-------|
| Frontend | Next.js 16 + React 19 + TypeScript | Full-stack en un solo proyecto, rendering híbrido |
| UI | Tailwind CSS + shadcn/ui | Componentes accesibles, tema oscuro nativo |
| Base de datos | Supabase (PostgreSQL) | Auth, RLS, tiempo real, sin servidor propio |
| Reconocimiento facial | face-api.js (TensorFlow.js) | Procesamiento 100% en navegador, privacidad por diseño |
| Exportación | xlsx | Generación directa de Excel para nómina |
| Estado | Zustand | Estado del kiosco sin boilerplate |
| Email | Resend | Correos transaccionales |
| Hosting | Vercel | Deploy automático, edge functions |

---

## Demo

🔗 [Ver demo en producción](#) — *(link disponible bajo solicitud)*
📹 [Ver video del flujo](#) — *(link disponible bajo solicitud)*

---

## Estado actual

- **En producción** con empresas reales usando el sistema
- **29+ migraciones** de base de datos — modelo de datos maduro y estable
- **Iteraciones recientes:** paginación de reportes, queries cacheadas para performance, configuración de nómina por cargo, hardening de seguridad

---

## Decisiones de producto

**Reconocimiento facial en el navegador, no en servidor**
Los descriptores faciales (vectores de 128 floats) se generan y comparan en el navegador del cliente. El servidor nunca procesa imágenes faciales. Esto elimina latencia de red para el matching, reduce costos de infraestructura y mantiene los datos biométricos fuera del tráfico de red.

**Salario asociado al cargo, no al empleado**
Inicialmente el salario estaba en la tabla de empleados. Se movió a la tabla de cargos. Si 15 personas tienen el mismo cargo, el salario se configura una sola vez. Cuando hay aumento, se cambia en un lugar, no en 15 registros.

**Sin hardware propietario**
El sistema funciona con cualquier cámara web. Una tablet de $200 en un soporte es el kiosco. No hay lector de huellas, no hay dispositivo propietario, no hay vendor lock-in de hardware.

**Seguridad en la base de datos, no en la aplicación**
Toda la isolación multi-tenant se implementa con Row Level Security de PostgreSQL. Si alguien bypassea la aplicación y consulta la base directo, los filtros de tenant siguen activos.

**Permisos en dos capas**
El acceso a features se controla por plan de la empresa Y por rol del usuario. Las dos condiciones deben cumplirse. Esto permite granularidad sin complejidad explosiva.

**Excel sobre PDF para reportes de nómina**
Los contadores y equipos de nómina necesitan manipular los datos, no solo verlos. Exportar a Excel permite que integren directo con su software sin re-digitar.

**Se descartó: app móvil nativa**
El kiosco es una web app responsive. Funciona en tablets y celulares sin publicar en App Store ni Play Store. Menos fricción de distribución, una sola base de código, actualizaciones instantáneas.

**Se descartó: reconocimiento por huella dactilar**
Requiere hardware específico por ubicación, drivers y mantenimiento. La cámara es universal. El reconocimiento facial con face-api.js logra ~98% de precisión con buena iluminación, suficiente para el caso de uso.

---

## Qué haría diferente hoy

**Empezar con el modelo de nómina antes que con el de asistencia**
El sistema se construyó desde la asistencia hacia la nómina. Pero los requisitos de nómina (periodos quincenales, recargos, festivos) terminaron redefiniendo la estructura de datos de asistencia. Si empezara de cero, diseñaría primero el modelo de liquidación y desde ahí derivaría qué datos necesita capturar la asistencia.

**Definir roles y permisos desde el día uno**
Los roles se fueron agregando según la necesidad. Esto generó refactors innecesarios. Un mapa completo de roles desde el inicio habría evitado varias migraciones.

**Separar la captura facial del registro de asistencia**
Hoy el componente de kiosco mezcla lógica de reconocimiento facial con lógica de negocio de asistencia. Deberían ser dos capas independientes para facilitar agregar otros métodos de identificación en el futuro.

**Internacionalización desde el inicio**
El sistema está en español con strings hardcodeados en componentes. Mover a i18n ahora es un refactor grande. Si hubiera usado un sistema de traducciones desde el principio, escalar a otros mercados sería trivial.

**Más tests automatizados desde el primer sprint**
En un sistema donde un error de cálculo de horas impacta directamente el salario de personas reales, los tests de la lógica de nómina deberían haber sido prioridad desde el inicio.

---

Construido por Natalia Zoque · [Labs IngenIA](https://www.labsingenia.com)
