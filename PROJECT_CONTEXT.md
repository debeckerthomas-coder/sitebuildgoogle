# 📖 PROJECT CONTEXT & AI INSTRUCTIONS : "BG3 HONOR COMPANION"

## 🎯 LA VISION DU PROJET
Ce projet n'est pas un simple wiki ou un blog basique. C'est une **Web-App de Theorycrafting et un Compagnon de Route interactif** dédié exclusivement au Mode Honneur de Baldur's Gate 3. 
Le niveau de qualité, de profondeur tactique et de finition visuelle doit égaler les guides officiels imprimés de type **Piggyback** ou **BradyGames**. 

## 🚨 RÈGLES D'OR POUR L'IA (DIRECTIVES STRICTES)
1. **ZÉRO HALLUCINATION & ZÉRO RÉSUMÉ :** Tu dois adopter une exhaustivité maladive. Explique la rotation exacte, les mathématiques derrière les dégâts, et la localisation précise de chaque objet.
2. **100% FRANÇAIS :** L'interface, les variables affichées à l'écran, et le contenu rédactionnel DOIVENT être en français, en utilisant la nomenclature officielle du jeu (ex: "Châtiment Divin", "Avantage", "Classe d'Armure"). Aucun "Lorem Ipsum", aucun placeholder en anglais.
3. **ARCHITECTURE AVANT TOUT :** Sépare toujours la donnée (fichiers `.ts` / `.json`), la logique (Hooks/Zustand), et la vue (Composants React/MDX).

## 🛠️ LA STACK TECHNIQUE
- **Framework :** Next.js (App Router) optimisé pour le Server-Side Rendering (déploiement cible : Firebase App Hosting ou Vercel).
- **Langage :** TypeScript (Mode Strict absolu).
- **Styling :** Tailwind CSS + Framer Motion (pour des animations fluides).
- **State Management :** `zustand` (couplé au `localStorage` pour persister la run du joueur).
- **Contenu Riche :** MDX (Next-MDX-Remote ou équivalent) pour injecter des composants React interactifs directement dans les textes stratégiques.

## 🎨 DESIGN SYSTEM (DARK FANTASY PREMIUM)
- **Couleurs de base :** Mode sombre natif. Fond principal `#111520`. Textes en blanc cassé.
- **Accents :** Doré (`#d4af37`) pour l'élégance, Rouge Sang (`#8b0000`) pour les alertes mortelles.
- **Raretés (Codes Larian) :** Vert (Inhabituel), Bleu (Rare), Magenta (Très Rare), Or (Légendaire).
- **Typographie :** Police Serif élégante pour les titres (ex: Cinzel, Lora), Sans-Serif lisible pour les statistiques (ex: Inter). L'espacement (`line-height` et `margins`) doit être généreux pour faire respirer la lecture.

## 🧩 LES COMPOSANTS UI OBLIGATOIRES (À utiliser massivement dans le MDX)
1. `<CodexTooltip id="item_id" text="Nom à afficher">` : Infobulle style Wowhead. Au survol, affiche la carte de stat de l'objet/sort (Rareté, Dégâts, Effet). *Doit utiliser Floating UI pour ne jamais sortir de l'écran.*
2. `<RunTracker stepId="step_1" label="Action à faire">` : Une case à cocher interactive reliée à Zustand. Permet au joueur de valider sa progression (ex: "Acheter Bénédiction de Boney").
3. `<EmergencyMatrix title="Alerte Boss">` : Encart visuel agressif (bordures rouges/pulsations) pour avertir des Actions Légendaires ou mécaniques de wipe (ex: Immunité Rétributive du Cerveau).
4. `<FailsafeCard missing="Objet raté" fallback="Plan B">` : Encart stratégique donnant une alternative si le joueur a tué un PNJ clé par erreur.
5. `<CombatLogSimulator>` : Accordéon démontrant mathématiquement les dégâts d'une attaque (ex: "Base 1d8 + 5 Force + 4d8 Smite").

## 🗄️ LA BASE DE DONNÉES EXIGÉE (`/data`)
L'application repose sur des données structurées et typées :
- `database.ts` : Dictionnaire des objets, armes, sorts et dons (pour alimenter les Tooltips).
- `builds.ts` : Compendium exact des **9 Builds Tier S** du Mode Honneur (Lockadin, Moine TB, Barde Contrôleur, Throwzerker, Clerc Orbes, Nuke Tempête, Bardadin, Sorcadin, Gloom Assassin). Avec répartition exacte des 27 points de stats, dons, et "Best in Slot" par acte.
- `playthrough.ts` / fichiers MDX : Le guide pas-à-pas découpé en Acte 1 (Route Pacifique), Acte 2 (Survie et Myrkul), Acte 3 (Endgame et Netherbrain).

## ⚙️ OUTILS MÉTA À DÉVELOPPER
- **Initiative Tracker :** Calculateur d'ordre de tour basé sur le **1d4** spécifique à BG3 (pas de 1d20).
- **Honor Dice Simulator :** Widget calculant les pourcentages exacts de réussite d'un jet (DD vs Modificateurs), gérant l'Avantage et les Échecs/Réussites critiques (1 et 20 naturels).

---
**Note finale à l'IA :** Lorsque le développeur te demandera de générer un fichier MDX (ex: `lockadin.mdx`), tu devras utiliser toute ta connaissance de BG3 pour écrire un texte dense, expert, et intégrer un maximum de nos composants UI personnalisés pour rendre la lecture interactive. Ne sois jamais superficiel.