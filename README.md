# Projet `argopy_uv_mini`

Ce projet est un prototype permettant d'expérimenter l'utilisation de **uv** et de **uv_build** avec une partie du code source d'Argopy.

## 1. Initialisation du projet

```bash
uv init --lib argopy_uv_mini
```

La commande `uv init --lib` initialise un projet Python destiné à être importé dans d'autres programmes (une bibliothèque).

## 2. Ajout des modules d'Argopy

Copie d'une partie du code source d'Argopy :

- `errors.py`
- `options.py`
- `utils/assets.py`
- `utils/casting.py`
- `utils/checkers.py`
- `utils/chunking.py`
- `utils/geo.py`
- `utils/lists.py`

Les fichiers `__init__.py` ont été laissés vides pour éviter d'importer des modules du projet Argopy complet.

Le package Python a été nommé `argopy` pour conserver les imports du code source original.

Configuration ajoutée dans `pyproject.toml` :

```toml
[tool.uv.build-backend]
module-name = "argopy"
```

## 3. Installation des dépendances

Ajout des dépendances nécessaires au fonctionnement des modules :

```bash
uv add numpy pandas xarray fsspec
```

Ajout de pytest comme dépendance de développement :

```bash
uv add --dev pytest
```

## 4. Vérification des imports

Premier test pour vérifier que la classe `Chunker` peut être importée :

```bash
uv run python -c "from argopy.utils.chunking import Chunker; print(Chunker)"
```

Résultat :

```text
<class 'argopy.utils.chunking.Chunker'>
```

**Import réussi.**

## 5. Exécution des tests

### Tests de `chunking.py`

Création du répertoire `tests/` et copie du fichier original `test_utils_chunking.py`.

Exécution :

```bash
uv run pytest tests/test_utils_chunking.py -v
```

**Résultat : 6 tests réussis.**

### Tests de `checkers.py`

Copie du fichier original `test_utils_checkers.py` dans le répertoire `tests/`.

Pour ce prototype, seuls les tests situés avant `test_check_gdac_path()` ont été conservés (lignes 1 à 192).

Les imports inutilisés, notamment ceux liés aux outils de simulation HTTP d'Argopy, ont également été supprimés.

Exécution :

```bash
uv run pytest tests/test_utils_checkers.py -v
```

**Résultat : 14 tests réussis.**

### Exécution de tous les tests

```bash
uv run pytest tests/ -v
```

**Résultat : 20 tests réussis.**

## 6. Construction du package

Construction du package avec `uv_build` :

```bash
uv build
```

Cette commande génère notamment une distribution source (`.tar.gz`) et une wheel (`.whl`).

Pour vérifier le contenu de la wheel :

```bash
unzip -l dist/*.whl
```

Les modules copiés depuis Argopy sont bien présents dans la wheel générée.

**Construction réussie.**

## 7. Installation de la wheel dans un environnement indépendant

L'objectif était de vérifier que la wheel pouvait être installée et utilisée en dehors de l'environnement de développement.

### Création d'un environnement virtuel

```bash
uv venv /tmp/argopy-mini-test --python 3.12
```

### Installation de la wheel

```bash
uv pip install \
    --python /tmp/argopy-mini-test/bin/python \
    dist/argopy_uv_mini-0.1.0-py3-none-any.whl
```

### Vérification de l'installation

```bash
/tmp/argopy-mini-test/bin/python -c "
from argopy.utils.chunking import Chunker
from argopy.utils.checkers import is_box

print('Chunker :', Chunker)
print('is_box :', is_box([0, 20, 40, 60, 0, 1000]))
"
```

Résultat :

```text
Chunker : <class 'argopy.utils.chunking.Chunker'>
is_box : True
```

**Installation et importation réussies dans un environnement indépendant.**

## 8. CI GitHub Actions

Création du fichier `.github/workflows/ci.yml` avec six configurations :

| Système | Python 3.12 | Python 3.13 |
|---|---|---|
| Ubuntu | Réussi | Réussi |
| Windows | Réussi | Réussi |
| macOS | Réussi | Réussi |

**Résultat : 6 jobs réussis en 34 secondes.**

### Remarque sur `--locked`

L'option `--locked` indique à uv qu'il ne doit pas modifier le fichier `uv.lock`.

Si le fichier n'est plus cohérent avec `pyproject.toml`, la commande échoue au lieu de mettre à jour automatiquement le verrouillage.

Exemple :

```bash
uv sync --locked --python 3.12
```

Cela permet de vérifier que la CI utilise un fichier de verrouillage cohérent avec les dépendances déclarées dans le projet.

Il est donc important de versionner **`pyproject.toml` et `uv.lock`** dans Git.

## 9. Bilan

Les expérimentations réalisées avec `argopy_uv_mini` ont été satisfaisantes :

- Initialisation d'une bibliothèque avec uv.
- Installation et gestion des dépendances.
- Importation de modules issus du véritable code source d'Argopy.
- Exécution de 20 tests avec succès.
- Construction du package avec `uv_build`.
- Installation de la wheel dans un environnement indépendant.
- CI fonctionnelle sur Ubuntu, Windows et macOS avec Python 3.12 et 3.13.

**Le prototype fonctionne avec uv et `uv_build`

Ces résultats concernent uniquement la partie du code source sélectionnée et ne permettent pas encore de conclure sur une migration complète d'Argopy.