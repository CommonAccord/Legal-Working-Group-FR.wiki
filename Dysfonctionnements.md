[Legal Working Group](https://github.com/CommonAccord/Legal-Working-Group-FR/wiki) – notes de la discussion du 28 novembre 2017

Question : en cas de dysfonctionnements vers qui se tourner ?

1. Sur le code

La question présuppose une architecture de smart-contracts, qui sont présents dans toutes les blockchains (la notion de script automatisé est présente maintenant sur tous les types de protocoles)
 
Puisque le smart contract est du code, le créateur du smart-contract devrait mettre des CGU. A moins que les CGU soient implicites sur l’architecture de blockchain considérée. Cette notion de CGU dans une blockchain peut permettre de préciser vers qui se retourner en cas de problème.
 
Exemples de cette situation :
* La 1ère version de Solidity avait des CGU qui précisaient que rien n’était garanti
* CORDA utilise une « Legal prose » qui ressemble à des CGU
 
L’intention du programme est la clause opérationnelle qui décrit le processus dans le contrat (contrat en langage naturel).
 
Il est possible que la gouvernance du contrat lui-même puisse suffire à fournir l’équivalent d’un **CGU pour le smart contract** si le contrat est conçu dès le départ pour prendre en compte l’automatisation des clauses opérationnelles.
 
Au-delà du smart contract lui-même, la personne morale qui édite le smart-contract est un facteur important.
 
Dans l’exemple qui est souvent utilisé pour parler de ce sujet, TheDAO :
* Ils avaient anticipé 27 jours de carence pour retirer les fonds, qui permettait d’avoir une fenêtre dans le temps pour permettre une correction en cas de problème. C’est ce qui a permis d’éviter que la personne qui a exploité le bug puisse retirer l’argent de son compte.
* L’entreprise était en Allemagne (juridiction choisie pour limiter les risques en cas de problème justement)
* Une transparence sur les montages juridiques était en place.
* Le code avait été audité par une entreprise au Canada.
 
Un autre exemple récent : le hack de Parity.
Dans ce cas, un 1er bug avait été corrigé, mais la correction de ce code a ouvert d’autres risques.
 
Du coup :
* Comment faire pour que la partie technique soit plus simple à comprendre ?
* Comment faire pour que des juristes puissent participer ?
 
2. Sur les sources de dysfonctionnements

Plusieurs sources possibles :
* Dysfonctionnement technique
   - Faille dans le smart contract lui-même
   - Faille dans la technologie blockchain
* Dysfonctionnement juridique
 
2.1. Dysfonctionnement technique peut avoir lieu sur deux “supports” :

* Dysfonctionnement technique sur le code (c a d le smart contract)
   - Open source : dans ce cas, il convient de se tourner vers le régime juridique de l’open source
   - “Close” source  : l’initiateur, le rédacteur (ou la personne morale dont le rédacteur est le préposé) est responsable du code et c’est vers lui qu’il conviendra de se tourner : même s’il n’existe pas de personne morale mais un regroupement d’individus, il existe toujours la société créée de fait qui permet de « rattraper » les membres du collectif ainsi créé. La seule limite à cette requalification « de justesse » est la nécessité d'avoir un but lucratif. En l’absence d’un tel but, il conviendrait de rechercher le statut juridique le plus adéquat (association, scie, fondation..).

* Dysfonctionnement technique sur la blockchain : 

Lorsqu’il s’agit d’une faille dans la technologie blockchain, 2 cas possible : Public vs. Privé. 

Sur une blockchain privée, il est sans doute plus facile de revenir en arrière. Par contre c’est moins le cas sur une blockchain publique (en fait on n’est pas censé le faire)

Dans ces 2 cas, il existe également des textes qui pourront éventuellement nous donner des éléments de réponse en cas de défaillance :
La directive 96/9/CE du 11 mars 1996 concernant la protection juridique des bases de données
Le droit de la cryptographie
Etc …

2.2. Dysfonctionnement juridique - les opérations ayant une consonance juridique effectuées sur la blockchain ou par le smartcontract
Dans ce cas, le problème juridique provient de l’absence de textes juridiques compatibles avec la philosophie blockchain. Par exemple, le règlement européen eIDAS prévoit différents types de signature électronique (plus ou moins robustes) mais il est prévu que toutes les signatures doivent permettre l’identification du signataire. Appliquer un tel texte revient à faire perdre un des avantages de la blockchain publique. En pareil cas, l’anonymat est en danger.
Dans ce cas, la réponse semble plus difficile à trouver. Peut-être, la liberté contractuelle permet de résoudre en partie cette problématique : les parties pourraient se mettre d’accord sur certaines modalités de forme. On vient ici toucher le domaine des conventions sur la preuve. Celles-ci offrent une réponse partielle : de telles conventions sont valables mais elles ne peuvent ni porter sur l’état et la capacité des personnes ni sur l’organisation judiciaire et nécessitent une vigilance particulière des signataires.

3. Quoi faire ?
 
Au delà d’un assemblage de technologies, une blockchain est aussi une communauté d’utilisateurs. Et donc au delà de la question de resolution d’un probleme immédiat, la question pose le problème sur le plus long terme de la gouvernance.
 
Sur Ethereum par exemple, qui décide ?
* Vitalik benevolent dictatorship
* La tyrannie de la foule ? (ce qui a été le cas pour TheDAO puisque le fork est le résultat de la majorité des utilisateurs qui ont décidé d’installer le nouveau client, système qui ne tient pas compte de l’impact sur la minorité qui avait un problème avec cette solution)
* Un modèle de démocratie a mettre en place ?
* ou autre type de fonctionnement
 
La question sur le fond est celle de la gouvernance des algorithmes.
 
La structure qui porte le produit ou le service est en général celle qui porte la gouvernance.
Il y a un manque de maturité sur le sujet dans le domaine de la blockchain.
