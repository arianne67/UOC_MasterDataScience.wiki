L'objectiu d'aquesta pràctica ([veure enunciat](https://github.com/arianne67/UOC_MasterDataScience/blob/master/Tipologia%20i%20cicle%20de%20vida%20de%20les%20dades/PRA1%20-%20WebScraping%20-%20News%20headlines/Enunciat.pdf)) és cobrir les fases de captura i emmagatzematge del cicle de vida de les dades.
A tal efecte, s'ha pensat en el següent cas:

1. Recollir mitjançant tècniques de _**Web Scraping**_ les notícies de portada de diversos diaris generalistes amb una certa rellevància (descartem regionals o monotemàtics).
   - S'utilitza un fitxer base [DIARIS.CSV](https://github.com/arianne67/UOC_MasterDataScience/blob/master/Tipologia%20i%20cicle%20de%20vida%20de%20les%20dades/PRA1%20-%20WebScraping%20-%20News%20headlines/datasets/diaris.csv) que conté la llista de diaris a tractar i les seves dades bàsiques por poder fer el _Web Scraping_.
   - Fonts de la pràctica: 
     - [WebScraping_News.py](https://github.com/arianne67/UOC_MasterDataScience/blob/master/Tipologia%20i%20cicle%20de%20vida%20de%20les%20dades/PRA1%20-%20WebScraping%20-%20News%20headlines/WebScraping_News.py): programa principal.
     - [/classes/WebScraping_class.py](https://github.com/arianne67/UOC_MasterDataScience/blob/master/Tipologia%20i%20cicle%20de%20vida%20de%20les%20dades/PRA1%20-%20WebScraping%20-%20News%20headlines/classes/WebScraping_class.py): classe que conté els mètodes necessaris per realitzar _Web Scraping_.
   - [[Recursos utilitzats](https://github.com/arianne67/UOC_MasterDataScience/blob/master/Tipologia%20i%20cicle%20de%20vida%20de%20les%20dades/PRA1%20-%20WebScraping%20-%20News%20headlines/recursos.MD)]

2. Les dades es guardaran en un sol arxiu (**dataset**) en format CSV.
   - Per cada execució de l'aplicació es genera un nou fitxer anomenat NEWS_YYYYMMDD_HHMMSS.CSV ([veure carpeta](https://github.com/arianne67/UOC_MasterDataScience/tree/master/Tipologia%20i%20cicle%20de%20vida%20de%20les%20dades/PRA1%20-%20WebScraping%20-%20News%20headlines/datasets)).
   - [Aquí](https://github.com/arianne67/UOC_MasterDataScience/blob/master/Tipologia%20i%20cicle%20de%20vida%20de%20les%20dades/PRA1%20-%20WebScraping%20-%20News%20headlines/datasets/NEWS_layout.MD) podem veure l'estructura del nostre _dataset_.
   - La [llicència](https://github.com/arianne67/UOC_MasterDataScience/blob/master/Tipologia%20i%20cicle%20de%20vida%20de%20les%20dades/PRA1%20-%20WebScraping%20-%20News%20headlines/datasets/LICENSE.MD) que s'ha aplicat al _dataset_ és [[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)]: ens hem decidit per la llicència _non-software_ que no permet un ús comercial ja que en volem preservar el seu ús en un context acadèmic. Tanmateix, volem que qualsevol treball derivat sigui llicenciat de la mateixa forma.

3. Emprar tècniques de _Business Analytics_ per tal d'elaborar un estudi que permeti:
   - Fer un _Sentiment Analysis_ per establir el context positiu/negatiu de la notícia, així com el seu grau de subjectivitat.
   - Trobar notícies comunes entre publicacions amb un nivell raonable de similitud mitjançant anàlisi de texts, per tal de veure el nivell de rellevància de les notícies entre els diferent medis.
   - A continuació es compararan les diferents publicacions per obtenir un rànquing de "neutralitat" en quant al tractament de les notícies. Aquí podem veure uns dels possibles anàlisis que es podrien realitzar (basat en les dades del fitxer NEWS_20171112_194134.csv).

![Anàlisi 12/11/17](https://github.com/arianne67/UOC_MasterDataScience/blob/master/Tipologia%20i%20cicle%20de%20vida%20de%20les%20dades/PRA1%20-%20WebScraping%20-%20News%20headlines/datasets/analysis_20191112.PNG)

5. En fases posteriors, es podrien utilitzar dades de població, enquestes del CIS, etc. que permetin classificar les publicacions anteriorment esmentades segons una certa tendència política, intentar segmentar els lectors, etc.

Creiem que el resultat que aportaria aquesta pràctica seria molt interessant per **mesurar la neutralitat dels mitjans de comunicació escrits**.
