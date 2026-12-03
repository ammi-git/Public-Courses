# Mini-projet M2 I2A — Enquêter sur les médias avec un agent IA

**Université Paris 8 · Cours d’IA agentique**

Choisissez un des onze sujets ci-dessous. Votre objectif est de construire un agent capable de mener une enquête sur le corpus choisi, de répondre à une question de suivi et de permettre à son utilisateur de vérifier sa conclusion.

## Sujets et données

| Sujet | Ce que votre prototype doit permettre de faire | Source |
|---|---|---|
| 1. Un événement, trois rédactions | Comparer les trois articles consacrés à un événement. Identifier les faits communs, un élément propre à une rédaction et les personnes citées. Rattacher chaque observation au média et au passage correspondant. | [BASIL · articles et annotations, anglais](https://github.com/launchnlp/BASIL) |
| 2. Vérifier un chiffre sur les JT | Comparer la place d’un thème sur deux chaînes et une période. Par exemple, comparer la santé sur TF1 et France 2 en mars 2020. Calculer la part en nombre de sujets et en durée, afficher les dénominateurs et expliquer un éventuel changement de classement. | [INA · données quotidiennes des JT de cinq chaînes, français](https://www.data.gouv.fr/datasets/classement-thematique-des-sujets-de-journaux-televises-janvier-2000-decembre-2020) |
| 3. À qui appartiennent les médias français ? | Rechercher si deux médias ont un actionnaire commun. Afficher les chaînes de détention, les intermédiaires et la version des données. Distinguer une relation documentée d’une absence de lien dans le corpus. | [Le Monde diplomatique · tables de propriété, français](https://github.com/mdiplo/Medias_francais) |
| 4. Vérifier une affirmation médiatique | Décomposer une affirmation en questions, retrouver les éléments de preuve et présenter une conclusion sourcée. Signaler les contradictions et les cas où les preuves disponibles ne permettent pas de trancher. | [AVeriTeC · affirmations et collections de preuves, anglais](https://fever.ai/dataset/averitec.html) |
| 5. Que cache un titre accrocheur ? | Retrouver dans l’article l’information promise par une accroche. Citer le ou les passages qui donnent la réponse et proposer un titre informatif fidèle à l’article. | [Webis Clickbait Spoiling Corpus · archive annotée, anglais](https://zenodo.org/records/8136637) |
| 6. Qu’est-ce qui rend une information crédible aux yeux du public ? | Interroger l’enquête pour comparer les jugements selon la source affichée, le nombre de réactions ou la mention d’une vérification. Pour chaque comparaison, préciser la variable, l’effectif, l’écart observé et les limites de l’interprétation. | [Arcom · bases anonymisées et dictionnaires des variables, français](https://www.data.gouv.fr/datasets/les-francais-et-les-fausses-informations) |
| 11. Analyser les discours politiques sur les réseaux sociaux | Interroger un corpus de transcriptions de vidéos pour repérer les thèmes abordés, les arguments employés, les acteurs mentionnés ou l’évolution d’un discours. Comparer plusieurs créateurs, vidéos ou périodes et étayer les réponses par des extraits horodatés, en distinguant les propos observés de leur interprétation. | Corpus au choix, constitué à partir de transcriptions de vidéos publiées sur YouTube, TikTok, Instagram ou d’autres plateformes. Une base existante peut être utilisée, mais aucune source particulière n’est imposée. |

## Exigences communes

- **Corpus.** Vous pouvez travailler sur un sous-ensemble. Indiquez sa provenance, son périmètre et sa date ou sa version. Réservez les réponses et annotations de référence à l’évaluation.
- **Boucle ReAct avec LangGraph.** L’agent choisit sa prochaine action à partir de la question et des résultats déjà obtenus. Prévoyez une condition d’arrêt et montrez un cas où une première recherche appelle une vérification supplémentaire.
- **Outils et MCP.** Exposez via un serveur MCP les opérations utiles à votre sujet, par exemple lire le contexte d’une citation, calculer une proportion ou suivre un lien de propriété. Rendez les appels et leurs résultats visibles pendant la démo.
- **RAG et mémoire.** Appuyez la réponse sur des passages du corpus ou de sa documentation. Pour les données chiffrées, faites effectuer le calcul par un outil. Une question de suivi doit pouvoir reprendre le même événement, les mêmes médias ou la même période.
- **Relecture humaine.** Avant de finaliser la réponse, affichez les extraits, références ou calculs qui permettent à l’utilisateur de la valider ou de demander une correction.
- **Évaluation.** Sur quelques questions réservées au test, comparez l’agent à un LLM interrogé en un seul appel, avec les mêmes données disponibles. Examinez l’exactitude, les justificatifs et le nombre d’appels au modèle. Incluez une question à laquelle le corpus ne permet pas de répondre.

## Livrable final — Démonstration et dossier du projet

Le dossier est à déposer sur Moodle au plus tard le **14 janvier 2027**. Il comprend un **fichier PDF unique** dont la première page présente, sur une page, le résumé du projet et le lien vers le dépôt Git public contenant l’ensemble du code. Les pages suivantes regroupent les documents relatifs au projet.

La démonstration du prototype dure **10 minutes**. Vous pouvez utiliser un notebook, un terminal ou une interface graphique.

1. **Présentez le sujet et le corpus (1 min).** Formulez la question à laquelle votre utilisateur cherche à répondre.
2. **Menez une enquête en direct (5 min).** Lancez une première question, montrez comment l’agent choisit ses outils et posez une question de suivi. Ouvrez une source ou détaillez un calcul, puis montrez l’étape de validation humaine.
3. **Montrez une limite (2 min).** Exécutez un cas ambigu ou insuffisamment documenté. Expliquez ce que l’agent peut établir avec les données disponibles.
4. **Présentez la comparaison (2 min).** Appuyez-vous sur vos résultats de test pour expliquer quand la boucle agentique améliore la réponse et combien d’appels supplémentaires elle demande.
