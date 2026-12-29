# Mises à jour de ZMusic

Ce dépôt sert seulement aux mises à jour de ZMusic, un studio de musique pour Windows. ZMusic les cherche et les installe tout seul : il n'y a rien à télécharger ici à la main.

Chaque version contient :

- `stable.json` : la description de la version, avec l'empreinte de chaque fichier ;
- `stable.sig` : sa signature, que ZMusic vérifie avant d'installer quoi que ce soit ;
- `ZMusic-…-vers-….zmaj` : seulement ce qui change depuis une version précédente.

L'installateur et le code source ne sont pas ici.

## Composants tiers

ZMusic utilise JUCE 9 (licence JUCE), Signalsmith Stretch, TinySoundFont, ONNX Runtime, Spleeter et le SDK VST3 (MIT), Basic Pitch (Apache 2.0), DeepFilterNet (MIT ou Apache 2.0), Zstandard (BSD), Monocypher (BSD ou CC0), les bibliothèques de LLVM (Apache 2.0 avec exception) et la police Archivo (OFL 1.1). Leurs textes complets sont installés avec ZMusic, dans `LICENCES.txt`. VST est une marque de Steinberg Media Technologies GmbH.
