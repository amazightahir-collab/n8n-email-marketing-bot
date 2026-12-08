# Automatisation IA avec n8n : générateur d'emails marketing sur Telegram

> **En une phrase :** un bot Telegram qui génère un email marketing complet (3 objets, pré-header, corps HTML, P.S.) à partir d'un brief, le fait retoucher en langage naturel, puis l'exporte en HTML prêt à l'envoi.

## 1. Le problème
Rédiger un email marketing (objets à tester, accroche, bénéfices, appel à l'action) prend du temps. L'objectif : passer d'un brief de 5 lignes à un email prêt à envoyer en quelques minutes, sans quitter Telegram.

## 2. Comment ça marche
![Schéma du workflow n8n](images/workflow.png)

1. **Brief sur Telegram** : l'utilisateur envoie le produit, l'audience, le ton (1 à 5), l'objectif et le texte du bouton d'action.
2. **Parsing et validation** (JavaScript) : lecture du brief ligne par ligne et message d'erreur si un champ manque.
3. **Génération par un LLM** (Llama 3.3 70B via Groq) avec un **parser de sortie structurée** : le modèle doit renvoyer un JSON strict (`subject_lines`, `preheader`, `body`, `ps`).
4. **Aperçu et retouches** : le bot affiche l'email. L'utilisateur peut demander des modifications (« rends le P.S. plus court »), traitées par un second agent avec mémoire de conversation.
5. **Validation** : sur « CONFIRMER », le bot construit un email HTML responsive (template avec styles inline), l'envoie en pièce jointe sur Telegram et par Gmail.
6. **Gestion d'état** par conversation (static data n8n) : attente du brief, attente de confirmation, réinitialisation.

### Exemple de rendu
Email final produit par le template HTML du workflow, à partir d'un brief d'exemple (produit fictif).

<img src="images/exemple-email-mai-2026.png" alt="Exemple d'email HTML généré" width="520">

## 3. Ce que montre ce projet
- **Prompt engineering** : consignes système strictes, sortie JSON contrôlée, variantes d'objets A/B/C.
- **Automatisation** : orchestration de 24 nœuds n8n (déclencheur Telegram, agents IA, code JavaScript, Gmail).
- **Logique applicative** : machine à états, validation des entrées, nettoyage du HTML.

Le dépôt contient aussi `agent-simple.json`, un agent conversationnel minimal (chat + modèle via OpenRouter) qui m'a servi de première prise en main de n8n.

## 4. Utiliser les workflows
1. Dans n8n : *Workflows → Import from file* et choisir le fichier JSON.
2. Créer ses propres identifiants (Telegram, Groq, Gmail, OpenRouter) et les associer aux nœuds concernés.
3. Remplacer l'adresse `destinataire@exemple.com` du nœud Gmail.

> Aucune clé API ni donnée personnelle n'est incluse dans ce dépôt.

## 5. Structure du dépôt
```
├── email-marketing-bot.json   # workflow principal (bot Telegram)
├── agent-simple.json          # agent conversationnel minimal
├── images/                    # schéma du workflow, exemple d'email
└── README.md
```

---
Amazigh TAHIR · [Portfolio](https://amazightahir-collab.github.io) · [LinkedIn](https://www.linkedin.com/in/amazigh-tahir)
