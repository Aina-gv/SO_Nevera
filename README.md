

# **SO\_NEVERA – Sistema Operativo para una Nevera Inteligente (IoT OS)**

Este proyecto implementa un **sistema operativo modular para una nevera inteligente**, con soporte para:

*   Gestión de procesos
*   Gestión de memoria
*   Sistema de archivos
*   Seguridad, roles y autenticación
*   Shell de comandos
*   Controladores de hardware (temperatura, LEDs, red, panel táctil...)
*   Integración IoT

Se trata de uno de los proyectos **más grandes y completos**, ya que simula el funcionamiento interno de un sistema operativo real adaptado a un dispositivo IoT.

***

# **¿Para qué sirve este proyecto?**

El objetivo del proyecto es **diseñar y simular un sistema operativo completo** que podría utilizar una nevera inteligente:

*   Controlar componentes internos (temperatura, leds, micrófono, panel táctil)
*   Administrar procesos del sistema con prioridades
*   Gestionar memoria mediante paginación
*   Controlar acceso y permisos según roles
*   Crear/leer/escribir/borrar archivos
*   Interactuar mediante comandos usando un shell simple

En esencia:  
**Es un mini-sistema operativo IoT funcionando dentro de Python.**

***

# **¿Qué problema estoy resolviendo con este sistema operativo?**

Este proyecto resuelve varias necesidades reales de un dispositivo IoT:

### **Modularidad y seguridad (Microkernel)**

Toda la arquitectura se ha diseñado bajo el enfoque *microkernel* para que el núcleo del sistema solo gestione lo esencial, y el resto se añada como módulos independientes.  
Esto lo hace escalable, seguro y perfecto para dispositivos IoT.

### **Control de recursos internos**

Una nevera tiene sensores, refrigeración, leds, red y panel táctil.  
Necesitábamos simular un sistema que los gestione *de forma ordenada y segura*.

### **Evitar fallos y fragmentación de memoria**

Por ello se implementó memoria paginada, asignación por PID y función de liberación.

### **Permitir interacción directa**

Para depuración y control manual se creó un **shell** con comandos como:

*   `estado`
*   `memoria`
*   `leer <archivo>`
*   `escribir <archivo> contenido`
*   `eliminar <archivo>`

### **Evitar accesos no autorizados**

Se creó un módulo de autentificación con roles y permisos.

***

# **Arquitectura del sistema**

El archivo contiene una arquitectura completa:

## 1️ **Microkernel (Diseño base)**

El microkernel gestiona:

*   Comunicación entre procesos
*   Estados
*   Límite de recursos
*   Certificados de seguridad

Ejemplo de proceso:

```python
class Proceso:
    def __init__(self, pid, estado, privilegio, usuario, limites_recursos, certificados_seguridad):
        self.pid = pid
        self.estado = estado
        self.privilegio = privilegio
        self.usuario = usuario
        self.limites_recursos = limites_recursos
        self.certificados_seguridad = certificados_seguridad
```


Los procesos se ordenan usando **SJF** (Shortest Job First) basado en memoria.

***

## 2️ **Gestión de memoria**

Representada como una lista de bloques que contienen `0` o el `pid` del proceso asignado.

```python
memoria = [0] * 64

def asignar_memoria(pid, inicio, tamaño):
    for i in range(inicio, inicio + tamaño):
        memoria[i] = pid
```

También se incluye una función visual utilizando:

    □ = bloque libre
    ■ = bloque ocupado

***

## 3️ **Sistema de archivos**

Hecho mediante un diccionario de diccionarios:

```python
sistema_archivos = {
    "archivo1.txt": {
        "contenido": "Hola mundo",
        "permisos": {"lectura": True, "escritura": True, "eliminacion": True}
    }
}
```

Permite:

*   **Leer archivo**
*   **Escribir archivo**
*   **Crear archivo nuevo si no existe**
*   **Borrar archivo**  
    (solo si el permiso lo permite)

***

## 4️ **Seguridad, roles y accesos**

Sistema de roles:

*   `estandar`
*   `supervisor`
*   `administrador`
*   `sistema`

Ejemplo real del archivo:

```python
roles = {
 "estandar": ["lectura_local", "escritura_local"],
 "supervisor": ["lectura_global", "escritura_local"],
 "administrador": ["lectura_global", "escritura_global"],
 "sistema": ["lectura_sistema", "escritura_sistema"]
}
```

Incluye:

*   Autenticación con contraseñas
*   Registro de eventos (`log`)
*   Verificación de permisos

***

## 5️ **Shell / Interfaz de comandos**

Un shell interactivo que permite usar comandos como:

```python
SO> estado
SO> memoria
SO> leer archivo.txt
SO> escribir archivo.txt nuevo_contenido
SO> eliminar archivo.txt
```

El shell gestiona errores, falta de argumentos y comandos desconocidos.

***

## 6️ **Controladores IoT**

Incluye módulos funcionales para controlar:

*   LEDs
*   Temperatura del frigorífico
*   Temperatura del congelador
*   Panel táctil
*   Micrófono
*   Red

Ejemplo:

```python
def controlar_temperatura_frigorifico(t_objetivo, t_actual):
    if t_actual < t_objetivo:
        print("Subiendo temperatura del frigorífico...")
```

***

#  **Cómo trabajé este proyecto**

Para que el sistema fuese modular y escalable, decidí:

### Dividir el proyecto en grandes módulos

*   Procesos
*   Memoria
*   Archivos
*   Permisos
*   Shell
*   Controladores IoT

### Mantener todo dentro de un único archivo

Esto permite visualizar cómo interactúan todos los componentes.

### Usar objetos para procesos

Nos permite replicar el funcionamiento real del sistema operativo.

### Implementar seguridad

Evita accesos incorrectos y hace la simulación más realista.

### Añadir un shell

Facilita probar cada módulo sin tocar el código.

***

# **Dificultades y desafíos**

Combinar varios módulos grandes sin perder coherencia  
Crear un shell que entienda distintos comandos  
Implementar paginación simple  
Ordenar procesos usando SJF  
Simular permisos sin romper el resto del sistema  
Asegurar que todas las funciones fueran independientes pero compatibles

Este proyecto es casi un mini–Linux especializado para neveras.

***

# **¿Por qué lo estructuré así?**

*   Un **microkernel** es lo mejor para dispositivos IoT.
*   Cada parte del OS debe poder actualizarse sin afectar a las otras.
*   Permite añadir hardware nuevo fácilmente (sensores, módulos...).
*   Refleja cómo funcionan sistemas reales de electrodomésticos conectados.

***

# **Ejemplo de uso**

```bash
SO> estado
SO> memoria
SO> leer archivo1.txt
SO> escribir archivo3.txt hola soy ainara
SO> eliminar archivo1.txt
SO> exit
```

***

# **Conclusión**

Este proyecto representa un sistema operativo funcional y modular con:

*   Procesos
*   Memoria paginada
*   Archivos
*   Roles y permisos
*   Shell
*   Controladores IoT
