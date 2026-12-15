\# Práctica 5



\## Entorno de FAB



DetectiveOffice



https://fab.com/s/087b5f196cd1



\## Mediciones





||ANTES|DESPUÉS|
|-|-|-|
|FPS|56.13|59.96|
|TIEMPO DE FOTOGRAMA (CPU/GPU)|14.18 ms|5.08 ms|
|DRAW CALLS|3249|2140|
|TRIÁNGULOS|1898210|858121|
|MEMORIA DE TEXTURAS|texture 2D: 327.79 MB<br />texture cube: 18.31 MB<br />textura 3D: 1.29 MB|texture 2D: 172.72 MB<br />texture cube: 58.50 MB<br />textura 3D: 1.29 MB|





\## Descripción



* Luces



He puesto todas las luces estáticas excepto las que representan luz exterior, que son estacionarias. 

He añadido un Lightmass Importance Volume en la zona que se va a visualizar.

He ajustado todas las resoluciones de Lightmap(Override) de los assets, en relación al modo de vista Lightmap Density. Finalmente calculando la iluminación final.



* Texturas



Mediante la lista de estadísticas he ido una por una ajustando según mi criterio la textura máxima de muchas texturas desde la más pesada.



* Objetos fusionados



He fusionado objetos estáticos según si se verían juntos al mirar alrededor en 4 direcciones o según se recorre el escenario.



* LODs



He asignado grupos de LODs como LevelArchitecture o como decoración.

He configurado LOD0, LOD1, LOD2 y LOD3 manualmente cambiando su screen size con poca diferencia, ya que es un escenario no muy amplio.



\## Técnica que ha tenido más impacto



Las técnicas en relación a la iluminación han tenido mayor impacto. Se ve reflejado en la caída drástica de tiempo de fotograma, la mayor caída en proporción. Las luces precalculadas liberan de mucho trabajo a la GPU.



\## Capturas



* Antes



!\[Imagen del antes](Antes.png)



* Después



!\[Imagen del después](Despues.png)

