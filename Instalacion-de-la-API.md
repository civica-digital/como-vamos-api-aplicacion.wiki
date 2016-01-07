## Dependencias

Dependencias
Python 2.7
MongoDB corriendo en el puerto default

Dependencias de Python para correr la API
'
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

##Proceso de instalación

Puedes instalar la API haciendo un clone al repositorio en l que te encuentras, de la forma:

Tras instalar las dependencias de python nesesarios. Procedamos a descargar los archivos lote, objetivos y subjetivos, de cada ciudad. Almacenalos en la carpeta data, dentro del directorio raíz de la aplicación.

Tras descargar los archivos. Verifica en fill_db.py si todas las ciudades de las que se han descargado los archivos en lote. 

Verifica que tu mongodb esté corriendo, y procede a correr el código fill.db.
`
python fill.db
`

Tras realizar esto, la API debe de estar lista para correr. Corre el código:`
`
python app.py
`