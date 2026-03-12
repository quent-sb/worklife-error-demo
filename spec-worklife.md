SPEC — Messages d'erreur contextualisés après refus paiement TR

## Contexte produit
Worklife est une plateforme d'avantages salariés dont le cœur est une carte 
de paiement unique. Le titre-restaurant (TR) est l'avantage le plus utilisé 
au quotidien. Les refus de paiement en caisse sont le point de friction #1 
identifié sur l'app salarié.

## Problème utilisateur
Quand un paiement TR est refusé, l'app affiche aujourd'hui un message 
générique ("Paiement refusé") qui ne donne aucune information exploitable 
au salarié. Il ne comprend pas pourquoi, ne sait pas quoi faire, et 
l'expérience est vécue comme humiliante (refus en caisse devant d'autres 
personnes).

## Data disco (insights fictifs représentatifs)
- 23% des contacts support sont liés à un refus de paiement incompris
- Top 5 codes de refus TR remontés par l'API de paiement :
  * ERR_NOT_WORKING_DAY → jour non ouvré (week-end, férié)
  * ERR_MERCHANT_NOT_ELIGIBLE → commerçant non agréé TR
  * ERR_DAILY_LIMIT_REACHED → plafond journalier 25€ atteint
  * ERR_INSUFFICIENT_BALANCE → solde TR insuffisant
  * ERR_CARD_NOT_ACTIVATED → carte non activée par le salarié
- NPS salarié : -12 sur les utilisateurs ayant subi un refus non expliqué
- 67% des utilisateurs ne rouvrent pas l'app dans les 7 jours suivant 
  un refus incompris

## Solution
Afficher un message d'erreur contextualisé selon le code de refus reçu,
avec : 
1. Une explication claire en langage non-technique
2. Une action concrète immédiate
3. Un lien vers la FAQ si besoin

## Messages par code d'erreur

| Code | Titre | Explication | Action |
|------|-------|-------------|--------|
| ERR_NOT_WORKING_DAY | Jour non ouvré | Ton titre-restaurant n'est utilisable que les jours travaillés. Aujourd'hui est un jour férié ou un week-end. | Utilise ta carte bancaire classique aujourd'hui |
| ERR_MERCHANT_NOT_ELIGIBLE | Commerçant non agréé | Ce commerçant n'accepte pas les titres-restaurant. | Trouve un restaurant agréé TR à proximité |
| ERR_DAILY_LIMIT_REACHED | Plafond journalier atteint | Tu as atteint le plafond de 25€/jour autorisé par la loi pour les titres-restaurant. | Règle le reste avec ta carte bancaire |
| ERR_INSUFFICIENT_BALANCE | Solde insuffisant | Ton solde TR est insuffisant pour ce paiement (solde : X€). | Règle la différence avec ta carte bancaire |
| ERR_CARD_NOT_ACTIVATED | Carte non activée | Ta carte Worklife n'a pas encore été activée. | Activer ma carte → [lien] |

## Design system Worklife — couleurs réelles

Fond page : #EDE9DF (beige chaud)  
Fond carte claire : #A8D5C2 (vert menthe)  
Fond carte foncée : #1C4A3E (vert profond)  
Accent/CTA primaire : #1C4A3E (vert profond)  
Texte principal : #1A1A1A  
Texte secondaire : #888888  
Erreur : #E85D2F (orange-rouge, couleur native app)  
Blanc : #FFFFFF  

Typographie :
- Font : Inter (Google Fonts CDN)
- Titres : font-weight 700, letter-spacing -0.03em
- Corps : font-weight 400, line-height 1.6

Style UI :
- Border-radius cards : 24px
- Border-radius boutons : 12px
- Ombres : box-shadow 0 8px 32px rgba(28,74,62,0.12)
- Beaucoup d'espace, aéré, minimaliste

iPhone frame :
- Fond extérieur : #EDE9DF
- Fond app intérieur : #FFFFFF
- Header app : #1C4A3E avec texte blanc
- Bouton primaire : #1C4A3E fond, #FFFFFF texte
- Couleur d'erreur : #E85D2F

## Critères d'acceptance
- [ ] 5 codes d'erreur couverts avec message spécifique
- [ ] Message affiché en moins de 500ms après le refus
- [ ] Bouton d'action primaire sur chaque message
- [ ] Lien "En savoir plus" vers FAQ
- [ ] Design cohérent avec le système de couleurs Worklife
- [ ] Accessible (contraste AA minimum)

## Hors scope
- Modification de la logique d'autorisation paiement
- Ajout de nouveaux codes d'erreur non listés
- Refonte de l'écran de paiement existant

---

## Étape 2 — Le prompt Cursor Agent

Une fois le fichier créé, ouvre Cursor en mode Agent et colle ce prompt :

En te basant sur SPEC.md, crée un prototype Vue.js (single file index.html) 
qui simule le parcours suivant sur mobile iPhone :

1. Écran de départ : carte Worklife prête, montant "12,50€ - Monoprix" affiché
2. Bouton "Approcher pour payer" → animation NFC / loader 2 secondes
3. Apparition du message d'erreur selon le code sélectionné

Contraintes techniques :
- Vue.js 3 via CDN (pas de build step, un seul fichier HTML)
- Pas de Nuxt (trop lourd pour un prototype statique)
- SCSS simulé via style scoped dans le fichier
- Tailwind CDN pour les utilitaires de layout
- Couleurs Worklife : primaire #6C47FF (violet), fond #F5F5F7, erreur #FF3B30

Structure du prototype :
- iPhone frame (375px, coins arrondis, notch simulé)
- Sélecteur des 5 codes d'erreur en haut pour la démo
- Animation NFC : onde circulaire expanding + loader 2 secondes
- Message d'erreur : icône ⚠️, titre, explication, bouton action primaire, 
  lien FAQ secondaire
- 100% statique, aucune API appelée
- Déployable sur Vercel sans configuration
