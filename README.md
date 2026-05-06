# Cambios en  AR Interacive Face Filter

## Escena AR Interactive Face Filter

- Añadí un modelo de un bigote a la carpeta de Assets/_ARInteractiveFaceFilter/Meshes.

- Añadí un *sprite* de una cara con un bigote a la carpeta de Assets/_ARInteractiveFaceFilter/Sprites.
    - Este *asset* fue utilizado para el botón de la interfaz que activa el bigote.

- Hice una versión del *sprite* UI_Icon_Glasses, llamada UI_Icon_GlassesHighlighted, a esta versión
    le añadí el botón que representa al mostacho y les añadí un borde rojo para resaltar el accesorio
    seleccionado y, en el caso de las pruebas desde Unity, sobré cuál está el ratón.

- Añadí el modelo del bigote al *prefab* *GlassesGroup*, le coloqué la etiqueta "Moustache" y en
    el componente MeshController del FilterController añadí la etiqueta para que, al presionar el
    botón de la interfaz, se active la malla del bigote.

- Debido a la incompatibilidad de dispositivos, la aplicación no fue probada fuera del entorno de Unity.