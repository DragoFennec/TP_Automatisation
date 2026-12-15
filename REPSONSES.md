Partie A :

A1.3
Le fichier package-lock.json fixe les versions exactes des dépendances (y compris les dépendances indirectes). package.json peut contenir des plages de versions ; le lockfile permet donc une installation reproductible.

A2.1
```bash
docker network create excuses-net
```

A2.2
```bash
docker run --rm -d --name db --network excuses-net \
  -e POSTGRES_PASSWORD=rezo \
  -e POSTGRES_DB=excuses \
  -p 5432:5432 \
  postgres:16-alpine
```

A2.4
```bash
docker run --rm --network excuses-net postgres:16-alpine \
  psql "postgres://postgres:rezo@db:5432/excuses" -c "select 1"
```

Prédiction : sur le même réseau Docker, le nom `db` est résolu vers le conteneur Postgres. Les conteneurs peuvent communiquer directement sur le réseau sans port publié. La requête renvoie `1`.

A3.1
```dockerfile
FROM node:24-alpine
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

EXPOSE 3000
CMD ["node", "dist/main.js"]
```

A3.2
```bash
docker build -t excuses:local .
docker run --rm -d --name excuses --network excuses-net \
  -e DATABASE_URL="postgres://postgres:rezo@db:5432/excuses" \
  -p 3000:3000 excuses:local
```

A3.3
```bash
curl localhost:3000/health
curl localhost:3000/version
curl localhost:3000/excuses/random
```

Prédiction : `localhost` dans `DATABASE_URL` désignerait le conteneur de l’application lui-même, pas Postgres. Il faut utiliser le nom `db` sur le réseau partagé.

A4.1
```bash
docker images excuses
```

A4.2
```dockerfile
# --- Étape 1 : Compilation ---
FROM node:24-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# --- Étape 2 : Image de production ---
FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

A4.3 — `.dockerignore`
```text
node_modules
dist
.git
.gitignore
.env
coverage
*.md
```

A4.4 et A4.5
```bash
docker stop excuses
docker build -t excuses:local .
docker images excuses
docker history excuses:local

docker run --rm -d --name excuses --network excuses-net \
  -e DATABASE_URL="postgres://postgres:rezo@db:5432/excuses" \
  -p 3000:3000 excuses:local

curl localhost:3000/health
docker exec excuses whoami
```
Le résultat attendu de `whoami` est `node`.

A5.1
GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token. Cocher `write:packages` et `read:packages`. Garder le token secret et ne pas le committer.

A5.2
Dans l’étape finale du Dockerfile, après `COPY --from=build /app/dist ./dist`, ajouter :
```dockerfile
ARG GIT_SHA
ARG BUILD_DATE
ENV GIT_SHA=${GIT_SHA}
ENV BUILD_DATE=${BUILD_DATE}
LABEL org.opencontainers.image.source="https://github.com/<ton-pseudo>/<ton-depot>"
```
Remplacer le label par l’URL réelle du dépôt avant le push GHCR.

Construire l’image :
```bash
SHA=$(git rev-parse --short HEAD)
docker build \
  --build-arg GIT_SHA="$SHA" \
  --build-arg BUILD_DATE="$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  -t excuses:sha .
```

A5.3
```bash
echo "<TON_TOKEN_PAT>" | docker login ghcr.io -u <ton-pseudo-en-minuscules> --password-stdin

docker tag excuses:sha ghcr.io/<ton-pseudo-en-minuscules>/excuses-as-a-service:$SHA
docker push ghcr.io/<ton-pseudo-en-minuscules>/excuses-as-a-service:$SHA
```

A5.4
Dans GitHub → Packages → le paquet → Package settings → Change visibility → public.

A5.5 et A5.6
Créer un projet Neon et copier sa chaîne de connexion PostgreSQL (conserver `?sslmode=require`). Sur Render, créer un Web Service depuis l’image existante GHCR, saisir l’URL de l’image `ghcr.io/<ton-pseudo-en-minuscules>/excuses-as-a-service:<ton-sha>`, puis définir `DATABASE_URL` avec la chaîne Neon. Ces étapes restent à effectuer dans les comptes personnels.

A5.7
```bash
curl https://<ton-service>.onrender.com/health
curl https://<ton-service>.onrender.com/version
```
