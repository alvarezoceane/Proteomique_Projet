# Contexte : 

Ce projet s’inscrit dans le cadre de l’UE **Traitement des Données Post-génomiques** dirigée par ***Raphael Mourad***, suivie au cours du second semestre du master 1 BBS (Bio-informatiques et biologie des Systèmes) à **l'Université de Toulouse**. 

Ce travail résulte d’une collaboration entre plusieurs étudiants : *Alvarez Océane*, *Laroussi Bachri*, *Mancel Gwenaelle* et *Georges Milo*.

# Objectif : 

Il a pour objectif de mettre en pratique les notions abordées en travaux pratiques ainsi que lors des cours magistraux mélant ainsi l’analyse de jeux de données protéomiques et l'approfondissement de notre maîtrise du logiciel RStudio.

Ce projet a permit de réaliser une analyse exploratoire et différentielle d’un jeu de données de quantification de protéines (fichier fourni au format .csv, nommé data_proteo.csv) issu de cellules du foie comprenant six échantillons. Au total, 2000 protéines ont été quantifiées.
Les échantillons ont été répartis en deux conditions expérimentales : une condition contrôle (cellules du foie non traitées par une drogue) et une condition malade (cellules du foie traitées par une drogue), chacune comprenant trois réplicats techniques.

Endin, ce projet vise à visualiser la structure globale des données, à mettre en évidence d’éventuelles différences d’expression protéique entre les conditions et à identifier les protéines significativement différentielles.

# Conclusions :

En conclusion, ce projet a permis d'analyser des données protéomiques avec R, en explorant les variations d'expression des 2000 protéines entre deux conditions expérimentales.
Les analyses exploratoires (incluant l’expression des cinq premières protéines ainsi que les ACP réalisées sur les échantillons et sur les protéines) indiquent une bonne cohérence entre les échantillons et leurs réplicats. Elles montrent également que le premier axe principal (PC1) concentre la majeure partie de la variance.
Le volcano plot a permis d'identifier plusieurs protéines présentant une surexpression ou une sous-expression significative entre les conditions, tandis que la heatmap a mis en évidence des clusters de protéines dont le profil d'expression diffère selon le traitement. Ces observations suggèrent que certaines protéines pourraient être impliquées dans la réponse des cellules au traitement, mais leur rôle exact ne peut être déterminé à partir de ce seul jeu de données. 

# Organisation du dépôt :

Sur ce git, vous pourrez retrouver un répertoire **report** contenant le rapport du projet avec les analyses, les conclusions et les figures (ACP, Heatmap, Volcanoplot), un dossier **data** contenant le csv avec les données protéomiques et un répertoire **code_R** où se trouve tout le code du projet.

# Language :

Ce projet utilise le **language R**, via le logiciel RStudio.