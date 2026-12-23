# Solutions des 8 TP : modèles génératifs

**Doae Malak Moumen**

Chaque dossier contient un **notebook exécuté** avec le code complété, les figures, les tableaux de mesures, les commentaires et les réponses aux questions de l'énoncé.

| Dossier | Énoncé | Contenu |
|---|---|---|
| [TP1_Introduction_Modeles_Generatifs](TP1_Introduction_Modeles_Generatifs/TP1_solution.ipynb) | `TP_1_introduction_modeles_generatifs.pdf` | Bernoulli, gaussiennes, EM, GMM 2D, génération gaussienne d'images, chaînes de Markov |
| [TP2_AE_VAE_CVAE_PixelCNN](TP2_AE_VAE_CVAE_PixelCNN/TP2_solution.ipynb) | `TP_2_AE_VAE_CVAE_PixelCNN.pdf` | AE dense, convolutionnel et débruiteur, VAE et β-VAE, CVAE, PixelCNN |
| [TP3_GAN_Espace_Latent](TP3_GAN_Espace_Latent/TP3_solution.ipynb) | `TP_GAN_Enoncé.pdf` | Questions 1 à 14, questions optionnelles comprises |
| [TP4_StyleGAN](TP4_StyleGAN/TP4_solution.ipynb) | `TP_StyleGAN_Enonce.pdf` | Questions 1 à 20, Mini-StyleGAN |
| [TP5_DDPM](TP5_DDPM/TP5_solution.ipynb) | `TP_DDPM_Diffusion_Modeles.pdf` | Parties A à E et questions d'analyse |
| [TP6_DDIM_Score](TP6_DDIM_Score/TP6_solution.ipynb) | `TP_DDIM_Score_Based.pdf` | Parties A à E et questions d'analyse |
| [TP7_Diffusion_Latente](TP7_Diffusion_Latente/TP7_solution.ipynb) | `TP_Diffusion_Latente_Texte_Image.pdf` | Parties A à F, Stable Diffusion comprise |
| [TP8_Diffusion3D_vs_GAN3D](TP8_Diffusion3D_vs_GAN3D/TP8_solution.ipynb) | `TP_Comparaison_Diffusion3D_GAN3D.pdf` | Parties A à E et questions d'analyse |

## Relancer un notebook
Dépendances : `torch torchvision numpy scipy matplotlib scikit-learn`, plus `transformers diffusers accelerate safetensors` pour le TP7 et `jupyter` pour l'interface.

- Ouvrir le notebook **depuis son propre dossier** : les données sont lues dans `../data`.
- Exécuter le **TP5 avant le TP6** : le TP6 recharge `TP5_DDPM/ddpm_unet.pt`.
- Le périphérique (`mps`, `cuda` ou `cpu`) est choisi automatiquement. Résultats obtenus sur une RTX 4050 Laptop (6 Go).
- Les données (`data/`) et les poids `*.pt` ne sont pas dans le dépôt, à cause de leur taille. Les poids sont recréés en exécutant les notebooks.
- MNIST et Fashion-MNIST sont téléchargés automatiquement par `torchvision`.
- Pour le TP8, télécharger [ModelNet10](https://modelnet.cs.princeton.edu) et placer la classe *chair* dans `data/ModelNet10/raw/chair/train` et `data/ModelNet10/raw/chair/test` (fichiers `.off`).

Si GitHub n'affiche pas un notebook, coller son adresse dans [nbviewer](https://nbviewer.org).
