# git-training

En este ejercicio se van realizar las acciones más comunes en el trabajo diario con un repositorio git.
Vamos a considerar que la rama main que existe en el repositorio remoto es la rama que únicamente contiene el código que esta en producción, es decir, código testeado y estable. Se va a crear una rama develop, que contendrá los evolutivos que se han terminado pero que no están listos para pasar a producción. Se crearán diversas ramas feature, que estan destinadas a almacenar el desarrollo de una funcionalidad concreta y atómica, lo que implica que este desarrollo no depende de otro ni ningún otro desarrollo depende de este. Por último se realizarán ramas release con sus tags correspondientes para indicar cuando se ha generado una versión del software.

En este ejercicio se va a utilizar una nomenclatura standard para las ramas y mensajes de los commits, esto facilíta la comprensión del histórico del repositorio.


- acceder a https://github.com/mariocarbonelliesabastos/git-training y clonar el repositorio en el equipo local

    git clone https://github.com/mariocarbonelliesabastos/git-training.git

- mostrar las ramas del repositorio

    git branch

- mostrar las ramas del repositorio incluyendo las ramas remotas

    git branch -a

- crear una rama local para develop

    git branch develop
    git checkout develop

- crear la primera rama feature, en el que se creará un fichero de texto. Este comando crea una rama y realiza el checkout a la misma.

    git checkout -b feature/create-txt-file

- crear un fichero de texto llamado commands.txt, y escribir en la primera línea "init command"

- mostrar el estado del repositorio

    git status

- añadir el fichero al stash

    git add commands.txt

- realizar el primer commit