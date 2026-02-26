# Recorrido-de-camara
# Puente Curvo con Recorrido de Cámara en Blender
Descripción

Este proyecto genera automáticamente un puente curvo en Blender utilizando Python y crea una animación donde una cámara recorre el puente por el centro.

El script construye la estructura del puente, agrega materiales, iluminación y posteriormente crea una cámara que se mueve siguiendo las posiciones centrales del puente mediante keyframes.


¿Qué hace el código?

El código tiene dos funciones principales:
``` bash
generar_puente()

crear_animacion(posiciones)
```
1. Generación del Puente

La función  generar_puente()  realiza lo siguiente:

Limpieza de la escena

Elimina todos los objetos existentes para comenzar desde cero:
``` bash
bpy.ops.object.select_all(action='SELECT')
bpy.ops.object.delete()
Creación de materiales
```


Se crean materiales para:

Pared oscura

Pared con detalle

Suelo

Soportes

Definición de variables principales
``` bash
largo_pasillo = 20
radio_curva = 20
ancho_pasillo = 4
altura_puente = 3
```

Estas variables controlan:

Longitud del puente

Curvatura

Ancho

Altura

2. Construcción de la curva

El puente se genera usando funciones trigonométricas:
```bash
x_centro = math.cos(angulo) * radio_curva
y_centro = math.sin(angulo) * radio_curva
```

Esto permite crear una trayectoria curva (circular).

Cada iteración del ciclo:

Crea el piso del puente

Crea pared izquierda

Crea pared derecha

Crea un soporte inferior

Guarda la posición central en una lista
``` bash
posiciones.append((x_centro, y_centro, altura_puente + 2))
```
Esta lista es fundamental para la animación de la cámara.

3. Creación de la Animación

La función crear_animacion(posiciones) recibe la lista de posiciones centrales.

Configuración del Timeline
```bash
scene.frame_start = 1
scene.frame_end = len(posiciones) * 10
```

Esto define la duración total de la animación.

4. Creación de la Cámara
``` bash
cam_data = bpy.data.cameras.new("Camara")
cam = bpy.data.objects.new("Camara", cam_data)
bpy.context.collection.objects.link(cam)
scene.camera = cam
```
Se crea una nueva cámara y se establece como cámara activa de la escena.

5. Movimiento de la Cámara por el Centro

La cámara recorre el puente usando la lista posiciones:
```bash
for pos in posiciones:
    cam.location = pos
    cam.keyframe_insert(data_path="location", frame=frame)
```

Como esas posiciones fueron calculadas en el centro del puente, la cámara se mueve exactamente por la parte media del pasillo.

6. Inserción de Keyframes

Cada posición se asigna a un frame distinto:
```bash
frame += 10
```

Esto genera un movimiento progresivo.

Blender interpola automáticamente entre keyframes, creando una animación fluida.

7. Rotación de la Cámara

Actualmente la rotación es fija:
``` bash
cam.rotation_euler = (math.radians(75), 0, math.radians(45))
```
Esto mantiene la cámara inclinada mientras avanza.

# ¿Por qué la cámara recorre el puente por el centro?

Porque:

Las coordenadas centrales del puente se calculan con seno y coseno.

Esas coordenadas se almacenan en la lista posiciones.

La cámara utiliza exactamente esas coordenadas para su movimiento.

Se insertan keyframes para cada posición.

Blender interpola el recorrido automáticamente.

Por eso la cámara atraviesa el puente por la parte central.

# Resultado Final

Puente curvo generado automáticamente.

Cámara creada por código.

Recorrido animado por el centro.

Escena lista para reproducirse en el Timeline.

# A continuacion te dejo un video


https://github.com/user-attachments/assets/34d3719d-e908-435c-8e5e-c8e46d5f1f60

# A continuacion te dejo una cap del mostrador


<img width="2875" height="1803" alt="image" src="https://github.com/user-attachments/assets/1b833964-466e-49a5-9016-b05961116029" />

# tambien te dejo el codigo

``` bash
import bpy
import math

def crear_material(nombre, color_rgb):
    mat = bpy.data.materials.new(name=nombre)
    mat.diffuse_color = (*color_rgb, 1.0)
    return mat

def generar_puente():

    bpy.ops.object.select_all(action='SELECT')
    bpy.ops.object.delete()

    mat_pared_a = crear_material("ParedOscura", (0.1, 0.1, 0.1))
    mat_pared_b = crear_material("ParedDetalle", (0.8, 0.2, 0.0))
    mat_suelo = crear_material("Suelo", (0.8, 0.8, 0.8))
    mat_soporte = crear_material("Soporte", (0.2, 0.2, 0.2))

    largo_pasillo = 20
    radio_curva = 20
    ancho_pasillo = 4
    altura_puente = 3

    posiciones = []

    for i in range(largo_pasillo):

        angulo = i * 0.12

        x_centro = math.cos(angulo) * radio_curva
        y_centro = math.sin(angulo) * radio_curva

        rotacion = angulo

        posiciones.append((x_centro, y_centro, altura_puente + 2))

        bpy.ops.mesh.primitive_cube_add(size=2,
            location=(x_centro, y_centro, altura_puente))
        suelo = bpy.context.active_object
        suelo.scale.x = ancho_pasillo
        suelo.scale.y = 1
        suelo.scale.z = 0.2
        suelo.rotation_euler[2] = rotacion
        suelo.data.materials.append(mat_suelo)

        bpy.ops.mesh.primitive_cube_add(size=2,
            location=(x_centro - math.cos(angulo)*ancho_pasillo,
                      y_centro - math.sin(angulo)*ancho_pasillo,
                      altura_puente + 1))
        pared_izq = bpy.context.active_object
        pared_izq.rotation_euler[2] = rotacion

        if i % 2 == 0:
            pared_izq.data.materials.append(mat_pared_a)
        else:
            pared_izq.data.materials.append(mat_pared_b)
            pared_izq.scale.z = 1.5

        bpy.ops.mesh.primitive_cube_add(size=2,
            location=(x_centro + math.cos(angulo)*ancho_pasillo,
                      y_centro + math.sin(angulo)*ancho_pasillo,
                      altura_puente + 1))
        pared_der = bpy.context.active_object
        pared_der.rotation_euler[2] = rotacion
        pared_der.data.materials.append(mat_pared_a)

        bpy.ops.mesh.primitive_cylinder_add(radius=0.3,
            depth=altura_puente,
            location=(x_centro, y_centro, altura_puente/2))
        soporte = bpy.context.active_object
        soporte.data.materials.append(mat_soporte)

    bpy.ops.object.light_add(type='POINT', location=(0, 0, 15))
    luz = bpy.context.active_object
    luz.data.energy = 1500

    crear_animacion(posiciones)


def crear_animacion(posiciones):

    scene = bpy.context.scene
    scene.frame_start = 1
    scene.frame_end = len(posiciones) * 10

    cam_data = bpy.data.cameras.new("Camara")
    cam = bpy.data.objects.new("Camara", cam_data)
    bpy.context.collection.objects.link(cam)
    scene.camera = cam

    frame = 1

    for pos in posiciones:
        cam.location = pos
        cam.rotation_euler = (math.radians(75), 0, math.radians(45))
        cam.keyframe_insert(data_path="location", frame=frame)
        cam.keyframe_insert(data_path="rotation_euler", frame=frame)
        frame += 10


generar_puente()
```




