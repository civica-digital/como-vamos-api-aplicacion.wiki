## Dependencias

`
Python >=2.7 `

`
MongoDB corriendo en el puerto default en localhost. 
`

Dependencias de Python para correr la API
`
Flask
Pymongo
Simplejson
requests
python-Levenshtein
pandas
csv
json
numpy
`

Puedes instalar estas dependencias mediante `pip install -r requirements.txt`

##Proceso de instalación

Puedes instalar la API haciendo un clone a este repositorio, de la forma:

`
git clone https://github.com/ricalanis/como-vamos-api.git
`

Tras instalar las dependencias de python necesarios. Procedamos a descargar los archivos lote, objetivos y subjetivos, de cada ciudad. Almacénalos en la carpeta `data`, dentro del directorio raíz de la aplicación. Esto no aplica para la red completa.

Para cada ciudad se necesita:

* Datos Objetivos en Lote
* Diccionario de Datos Objetivos en Lote 
* Datos Subjetivos en Lote
* Diccionario de Datos Subjetivos en Lote

Verifica que tu mongodb esté corriendo, y procede a correr el código fill.db.

`
python fill_db.py
`


Para agregar una ciudad más, solo hace falta agregar sus archivos de diccionarios y las bases de datos con la estructura del resto de la red en la carpeta data. Y agregar el nombre de la ciudad, de manera plana y de manera descriptiva en la variable "cities_pretty_name"en la línea 25 de "fill_db.py"; Además, agrega la ciudad a la variable "geocities" en la línea 12 con el formato de las demás ciudades, cuidando que sea consistente con la forma en la que la nombraste en "fill_db.py"

Si hace falta volver a llenar la base de la aplicación, corre:

`
db.test_cities.remove({})
`

Tras realizar esto, la API debe de estar lista para correr. Corre el código:

`
python app.py
`
