Gestion des models
===================
Les models (DATA_Model) permettent de gérer les données du site core en facilitant au maximum les manipulations SQL.

----------

Features
-------------

Correctement configurés, les DATA_Model permettent actuellement de faire des choses intéressantes :

 - Fonctionnalité de **CRUD** : ajouts, éditions, suppressions, récupérations, jointures et tri de données.
 - Gestion de l'**héritage** de modèles côté SQL **et** PHP.

> Le fonctionnement des modèles sera peut-être changé de façon assez marquée d'ici peu du fait de l'intégration du système de traduction. Des limitations (non bloquantes) peuvent être envisagée afin de sécuriser la classe DATA_Model.

Création d'un Model
---------------------------

###  Creation de la classe d'un model

Pour créer un model, il suffit de créer un nouveau fichier de classe PHP dans le dossier **models/** du répertoire **application/** du core ou dans le celui du module que vous êtes en train de créer.
Cette nouvelle classe *doit* étendre la classe DATA_Model ou une classe fille de DATA_Model. Par exemple : 

    <?php  
    class Monmodel extends DATA_Model {
    
    }

La plupart du temps, le modèle travaille avec une table en base de données. Comme il n'existe pas de convention liant le nom d'une table et son nom de modèle, il faut impérativement implémenter la méthode getTableName() pour qu'elle retourne le nom de la table:

    class Monmodel extends DATA_Model {
    	
    	CONST TABLE_NAME = 'models';
    	
    	public function getTableName() {
    		return self::TABLE_NAME;
    	}
    }
   
C'est le seul code minimal pour avoir un modèle travaillant avec la base de donnée. 


