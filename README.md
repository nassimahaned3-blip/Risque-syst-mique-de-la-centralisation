La Base Centrale, Point de Défaillance Systémique
Risque systémique de la centralisation des données de sécurité industrielle : de la matrice de défaillance E(t) au facteur de multiplication M.

Auteure
Nassima Haned
Ingénieure en Planification et Statistique
Algérie

Présentation
Cet ouvrage propose une formalisation mathématique du risque systémique induit par la centralisation des données de sécurité industrielle dans une base de données unique (BDC).

À partir d'une matrice de défaillance matériel E(t) construite par inférence bayésienne sur un réseau BPCS de 13 nœuds et 195 tables de probabilités conditionnelles (CPT), l'ouvrage :

étend la matrice E(t) locale à un parc de N installations interconnectées ;
formalise la base centrale comme un point de défaillance unique et comme une carte de vulnérabilité pour un attaquant ;
quantifie le facteur de multiplication du risque M = R_attaque / R_référence par simulation Monte Carlo ;
propose des contre-mesures (segmentation, chiffrement homomorphe, redondance physique) ;
intègre ces résultats dans le cadre normatif IEC 62443, NIST SP 800-82 et la directive NIS2 ;
introduit la défense dynamique (Moving Target Defense) et la matrice vivante comme extensions du cadre.
Structure de l'ouvrage
Chapitre	Titre	Contenu
0	Ce que le Tome I a construit	Rappel des fondements pour rendre le Tome II autonome
1	Du réseau bayésien BPCS à la matrice E(t)	Formalisation de E(t) comme sortie du réseau bayésien
2	De E(t) locale au parc de N installations	Extension à N sites, matrice de dépendance Δ, couplage β
3	Détection par cohérence physique	Tests chi², cohérence multi-capteurs, CUSUM, EWMA
4	La BDC comme carte de vulnérabilité	Limites de la détection, attaques furtives, indétectabilité
5	Attaque ciblée et information mutuelle	I(BDC ; V(t)), stratégies G1/G2/G3, gain η
6	Défense et décentralisation	Segmentation, chiffrement homomorphe, redondance
7	Gouvernance et normes	IEC 62443, NIST SP 800-82, NIS2, fiches de synthèse
8	Conclusion, limites et perspectives	Synthèse, hypothèses, voies futures
9	Vision future : du modèle au standard	Calibration, extension, intégration, standardisation
10	Détection et défense dynamique	Barrière A_dyn, chiffrement dérivé de la physique, MTD
Annexe A : Script Python de calcul du multiplicateur de risque M
Annexe B : Bibliographie structurée par thème

Lire le livre en ligne
Version web (GitHub Pages) :
https://nassimahaned3-blip.github.io/Risque-syst-mique-de-la-centralisation/

Le livre est un document HTML autonome. Il s'affiche dans n'importe quel navigateur moderne (Chrome, Firefox, Safari, Edge) sans installation préalable.

Cas d'étude
L'ensemble de l'ouvrage s'appuie sur un cas d'étude unique et traçable :

Réservoir atmosphérique vertical R-101 de 30 m³ stockant de l'essence automobile
Pompe centrifuge P-101
Vannes V-101 / V-102, ligne DN 50
Bac de rétention de 35 m³
Réseau BPCS avec capteurs LT-101, PT-101, TT-101, FT-101
Chaque chapitre comporte une section de validation confrontant la prédiction du modèle à des données réalistes.

Méthodes utilisées
Réseaux bayésiens et inférence exacte par élimination de variables
Simulation Monte Carlo (500 à 10 000 tirages)
Tests statistiques séquentiels (CUSUM, EWMA)
Théorie de l'information (information mutuelle, entropie)
Chiffrement homomorphe (conceptuel)
Analyse normative (IEC 62443, NIST SP 800-82, NIS2)
Reproductibilité
Les scripts Python utilisés dans cet ouvrage sont disponibles dans le dépôt. Les paramètres, graines aléatoires et jeux de données sont documentés pour permettre la réplication des résultats.

Licence
Ce document est mis à disposition sous licence Creative Commons BY-NC-ND 4.0.

BY (Paternité) : vous devez créditer l'auteure, Nassima Haned.
NC (Non Commercial) : vous ne pouvez pas utiliser cet ouvrage à des fins commerciales.
ND (No Derivatives) : vous ne pouvez pas modifier, transformer ou adapter cet ouvrage.
Pour toute utilisation hors de ces conditions, contactez l'auteure.

Avertissement
Ce document est un ouvrage de recherche et de réflexion méthodologique. Il ne constitue en aucun cas une norme, une réglementation, une procédure opérationnelle ou un mode d'emploi destiné à être appliqué directement sur une installation industrielle sans expertise préalable.

L'application des méthodes, modèles, formules et codes informatiques décrits relève de la seule responsabilité du professionnel qualifié qui les utilise.

Citation
Si vous utilisez ce travail dans un contexte académique ou professionnel, veuillez citer :

Haned, N. (2026). La Base Centrale, Point de Défaillance Systémique : risque systémique de la centralisation des données de sécurité industrielle. Ouvrage de recherche méthodologique.

Contact
Pour questions, suggestions ou collaborations :
via GitHub Issues sur ce dépôt.

Ce livre a été structuré et formalisé avec l'assistance éditoriale de Namazu (Sakana AI). La responsabilité scientifique et technique du contenu incombe entièrement à l'auteure.
