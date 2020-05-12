¡Gracias por el interés en colaborar con esta traducción! Con esta guía queremos ayudarle para que sus aportes pueden llegar al repositorio. 

## Establecer su ambiente de trabajo para las traducciones

1. Crear una bifurcación (en inglés *fork*) del repositorio original. El repositorio original en ese caso será: *inventar-con-python* del JarquerEspeis. Le recomendamos leer la sección [Bifurcar un repositorio](https://help.github.com/es/github/getting-started-with-github/fork-a-repo) de la ayuda oficial de Github.

2. Clone la bifurcación (*fork*) del repositorio que acaba de crear:

~~~
$ git clone git@github.com:<TU-USUARIO>/inventar-con-python.git
~~~

3. El comando `git clone`, ejecutado en el paso anterior, creó una carpeta en su computadora. Ingrese a esta carpeta:

~~~
$ cd inventar-con-python/
~~~

4. Agrega el repositorio original como «upstream»:

~~~
$ git remote add upstream https://github.com/JaquerEspeis/inventar-con-python.git
~~~

Con estos 4 pasos ha establecido su ambiente de trabajo. Estos pasos solo deberá hacerlos una vez.