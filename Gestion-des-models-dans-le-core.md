Gestion des models
===================
Les models (DATA_Model) permettent de gérer les données du site core en facilitant au maximum les manipulations SQL.

----------

Features
-------------

Correctement configurés, les DATA_Model permettent actuellement de faire des choses intéressantes :

 - Fonctionnalité de **CRUD** : ajouts, éditions, suppressions, récupérations, jointures et tri de données.
 - Gestion de l'**héritage** de modèles côté SQL **et** PHP.
 - Validation et traitement des données directement depuis un formulaire.
 - Gestion des traductions.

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
   
C'est le seul code minimal pour avoir un modèle travaillant avec la base de donnée (accès, listing, tri, insertion, mise à jour etc.)

### Configuration pour Insertion/Mise à jour en bdd directement depuis un formulaire

Il est également possible d'utiliser les models afin d'effectuer le processus entier de validation et de traitement des données depuis un formulaire.
Pour cela, il faut surcharger les méthodes *validationRulesForInsert()* et *validationRulesForUpdate()* lesquels doivent retourner un tableau de règles de validation semblable [à ceux qu'utilisent Code igniter](http://www.codeigniter.com/user_guide/libraries/form_validation.html?highlight=form%20validation#setting-rules-using-an-array).
Ainsi, si notre model possède un champ titre, un champs description et un champs image, notre classe aura cette allure : 

    class Monmodel extends DATA_Model {
    	
    	CONST TABLE_NAME = 'models';
    	
    	public function getTableName() {
    		return self::TABLE_NAME;
    	}
    	
    	public function validationRulesForInsert($datas) {
    		$rules = array(
    			array(
    				'field' => 'title',
    				'label' => translate('Titre'),
    				'rules' => 'required|min_length[2]|max_length[30]'
    			), 
    			array(
    				'field' => 'description',
    				'label' => translate('Description'),
    				'rules' => 'required|min_length[20]|max_length[255]'
    			), 
    			array(
    				'field' => 'image',
    				'label' => translate('Image'),
    				'rules' => 'file_required|file_image_mindim[500,500]|file_image_maxdim[2000,1500]|file_allowed_type[image]'
    			)
    			
    		);
    		return $rules;
    	}
    	
    	public function validationRulesForUpdate($datas) {
    		$rules = array(
    			array(
    				'field' => 'title',
    				'label' => translate('Titre'),
    				'rules' => 'min_length[2]|max_length[30]'
    			), 
    			array(
    				'field' => 'description',
    				'label' => translate('Description'),
    				'rules' => 'min_length[20]|max_length[255]'
    			), 
    			array(
    				'field' => 'image',
    				'label' => translate('Image'),
    				'rules' => 'file_image_mindim[500,500]|file_image_maxdim[2000,1500]|file_allowed_type[image]'
    			)
    			
    		);
    		return $rules;
    	}
    }

L'utilisation d'une classe personnalisée pour la validation rend également possible la validation (type mime, taille, dimensions etc.) et le traitement (upload) des fichiers.

Si des fichiers sont postés, validés et traités, ils seront par défaut placés dans le répertoire **uploads/**. Pour changer ce comportement, il convient de surcharger la méthode *uploadPaths()*. Cette dernière doit renvoyer soit un chaîne de caractère, soit un tableau associatif. Si on choisit une chaine de caractère, tous les fichiers seront placés dans le répertoire correspondant. Si c'est un tableau associatif, les clés seront les noms de colonne du model et les valeurs les chemins correspondants :

	public function uploadPaths() {
		return array(
			'image' => 'uploads/models_imgs',
			'logo' => 'uploads/models_logos'
		);
	}

### Configuration de l'héritage

Il est également possible de faire *hériter* un model d'un autre model. Pour cela, il faut organiser cet héritage côté SQL **et** côté PHP.

#### Côté DB

Pour organiser l'héritage côté SQL, il convient de créer une nouvelle table contenant les colonnes que l'on souhaite ajouter aux colonnes déjà présents dans la table du modèle dont on souhaite hériter PLUS une colonne *id*. Sur cette colonne *id* devra être définie une contrainte de clé étrangère DELETE CASCADE UPDATE CASCADE. 
Par exemple, si on a une table d'utilisateurs et que l'on souhaite créer une table d'administrateurs qui héritera des caractéristiques des utilisateurs, on écrira les requêtes SQL suivantes:

    CREATE TABLE `users` (
      `id` int(11) NOT NULL AUTO_INCREMENT,
      `login` varchar(100) NOT NULL,
      `password` varchar(100) NOT NULL,
      `email` varchar(255) NOT NULL,
      PRIMARY KEY (`id`)
    ) AUTO_INCREMENT=1 ;
    
    CREATE TABLE `admins` (
      `id` int(11) NOT NULL,
      `name` varchar(150) NOT NULL,
      `forname` varchar(150) NOT NULL,
      PRIMARY KEY (`id`)
    );
    
    ALTER TABLE `users_admin`
      ADD CONSTRAINT `users_admin_ibfk_1` FOREIGN KEY (`id`) REFERENCES `users` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

#### Côté PHP

Du côté du code source, on utilisera un simple héritage de classe en prenant soin néanmoins de préciser le nom de la table nouvellement crée comme valeur de retour de la méthode *getTableName()*. Si on reprend l'exemple des utilisateurs et des administrateurs, on obtient le code suivant : 

    <?php
    class Admin extends User {
    	
    	const $TABLE_NAME = 'admins';
    
    	public function getTableName() {
    		return self::$TABLE_NAME;
    	}
    	
    }
### Configuration des traductions

Il est également possible de configurer un modèle pour qu'il soit traduisible dans une ou plusieurs langues. Pour l'héritage, la seule configuration nécessaire se déroule en base de donnée.

#### côté DB
La configuration des traductions d'un model côté SQL est très proche de ce qui se fait pour l'héritage. Attention néanmoins car la nomenclature (nom de table et des colonnes) est très importante.

Pour que le model soit tradusible en une autre langue, il suffit de créer un table en base de données portant le même nom que la table modèle **suffixée** par "*_translations*". Les conventions internes au core feront que ce sera cette table qui sera utilisée pour les traductions. Cette table doit contenir toutes les colonnes qui **doivent être traduisibles suffixée**  par "*_lang*" **+** une colonne appelée *lang* (**varchar(10)**) **+** une colonne id. En outre, la clé primaire de cette table doit être définie sur la colonne id **et** sur la colonne lang avec en sus une contrainte de clé étrangère DELETE CASCADE UPDATE CASCADE sur la table d'origine.
> Attention, il faut impérativement que les type des colonnes d'origine soient les mêmes que ceux des colonnes traduites. 

Par exemple, si on a une table post définie de cette façon : 

    CREATE TABLE IF NOT EXISTS `posts` (
      `id` int(11) NOT NULL AUTO_INCREMENT,
      `title` varchar(100) NOT NULL,
      `content` text NOT NULL,
      `creation_time` int(11) NOT NULL,
      `update_time` int(11) NOT NULL,
      PRIMARY KEY (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=latin1;

Si on souhaite que les colonnes *title* et *content* soient traduisibles. On créera notre table traduite ainsi :

    CREATE TABLE IF NOT EXISTS `posts_translations` (
      `id` int(11) NOT,
      `title_lang` varchar(100) NOT NULL,
      `content_lang` text NOT NULL
      PRIMARY KEY (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=latin1;

    ALTER TABLE `posts_translations`
       ADD CONSTRAINT `posts_translations_ibfk_1` FOREIGN KEY (`id`) REFERENCES `posts` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

C'est tout ce dont on a besoin en terme de configuration pour les traductions.

Utilisation des models
------------------------------

Les models sont chargés comme tout model du HMVC Code igniter. Pour plus d'information, rendez-vous sur la [documentation de code igniter](http://www.codeigniter.com/user_guide/general/models.html) et sur la documentation de [HMVC](https://bitbucket.org/wiredesignz/codeigniter-modular-extensions-hmvc/)

### Accès aux données

La façon la plus simple d'accéder aux données d'une table via le model de cette table est d'utiliser les méthodes *getRow()* et *get()* qui retournent respectivement une ou plusieurs lignes de la table:

    $this->load->model('user');
    $manyUsers = $this->user->get(array('age'=>28)); // fetches all users from database where age is 28 in an array. 
    $singleUser = $this->user->get(array('id'=>42); // fetches the user who's id is 42

Il est à noter que les models utilisent la classe DB de code igniter pour fonctionner. Ainsi, il est possible d'utiliser directement les méthodes de la classe DB pour modifier le comportement des méthodes *get()* et *getRow()*. En revanche, il est **impératif** d'utiliser les méthodes *get()* et *getRow()* pour la récupération finale des données pour profiter des fonctionnalités d'héritage (voir plus loin) :

    <?php 
    $this->load->model('user');
    $this->db->order_by('login ASC');
    $usersByLoginOrder = $this->user->get();

 Une **exception** : les jointures doivent obligatoirement passer par le model et non par la classe DB de code igniter. Ainsi, pour effectuer une jointure, on procédera de la manière suivante :

    <?php 
    $this->load->model('user');
    $this->user->join('additionnal_infos', 'additionnal_infos.user_id='.$this->user->getTableName().'.id);
    $users = $this->user->get();

Cette exception s'explique par le fait que le système utilise des jointures pour gérer l'héritage des models et les traductions.

#### Cas de l'héritage
Les models proposent une gestion automatisée et simplifiée de l'héritage. Comme vu précédemment, il est possible d'éclater les données d'un modèle sur plusieurs tables. Cependant, la récupération et le traitement des données sera simplifié au moyen de jointures faites automatiquement par le core. Ainsi, si j'ai un modèle d'administrateur qui hérite d'un modèle d'utilisateur, je récupèrerais les champs du modèle administrateur *et* du modèle utilisateur. 

    <?php 
    $this->load->model('user');
    $users = $this->user->get();

Si ce code récupère ces données : 

| id | login | password |
|-------------|-------------|-----|
| 1      | Wolverine | xmen |

Ce code : 

    <?php 
    $this->load->model('admin');
    $admins = $this->admin->get();

récupèrera celles-ci

| id | login | password | name | forname
|-------------|-------------|-----| --- | --- |
| 1      | Wolverine | xmen | John | Smith |


### Insertion et mise à jour

Il existe plusieurs méthodes pour gérer l'insertion et la mise à jour des données en base. Les deux méthodes principales pour cela sont les méthodes *insert()*, *update()* et *save()*.

#### La méthode Insert()

Cette méthode prend en paramètre un tableau associatif de données et va gérer leur insertion en base. Ainsi l'exemple suivant : 

    <?php 
    	$this->load->model('user');
    	$datas = array('login' => 'Wolverine', 'password' => 'xmen');
    	$this->user->insert($datas);

Insérera le rang suivant en base :

| id | login | password |
|-------------|-------------|-----|
| 1      | Wolverine | xmen |

Supposons que j'ai un modèle administrateur possédant nom et prénom et correctement configuré, le code suivant : 
     <?php 
    	$this->load->model('admin');
    	$datas = array('login' => 'Wolverine', 'password' => 'xmen', 'name'=>'John', 'forname' => 'Smith');
    	$this->user->insert($datas);

Insérera ceci dans la table *users* ...

| id | login | password |
|-------------|-------------|-----|
| 1      | Wolverine | xmen |

... et ceci dans la table *administrators* : 

| id | login | password | name | forname
|-------------|-------------|-----| --- | --- |
| 1      | Wolverine | xmen | John | Smith |

####La méthode update()
Cette méthode prend en paramètre un tableau associatif de données et une clause where qui peut être mixée. 

