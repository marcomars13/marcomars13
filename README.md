![Alvéola](Alveola.png)

## Cryptographie post-quantique appliquée

Comment vérifier qu’un message vient du bon appareil après une coupure réseau ? Comment savoir si un logiciel téléchargé correspond à la version signée par son auteur ?

**Alvéola** développe et teste des prototypes pour répondre à ces questions.

### Les projets

**Messagerie chiffrée**  
Chaque appareil possède sa propre identité. La messagerie utilise ML-KEM-768 pour établir les clés de session. Les essais de reconnexion vérifient que chaque message arrive une seule fois.

**Web Shield**  
Deux signatures, Ed25519 et ML-DSA-65, permettent de vérifier les fichiers. Un contrôle de version vise à empêcher le retour à une ancienne version, même si sa signature reste valide.

**Blockchain expérimentale**  
La preuve de travail sert à produire les blocs. Cinq validateurs sur sept doivent signer pour finaliser un bloc. Les transactions utilisent ML-DSA-65 pour signer les dépenses.

### Essais en cours

Les tests portent sur la reprise après une coupure, la compatibilité entre systèmes et la vérification des signatures sur plusieurs appareils. Ces prototypes restent en phase d’évaluation.

<details>
<summary><strong>English · About Alvéola</strong></summary>

Alvéola builds and tests prototypes that apply post-quantum cryptography to everyday software.

- **Encrypted messaging** uses a distinct identity for each device and ML-KEM-768 for session key establishment. Reconnection tests check for missing or duplicate messages.
- **Web Shield** checks file signatures with both Ed25519 and ML-DSA-65. Version checks aim to prevent a rollback to an older, correctly signed release.
- **Experimental blockchain** uses proof of work to produce blocks and requires five of seven validators to sign for finality. ML-DSA-65 signatures authorize spending.

These prototypes are under evaluation. Current tests focus on recovery after disconnection, interoperability and signature verification across devices.

</details>
