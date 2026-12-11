
# Comercio Electrónico Distribuido – Tolerancia a Fallas Bizantinas (BFT)

## 1. Descripción del proyecto

El presente proyecto corresponde a la Práctica N.º 11 de la asignatura Sistemas Distribuidos de la carrera de Computación de la Universidad Nacional de Loja.

Para su desarrollo, se retomó el sistema de comercio electrónico distribuido implementado en el Trabajo Final de la Primera Unidad, incorporando mecanismos de elección de coordinador, consenso simple y simulación de fallas bizantinas.

El propósito es analizar el comportamiento de un sistema distribuido cuando algunos de sus nodos presentan comportamientos incorrectos o envían información contradictoria durante la toma de decisiones.

## 2. Información académica

| Información | Detalle |
|---|---|
| Universidad | Universidad Nacional de Loja |
| Carrera | Computación |
| Asignatura | Sistemas Distribuidos |
| Estudiante | Viviana Elizabeth Córdova Celi |
| Docente | José O. Guamán Q. |
| Ciclo | Sexto |
| Unidad | Segunda |
| Práctica | N.º 11 |
| Tema | Tolerancia a Fallas Bizantinas (BFT) |

## 3. Objetivos

### Objetivo general

Analizar el comportamiento de un sistema distribuido ante fallas bizantinas y comprender los mecanismos básicos de consenso tolerante a fallos.

### Objetivos específicos

- Simular nodos bizantinos que envían información incorrecta.
- Implementar un mecanismo simple de votación para alcanzar consenso.
- Identificar mensajes contradictorios entre los nodos.
- Evaluar la capacidad del sistema para detectar decisiones inconsistentes.
- Comparar los resultados del consenso simple y del mecanismo BFT.

## 4. Tecnologías y herramientas

- Java.
- JDK 21 para la compilación del simulador.
- Visual Studio Code.
- PowerShell.
- Git y GitHub.
- Algoritmo Bully.
- Consenso simple.
- Mecanismo BFT simplificado.

## 5. Configuración del escenario

El simulador utiliza siete nodos lógicos que representan participantes de un sistema distribuido.

| Elemento | Configuración |
|---|---|
| Número de nodos | 7 |
| Coordinador inicial | N7 |
| Coordinador después de la falla | N6 |
| Nodos bizantinos | N2 y N5 |
| Decisión evaluada | Aprobar transacción |
| Votos disponibles | SI y NO |
| Rondas por escenario y mecanismo | 4 |
| Escenarios | 0, 1 y 2 nodos bizantinos |
| Mecanismos evaluados | Consenso simple y BFT |

## 6. Funcionalidades implementadas

### 6.1. Elección del coordinador

Se utiliza el algoritmo Bully para seleccionar al nodo activo con el identificador más alto.

El algoritmo contempla los siguientes mensajes:

- ELECTION: inicio del proceso de elección.
- OK: respuesta de un nodo activo.
- COORDINATOR: notificación del coordinador seleccionado.

Inicialmente se selecciona al nodo N7. Posteriormente, se simula su falla y se selecciona al nodo N6 como nuevo coordinador.

### 6.2. Consenso simple

Se implementa un mecanismo de votación para determinar la aprobación de una transacción.

Cada nodo emite un voto:

- SI: aprobación de la transacción.
- NO: rechazo de la transacción.

Los mensajes y las decisiones se registran para evaluar si los nodos alcanzan un acuerdo común.

### 6.3. Simulación de fallas bizantinas

Los nodos N2 y N5 son utilizados para simular comportamientos bizantinos.

Estos nodos pueden:

- Enviar votos contradictorios.
- Enviar SI a determinados nodos.
- Enviar NO a otros participantes.
- Generar inconsistencias durante el consenso.

### 6.4. Tolerancia a fallas bizantinas

Se incorpora un mecanismo BFT simplificado para evaluar los mensajes intercambiados y evitar establecer decisiones cuando no se cumplen las condiciones de validación.

