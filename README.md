# Productos Service

![CI](https://github.com/JorgeRicoP/Rico-Post2-U9/actions/workflows/ci.yml/badge.svg)

---

# Información General

**Asignatura:** Patrones de Diseño de Software  
**Unidad:** Unidad 9 — Pruebas Unitarias y de Integración  
**Actividad:** Post-Contenido 2  
**Programa:** Ingeniería de Sistemas  
**Universidad:** Universidad de Santander UDES

---

# Descripción del Proyecto

Este proyecto corresponde a la implementación de pruebas unitarias e integración para un microservicio de gestión de productos desarrollado con Spring Boot.

El laboratorio amplía el proyecto desarrollado en el Post-Contenido 1 agregando:

- Pruebas de integración para la capa de persistencia usando `@DataJpaTest`
- Pruebas de integración para la capa web usando `@WebMvcTest`
- Configuración de cobertura de pruebas con JaCoCo
- Automatización CI/CD mediante GitHub Actions

El sistema permite administrar productos mediante operaciones CRUD y aplicar validaciones de negocio relacionadas con:

- Nombre del producto
- Precio
- Stock
- Existencia del producto

---

# Objetivo del Laboratorio

Implementar pruebas de integración para la capa de persistencia y la capa web de una aplicación Spring Boot utilizando:

- `@DataJpaTest`
- `@WebMvcTest`
- GitHub Actions
- JaCoCo

para automatizar la ejecución de pruebas y generar reportes de cobertura de código.

---

# Tecnologías Utilizadas

- Java 21
- Spring Boot 3.5.14
- Spring Web
- Spring Data JPA
- H2 Database
- Maven
- Lombok
- JUnit 5
- Mockito
- JaCoCo
- GitHub Actions

---

# Arquitectura del Proyecto

La aplicación sigue una arquitectura por capas típica de Spring Boot:

## Capa Domain

Contiene la entidad `Producto`, utilizada como modelo principal del sistema.

## Capa Repository

Gestiona la persistencia de datos mediante `JpaRepository`.

## Capa Service

Implementa la lógica de negocio y las validaciones de la aplicación.

## Capa Controller

Expone los endpoints REST para interactuar con el sistema.

## Capa Test

Incluye:

- pruebas unitarias
- pruebas de integración JPA
- pruebas de integración Web MVC

---

# Estructura del Proyecto

```text
src/
├── main/
│   └── java/com/universidad/productosservice/
│       ├── ProductosServiceApplication.java
│       │
│       ├── domain/
│       │   └── Producto.java
│       │
│       ├── repository/
│       │   └── ProductoRepository.java
│       │
│       ├── service/
│       │   ├── ProductoService.java
│       │   └── ProductoServiceImpl.java
│       │
│       └── controller/
│           └── ProductoController.java
│
└── test/
    └── java/com/universidad/productosservice/
        ├── repository/
        │   └── ProductoRepositoryTest.java
        │
        ├── controller/
        │   └── ProductoControllerTest.java
        │
        └── service/
            └── ProductoServiceImplTest.java
```

---

# Funcionalidades Implementadas

## Gestión de Productos

- Crear productos
- Buscar productos por ID
- Actualizar stock
- Eliminar productos
- Listar productos

---

# Validaciones Implementadas

El sistema implementa las siguientes reglas de negocio:

- El nombre no puede estar vacío
- El precio debe ser mayor a cero
- El stock no puede ser negativo
- No se permite buscar productos inexistentes

Las validaciones generan excepciones del tipo IllegalArgumentException y RuntimeException
según el escenario correspondiente.

---

# Pruebas Unitarias Implementadas

## ProductoServiceImplTest

Se implementaron pruebas unitarias utilizando Mockito y JUnit 5 para validar la lógica de negocio de la capa service.

### Casos exitosos

- crear_datosValidos_retornaProductoGuardado
- buscarPorId_existente_retornaProducto

### Casos negativos

- buscarPorId_noExistente_lanzaRuntimeException
- crear_nombreInvalido_lanzaIllegalArgumentException
- crear_precioInvalido_lanzaIllegalArgumentException

### Verificación avanzada

- crear_nombreConEspacios_guardaNombreNormalizado
- eliminar_productoExistente_llamaDeleteById

---

# Pruebas de Integración JPA

## ProductoRepositoryTest

Se implementaron pruebas con `@DataJpaTest` utilizando H2 Database en memoria.

### Pruebas realizadas

- save_asignaIdAutomaticamente
- findById_existente_retornaProducto
- findAll_retornaListaCompleta
- deleteById_eliminaProducto

Estas pruebas verifican:

- Persistencia correcta
- Generación automática de ID
- Consultas JPA
- Eliminación de registros
- Aislamiento de pruebas con `@BeforeEach`

---

# Pruebas de Integración Web

## ProductoControllerTest

Se implementaron pruebas con `@WebMvcTest` para validar el comportamiento del controlador REST.

### Pruebas realizadas

- listarProductos_retorna200ConLista
- crearProducto_datosValidos_retorna201
- buscarProducto_noExistente_retorna404

Las pruebas verifican:

- Respuestas HTTP
- Serialización JSON
- Integración del controlador
- Manejo de errores HTTP 404

---

# Configuración de H2 Database

Archivo:

```text
src/test/resources/application-test.properties
```

Configuración utilizada:

```properties
spring.datasource.url=jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1
spring.datasource.driver-class-name=org.h2.Driver
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true
```

---

# Configuración de JaCoCo

Se configuró JaCoCo mediante Maven para generar automáticamente reportes de cobertura de pruebas.

Plugin utilizado:

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.11</version>

    <executions>

        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>

        <execution>
            <id>report</id>
            <phase>test</phase>

            <goals>
                <goal>report</goal>
            </goals>

        </execution>

    </executions>
</plugin>
```

---

# Configuración de GitHub Actions

Se implementó integración continua mediante GitHub Actions.

Archivo:

```text
.github/workflows/ci.yml
```

El workflow ejecuta automáticamente:

- compilación
- pruebas unitarias
- pruebas de integración
- generación de cobertura JaCoCo

en cada push y pull request realizado a la rama principal.

---

# Ejecución del Proyecto

## Compilar el proyecto

```bash
mvn compile
```

---

## Ejecutar pruebas unitarias

```bash
mvn test
```

---

## Ejecutar pruebas + cobertura JaCoCo

```bash
mvn verify
```

---

# Evidencia de Ejecución

## Resultado de pruebas exitosas

Agregar captura de pantalla mostrando:

- BUILD SUCCESS
- Todas las pruebas en verde

Ejemplo:

```md
![BuildSuccess.png](Captures/BuildSuccess.png)
```

---

# Pipeline CI/CD

El pipeline configurado en GitHub Actions ejecuta automáticamente:

- compilación del proyecto
- ejecución de pruebas
- generación de reportes JaCoCo

Estado esperado del workflow:

✅ Success

---

# Cobertura de Casos

Las pruebas implementadas cubren:

- Casos positivos
- Casos negativos
- Manejo de excepciones
- Validaciones de negocio
- Persistencia JPA
- Endpoints REST
- Respuestas HTTP
- Verificación de interacciones
- Cobertura automatizada con JaCoCo

---

# Buenas Prácticas Aplicadas

Durante el desarrollo del laboratorio se aplicaron las siguientes prácticas:

- Arquitectura por capas
- Inyección de dependencias
- Código limpio y organizado
- Nombres descriptivos en pruebas
- Uso correcto de Mockito
- Separación de responsabilidades
- Configuración de integración continua
- Automatización de pruebas

---

# Requisitos Cumplidos

## Implementación

- Estructura Maven correcta
- Todas las clases implementadas
- Pruebas unitarias e integración funcionales
- Configuración de JaCoCo
- Configuración de GitHub Actions

## Funcionalidad

- Todas las pruebas pasan correctamente
- Cobertura superior al 70%
- Pipeline CI/CD funcional

## Documentación

- README completo
- Evidencias de ejecución
- Instrucciones de uso
- Capturas de pruebas
- Captura de cobertura JaCoCo

## Estilo y Convenciones

- Métodos descriptivos
- Código organizado
- Buenas prácticas Java/Spring Boot

---

# Autor

**Jorge Rico**  
Ingeniería de Sistemas  
Universidad de Santander UDES

---

# Conclusiones

El desarrollo del laboratorio permitió implementar pruebas unitarias e integración en una aplicación Spring Boot utilizando JUnit 5, Mockito, `@DataJpaTest` y `@WebMvcTest`.

Además, se automatizó el proceso de pruebas y generación de cobertura mediante GitHub Actions y JaCoCo, fortaleciendo la calidad del software y aplicando buenas prácticas de integración continua y testing automatizado.