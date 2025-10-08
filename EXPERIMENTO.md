
# Funcionamiento de .gitignore y .gitignore_global

## 1. Configuración Global

He creado un archivo global en `$HOME/.gitignore_global` con las siguientes instrucciones:

```
# Compiled source #
###################
*.com
*.class
*.dll
*.exe
*.o
*.so


# Packages #
############
# it's better to unpack these files and commit the raw source
# git has its own built in compression methods
*.7z
*.dmg
*.gz
*.iso
*.jar
*.rar
*.tar
*.zip


# Logs and databases #
######################
*.log
*.sql
*.sqlite


# OS generated files #
######################
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes
ehthumbs.db
Thumbs.db
*~
*.swp


# IDEs               #
######################
.idea
.settings/
.classpath
.project

```


Para comprobar que el fichero se ha creado y Git lo reconoce, he ejecutado el siguiente comando.

```bash
git config --get core.excludesfile
```
![git config --get core.excludesfile](images/1.png)


Despues he creado varios ficheros para comprobar si funciona correctamente.

```bash
touch prueba.o
touch documento.log
touch archivo.zip
mkdir carpeta
touch carpeta/.DS_Store
```
```bash
git status
```
![git status](images/2.png)

Como podemos ver en la imagen, ninguno de esos archivos aparece en la lista al ejecutar el comando `git status`.
Esto quiere decir que `.gitignore_global` está bien configurado.

---

## 2. Configuración Local (.gitignore)

En la raiz del proyecto (repositorio) he creado un archivo `.gitignore` con este contenido.

```
# Ignorar todo dentro de dir1
dir1/*
# Pero no ignorar este archivo específico
!dir1/info.txt

# Ignorar todos los .txt en dir2
dir2/*.txt

# Ignorar todos los .txt en dir3 y sus subcarpetas
dir3/**/*.txt
```

Despues he creado varios ficheros y directorios para comprobar si funciona correctamente.

```bash
mkdir dir1
touch dir1/info.txt
touch dir1/fichero1.txt
touch dir1/fichero2.txt

mkdir dir2
touch dir2/test.txt
touch dir2/otros.py

mkdir -p dir3/subdir
touch dir3/test1.txt
touch dir3/subdir/test2.txt
```

```bash
git status
```

![git status](images/3.png)
**Como podemos ver en la imagen:**
- Todo el contenido de `dir1` está ignorado excepto `dir1/info.txt`.
- Los `.txt` en `dir2` están ignorados, pero `dir2/otros.py` aparece como pendiente.
- Todos los `.txt` en `dir3` y sus subcarpetas están ignorados.
- Todos los `.o` en cualquier carpeta están ignorados.

---

## 3. Prueba del operador “!”

Para confirmar que `!` está funcionando de forma correcta, modifiqué el contenido de `dir1/info.txt`:

```bash
nano dir1/info.txt
```
```bash
git status
```

![git status](images/4.png)
Como podemos observar funciona perfectamente, ya que solo estan disponibles los ficheros que he permitido.

---

## 4. Conclusión final

- `.gitignore_global` sirve para ignorar archivos en todos los proyectos.
- `.gitignore` local permite añadir ignorar ficheros en proyectos espefíficos.
- El operador `!` nos permite incluir archivos que serian ignorados.
