# Gestión Veterinaria

**Desarrollo de Aplicaciones Móviles I — Semana 7**  
**Actividad formativa:** Utilizando patrones en Aplicaciones Móviles

Aplicación Android desarrollada en **Kotlin** con **Jetpack Compose** para gestionar dueños, mascotas y consultas veterinarias. En la Semana 7 se reorganizó la aplicación con el patrón **Model–View–ViewModel (MVVM)** y se aplicaron criterios de **SOLID** y **KISS** para separar responsabilidades y facilitar las pruebas.

## 1. Funcionalidades

- **Inicio:** visualizar el total de dueños, mascotas y consultas, además del último dueño registrado. El botón **Actualizar resumen** consulta los datos actuales sin una espera artificial.
- **Dueños:** registrar dueños, validar los campos y consultar el listado.
- **Mascotas:** registrar mascotas asociadas a un dueño existente y consultar el listado.
- **Consultas:** registrar consultas asociadas a una mascota existente y consultar sus datos.
- **Navegación:** cambiar entre las cuatro secciones mediante una interfaz desarrollada con Jetpack Compose.

## 2. Arquitectura MVVM

La aplicación separa la interfaz visual, los estados de presentación y el acceso a los datos.

```text
                 VISTAS (Jetpack Compose)
        PantallaVeterinaria / Formularios
                           |
                  eventos y estados
                           |
           VIEWMODELS (LiveData / UiState)
   +----------------+------------------------+
   | InicioViewModel       DuenosViewModel   |
   | MascotasViewModel     ConsultasViewModel|
   +----------------+------------------------+
                           |
                    interfaces de datos
                           |
             RepositorioDuenos
             RepositorioMascotas
             RepositorioConsultas
                           |
               ContenedorVeterinaria
                           |
               VeterinariaRepository
                           |
               Almacenamiento en memoria
```

| Sección | ViewModel | Responsabilidad principal |
|---|---|---|
| Inicio | `InicioViewModel` | Exponer y actualizar el resumen de registros. |
| Dueños | `DuenosViewModel` | Mantener el listado y el resultado del registro de dueños. |
| Mascotas | `MascotasViewModel` | Mantener dueños disponibles, mascotas y resultado del registro. |
| Consultas | `ConsultasViewModel` | Mantener mascotas disponibles, consultas y resultado del registro. |

Las vistas observan estados mediante **LiveData**, muestran los datos y envían acciones de usuario a sus ViewModels. Los ViewModels usan **interfaces de repositorio** para solicitar operaciones, sin implementar directamente el almacenamiento. Las reglas de validación y consistencia de los registros están en las capas de datos y utilidades.

## 3. Organización del proyecto

```text
PizzeriaApp/
├── app/
│   └── MainActivity.kt
├── data/
│   └── src/main/java/com/example/pizzeriaapp/model/
│       ├── Dueno.kt
│       ├── Mascota.kt
│       ├── ConsultaVeterinaria.kt
│       ├── RepositoriosVeterinaria.kt
│       ├── ContenedorVeterinaria.kt
│       └── VeterinariaRepository.kt
├── ui/
│   └── src/main/java/com/example/pizzeriaapp/ui/
│       ├── InicioViewModel.kt
│       ├── DuenosViewModel.kt
│       ├── MascotasViewModel.kt
│       ├── ConsultasViewModel.kt
│       ├── PantallaVeterinaria.kt
│       ├── FormularioMascota.kt
│       ├── FormularioConsulta.kt
│       └── theme/
├── utils/
│   └── src/main/java/com/example/pizzeriaapp/utils/
│       └── Validaciones.kt
└── README.md
```

**Módulos:**

- **`app`:** punto de entrada Android mediante `MainActivity`.
- **`data`:** entidades, contratos de repositorio, contenedor de dependencias e implementación del repositorio.
- **`ui`:** pantallas Compose y cuatro ViewModels especializados.
- **`utils`:** funciones de validación reutilizables.

El nombre de la carpeta y el identificador del paquete conservan `pizzeriaapp` por continuidad del proyecto académico anterior. La funcionalidad actual corresponde a **Gestión Veterinaria**.

