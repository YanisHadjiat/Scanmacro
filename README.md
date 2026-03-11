# 🍎 Scan Macro - Nutrition IA Haute Précision

<p align="center">
  <img src="https://img.shields.io/badge/Status-Closed%20Beta-orange" alt="Status">
  <img src="https://img.shields.io/badge/Kotlin-1.9+-blue.svg" alt="Kotlin">
  <img src="https://img.shields.io/badge/Jetpack-Compose-green.svg" alt="Compose">
  <img src="https://img.shields.io/badge/Architecture-MVVM%20%7C%20Clean-lightgrey" alt="Architecture">
</p>

**Scan Macro** simplifie le suivi nutritionnel en supprimant la corvée de la saisie manuelle. Grâce à la puissance de l'IA (Vision & NLP), l'application permet de suivre ses apports caloriques, ses macros et 21 micronutriments essentiels en une fraction de seconde, à partir d'une simple photo ou d'un texte.

---

## 🚀 État du Projet : Phase de Test Fermé (Closed Testing)
L'application est actuellement en phase de test fermé sur le Google Play Store. Je peaufine l'expérience utilisateur et la précision des modèles d'IA avant un déploiement public. 
> 💡 **Note aux recruteurs :** L'accès public est pour l'instant restreint, mais je serais ravi de vous faire une démonstration en direct de l'application lors d'un entretien !

---

## 📱 Visite Guidée de l'Application

Afin de rendre le suivi nutritionnel le moins contraignant possible, l'interface a été pensée pour être minimaliste, rapide et centrée sur l'action. Voici un aperçu du parcours utilisateur :

<table>
  <tr>
    <td align="center"><b>1. Un tableau de bord intuitif</b></td>
    <td align="center"><b>2. Une analyse instantanée</b></td>
    <td align="center"><b>3. Un coaching personnalisé</b></td>
  </tr>
  <tr>
    <td><img width="398" height="841" alt="image" src="https://github.com/user-attachments/assets/b119acb1-fac5-49f7-a0a0-2bec7976bcfd" />
</td>
    <td><img width="389" height="834" alt="image" src="https://github.com/user-attachments/assets/91a86a59-3863-496f-a28f-bbe2f9a1397a" />
</td>
    <td><img width="386" height="725" alt="image" src="https://github.com/user-attachments/assets/5ce8e881-98ae-49c3-9f22-ac0c79bf3a3b" />
></td>
  </tr>
  <tr>
    <td>Dès l'ouverture, l'utilisateur a une vue claire sur son objectif journalier, ses calories consommées et l'accès direct au scanner ou au Chef IA.</td>
    <td>Il suffit de prendre son assiette en photo. L'IA identifie le plat, estime les portions, calcule les calories et attribue un Score Nutri-Santé.</td>
    <td>L'assistant IA (ici Léa) prend en compte le contexte des repas précédents pour proposer des alternatives et équilibrer la journée.</td>
  </tr>
</table>

---

## ✨ Fonctionnalités Clés

* 📸 **Analyse Vision Laser :** Identification des aliments et calcul des portions par simple photo.
* 🗣️ **Coaching IA Personnalisé :** Interactions dynamiques avec différents coachs virtuels (Marcus, Aris, Léa).
* 👨‍🍳 **SnapCook (Chef IA) :** Génération de recettes sur-mesure basées sur les restes du frigo.
* 🔬 **Suivi Micro-nutritionnel :** Analyse détaillée de 21 nutriments essentiels (vitamines, minéraux, oméga-3...).
* 🏆 **Gamification :** Système de badges, streaks (séries) et récompenses pour maintenir la motivation intacte.

---

## 🏗️ Architecture & Conception Technique

L'application a été développée en natif avec Kotlin, en respectant les standards de développement Android modernes pour assurer scalabilité et maintenabilité :
* **Clean Architecture :** Séparation stricte des couches (Data, Domain, UI).
* **MVVM (Model-View-ViewModel) :** Gestion réactive de l'état de l'interface utilisateur.
* **UDF (Unidirectional Data Flow) :** Utilisation de `StateFlow` et `SharedFlow` pour une gestion prévisible des données.
* **Injection de Dépendances :** Implémentation complète avec Dagger Hilt.

---

## 🛠️ Stack Technique & APIs

### ⚙️ Backend & Infrastructure
* **Firebase :** Authentification, base de données NoSQL temps réel (Firestore) et stockage des logs.
* **Cloudflare Workers :** Architecture Serverless pour sécuriser les appels API et optimiser les requêtes.
* **RevenueCat :** Gestion robuste des abonnements et des achats in-app (Paliers Free, Silver, Gold).
* **GitHub Actions :** Pipeline CI/CD pour l'analyse de code.

### 🧠 Intelligence Artificielle & Données
* **Mistral AI / OpenRouter :** Modèles de pointe pour la reconnaissance d'image (Vision) et le traitement du langage naturel (NLP).
* **Prompt Engineering :** Système avancé de levée d'ambiguïté développé spécifiquement pour garantir la fiabilité des données nutritionnelles renvoyées par l'IA.
* **OpenFoodFacts API :** Récupération des données mondiales via scan de codes-barres traditionnels.
* **Retrofit & OkHttp :** Client HTTP performant avec gestion des timeouts.
* **Coil :** Chargement asynchrone et mise en cache des images.

---

## 🛡️ Confidentialité & Sécurité
Les données de santé sont sensibles. Scan Macro utilise Firebase pour le stockage sécurisé et s'engage à ne partager aucune donnée personnelle avec des tiers sans consentement explicite.

---
*Projet développé par [Yanis Hadjiat](https://github.com/YanisHadjiat) dans le cadre de ma recherche d'alternance (Bachelor / Master) pour Septembre 2026.*
