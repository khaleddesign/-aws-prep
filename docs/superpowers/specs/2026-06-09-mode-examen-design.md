# Design — Mode Simulation Examen CLF-C02

**Date :** 2026-06-09
**Scope :** Ajout d'un mode examen simulé au site AWS CLF-C02 Prep (index.html)

---

## Objectif

Ajouter un mode entraînement qui reproduit fidèlement les conditions du vrai examen AWS Cloud Practitioner (CLF-C02) pour que l'utilisateur puisse s'évaluer objectivement et habituer à la pression du temps réel.

---

## 1. Entrée dans le mode examen

- Nouveau bouton `🎓 Examen` dans la barre de navigation header (après `📖 Révision`)
- Cliquer lance directement l'examen (pas d'écran de configuration intermédiaire)

---

## 2. Structure de l'examen

### Sélection des questions
65 questions tirées aléatoirement, réparties par domaine officiel CLF-C02 :

| Domaine | % Examen | Nb questions | Catégories sources |
|---|---|---|---|
| Cloud Concepts | 24% | 16 | Global Infrastructure, Well-Architected, Autres Services |
| Security & Compliance | 30% | 19 | Security, IAM |
| Cloud Technology & Services | 34% | 22 | EC2, S3, VPC, Lambda, RDS, Containers, CloudFront, SQS/SNS, Route53, Monitoring, Migration |
| Billing & Support | 12% | 8 | Billing |

Si un domaine n'a pas assez de questions disponibles, toutes les questions disponibles sont prises (pas d'erreur).

### Chrono
- Durée : **90 minutes**
- Affiché en haut de l'écran en format `MM:SS`
- Passe au rouge quand il reste moins de 10 minutes
- À 0:00 : soumission automatique avec les réponses déjà données
- Sauvegardé en `localStorage` (clé `aws_exam_inprogress_v1`) pour survivre à un refresh : index question courante, réponses données, questions marquées, temps restant

### Comportement pendant l'examen
- **Pas de feedback immédiat** après une réponse (pas de vert/rouge)
- Navigation libre : boutons Précédent / Suivant
- **Marquage de question** : bouton `🔖 Marquer` pour revenir plus tard
- Indicateur de progression : `Q X / 65` + pastilles de statut (répondue / marquée / non répondue)
- Bouton `✅ Terminer l'examen` accessible à tout moment

---

## 3. Écran de résultats

### Score principal
- Score calculé sur **1000 points** : `score = round((nb_correctes / 65) × 1000)`
- Grand cercle central avec le score numérique
- Verdict : **PASS ✅** si score ≥ 700, **FAIL ❌** si score < 700
- Couleur verte (pass) ou rouge (fail)

### Score par domaine
- 4 barres de progression, une par domaine officiel
- Format : `Domaine — X% (Y/Z questions correctes)`
- Permet d'identifier les domaines faibles

### Stats rapides
- Temps utilisé
- Nombre de questions répondues / sautées
- Nombre de bonnes réponses / mauvaises

### Actions post-examen
- `📖 Revoir les erreurs` : affiche les questions ratées avec explications (réutilise le composant Review existant)
- `🔄 Nouvel examen` : lance un examen avec 65 nouvelles questions aléatoires

---

## 4. Intégration avec l'historique existant

- Chaque session d'examen est sauvegardée dans `localStorage` (clé `aws_exam_history_v1`)
- Les sessions d'examen sont distinguées par un badge `🎓 EXAM` dans la vue Historique
- Les données stockées incluent : date, score/1000, pass/fail, score par domaine, détail question par question

---

## 5. Contraintes techniques

- Tout dans `index.html` — pas de fichiers externes, pas de dépendances
- Compatible avec les questions personnalisées ajoutées via le modal existant
- Les questions personnalisées sont assignées au domaine "Cloud Technology & Services" par défaut (catégorie Autres Services)
- Pas de modification de la structure localStorage existante — ajout uniquement

---

## Ce qui n'est PAS dans ce scope

- Répétition espacée (possible future évolution)
- Augmentation du nombre de questions
- Mode cours / mémos
