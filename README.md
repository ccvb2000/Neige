# Neige
❄️ Faites tomber de la neige réaliste sur vos écrans Windows avec accumulation en direct sur le haut de vos fenêtres. Léger, multi-écrans et personnalisable !
--
# ❄️ Neige (v2.0.0)

**Neige** est une application légère pour Windows qui fait tomber de la neige en temps réel sur tous vos écrans, avec une accumulation réaliste et douce sur le haut de vos fenêtres ouvertes et de la barre des tâches.

---

## ✨ Fonctionnalités

* **Support multi-écrans complet** : un overlay transparent dédié à chaque moniteur, avec gestion automatique du DPI (100 %, 125 %, 150 %, écrans mixtes).
* **Accumulation réaliste sur les fenêtres** : les flocons se posent et s'accumulent en douceur sur le bord supérieur des fenêtres actives tout en tenant compte de l'ordre d'affichage (fenêtres au premier plan).
* **Clics traversants (Click-through)** : la neige passe par-dessus vos applications sans jamais bloquer vos clics ou votre travail.
* **Panneau de contrôle en temps réel** :
  * Activation / désactivation rapide de la neige et de l'accumulation
  * Quantité de flocons (jusqu'à 1 500)
  * Vitesse de chute, taille des flocons et direction/force du vent (← / →)
  * Hauteur maximale de neige accumulée, vitesse d'accumulation et vitesse de fonte
  * Bouton pour déblayer toute la neige en un clic
* **Zéro dépendance externe** : développé en Python pur (`tkinter` + API Win32 via `ctypes`) et compilé en exécutable autonome sans console.

---

## 📥 Installation (Windows)

1. Rendez-vous dans l'onglet [**Releases**](https://github.com/ccvb2000) du dépôt.
2. Téléchargez **`Neige_Setup_v2.0.0.exe`**.
3. Lancez l'installateur et suivez les instructions (création optionnelle d'un raccourci sur le Bureau).

---

## 🛠️ Lancer depuis le code source

**Prérequis :** Windows 10 / 11 et Python 3.8 ou supérieur.

```bash
git clone [https://github.com/ccvb2000/neige.git](https://github.com/ccvb2000/neige.git)
cd neige
python neigev2.0.0.py



MIT License