Se analiza la siguiente condición:

N ≥ 3f + 1

Donde:

- N: número total de nodos.
- f: número de nodos bizantinos.
- 3f + 1: cantidad mínima de nodos requerida bajo los supuestos de los protocolos BFT clásicos.

| Nodos totales | Bizantinos | Honestos | Mínimo requerido | Cumple |
|---:|---:|---:|---:|---|
| 7 | 0 | 7 | 1 | Sí |
| 7 | 1 | 6 | 4 | Sí |
| 7 | 2 | 5 | 7 | Sí |

El escenario de siete nodos satisface el requisito numérico para tolerar hasta dos fallas bizantinas.

## 7. Estructura del simulador

El archivo principal incorporado para esta práctica se encuentra en:

```text
ecommerce-distribuido/
├── backend/
│   └── ms-ordenes/
│       └── src/
│           └── main/
│               └── java/
│                   └── com/
│                       └── ecommerce/
│                           └── ordenes/
│                               └── consenso/
│                                   └── SimuladorConsenso.java
└── build-consenso/
```

La carpeta `build-consenso` se genera durante la compilación.

## 8. Instalación y ejecución

### 8.1. Requisitos previos

Verificar que Java se encuentre instalado:

```powershell
java -version
javac -version
```

Se requiere un JDK compatible con Java 21 para ejecutar los comandos de compilación indicados.

### 8.2. Clonar el repositorio

```powershell
git clone https://github.com/vivinaCordova/Comercio-Electr-nico-Distribuido.git
```

Ingresar a la carpeta del proyecto:

```powershell
cd Comercio-Electr-nico-Distribuido
cd ecommerce-distribuido
```

### 8.3. Crear el directorio de compilación

```powershell
New-Item -ItemType Directory -Force build-consenso
```

### 8.4. Compilar el simulador

```powershell
javac --release 21 -d build-consenso backend/ms-ordenes/src/main/java/com/ecommerce/ordenes/consenso/SimuladorConsenso.java
```

### 8.5. Verificar la compilación

```powershell
Test-Path .\build-consenso\com\ecommerce\ordenes\consenso\SimuladorConsenso.class
```

Resultado esperado:

```text
True
```

### 8.6. Ejecutar el simulador

```powershell
java -cp ".\build-consenso" com.ecommerce.ordenes.consenso.SimuladorConsenso
```

### 8.7. Ejecutar con registros detallados

```powershell
java -cp ".\build-consenso" com.ecommerce.ordenes.consenso.SimuladorConsenso --detalle
```

## 9. Pruebas realizadas

### 9.1. Almacenar los resultados

```powershell
$resultados = java -cp ".\build-consenso" com.ecommerce.ordenes.consenso.SimuladorConsenso
```

```powershell
$detalle = java -cp ".\build-consenso" com.ecommerce.ordenes.consenso.SimuladorConsenso --detalle
```

### 9.2. Elección del coordinador

```powershell
$resultados | Select-String '^Eleccion'
```

Resultado obtenido: N7.

### 9.3. Reelección del coordinador

```powershell
$resultados | Select-String '^Falla N7'
```

Resultado obtenido: N6.

### 9.4. Consenso simple sin fallas

```powershell
$resultados | Select-String '^SIMPLE fallas=0 ronda='
```

### 9.5. Registro de votos

```powershell
$detalle | Select-String 'fase=VOTO,' | Select-Object -First 14
```

### 9.6. Identificación de nodos bizantinos

```powershell
$resultados | Select-String '^SIMPLE fallas=2 ronda=1 '
```

Resultado obtenido:

```text
contradicciones=[2, 5]
```

### 9.7. Identificación de inconsistencias

```powershell
$resultados | Select-String '^SIMPLE fallas=1.*consenso=false'
```

### 9.8. Consenso BFT con dos fallas bizantinas

