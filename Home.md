# Cómo correr la aplicación
Para correr la aplicación, primero instale los requerimientos tanto del front como el back, desde una consola de comandos utilice `cd front/` para ir a la carpeta del front, y a continuación utilice `npm install` para instalar las dependencias del front, después de instalar las dependencias puede utilizar `npm start` para correr el front de la aplicación.

A continuación, abra otra consola de comandos en la carpeta raíz del proyecto y use `cd back/` para ir a la carpeta del back, si lo desea, puede utilizar un venv para la instalación de los requerimientos o no, en todo caso, para hacer la instalación de los requerimientos del back, use `pip install -r requirements.txt` seguido de `python -m spacy download es_core_news_sm` (Note que este comando puede variar a python3 o py dependiendo de la versión de Python que usted utilice), y, finalmente, utilice `flask run` para correr el back de la aplicación.

Cabe destacar que tanto el front como el back deben estar corriendo para garantizar el funcionamiento debido de la aplicación

# Uso de la aplicación
https://youtu.be/-0uQYs0OqSA?si=RQ-r1py5TqYusxvI&t=13