## 4. Aplicación de SOLID y KISS

### Responsabilidad única (SRP)

Cada ViewModel atiende una sección específica. Las vistas se ocupan de presentar información y recoger interacciones, mientras que el repositorio administra los registros y sus reglas de consistencia.

### Segregación de interfaces (ISP)

Se definieron contratos separados (`RepositorioDuenos`, `RepositorioMascotas` y `RepositorioConsultas`), de modo que cada ViewModel depende solo de las operaciones que necesita.

### Inversión de dependencias (DIP)

Los ViewModels aceptan interfaces de repositorio por constructor. Esto permite probarlos con dependencias controladas y desacoplarlos de una implementación concreta. `ContenedorVeterinaria` suministra, por defecto, la instancia compartida del repositorio.

### Simplicidad (KISS)

Se prefirió una solución adecuada al alcance de la actividad: estados `UiState` observables mediante LiveData, cuatro ViewModels de responsabilidad definida, interfaces pequeñas y almacenamiento temporal en memoria. No se añadió una base de datos ni una capa de complejidad innecesaria para esta refactorización.

> La aplicación utiliza los principios pertinentes para este diseño; no se afirma que todos los principios SOLID requieran una implementación independiente dentro de la actividad.

## 5. Pruebas y verificación

### Pruebas automatizadas de los ViewModels

Archivo: `ui/src/test/java/com/example/pizzeriaapp/ui/ViewModelsVeterinariaTest.kt`.

| ViewModel | Casos comprobados | Cantidad |
|---|---|---:|
| `DuenosViewModel` | Registro válido, correo duplicado y limpieza de mensaje. | 3 |
| `MascotasViewModel` | Registro válido, dueño inexistente y mascota duplicada. | 3 |
| `ConsultasViewModel` | Registro válido, mascota inexistente y motivo inválido. | 3 |
| `InicioViewModel` | Actualización de los contadores desde los repositorios. | 1 |
| **Total** | | **10** |

**Resultado obtenido:** 10 pruebas ejecutadas, **0 fallos y 0 errores**.

Ejecutar las pruebas del módulo de interfaz:

```powershell
.\gradlew.bat :ui:testDebugUnitTest
```

Ejecutar las pruebas de los módulos y compilar la aplicación:

```powershell
.\gradlew.bat :utils:testDebugUnitTest :data:testDebugUnitTest :ui:testDebugUnitTest :app:testDebugUnitTest :app:assembleDebug
```

La ejecución general más reciente terminó con **BUILD SUCCESSFUL** y 115 tareas ejecutadas con `--rerun-tasks`.

### Pruebas funcionales en emulador

Se utilizó un emulador **Pixel 4** para comprobar el flujo completo:

1. Registrar un dueño y verificar su aparición en el selector de Mascotas.
2. Registrar una mascota y verificar su aparición en el selector de Consultas.
3. Registrar consultas y comprobar que se muestran en el listado.
4. Regresar a Inicio y comprobar la actualización de los contadores.
5. Navegar entre secciones y comprobar que sus mensajes corresponden a la operación realizada.

## 6. Limitaciones conocidas

Los registros se guardan **en memoria** dentro de `VeterinariaRepository`. Se mantienen disponibles entre secciones mientras vive el proceso, pero **no persisten si Android finaliza el proceso o se reinicia la aplicación en un proceso nuevo**.

La implementación de persistencia mediante Room u otra solución queda fuera del alcance de esta actividad, centrada en la organización **MVVM**, la separación de responsabilidades y las pruebas.

## 7. Evidencias sugeridas para la entrega

Incluir capturas donde se aprecien:

- La estructura de los módulos y los archivos de los cuatro ViewModels.
- Los contratos de repositorio y la implementación compartida.
- La pantalla Inicio con los contadores actualizados.
- El registro y listado de dueños.
- El registro de mascotas y la asociación con un dueño.
- El registro de consultas y la asociación con una mascota.
- El resultado de las 10 pruebas automatizadas, con cero fallos y cero errores.

## 8. Tecnologías

**Kotlin · Android · Jetpack Compose · AndroidX ViewModel · LiveData · Gradle · JUnit**
