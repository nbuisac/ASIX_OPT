# Introducció al Git i al GitHub

## Què és Git?

Git és un **sistema de versions** que permet guardar tots els canvis que es realitzen en un repositori. 

Aquests canvis es poden actualitzar en un repositori central. D’aquesta manera tots els usuaris poden pujar el canvis i també poden descarregar els canvis del repositori principal.

En la imatge es pot observar que cada programador pot fer un **push** per a enviar els canvis que ha realitzat. El programador pot baixar els canvis que han fet els altres programadors fent un **pull**.

![commit, pull i push](image-3.png){ .center width="350px" }

## Instal·lar el Git

Git es pot instal·lar en diferents sistemes operatius: **Windows**, **Linux** i **macOS**.

**Instal·lar Git en Linux:**

```bash
sudo apt update
sudo apt install git
```

**Instal·lar Git en Windows**

Descarrega l'instal·lador del Git en el següent enllaç: [https://git-scm.com/download/win](https://git-scm.com/download/win)

![descarrega el Git](image-4.png){ width="500px" }

Un cop descarregat, executa el fitxer i deixa les opcions **per defecte** durant la instal·lació.

## Què és GitHub?

No s’ha de confondre Git amb GitHub, una cosa és el control de versions i l’altre és la plataforma GitHub que permet crear i centralitzar els repositoris fets en git.

![git i github](image-5.png){ width="200px" }

## Crear un compte a GitHub

GitHub és un projecte web basat en el git, un sistema de control de versions. 

 * El GitHub es pot utilitzar per a diferents propòsits: 
 * Eina de publicació
 * Sistema de control de versions
 * Eina col·laborativa
 * Docència
 * Etc. 

![github-users](github-users.png){ .center width="250px" }

