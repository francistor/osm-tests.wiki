## Developer IDE

Use Intellij Idea community edition with Python Community Edition plugin

## Install python3 and pip3

Python3 should already be installed

```
sudo apt install -y python3-pip
sudo apt install build-essential libssl-dev libffi-dev python3-dev
```

## Install Openstack clients

```
pip3 install python-keystoneclient
pip3 install gnocchiclient
```

## Quick notes

In order to get MON running, I had to edit setup.py and remove some dependencies that were not pulled, and install those modules by hand.

The `common` component uses a key to store passwords encrypted. In Kubernetes this is stored in the OSMXXX_DATABASE_COMMONKEY key of a secret for each one of the components. When executing MON outside the Kubernetes deployment, you must set the OSMMON_DATABASE_COMMONKEY enironment variable appropriately. 

## Contribution

Clone the repository. For instance, for RO
```
git clone https://osm.etsi.org/gerrit/osm/RO.git 
```

Set the username and email
```
git config --local user.name rodriguezgar
git config --local user.email frodriguezg@indra.es
```

Install the hook for commit message
```
curl -Lo RO/.git/hooks/commit-msg http://osm.etsi.org/gerrit/tools/hooks/commit-msg 
chmod u+x RO/.git/hooks/commit-msg
```
Add and commit, with signature and message stating what bug was corrected or feature implemented

```
git add <file>
git commit -s -m "Bug 2 fixed!!"  
```

In case there have been other changes

```
git pull --rebase
```

Push to Gerrit

```
git push origin HEAD:refs/for/master
```

Ammend

```
git add .
git commit --amend
```



## Cherry pick


Los cherry picks los hago desde mi PC, con git bash.

 

-          Te bajas la versión actual de master que ya incluye tu cambio y obtienes el id del cambio

 

garomero@11LAP1GJWFK3 MINGW64 /c/proyectos/REPOS/NBI (master)

$ git log --oneline | head -5

81b30e9 Bug 1989 Do not use trailing / for directory

cee2ebf Feature 10908: NBI Revisions

9fb3271 Fix bug 1961 to allow IPv6 addresses besides IPv4 as instantiation param

03fb584 Feature 10906: Support for Anti-Affinity groups

c2ee2fc Bug 1926: Update version of Six

 

-          Cambias a la rama que quieres (ej. V11.0) y haces el cherry-pick. Parece no tendrás conflictos que resolver:

 

$ git checkout v11.0

$ git cherry-pick 9fb3271

[v11.0 31b7be2] Fix bug 1961 to allow IPv6 addresses besides IPv4 as instantiation param

Author: garciadeblas <gerardo.garciadeblas@telefonica.com>

Date: Mon Apr 4 16:33:59 2022 +0200

1 file changed, 4 insertions(+), 4 deletions(-)

 

 

-          Compruebas que tu cambio está por encima del remoto:

 

$ git log --oneline --decorate | head -5

31b7be2 (HEAD -> v11.0) Fix bug 1961 to allow IPv6 addresses besides IPv4 as instantiation param

a82cae9 (origin/v11.0) Feature 10906: Support for Anti-Affinity groups

be09618 (tag: v11.0.2) Bug 1872 fix - Helm based KNF cannot be instantiated if values files contains a label with special characters '.'

dd22f64 (tag: v11.0.1) Bug 1844: LTS Support

15c01a0 Fix bug 1816 to support IPv6 schema for PDU IP address

 

-          Finalmente subes los cambios: git push origin HEAD:refs/for/v11.0