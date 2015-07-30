J'ai participé au cours LFSAB1401 et j'ai trouvé stimulante la réalisation des exercices en lignes sur le site du cours ou enore durant mon apprentissage personnel je suis tombé sur des colles que je trouverais intéressant de transformer en exercices pour la postérité.

Cela peut être réalisé en suivant quelques étapes simples.

###Je rédige un énoncé

*"Ecrivez la signature et le corps d’une methode baptisée afficheMax qui prendre deux nombres entiers comme arguments et affiche le plus grand de ces nombres. La spécification de cette méthode est :"*

```java
   /**
    ∗ @pre -
    ∗ @post affiche le maximum entre les nombres entiers a et b
    *
    ∗ /
```

###Je rédige la réponse à la question

L'ideal serait que je connaisse tout de même déja la réponse à la question que je souhaite poser :)

Je me sert de blueJ pour écrire le code java qui correspond à la réponse correcte.

###J'écris les classes de tests qui vont permettre de vérifier les résultats.

A force d'écrire des tests des programmeurs en sont venus à la conclusion qu'il serait très utile de créer un outil spécifique pour cela.

L'emploi du framework JUnit à été vue en fin de quadrimestre. Il est possible pour moi d'écrire mes tests sans mais m'en servir me facilitera énormément la tâche au final.

La première classe que j'écrit ressemble dans un premier temps à ceci :

```java

	public static class MonExoTests extends junit.framework.TestCase{
		
		/**varibles de classe**/
		Random gen = new Random();
		private MonExoStu monExoStu = new MonExoStu();
		private MonExoCorr monExoCorr = new MonExoCorr();
		int a ;
		int b ;
		public static String rep1;
		public static String rep2;

		
        /**
         * @pre 
         * @post 
         */
		public void testCorrectnessWhenAEqualsB(){
        }

		/**
         * @pre
         * @post 
         */
		public void testCorrectnessWhenAGreaterThanB(){
		}
     
        /**
         * @pre
         * @post
         */
		public void testCorrectnessWhenASmallerThanB(){
        }
	}

```

J'ai écrit le squelette d'un TestCase avec trois tests qui représentent *indépendamment* trois situations dans lesquelles la question de mon énoncé pourrait être posée.

| L'un des talents que cela développe d'écrire des tests est *d'imaginer* le comportement d'un bout de code informatique dans différentes situations données et de déterminer lesquelles ce ces situations sont les plus intéressantes à vérifer!|
|:-----------------------------------------------------------------------:|

J'identifie trois situations lorsque une méthode doit calculer le maximum de deux entiers bien déterminés:

- le premier est plus grand que le second
- le second est plus grand que le premier
- les deux entiers sont égaux

Il n'y a aucun entier en particulier qui dérroge à cet ensemble de situations.

Losqu'on écrit des tests il est normal d'avoir parfois de longs noms de méthodes car lorsque seules les signature de méthodes sont affichées à l'utilisateur il faut pouvoir donner un maximum d'informations sur ce que cette méthode a trouvé comme erreur. Mais dans une situation "normale" de programmation cela serait bien entendu un mauvais dessign.

Concernant les variables de classe, l'objet ``Random`` va m'aider aider à rendre les tests plus *animé*. Une utilité secondiare (très très secondaire) pourra aussi être de me faire découvrir des situations spécifiques à tester auquelles je n'avais pas pensé.

Les paramètres ``a`` et ``b`` à passer à la méthode à vérifier, les ``monExoStu`` ``monExoCorr`` classes   qui contiennent la réponse de l'étudiant et le corrigé et des variables qui contiendront les valeur renvoyées sont également mis en varibles de classe.

Pour la structure des autres classes de test, la section !!!!lien!!!!! explique bien comment les créer. Il s'agit en bref de la calsse qui exécute les tests, la classe qui continedra le code étudiant et la classe qui contiendra le code corrigé.

Ensuite il va me falloir mettre un contenu à mes méthodes. En simple, ce que je voudrais faire c'est ceci:

```java

    	public static class M3Q4Tests extends junit.framework.TestCase{
		
		/**varibles de classe**/
		Random gen = new Random();
		int a ;
		int b ;
		public static String rep1;
		public static String rep2;
        final int ITER = 3;
		private M3Q4Stu m3q4stu = new M3Q4Stu();
		private M3Q4Corr m3q4corr = new M3Q4Corr();
		
        /**
         * @pre gen est initilaisé
         * @post -
         */
		public void testCorrectnessWhenAEqualsB(){
        
            /**initialisation des valeurs de test**/
          	a = gen.nextInt();
            b = a;
      
			/**lancement d'une routine de test qui vérifie
			 * les réponses en sortie standard**/
			assertPrintsRightAnswer();
      }

		/**
         * @pre gen est initilaisé
         * @post -
         */
		public void testCorrectnessWhenAGreaterThanB(){
        
            /**initialisation des valeurs de test**/
	        a = gen.nextInt();
    	    while(a <= b){
        	 	    b = gen.nextInt();
            }

    	    /**lancement d'une routine de test qui vérifie
    	     * les réponses en sortie standard */
			assertPrintsRightAnswer();
		}

      
        /**
         * @pre gen est initilaisé
         * @post -
         */
		public void testCorrectnessWhenASmallerThanB(){
        
            /**initialisation des valeurs de test**/
            a = gen.nextInt();
   	        while(a >= b){
   	            	b = gen.nextInt();
            }
    	    /**lancement d'une routine de test qui vérifie
    	     * les réponses en sortie standard */
			assertPrintsRightAnswer();
      }
}

```
Je voudrais vérifier que le code de l'étudiant et le code du corrigé impriment bien la même réponse à l'écran en me servant des assertions de JUnit.

La méthode ``nextInt()`` est l'une des méthodes rendues disponibles par le générateur pour créer des valeurs alétoires. Je génère donc des valeurs aléatoires jusqu'à ce qu'elles respectent mes spécifications pour ``a`` et ``b``.

Mais ma classe test ne peut pas encore être exécutée car en vrai une méthode assertPrintsRightAnswer() n'existe pas. Toutefois, comme vous aurez pu le remarquer, en programmation tout ce dont on a besin et qui n'existe pas on le crée.

```java


```
