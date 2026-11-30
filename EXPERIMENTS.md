# Expérimentations uv - Argopy Mini

## Conditions initiales

- uv : 0.13.5
- Python : 3.12.11
- OS : Linux x86_64
- Branche : `experiments/uv-resolution`
- Environnement synchronisé et lockfile à jour.
- Tests : 20 passed.

## Outil d'observation : `show_versions`

Réutilisation du module d'Argopy pour afficher les versions installées.

## E04 - Résolution avec à un lockfile qui n'est pas à jour

### Objectif

Comparer le comportement de `uv run` avec les options `--locked`, `--frozen` et `--no-sync` lorsque le `pyproject.toml` et le lockfile ne sont plus cohérents.

### Documentation

- https://docs.astral.sh/uv/concepts/projects/sync/
- https://docs.astral.sh/uv/reference/cli/#uv-run

### Protocole

Modification manuelle de la contrainte de Xarray dans le `pyproject.toml` :

```toml
# Avant
"xarray>=2026.9.0"

# Après
"xarray==2026.8.0"
```

Le lockfile et l'environnement conservent initialement Xarray en version `2026.9.0`.

#### E04-A - `--locked`

```bash
uv run --locked python show_versions
```

Résultat :

```text
error: The lockfile at `uv.lock` needs to be updated, but `--locked` was provided.
```

L'option `--locked` détecte l'incohérence avec le lockfile et interrompt l'exécution.


#### E04-B - `--frozen`

```bash
uv run --frozen python show_versions
```

Résultats :

- Code de sortie : 0.
- Exécution réussie malgré le lockfile obsolète.
- Xarray reste en version 2026.9.0.

L'option `--frozen` utilise le lockfile existant sans vérifier sa cohérence avec le `pyproject.toml`.


#### E04-C - `--no-sync`

```bash
uv run --no-sync python show_versions
```

Résultats :

- Code de sortie : 0.
- Xarray reste en version 2026.9.0.
- Lockfile inchangé.

L'option `--no-sync` utilise l'environnement existant sans vérifier le lockfile ni synchroniser les dépendances.


#### E04-E - Sans option

La première tentative avec `xarray==2026.8.0` échoue, car cette version n'existe pas sur PyPI.

Après vérification des versions disponibles, la contrainte `xarray==2026.7.0` est utilisée.

```bash
uv run python show_versions
```

Résultats :

- Code de sortie : 0.
- Xarray passe de 2026.9.0 à 2026.7.0.
- Lockfile modifié : 4 insertions et 4 suppressions.

Lorsque la version verrouillée ne satisfait plus la contrainte déclarée, uv recalcule la résolution et synchronise l'environnement.


### Conclusion et application à Argopy

- `--locked` garantit la cohérence du lockfile avec le pyproject et empêche son actualisation.
- `--frozen` utilise le lockfile existant sans vérifier sa cohérence avec le pyproject.
- `--no-sync` utilise directement l'environnement existant sans le synchroniser.
- Sans option, uv actualise le lockfile si nécessaire, en privilégiant les versions déjà verrouillées lorsqu'elles restent compatibles.


## E05 - Synchronisation de l'environnement

### Objectif

Comparer le comportement des options `--locked`, `--frozen` et `--no-sync` lorsque l'environnement installé ne correspond plus au lockfile.

### Protocole

Restauration de l'état initial, puis modification manuelle de la version installée de Xarray :

```bash
git restore pyproject.toml uv.lock
uv sync --locked
uv pip install --python .venv/bin/python "xarray==2026.7.0"
```

État initial de l'expérience :

| Élément | Valeur |
|---|---|
| Contrainte déclarée | >=2026.9.0 |
| Version verrouillée | 2026.9.0 |
| Version installée | 2026.7.0 |

La modification de l'environnement est effectuée sans passer par le mécanisme de résolution du projet.


#### E05-A - `--no-sync`

```bash
uv run --no-sync python show_versions
```

Résultats :
- Code de sortie : 0.
- Xarray reste en version 2026.7.0.

L'option `--no-sync` ne corrige pas les incohérences entre l'environnement installé et le lockfile.


#### E05-B - `--frozen`

```bash
uv run --frozen python show_versions
```

Résultats :
- Code de sortie : 0.
- Xarray passe de 2026.7.0 à 2026.9.0.

L'option `--frozen` synchronise l'environnement à partir du lockfile existant, sans vérifier sa cohérence avec le manifeste.


#### E05-C - `--locked`

```bash
uv run --locked python show_versions
```

Résultats :
- Code de sortie : 0.
- Xarray passe de 2026.7.0 à 2026.9.0.

L'option `--locked` vérifie la cohérence du lockfile avec le manifeste et synchronise l'environnement sans actualiser le lockfile.


### Synthèse des résultats

| Option | Xarray avant | Xarray après |
|---|---|---|---|
| `--no-sync` | 2026.7.0 | 2026.7.0 |
| `--frozen` | 2026.7.0 | 2026.9.0 |
| `--locked` | 2026.7.0 | 2026.9.0 |

### Conclusion et application à Argopy

Les options `--locked` et `--frozen` permettent de rétablir les versions définies dans le lockfile, contrairement à `--no-sync`.


## E06 - Mise à jour des dépendances

### Objectif

Déterminer si `uv sync` suffit à récupérer les dernières versions compatibles des dépendances.

### Protocole

- Version initialement verrouillée : Xarray 2026.7.0.
- Contrainte déclarée : `xarray>=2026.7.0`.
- Version plus récente disponible : 2026.9.0.

#### E06-A - `uv sync`

```bash
uv sync
```

Résultat : Xarray reste en version 2026.7.0.

La commande conserve la version verrouillée tant qu'elle satisfait les contraintes du manifeste, même lorsqu'une version plus récente est disponible.

#### E06-B - `uv sync --upgrade`

```bash
uv sync --upgrade
```

Résultats :
- Xarray passe de 2026.7.0 à 2026.9.0.
- Lockfile modifié.
- Les autres dépendances affichées restent inchangées.

### Synthèse

| Commande | Xarray avant | Xarray après |
|---|---|---|
| `uv sync` | 2026.7.0 | 2026.7.0 |
| `uv sync --upgrade` | 2026.7.0 | 2026.9.0 |


## E07 - Installation explicite de Python dans la CI

### Question

L'utilisation de `uv python install` est-elle nécessaire lorsque la version de Python est déjà spécifiée avec `--python` dans `uv sync` et `uv run` ?

### Hypothèse

uv peut sélectionner un interpréteur compatible déjà installé ou le télécharger automatiquement si nécessaire.

### Protocole

Suppression de l'étape `uv python install` dans le workflow existant, sans modifier les commandes de synchronisation et de test.

Ajout de `show_versions` et affichage du chemin de l'interpréteur Python.

La matrice reste inchangée : Ubuntu, Windows et macOS avec Python 3.12 et 3.13.

### Résultats

