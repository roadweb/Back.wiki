# Comment s'organise les branches ?

Il y a trois branches: 
  1. La branche master
  2. La branche develop
  3. La branche version (1.0.0)

> **1.** La branche master est la branche principale. C'est dans celle-ci qu'on ajoutera les fonctionnalités développées dans la branche develop. 

> **2.** La branche develop est la branche dans laquelle vous travaillerez. C'est dans cette branche que vous développerez vos fonctionnalités. Une fois le code testé est fonctionnel, vous pourrez merger vers la branche master.

> **3.** La branche version est la branche de production. C'est dans cette branche que se situera le site.

# Vos libertés

Vous n'aurez accès qu'à la branche develop. Dans celle-ci, vous pourrez créer vos propres branches pour créer de nouvelles fonctionnalités. Une fois satisfait de votre code, vous ferez un pull request vers la branche develop. Seul le régulateur de git pourra merger vers la branche master et vers la branche version.

# Convention de nommage

Une fois dans la branche develop, si vous devez par exemple créer la page d'index, vous créerez alors une branche `1.0.0-index`. 
> ***1.0.0 sera le numéro de version de la branche master.***