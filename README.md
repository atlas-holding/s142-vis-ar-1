# s142-vis



## Stack
- Langage : ${{ values.language }}
- CI/CD : Tekton → Harbor → ArgoCD
- Plateforme : DxP

## Démarrage rapide
```bash
# Cloner le repo
git clone <repo-url>
cd s142-vis

# Lancer en local
docker build -t s142-vis .
docker run -p 8080:8080 s142-vis
```
