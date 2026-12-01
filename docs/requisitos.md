# Requisitos • JGValdemoraArcoiris
 
## 1. Roles
| Rol | Quién es | Qué necesita conseguir |
|-----|----------|------------------------|
| Alumno/a | Alumnos del centro | Acceder a los recursos y apoyos de la página web o participar en foros |
| Administrador | Alumnos del centro | Acceder a los recursos y apoyos de la página web o participar en foros |
| Alumno/a | Alumnos del centro | Acceder a los recursos y apoyos de la página web o participar en foros |

## 2. Requisitos funcionales
| ID | El sistema permite… | Rol | Prioridad |
|----|---------------------|-----|-----------|
| RF-01 | Crear un post en el foro. | Alumno | M |
| RF-02 | Asignar etiquetas al post. | Alumno | S |
| RF-03 | Leer posts creados por otros usuarios. | Alumno | M |
| RF-04 | Responder los posts | Mentor | M |
| RF-05 | Cerrar posts solucionados | Mentor | M |
| RF-06 | Crear incidencias de funcionamiento | Alumno y Mentor | S |
| RF-07 | Eliminar posts conflictivos  | Administrador | M |
| RF-08 | Crear usuarios personales | Alumno y Mentor | M |
| RF-09 | Configurar preferencias personales de identidad | Alumno y Mentor | C |
| RF-10 | Reiniciar credenciales de usuario | Administrador | M |

## 3. Requisitos no funcionales
| ID | Tipo | Requisito medible | ¿Cómo lo compruebo? |
|----|---------------------|-----|-----------|
| RNF-01 | Accesibilidad | Es una página totalmente compatible con lectores de pantallas. | Usando un lector de pantalla |
| RNF-02 | Responsive | La página se adapta a teléfonos, tablets y ordenadores de diferentes resoluciones. | Modo dispositivo de las DevTools |
| RNF-03 | Seguridad | No se puede acceder a los datos de un usuario anónimo. | Intentando acceder a un perfil de usuario |
| RNF-04 | Rendimiento | La página de inicio con los posts carga en menos de cinco segundos. | Cronometrando la página al abrirla en varios dispositivos |
| RNF-05 | Compatibilidad | La página carga correctamente en distintos navegadores web. | Probando la página en diferentes navegadores. |