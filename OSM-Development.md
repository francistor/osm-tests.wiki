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

Get the latest version in a clean git repository, in which the user.name and user.email have been configured and the message-hook installed

Get the change that will be cherry-picked

```
> git log --oneline|head -5
0dd83fd Bug 2029 mempage-size is ignored
e5d7842 Logging traceback for key injection error in robot tests
247cc43 Fixes bug 2026 : Persistent volumes to be created in the same AZ as the VM that will use them.
79ac6df Fix Bug 2022: RO updating VIM details with null info when VM is in error state
285185e Fixing Black and Flake8 errors in RO master
```

Checkout the target branch

```
git checkout v11.0
```

Do the cherry pick

```
> git cherry-pick 0dd83fd
Auto-merging RO-VIM-openstack/osm_rovim_openstack/vimconn_openstack.py
[v11.0 1a0e2c8] Bug 2029 mempage-size is ignored
 Date: Sun May 15 00:42:45 2022 +0200
 2 files changed, 40 insertions(+)
 create mode 100644 releasenotes/notes/fix_bug_2029-bd1593d45e9c885b.yaml
```

Check that the change has been applied

```
> git log --oneline --decorate | head -5
1a0e2c8 (HEAD -> v11.0) Bug 2029 mempage-size is ignored
5cd8b18 (origin/v11.0) Logging traceback for key injection error in robot tests
c643920 Fixes bug 2026 : Persistent volumes to be created in the same AZ as the VM that will use them.
0bd5b30 Fix Bug 1911 Root disk cannot be a Persistent Volume

```

Push

```
git push origin HEAD:refs/for/v11.0
```
