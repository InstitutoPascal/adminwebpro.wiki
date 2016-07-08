Para la instalación de Mercurial, realizaremos los siguientes pasos: 

Instalación de Mercurial
sudo apt-get install mercurial
sudo apt-get python_dev
sudo apt-get python_pip
sudo pip install hg-git
gedit .hgrc  [ui]
username=Javier A. Rodriguez <jrodriguezncs@gmail.com
hgext.bookmarks =
hggit =
[auth] =
git.prefix = *
git.username= jrodriguezncs
git.password= PEGAR TOKEN

Cambiar username según corresponda. En token, crear uno en GitHub, Perfil, Settings, "Personal Access Tokens": https://github.com/settings/tokens
Luego tildamos Repo y le ponemos un comentario tipo Token Mercurial y Generar token
Luego lo copiamos y pegamos en el password del archivo .hgrc Guardar y cerrar

Ahora vamos a github.com/institutopascal/sandbox