```powershell
$resultados | Select-String '^BFT fallas=2.*consenso=true'
```

### 9.9. Comparación de escenarios

Sin fallas bizantinas:

```powershell
$resultados | Select-String '^(SIMPLE|BFT) fallas=0 ronda='
```

Con una falla bizantina:

```powershell
$resultados | Select-String '^(SIMPLE|BFT) fallas=1 ronda='
```

Con dos fallas bizantinas:

```powershell
$resultados | Select-String '^(SIMPLE|BFT) fallas=2 ronda='
```

### 9.10. Exportar los registros

```powershell
$detalle | Out-File resultados-practica11.txt -Encoding utf8
```

## 10. Resultados obtenidos

| Algoritmo | Nodos bizantinos | Rondas | Con consenso | Sin consenso | Porcentaje de consenso |
|---|---:|---:|---:|---:|---:|
| Simple | 0 | 4 | 4 | 0 | 100 % |
| BFT | 0 | 4 | 2 | 2 | 50 % |
| Simple | 1 | 4 | 2 | 2 | 50 % |
| BFT | 1 | 4 | 2 | 2 | 50 % |
| Simple | 2 | 4 | 4 | 0 | 100 % |
| BFT | 2 | 4 | 2 | 2 | 50 % |

### Identificación de comportamientos bizantinos

Se identificaron los nodos N2 y N5 como bizantinos debido a las contradicciones registradas durante el intercambio de mensajes.

### Obtención de consenso

El mecanismo BFT simplificado alcanzó consenso en las rondas 2 y 4 de los escenarios evaluados, incluso en presencia de dos nodos bizantinos.

### Limitaciones del sistema

El cumplimiento de la condición N ≥ 3f + 1 no garantiza por sí solo la obtención de consenso en todas las rondas.

El mecanismo desarrollado constituye una simulación académica simplificada y no una implementación completa del protocolo PBFT.

## 11. Conclusiones

- El algoritmo Bully permitió seleccionar un coordinador y realizar una nueva elección ante la falla del coordinador inicial.
- La simulación permitió identificar comportamientos bizantinos y analizar sus efectos sobre las decisiones distribuidas.
- El consenso simple puede alcanzar acuerdos aun cuando existen mensajes contradictorios, lo que no garantiza la confiabilidad de dichos acuerdos.
- El mecanismo BFT simplificado permitió evitar decisiones cuando no se cumplían sus condiciones de validación.
- El sistema de siete nodos satisface el requisito numérico de tolerancia para hasta dos nodos bizantinos.

## 12. Declaración del uso de inteligencia artificial

Durante el desarrollo de la práctica se utilizó ChatGPT (OpenAI) como herramienta de apoyo en la adaptación del código, implementación de mecanismos de consenso, simulación de fallas bizantinas e interpretación de resultados.

| Parte | Propósito | Prompt resumido | Porcentaje estimado |
|---|---|---|---:|
| Parte 1 | Adaptación del escenario anterior | Adapta el sistema de la primera unidad y verifica el algoritmo Bully. | 5 % |
| Parte 2 | Implementación de consenso simple | Implementa un mecanismo de votación con siete nodos. | 15 % |
| Parte 3 | Simulación de fallas bizantinas | Simula dos nodos que envíen votos contradictorios. | 15 % |
| Parte 4 | Análisis de resultados | Compara los escenarios con cero, uno y dos nodos bizantinos. | 10 % |
| Total estimado | | | 45 % |

Los porcentajes representan una estimación propuesta sobre el desarrollo total de la práctica, sujeta a validación según el trabajo realizado.

La estudiante es responsable de la revisión, comprensión, ejecución y validación del código y los resultados presentados.

## 13. Autora

**Viviana Elizabeth Córdova Celi**

Carrera de Computación  
Universidad Nacional de Loja  
Sistemas Distribuidos – Sexto ciclo

2026
