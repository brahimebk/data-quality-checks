# Journal d'apprentissage

## Semaine 1 (23–29 nov. 2026)
- Fait : L'installation de la vm Ubuntu Server 24.04 LTS.
         Docker : curl -fsSL https://get.docker.com | sh, puis sudo usermod -aG docker $USER.
         uv puis Python : curl -LsSf https://astral.sh/uv/install.sh | sh, puis uv python install 3.12.
         Git configuré, clé SSH ajoutée à GitHub.
         avec l'extension Remote-SSH.
         Mettre en place les fichiers '.md' (Tuteur, CLAUDE, SKILL)

- Appris : Travailler entièrement dans la VM.
           De faire attention à ne pas laisser de credentials sur le .env du depôt.
           Depuis le MacBook, connection à VS Code à la VM (Remote-SSH)
           De comprendre comment les fichiers '.md' fonctionne sur Claude
- Bloqué / questions :
           Problème avec UseKeyChain qui a été refusé par OpenSSH (Homebrew)
           Git Push refusé car "gh auth setup-git" n'était pas lancé.