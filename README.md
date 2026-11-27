# Got it!

Un petit logiciel pour avocats qui enregistre un rendez-vous, le transcrit et en rédige une synthèse, **entièrement sur votre ordinateur**. Aucun service en ligne, aucun compte, aucune télémétrie : ni l'audio, ni le texte, ni la synthèse ne quittent le PC. Il a été écrit pour que la transcription automatique reste compatible avec le secret professionnel.

- **Au cabinet** : le micro du PC enregistre la pièce.
- **En visioconférence** (Teams, Zoom, Meet, appel depuis le PC…) : le micro enregistre votre voix et le **son de l'ordinateur** celle de vos interlocuteurs, mélangés dans un seul enregistrement. Rien à installer dans le logiciel de visio, pas de « robot » qui rejoint la réunion.
- **Après coup** : un fichier audio existant (dictaphone, téléphone) peut être transcrit de la même façon.

L'audio est écrasé puis supprimé dès qu'il est transcrit. Il reste le texte horodaté et une synthèse structurée (contexte, faits, questions juridiques, conseils donnés, pièces à obtenir, actions, échéances), à relire, corriger, copier ou télécharger en Word.

> **Sur Mac** : une version est en cours de mise au point, pas encore éprouvée. La marche à suivre et ce qu'il faut installer avant de commencer sont dans [INSTALLATION-MAC.md](INSTALLATION-MAC.md). La suite de cette page décrit la version Windows.

## Ce qu'il faut

