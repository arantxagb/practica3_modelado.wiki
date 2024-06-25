# Introducción al Modelado y Simulación de Robots con ROS2

En el ámbito de la robótica, es esencial la capacidad de modelar y simular robots con precisión. En esta entrada de blog, presentaremos la última práctica de la asignatura, centrada en la configuración y simulación de un modelo de robot utilizando ROS2. Este ejercicio da continuidad a la segunda práctica, en la que diseñamos un modelo en Blender, ahora adaptándo éste para su integración y operatividad en el entorno ROS2.

El objetivo principal de esta práctica es asegurar la correcta configuración del modelo del robot, garantizando su compatibilidad con los estándares REP-103 y REP-105. Este proceso incluye la integración de componentes críticos como un sensor IMU ubicado en el centro del robot, una cámara frontal posicionada en la parte delantera y una cámara adicional montada en el eslabón final del manipulador. Al concluir la práctica, desarrollamos un paquete de ROS denominado "prct3_mod", que contiene un modelo URDF (Unified Robot Description Format) completamente funcional y apto para aplicaciones robóticas complejas.

# PARTE B

## Rosbags

### Floor:

https://urjc-my.sharepoint.com/:f:/r/personal/a_garciab_2021_alumnos_urjc_es/Documents/[floor_bag](https://urjc-my.sharepoint.com/:f:/r/personal/a_garciab_2021_alumnos_urjc_es/Documents/floor_bag?csf=1&web=1&e=U8bFt4)?csf=1&web=1&e=U8bFt4

### Sand:

https://urjc-my.sharepoint.com/:f:/r/personal/a_garciab_2021_alumnos_urjc_es/Documents/[sand_bag](https://urjc-my.sharepoint.com/:f:/r/personal/a_garciab_2021_alumnos_urjc_es/Documents/sand_bag?csf=1&web=1&e=k5txiA)?csf=1&web=1&e=k5txiA

## Trayectorias

### Floor:

[Screencast from 06-25-2024 07:59:38 PM.webm](https://github.com/arantxagb/practica3_modelado/assets/92941311/32e2767b-c34a-4020-88f2-24800f17a9c2)

### Sand:

Como podemos ver a continuación mi robot no funciona bien en el escenario de arena:

[Screencast from 06-25-2024 08:02:11 PM.webm](https://github.com/arantxagb/practica3_modelado/assets/92941311/553d3726-a516-4d31-b67e-c9d94722cfb4)

## Gráficas

Comparativa de la velocidad de las ruedas publicadas en joint_states y los desplazamientos que el controlador cree hacer, publicados en el topic de la odometría. 

### Floor:

No se nota mucho el choque porque, como se ve en el video de trayectorias, no frena prácticamente al robot.

![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/a484a609-2970-4dd1-bf53-09097359f0d3)

### Sand:

![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/23bbc426-1594-4655-be6f-c7f5579c4cc7)

Comparativa de las aceleraciones ejercidas por el robot en cada mundo, siendo de especial interés el momento en el cual choca con los cubos. 

### Floor:

![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/0d36e66f-997c-42a1-a5b3-052c54ff7042)

### Sand:

![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/58a3b851-aa99-4684-8885-c17dcea2fd82)

Comparativa de las velocidades de las ruedas en los dos escenarios publicadas en joint_states

### Floor:

![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/5211083b-433b-4c25-9e98-599b366d0782)

### Sand:

![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/9c917a34-8ae1-4ca3-8135-1a65ed72426c)

# PARTE A

## REP-103 y REP-105: Estándares para la Descripción y Modelado de Robots

### REP-103: Unidades de Medida

El REP-103 (Robot Enhancement Proposal 103) establece las unidades estándar para medir diferentes parámetros en la robótica dentro del ecosistema ROS. Este estándar asegura la coherencia y compatibilidad entre diferentes componentes y sistemas. Algunas de las unidades establecidas por REP-103 incluyen:

- La representación de las unidades se hace en SI.
- La convención del sistema de coordenadas debe cumplir la regla de la mano derecha.
- Los sistemas de referencia de las plataformas móviles deben ser:
    - *X*: adelante.
    - *Y*: izquierda.
    - *Z*: arriba.
- Los sistemas cartográficos de corto alcance en ENU y de largo alcance en NED.

Para más información, puedes consultar el enlace oficial de REP-103: https://www.ros.org/reps/rep-0103.html

Aquí podemos ver como hemos colocado nuestro base_footprint para que cumpla con el REP-103:

![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/37a46de5-1c5e-4578-a0f9-7200929cb381)

### REP-105: Convenciones de Coordenadas

El REP-105 define las convenciones para los sistemas de coordenadas utilizados en la descripción de robots. Estas convenciones son esenciales para asegurar que todos los componentes y sistemas interpreten las posiciones y orientaciones de manera coherente. Los puntos clave del REP-105 incluyen:

![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/a0513da0-14ce-4bca-bc83-98e56d8fe509)
Para obtener más detalles, consulta el enlace oficial de REP-105: https://www.ros.org/reps/rep-0105.html

Aquí podemos ver como ha quedado nuestro URDF:

![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/4d857fbc-8fc2-4b38-9b5a-70e6744240e3)


## Integración de Sensores en un Modelo de Blender

Para integrar sensores en un modelo de Blender, es necesario realizar modificaciones en los archivos principales del modelo y convertirlos al formato XACRO. Este proceso simplifica la creación de macros que permiten la adición de sensores al modelo. En este proyecto, se incorporarán dos tipos principales de sensores:

### Sensor IMU
El sensor IMU (Unidad de Medición Inercial) se colocará en el centro del robot para medir la aceleración del sistema. Un IMU combina acelerómetros y giroscopios para proporcionar información detallada sobre la aceleración lineal y la velocidad angular. Este sensor es crucial para evaluar la dinámica y la estabilidad durante la navegación en diversos entornos.

![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/b01655ef-6959-4018-bf1c-d58ef9fc32a8)

Aquí podemos ver los datos que nos da el sensor IMU.

### Cámara
La cámara estará ubicada en la parte frontal del robot y proporcionará información visual del entorno. Este dispositivo captura imágenes o secuencias de video, lo que facilita tareas como la navegación y el mapeo del entorno.

![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/c7e6e32f-f655-4808-99fb-98e132b5f778)

Aquí podemos ver la cámara funcionando (no he conseguido la parte dos así que podemos ver que el robot no está en su mejor momento)

### Código

![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/24133f26-a030-498d-8e18-5aa7ab008754)


## Robot
Aquí podemos ver un ejemplo del robot en rviz2 antes de intentar simplificarlo para mejorar su funcionamiento.

![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/1d2ab683-d6f5-45d3-aa2a-a269099391a4)
![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/88d99b20-f5d4-4b01-b6aa-2b100baeca0b)
![image](https://github.com/arantxagb/practica3_modelado/assets/92941311/d66f71f3-16bb-4dfe-928c-98fa361d13ac)

# Video explicativo

Ahora pongo el enlace al video que explica la primera parte. Hay un par de ratos que se queda pillado, no sé por qué se ha editado así pero luego el video sigue normal.

https://youtu.be/bBvBeq-IXqg?si=y4cP1KsAU5opCU-O

¡Muchas gracias por llegar hasta aqui!

