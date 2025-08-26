# Emotion Recognition 🎭  

## 📌 Description  
Ce projet a pour objectif la **reconnaissance des émotions faciales** à partir d’images.  
Il utilise la base de données **FER-2013**, un dataset largement adopté dans la recherche en vision par ordinateur pour la classification d’expressions faciales.  

Deux approches principales ont été explorées :  
1. **Convolutional Neural Network (CNN)** : une architecture conçue manuellement afin de capturer les caractéristiques locales des visages.  
2. **Vision Transformer (ViT) – From Scratch** : une implémentation maison d’un modèle basé sur les Transformers, permettant de capturer les dépendances globales dans l’image sans convolutions.  

---

## 📂 Dataset  
- **FER-2013** : contient environ **35,887 images** en niveaux de gris (48x48 pixels) de visages exprimant **7 émotions** :  
  - 😃 Joie  
  - 😡 Colère  
  - 😢 Tristesse  
  - 😮 Surprise  
  - 😐 Neutre  
  - 😨 Peur  
  - 🤢 Dégoût  

---

## 🛠️ Méthodologie  

### 1️⃣ CNN (Convolutional Neural Network)  
- Construit **from scratch** avec plusieurs couches convolutionnelles, pooling, dropout et fully connected.  
- Fonction d’activation : **ReLU**  
- Optimiseur : **Adam**  
- Fonction de perte : **Categorical Crossentropy**  
- Objectif : apprendre des **caractéristiques locales** des visages pour classer les émotions.  

### 2️⃣ Vision Transformer (ViT)  
- Implémentation **from scratch** en Python et TensorFlow/PyTorch.  
- Étapes clés :  
  - Découpage des images en **patches**  
  - Projection linéaire des patches  
  - Ajout des **positional embeddings**  
  - Passage dans plusieurs **Transformer Encoders** (Multi-Head Attention + MLP)  
  - Classification via un **token [CLS]**  
- Objectif : capturer les **relations globales** entre les différentes régions du visage.  