Per a crear un compte de GitHub, accedeix a la pàgina [https://github.com](https://github.com). Prem el botó per a donar-te d'alta.

![sign up](sign-up.png){ width="200px" }

Emplena les teves dades utilitzant utilitzant els següents criteris:

 * Utilitza el correu electrònic de l'institut: **xxxxx@institutmontilivi.cat**
 * El nom d'usuari ha d'estar format pel teu *nom* i *primer cognom* concatenats i sense cap lletra majúscula. Per exemple, el senyor **Pere Pi**, hauria de tenir el nom d'usuari **perepi**. 
 
 Si el teu nom d'usuari ja existeix, llavors has de posar un número començant per 2, 3, etc. fins aconseguir un número que estigui lliure. Per exemple, si l'usuari perepi existeix, llavors hauria de provar perepi2, perepi3, perepi4,... fins trobar un nom d'usuari lliure.
     
![fomulari alta git](formulari-alta-git.png){ width="450px" }

## Autenticació amb GitHub: PATs i Claus SSH

Des de l'agost de 2021, GitHub **va eliminar el suport per a la contrasenya del compte** quan s'executen comandes de Git des del terminal per raons de seguretat. En el seu lloc, cal utilitzar un **Personal Access Token (PAT)** o una **clau SSH**.

### Opció 1: Personal Access Token (PAT)

Un PAT és un codi secret generat per GitHub que actua com una contrasenya temporal i amb permisos limitats.

#### Com generar un PAT a GitHub:

1. Anau al vostre perfil de GitHub (a dalt a la dreta) i seleccioneu **Settings**.

2. A la columna de l'esquerra, baixeu fins a **Developer settings**.

3. Aneu a **Personal access tokens** > **Tokens (classic)** (o *Fine-grained tokens*).

4. Cliqueu a **Generate new token (classic)**.

5. Empleneu el camp **Note** (p. ex. `Ordinador Classe DAM/DAW`).

6. Seleccioneu la caducitat (*Expiration*) i marqueu el permís principal: **`repo`** (permet accés total als repositoris).

7. Cliqueu a **Generate token** i **copieu el codi generat immediatament** (no el podreu tornar a veure).

#### Com utilitzar-lo:

Quan executeu una comanda per enviar canvis (`git push`), el terminal us demanarà:

* **Username:** El vostre nom d'usuari de GitHub.

* **Password:** Enganxeu el **PAT** que heu generat (en lloc de la contrasenya real).

### Opció 2: Claus SSH (Recomanat)

L'ús de claus SSH és el mètode més còmode i segur: permet connectar el vostre equip amb GitHub de manera permanent sense haver d'introduir cap contrasenya o token cada vegada.

#### Com configurar una clau SSH pas a pas:

1. **Generar la parella de claus localment:**

    Obriu la consola (Git Bash, Terminal o PowerShell) i executeu:

    ```bash
    ssh-keygen -t ed25519 -C "el_teu_email@example.com"
    ```
    
    !!!not "Premeu Enter a totes les preguntes per acceptar la ubicació per defecte i no posar-hi contrasenya."

2. Obtenir la clau pública:

Mostreu el contingut de la clau pública generada i copieu-lo sencer:

=== "CMD"

    ```doscon
    type %USERPROFILE%\.ssh\id_ed25519.pub
    ```

=== "Linux"

    ```bash
    cat ~/.ssh/id_ed25519.pub
    ```

3. Afegir la clau a GitHub:

    * A GitHub, aneu a `Settings` --> `SSH and GPG keys`.

    * Cliqueu el botó <kbd>New SSH key</kbd>.

    * Poseu un **Title** identificatiu (p. ex. `Portàtil Insti`) i enganxeu el text a **Key**.

    * Premeu **Add SSH key**.

4. Comprovar la connexió:
    
    Comproveu des del terminal que la connexió s'ha convalidat amb èxit:

    ```bash
    ssh -T git@github.com
    ```

    !!!note "Si us diu..."

        Si us diu: *Hi username! You've successfully authenticated...*, ja ho teniu configurat.
    
    !!!note "Si utilitzeu claus SSH..."

        Si utilitzeu claus SSH, quan cloneu un repositori heu d'utilitzar l'adreça SSH (`git@github.com:usuari/repo.git`) en comptes de la URL HTTPS.

## Crear un repositori a GitHub

Des del GitHub, es poden crear nous repositoris.

![crear un repositori](image.png)

En crear un repositori s’ha d’indicar el nom del repositori i definir si aquest repositori serà públic o privat. En aquest cas es crea un repositori anomenat **repo**.

![crear un repositori anomenat repo](image-7.png)

En l'exemple es selecciona l'opció de **public**, d’aquesta manera qualsevol persona podrà accedir al repositori, però només en mode de lectura.

![seleccionar opció de repositori public](image-8.png)

Afegim el fitxer **.gitignore** que permet definir carpetes i fitxers que no s’afegiran al repositori. 
També és altament recomanable afegir el fixter **README** per a escriure informació sobre el repositori. 
Opcionalment, també es pot escollir un tipus de **llicència** sobre el repositori.

![opcions del repositori](image-9.png)

La branca principal s’anomena **main**, tot i que tradicionalment es deia **master**.

![alt text](image-10.png)

Els **tags** són etiquetes que permeten guardar les diferents versions del repositori, en aquest moment no hi ha cap tag.

## Clonar un repositori

Un **repositori local** és una còpia del projecte Git que tens al teu ordinador, que està sincronitzada amb un **repositori remot**. 

Per a descarregar el repositori creat a GitHub, primer de tot cal saber l’adreça del repositori que es pot obtenir des de la mateixa interfície gràfica del GitHub.

![adreça del repositori](image-11.png)

Utilitza la comanda git clone amb l'adreça del repositori.

```bash
git clone git@github.com:usuari/DAMW_0487.git
```

Si el repositori és públic no demana autentificació, en canvi, si el repositori és privat demana les credencials.

```doscon hl_lines="1"
C:\INS> git clone git@github.com:usuari/DAMW_0487.git
Cloning into 'DAMW_0487'...
remote: Enumerating objects: 454, done.
remote: Counting objects: 100% (454/454), done.
remote: Compressing objects: 100% (394/394), done.
remote: Total 454 (delta 90), reused 419 (delta 55), pack-reused 0 (from 0)
Receiving objects: 100% (454/454), 25.70 MiB | 7.32 MiB/s, done.
Resolving deltas: 100% (90/90), done.
Updating files: 100% (318/318), done.
```