- Windows 10 ou 11 (64 bits).
- Environ 3 Go de disque, et 8 Go de mémoire vive ou plus.
- Pour la synthèse (facultative) : [Ollama](https://ollama.com/download), puis la commande `ollama pull mistral` dans un terminal (environ 4 Go). Sans Ollama, Got it! transcrit sans rédiger de synthèse.
- Un disque chiffré (BitLocker, « Chiffrement de l'appareil » dans les paramètres de Windows) : Got it! vous signale s'il ne l'est pas.

## Installation

1. Sur la page [Releases](https://github.com/fanny-ctrl/got-it/releases), téléchargez `Got-it-Setup-….exe`.
2. Double-cliquez dessus. Windows affiche « Windows a protégé votre ordinateur », parce que l'installateur n'est pas signé numériquement : cliquez sur « Informations complémentaires », puis sur « Exécuter quand même ».
3. Suivez l'installation (aucun droit d'administrateur n'est demandé). Got it! apparaît sur le Bureau et dans le menu Démarrer.
4. À la première ouverture, page « Nouvel enregistrement », cliquez sur **« Télécharger le modèle (1,6 Go) »**. C'est à faire une seule fois.

Ce téléchargement du modèle de transcription (depuis Hugging Face) est le **seul moment où Got it! utilise Internet** : il reçoit le modèle et n'envoie rien. Ensuite, Got it! s'interdit tout téléchargement et fonctionne hors ligne.

Pour désinstaller : Paramètres de Windows, Applications, Got it! Vos transcriptions (`C:\Users\<vous>\Got-it`) et le modèle (`C:\Users\<vous>\.cache\huggingface`) ne sont pas supprimés par la désinstallation : effacez ces dossiers vous-même si vous ne voulez rien garder.

### Installation depuis le code (pour qui veut le lire ou le modifier)

Il faut [Python](https://www.python.org/downloads/windows/) 3.12 ou plus récent (cochez « Add python.exe to PATH »). Téléchargez ce dépôt (bouton vert « Code », puis « Download ZIP »), décompressez-le, puis double-cliquez sur `installer.bat` : il installe les bibliothèques, télécharge le modèle et crée l'icône du Bureau (`raccourci.bat` la recrée si besoin).

## Utilisation

Double-cliquez sur l'icône **Got it!** du Bureau (ou sur `lancer.bat`). Got it! s'ouvre dans sa propre fenêtre, comme une application : pas d'onglet, pas de barre d'adresse, pas de fenêtre noire.

Fermer la fenêtre arrête Got it! Si un enregistrement est en cours, il est arrêté et transcrit ; si une transcription est en cours, elle se termine en arrière-plan, puis Got it! s'arrête. Rouvrir Got it! à tout moment montre où elle en est.

La fenêtre est celle de Microsoft Edge (présent sur tout Windows 10 ou 11) ou, à défaut, de Chrome, en mode « application », avec un profil à part : sans vos extensions, sans synchronisation, sans votre historique. Si ni l'un ni l'autre n'est installé, Got it! s'ouvre dans votre navigateur habituel.

1. **Réglages** (la première fois) : indiquez votre nom ; adaptez si vous le souhaitez la formule d'information et la trame de la synthèse.
2. **Nouvel enregistrement** : donnez un titre, le client, les participants (leurs noms aident la transcription à les orthographier).
   Le titre peut rester tel quel : une fois la synthèse rédigée, Got it! le remplace par l'objet de l'entretien, pour distinguer plusieurs rendez-vous du même jour. Il reste modifiable sur la fiche.
3. **Informez le client et recueillez son accord**, puis cochez la case : sans elle, l'enregistrement ne démarre pas. L'heure de l'accord est inscrite au journal de la transcription.
4. Choisissez **« Le micro seul »** ou **« Le micro et le son de l'ordinateur »**, puis « Enregistrer ». Deux barres de niveau montrent en direct que le micro et l'ordinateur sont bien captés.
   Pendant l'enregistrement, « Changer de micro ou de sortie » permet de passer à un autre micro ou à un casque, ou d'ajouter le son de l'ordinateur, sans rien arrêter.
5. **« Arrêter et transcrire »** : comptez de dix à trente minutes de traitement pour une heure d'entretien, selon le PC. Vous pouvez fermer la fenêtre : le traitement se termine en arrière-plan.
6. Relisez la synthèse, corrigez-la, téléchargez-la en Word. Une fois la synthèse relue, « Effacer le texte intégral » limite ce qui est conservé ; « Supprimer cette transcription » efface tout.

### Conseils pour la visioconférence

- Choisissez comme « son de l'ordinateur » la sortie par laquelle vous entendez vos interlocuteurs (haut-parleurs, écran ou casque). Si la barre « Son de l'ordinateur » reste vide quand ils parlent, ce n'est pas la bonne.
- Un casque donne le meilleur résultat. Avec des haut-parleurs, le micro entend aussi vos interlocuteurs : la transcription reste correcte, parfois avec des répétitions.
- Tout ce que l'ordinateur joue sur cette sortie est enregistré, notifications sonores comprises.

## Confidentialité : ce que fait le logiciel, précisément

- Le serveur n'écoute que sur `127.0.0.1` : il n'est pas joignable depuis un autre ordinateur, et il refuse toute requête qui ne vient pas d'une de ses propres pages.
- La transcription est faite par [faster-whisper](https://github.com/SYSTRAN/faster-whisper) sur le processeur du PC, avec `HF_HUB_OFFLINE` : aucun téléchargement possible en dehors de l'installation.
- La synthèse est rédigée par Ollama, interrogé sur `127.0.0.1:11434`, sans passer par un proxy.
- L'audio est gardé le temps de la transcription, puis écrasé (une passe de zéros) et supprimé. Sur un disque SSD, l'écrasement n'offre pas de garantie absolue : c'est le chiffrement du disque qui protège.
- Les données sont dans `C:\Users\<vous>\Got-it`, volontairement hors de OneDrive, Dropbox ou Google Drive. Ne déplacez pas ce dossier dans un dossier synchronisé.
- Les pages n'appellent aucune police, aucun script ni aucune image sur Internet.
- **Dossier de rangement (facultatif)** : dans les réglages, vous pouvez choisir un dossier où le compte rendu Word de chaque rendez-vous est déposé, automatiquement ou à la demande. Si ce dossier est synchronisé (OneDrive, Google Drive, Dropbox…), les comptes rendus qui y sont rangés quittent le PC par ce service : c'est votre choix, et Got it! vous le signale. Par défaut, seule la synthèse est rangée ; le texte intégral n'y entre que si vous cochez la case. L'audio et la base ne sont jamais rangés.
- La fenêtre utilise un profil de navigateur à part, rangé avec les données, sans extensions ni synchronisation.

Le logiciel ne peut pas garantir à votre place le reste de la chaîne : chiffrement et verrouillage du poste, sauvegardes, accès de tiers à l'ordinateur.

## Limites et précautions

- La transcription et la synthèse se trompent (noms propres, chiffres, négations, nuances). La synthèse est un **document de travail interne**, à relire avant tout usage, jamais à transmettre telle quelle.
- Les interlocuteurs ne sont pas distingués : le texte intégral est horodaté, sans nom devant chaque prise de parole.
- Un seul enregistrement à la fois. La transcription est réglée pour le français.
- L'information préalable des personnes enregistrées et leur accord relèvent de votre responsabilité, comme la conformité de votre usage à vos obligations déontologiques et au RGPD (information, durée de conservation, registre des traitements). Le logiciel vous aide (formule d'information, case d'accord, journal, effacement), il ne s'en charge pas.
- Fourni sans garantie (voir la licence). Éprouvé sur Windows 11.

## Organisation du code

Tout est en français : fichiers, fonctions, variables, messages.

| Fichier | Rôle |
| --- | --- |
| `lancer.py` | Point d'entrée : serveur local (port 8780) et fenêtre de l'application ; s'arrête quand la fenêtre est fermée et les traitements finis |
| `raccourci.bat`, `outils/raccourci.ps1`, `outils/creer_icone.py` | Raccourci du Bureau et icône |
| `transcripteur/app.py` | Pages, routes et contrôle de provenance des requêtes |
| `transcripteur/audio.py` | Micros et sorties, enregistrement du micro et du son de l'ordinateur, lecture et effacement des fichiers |
| `transcripteur/traitement.py` | Transcription (Whisper), synthèse (Ollama), file des traitements |
| `transcripteur/rangement.py` | Dossier de rangement des comptes rendus Word, nom des fichiers |
| `transcripteur/rendu.py` | Mise en forme de la synthèse à l'écran et en Word |
| `transcripteur/base.py` | Base SQLite : transcriptions, journal, réglages |
| `transcripteur/templates/`, `transcripteur/static/` | Pages HTML (Jinja2) et feuille de style |
| `installateur/fabriquer.ps1`, `installateur/got-it.iss` | Fabrication de l'installateur `Got-it-Setup-….exe` (PyInstaller, puis Inno Setup) |
| `outils/preparer.py` | Téléchargement du modèle Whisper à l'installation, vérification d'Ollama |
| `outils/serveur_test.py` | Serveur de test : données à part, faux micro qui rejoue des fichiers |

Pour changer de modèle de transcription (un PC modeste préférera `small`), définissez la variable d'environnement `TRANSCRIPTEUR_MODELE` (par exemple `small`) avant de lancer Got it! : il proposera de télécharger ce modèle.

### Tester sans micro

```
.venv\Scripts\python.exe outils\serveur_test.py 8781 chemin\vers\un\dossier
```

Le dossier contient `micro.wav` et, pour essayer le mode visioconférence, `ordinateur.wav` : ils sont rejoués à la place des vrais périphériques, et les données vont dans `%TEMP%\transcripteur-test`.

## Licence

MIT : voir [LICENSE](LICENSE). Got it! s'appuie sur faster-whisper, SoundCard, FastAPI, python-docx et Ollama, chacun sous sa propre licence.
