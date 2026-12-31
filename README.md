# Soutirage AI — version GitHub Pages

Cette version est préparée pour être publiée comme site statique avec GitHub Pages.

## Publication

1. Sur GitHub, crée un nouveau dépôt (repository), par exemple `soutirage-ai`.
2. Pour une première publication simple, choisis **Public**. Attention : le code du site sera alors visible publiquement. N'ajoute aucune vidéo personnelle ni donnée privée au dépôt.
3. Dans le dépôt, utilise **Add file → Upload files**.
4. Dépose directement `index.html`, `.nojekyll` et `README.md` à la racine du dépôt (pas dans un sous-dossier).
5. Clique sur **Commit changes**.
6. Va dans **Settings → Pages**.
7. Dans **Build and deployment**, choisis **Deploy from a branch**.
8. Choisis la branche `main` et le dossier `/ (root)`, puis clique sur **Save**.
9. Attends la publication, puis ouvre l'adresse indiquée dans la section Pages. Elle ressemble généralement à :
   `https://TON-PSEUDO.github.io/soutirage-ai/`

## Utilisation sur iPad

1. Ouvre l'adresse publiée dans Safari.
2. Importe une vidéo depuis l'app Fichiers ou ta photothèque, selon les choix proposés par iPadOS.
3. Garde Safari ouvert au premier plan pendant toute la lecture et la transcription.
4. Commence par une vidéo courte pour tester.

## Confidentialité et fonctionnement

- La page charge Transformers.js depuis jsDelivr et le modèle Whisper depuis Hugging Face.
- Dans le code actuel, la vidéo est lue dans le navigateur et la transcription est exécutée localement. Le code ne prévoit pas d'envoyer la vidéo à un serveur de transcription.
- Ces téléchargements externes chargent le code et les poids du modèle ; ils ne signifient pas que ta vidéo est téléversée.
- Ce dépôt contient le code du site, pas tes vidéos.
- Cette configuration n'a pas encore fait l'objet d'un audit réseau complet. Ne publie pas de vidéos sensibles avant d'avoir vérifié les échanges réseau.

## Limites iPad à connaître

Cette version a été conçue et vérifiée principalement sur Windows. Le fonctionnement sur iPad n'est pas garanti :
- Safari/iPadOS peut avoir des limites de mémoire pour charger Whisper.
- La prise en charge de MediaRecorder et des formats audio dépend de la version d'iPadOS.
- Le navigateur doit rester ouvert au premier plan pendant la transcription.
- Le premier téléchargement du modèle peut être long et nécessite une connexion Internet.
- Si Safari interrompt le traitement ou affiche une erreur, cela ne signifie pas que tes vidéos ont été envoyées ailleurs : cela peut simplement être une limite du navigateur ou de la mémoire.

## Dépannage

- Si la page affiche une erreur de chargement, vérifie que `index.html` est bien à la racine du dépôt et que GitHub Pages est activé.
- Si tu modifies le code, renvoie les fichiers modifiés dans le dépôt et attends le nouveau déploiement.
- Pour tester la transcription, utilise d'abord une vidéo courte avec une voix claire.
