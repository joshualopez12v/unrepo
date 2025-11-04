# Resumen de Git

## Comandos utiles
- git init = inicializa un repo 
- git status = te dice que esta en el stage
- git log = lista de commits
- git add = agrega al stage
- git commit = guarda un commit
- git config = para configurar nombre y mail
- git remote = para agregar repos remotos
- git push = para subir a un remoto

## Receta

### pasos para crear un repo vacio y hacer el primer commit (si no configuraste usar git config antes de commit)

1) mkdir carpeta
2) cd carpeta
3) git init
4) crear al menos un archivo con alguna linea
5) git add .
6) git commit -m "algun mensaje"

### seguir haciendo commits despues del primero

7) modificar y crear archivos
8) git add .
9) git commit -m "algun mensaje"

### copiar el repo local a uno en github

10) crear un repo vacio en github
11) git remote add origin https://github.com/joshualopez12v/nombrederepo
12) git push -u origin master

### cuando tengas nuevos commits para subir usar solo 

13) git push