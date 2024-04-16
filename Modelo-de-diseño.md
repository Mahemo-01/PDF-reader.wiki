# I. Introducción
- Leer y extraer el texto de dos (.pdf).
- Generar dos diccionarios, uno de frases y otro de palabras.
- Comparar cuantas veces se repiten las frases o palabras del diccionario en el otro (.pdf).
- Generar dos (.pdf) final que contenga la cantidad de repeticiones de frases / palabras.
 
# II. Criterios
### Arquitectura:
- Se opto por una arquitectura modular ya que es mas sencilla darle mantenimiento.
- Solo puede leer archivos (.pdf).
- Usar el subproceso del Finder para abrir y guardar los archivos.
- El resultado generarlo en (.pdf).
 
### Herramientas:
- Documentacion: notion era buena opcion pero fue requisito hacerlo en word.
- PyPDF2: habia varias opciones pero esta era mas simple a las otras manteniendo una calidad buena de manipulacion de (.pdf)
- Re: es una librería nativa de python que es muy potente para manipular textos.
- Tkinter: es una librería nativa de python que te permite hacer GUI simples, usado para abrir archivos de manera dynamica y practica
- FPDF: librería que permite crear y manipular archivos (.pdf) es util si deseas crear un (.pdf) desde cero
 
 
# III. Inventario de Artefactos

Nombre | Tipo | Archivo | Descripción
-- | -- | -- | --
CLI | consola | main.py | Abre el fnder   para seleccionar pdf
re | Libreria | Regex.py | Librería que te   permite usar expresiones regulares para manipular textos
tkinter | Libreria | Tkinter.py | Librería que te   permite generar GUI simples en python por medio de ventanas y widgets
PyPDF2 | Libreria | PyPDF2.py | Librería que te   permite leer (.pdf) de manera simple
FPDF | Libreria | FPDF.py | Librería que te   permite crear y manipular (.pdf)
phrases_repetitions | archivo | phrases_repetitions.pdf | (.pdf) de un dictionario   de frases
words_repetitions | archivo | words_repetitions.pdf | (.pdf) de un dictionario   de palabras
select_file | Funcion | main.py | Abre el finder   para seleccionar archivos
select_file_output | Funcion | main.py | Abre el finder   para elegir ubicación para guardar archivos
extract_text_from_pdf | Funcion | main.py | Extrae el texto   de un pdf
create_dictionary | Funcion | main.py | Crea dos   diccionarios a travez de una lista
count_repetitions | Funcion | main.py | Cuenta las   repeticiones de 2 diccionarios en un texto
write_file_pdf | funcion | main.py | Crea un archivo (.pdf)   con las repeticiones de cada frase

# IV. Restricciones de la Arquitectura
 
Restricciones:
- El software debe ser capaz de extraer el texto de un (.pdf).
- El software debe contemplar errores que puedan surgir.
- El software solo debe aceptar (.pdf).
- El resultado generarlo en (.pdf).
- Necesita tener python 3 instalado.
- El software funciona en PC´s.
 
# V. Criterios de Orden de Construcción
### Orden de construccion:

Prioridad | Componente
-- | --
CLI | pythonX main.py
select_pdf | Abre finder para buscar tipo (.pdf), como pdf principal
select_pdf | Abre finder para buscar tipo (.pdf) como pdf diccionario
extract_text_from_pdf | Extrae el texto de un (.pdf) y lo guarda en una lista
extract_text_from_pdf | Extrae el texto de un (.pdf) y lo guarda en una lista
create_dictionary | Crea un diccionario de frases y otro de palabras
count_repetitions | Cuenta la cantidad de repeticiones de frases y palabras
select_file_output | Selecciona el destino del archivo de las repeticiones de frases
select_file_output | Selecciona el destino del archivo de las repeticiones de palabras
write_file_pdf | Crea un nuevo (.pdf) con las frases y sus repeticiones
write_file_pdf | Crea un nuevo (.pdf) con las palabras y sus repeticiones

### Construccion en base a la prioridad:
Prioridad | Componente
-- | --
CLI | pythonX main.py
select_pdf | Abre finder para buscar tipo (.pdf), como pdf principal
select_pdf | Abre finder para buscar tipo (.pdf) como pdf diccionario
extract_text_from_pdf | Extrae el texto de un (.pdf) y lo guarda en una lista
extract_text_from_pdf | Extrae el texto de un (.pdf) y lo guarda en una lista
create_dictionary | Crea un diccionario de frases y otro de palabras
count_repetitions | Cuenta la cantidad de repeticiones de frases y palabras
select_file_output | Selecciona el destino del archivo de las repeticiones de frases
select_file_output | Selecciona el destino del archivo de las repeticiones de palabras
write_file_pdf | Crea un nuevo (.pdf) con las frases y sus repeticiones
write_file_pdf | Crea un nuevo (.pdf) con las palabras y sus repeticiones

# VI. Definición de las Pantallas del Sistema
### Diagrama de Navegacion de pantallas:

### Consola:
 
### Objetivo de la Consola:
Pantalla principal del sistema para poder ejecutar nuestro programa con el comando “pythonX main.py” esto en el directorio en donde se encuentra nuestro archivo. Tambien es usada para darle indicaciones al usuario.
 
### Finder (Explorador de archivos):
 
### Objetivo del finder:
Esta pantalla del finder le permite seleccionar al usuario la ubicación de donde se encuentran los (.pdf). Solo permite seleccionar (.pdf) para evitar errores.
 
### Objetivo de finder[save as]:
Esta pantalla del finder le permite seleccionar al usuario la ubicación de donde se quiere guardar los resultados de los dos (.pdf). Solo permite (.pdf) para evitar errores.
 
# VII. Definición de interfaces del sistema
## Interfaz - FileManager
### Objetivo:
Esta interfaz proporciona métodos para seleccionar archivos, tipo de archivos y ubicación de ellos en el dispositivo del usuario
### Origen:
main.py
### Firma de operaciones:
Operación: select_file()
Operación: select_file_ouput()
### Propiedades:
No hay propiedades publicas
 
## select_file()
 
### Descripcion:
Permite al usuario la selección de un archivo meiante el finder (explorador de archivos)
 
### Precondiciones: 
- Se requiere el uso de tkinter
 
### Postcondiciones: 
- Devolver la ruta del archivo seleccionado por el usuario
 
pdf_file: str = select_file('PDF', ('PDF Files', '*.pdf'))
 
### Destino:
pdf_file, pdf_dictionary
 
### Evento:
Llamar a la funcion select_file()
 
### Parametros:
