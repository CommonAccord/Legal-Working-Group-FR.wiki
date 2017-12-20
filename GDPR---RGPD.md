# Blockchain et RGPD

## Legal Working Group – notes de la discussion du 19/12/17

### Contexte

Des données personnelles peuvent faire partie des transactions sur une blockchain. Comme une blockchain inclut une base de données partagée, cela soulève des questions par rapport au règlement général pour la protection des données (RGPD), qui contient des obligations en matière de sécurité de données personnelles, droit d’accès, rectification etc.

Il faut prendre en compte ces contraintes pour décider ce qui est stocké dans la blockchain et comment.

### Discussion

Il est indispensable de faire une cartographie de quels types d’utilisateurs, quels types de données.

Comme une blockchain inclut un principe d’irréversibilité, donc plus il y a de données dans la blockchain plus il y a un risque.

#### Les rôles : avec une blockchain, qui est responsable du traitement, qui est sous-traitant?

Une blockchain gère des transactions, donc la communauté agit comme un sous-traitant.

Le rôle du responsable de traitement est qu’il est responsable de la finalité et des moyens. Mais dans une blockchain publique, qui décide de la mise en œuvre ? 
Le responsable de traitement qui se repose sur la blockchain ne peut pas influer sur la façon dont la blockchain fonctionne. Donc pour ce traitement, la blockchain contrôle. 

Du coup il y a plutôt responsabilité partagée des participants de la blockchain.

Si il y a sous-traitant, alors il faut un contrat, mais si c’est le cas qui signe le contrat ?

Si on parle de coresponsabilité, il faut aussi un contrat qui serait plutôt du type BCR (binding corporate rules)
Par exemple des **conditions générales d’utilisation** que les participants signent quand ils rejoignent la communauté.

Il faut aussi prendre en compte la différence entre une blockchain privée vs. publique.

Dans une blockchain publique, les mineurs pourraient être considérés comme sous-traitants, mais la gestion de ces sous-traitants est compliquée. Par contre dans une blockchain privée c’est plus facile.


#### Les données :

Est-ce qu’on a besoin de données personnelles dans la blockchain ? Typiquement il est mieux de garder les données off-chain.

On pourrait imaginer un dispositif d’anonymisation.

En fait dans une blockchain on a pseudonymisation. Les utilisateurs ne sont pas directement connus ils sont représentés par un hash, la connexion se fait uniquement via le wallet. Les données du wallet n’ont pas à être connues.

Il est important de séparer la résolution d’équations (travail des mineurs) du traitement de donnée personnelles.

Ça pose un vrai problème par contre pour ce qui est KYC ou gestion d’un passeport digital.

La notion de pseudonymisation est admise dans la RGPD. 
Par contre seule l’anonymisation libère des contraintes du RGPD, pas la pseudonymisation. Donc la contrainte persiste.

Du coup sur le responsable de traitement doit prévoir de gérer la compliance.

AXA a lancé une assurance retard vols sur une blockchain. il serait intéressant de voir comment ils gèrent tous ces aspects.

#### Transfert des données

Sur une blockchain publique il y a aussi le fait que les mineurs peuvent être n’importe où dans le monde, donc il y a un sujet sur le transfert des données.

On retombe sur la notion de gouvernance. On retrouve aussi la notion de certification, habilitation pour les mineurs.

#### Droits des utilisateurs

Droit des utilisateurs : 
-	Droit d’accès, modification etc. 
-	Portabilité également. Ça peut mener à des sujets d’interopérabilité.

