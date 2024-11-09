# Documentación de Avances

## 1. Incorporación de Modificaciones Previas
En esta entrega, se han incorporado las modificaciones solicitadas del Hito anterior:
- **Documentación:** Se añadió una guía en el archivo `README.md` que explica cómo correr el programa y sus funcionalidades.
- **Video:** Se ha adjuntado un video que muestra el funcionamiento de las funcionalidades implementadas y como importar la base de datos.

## 2. Modificaciones No Consideradas
No hay observaciones pendientes o ignoradas de entregas anteriores. Se garantiza la incorporación total de las observaciones.

## 3. Incremento en el Código Desarrollado
Se realizaron los siguientes avances en el código:
- **Vinculación de la Base de Datos:** Ahora la base de datos está correctamente enlazada con el programa.
- **Gestión de Roles:** Se añadió una funcionalidad que permite al administrador cambiar los roles de los usuarios en `localhost:3000/usuarios`.

## 4. Nueva Historia de Usuario:

Se creó la HU005, descrita a continuación:
### HU005: Creación de un Login para Diferenciar Roles
- **Yo como:** Administrador de la plataforma VIGIFIA.
- **Quiero:** Tener un sistema de autenticación con inicio de sesión para diferenciar los tipos de usuarios (administradores y colaboradores).
- **Para:** Asegurar que cada tipo de usuario tenga acceso adecuado a las funciones y permisos específicos según su rol.

#### Criterios de Aceptación
1. **Criterio 1:**  
   - **Dado:** Que accedo a la plataforma VIGIFIA.  
   - **Cuando:** Ingreso mi usuario y contraseña.  
   - **Entonces:** El sistema me autentica y asigna permisos específicos según mi rol (administrador o colaborador).  
2. **Criterio 2:**  
   - **Dado:** Que estoy autenticado como administrador.  
   - **Cuando:** Accedo a la plataforma.  
   - **Entonces:** Puedo ver y gestionar todas las funcionalidades de creación, modificación, eliminación de boletines y estudios, y los roles de otros usuarios en la plataforma.

## 5. Estado de las Tareas Identificadas
- La historia de usuario **HU005** pasó de "inexistente" a "en proceso."

## 6. Documentación en la Wiki
La documentación del apartado **Servicios** describe cómo utilizar la API en el contexto del prototipo, incluyendo:
- **URLs de Endpoints.**
- **Métodos HTTP** utilizados (GET, POST, etc.).
- **Formato de Entrada y Salida:** JSON.
- **Ejemplos de Solicitudes/Respuestas.**
- Diagramas de secuencia para ilustrar el flujo de interacción.

## 7. Coherencia entre Documentación y Avances
- **Documentación en el README:** 
  - Se detalla cómo correr el programa, las dependencias necesarias, y comandos de instalación y ejecución.
  - Incluye ejemplos prácticos de funcionamiento.
- **Video:** Disponible como complemento visual para mostrar las funcionalidades implementadas.
