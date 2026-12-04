# Conclusión conjunta

**Materia: Introducción a la ciencia de datos para economía (Gpo 701)**

**Integrantes: Jimena Bello Guzmán y Kevin Hugo Basurto Gómez.**

El C5 quiere priorizar qué reportes verificar con cámaras, pero solo puede verificar 100 por semana. Hicimos dos análisis: supervisado, para predecir qué reportes cerrarán como falsa alarma (F), y no supervisado (DBSCAN), para encontrar zonas donde se concentran los reportes.

En el supervisado entrenamos con datos anteriores a cada trimestre y probamos en los 4 trimestres de 2023. Comparamos un Dummy (línea base) contra árbol, logística y Random Forest, en 3 implementaciones (inicial, nuevas variables de tiempo y ubicación). Medimos el AUC y, por semana, la eficiencia@100, la cobertura@100 y la tasa base.

Recomendamos la regresión logística con ubicación: eficiencia@100 promedio de 0.42 contra una tasa base de 0.22 (casi el doble). Empató con Random Forest (0.416 ambos), pero es más simple, rápida y fácil de explicar. La ubicación mejoró a los tres modelos. Las variables de tiempo ayudaron sobre todo a la logística. El desempeño fue estable entre trimestres: AUC de 0.70 en los cuatro.

Con DBSCAN usamos una muestra del 10% (12,426 reportes), coordenadas en radianes y distancia haversine. Quitamos 4 reportes con una coordenada por defecto. Probamos 4 configuraciones y elegimos eps = 0.5 km, min_samples = 25: 57 clusters, 36% de ruido, y el cluster más grande bajó a 4,589 reportes. Encontramos que, las falsas alarmas no tienen zonas propias: 19% de F dentro de los clusters contra 22% fuera, y DBSCAN con solo F dio clusters casi iguales (57 contra 59). Esto explica por qué agregar la ubicación al modelo supervisado mejoró poco. 

La principal limitación del análisis supervisado es que la evaluación es retrospectiva, porque ordenamos toda la semana después, cuando en la realidad las llamadas llegan una por una; la cobertura es baja (1 de cada 4 F); las semanas incompletas inflan la cobertura; la etiqueta es el código de cierre y no si hubo emergencia real.

Por su parte, DBSCAN depende mucho de los parámetros: con reglas flojas se forma un solo cluster gigante; con reglas estrictas, casi todo es ruido. Le cuesta cuando hay densidades muy distintas: el centro queda como un cluster grande y la periferia como ruido. No predice ni usa la etiqueta, así que no sirve para elegir los 100 reportes. Además, no considera el tiempo. Una concentración de reportes no implica más falsas alarmas.

Antes de implementar este modelo en el C5, sería necesario hacer una prueba piloto en tiempo real, en la que el modelo asigne un score a las llamadas conforme van llegando. Esto es importante porque nuestra evaluación fue retrospectiva y necesitamos comprobar que el modelo funciona en la operación real del C5. Además, para el análisis geográfico, se podría probar HDBSCAN, que se adapta a zonas con densidades distintas.

