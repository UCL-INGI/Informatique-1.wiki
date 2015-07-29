#Suvez le guide!

J'ai participé au cours LFSAB1401 et j'ai trouvé stimulante la réalisation des exercices en lignes sur le site du cours ou enore durant mon apprentissage personnel je suis tombé sur des colles que je trouverais intéressant de transformer en exercices pour la postérité.

Cela peut être réalisé en suivant quelques étapes simples.

##Je rédige un énoncé

*"Ecrivez la signature et le corps d’une methode baptisée afficheMax qui prendre deux nombres entiers comme arguments et affiche le plus grand de ces nombres. La spécification de cette méthode est :*

```java
   /**
    ∗ @pre -
    ∗ @post affiche le maximum entre les nombres entiers a et b
    *
    ∗ / "
```

##J'écris la réponse à la question

L'ideal serait que je connaisse tout de même déja moi même la réponse à la question que je souhaite poser :)

Je me sert de blueJ pour écrire le code java qui correspond à la réponse correcte.

##J'écris les calsses de tests qui vont permettre de vérifier les résultats.

A force d'écrire des tests des programmeurs en sont venus à la conclusion qu'il serait très utile de créer un outil spécifique pour cela.

L'emploi du framework JUnit à été vue en fin de quadrimestre. Il est possible pour moi d'écrire mes tests sans mais m'en servir me facilitera énormément la tâche au final.

La première classe que j'écrit ressemble dans un premie temps à ceci :

```java

	public static class MonExoTests extends junit.framework.TestCase{
		
		/**varibles de classe**/
		Random gen = new Random();
		private MonExoStu MonExostu = new MonExoStu();
		private MonExoCorr MonExocorr = new MonExoCorr();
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

J'ai écrit un TestCase avec trois tests qui représentent *indépendamment* trois situations dans lesquelles la question de mon énoncé pourrait être posée.

|                                                                  |
|:----------------------------------------------------------------:|
| L'un des talents que cela développe d'écrire des tests est       |
| *d'imaginer* le comportement d'un bout de code informatique dans |
| différentes situations données et de déterminer lesquelles ce ces|
| situations sont les plus intéressantes à vérifer!                |

