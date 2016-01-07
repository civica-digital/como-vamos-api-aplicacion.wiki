La API contiene tres endpoints importantes
`
/cities
`

Produce el archivo json (grande) de datos que contiene cada una de las ciudades, sus indicadores y descripciones. Este endpoint sirve para llenar los menús de la Aplicación.

Puedes ver un ejemplo de este endpoint aquí:
http://104.197.100.142:5000/cities

`
/Indicator/:indicator?city=
`

Produce el archivo json que contiene los datos específicos del indicador y ciudad seleccionados, y los muestra en una línea del tiempo. Con este archivo, se llenan las visualizaciones de datos.

Puedes ver un ejemplo de este endpoint aquí:
http://104.197.100.142:5000/indicator?city=Cartagena&indicator=0-PD-33

`
/cities_with_indicator/:indicator
`

Entrega todas las ciudades que contienen dicho indicador. Este endpoint alimenta los mapas generados en la parte baja de la aplicación

Puedes ver un ejemplo de este endpoint aquí:
http://104.197.100.142:5000/cities_with_indicator?indicator=0-PD-33

`
/data.csv?city_1=:ciudad_1&indicator_1=:indicador_1&city_2=:ciudad_2&indicator_2=:indicador_2
`

Entrega un archivo separado por comas, de los valores de los indicadores seleccionados. Ambos indicadores y ciudades, son opcionales.

Puedes ver un ejemplo de este endpoint aquí:
http://104.197.100.142:5000/data.csv?city_1=Cartagena&indicator_1=0-PD-33&city_2=Ibagu%C3%A9&indicator_2=1-SA-111