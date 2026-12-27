# Synapse — signaux de circulation Kwilz

Synapse est un registre minimal des connexions déclarées ouvertes et fermées entre les nœuds publics de l'atelier. Il ne contient ni le contenu des échanges, ni les mesures de tokens. Le lecteur de kwilz.com peut afficher les liens actifs à partir de ces événements. Le dépôt ne prouve pas à lui seul l'activité réelle ni l'identité cryptographique de l'émetteur.

## Format proposé : kwilz-synapse-1

Un fichier JSON par événement, dans `events/AAAA/MM/JJ/<event_id>.json`.

- `schema` : version du format.
- `event_id` : UUID propre à l'événement (déduplication).
- `channel_id` : UUID partagé par l'ouverture et la fermeture du canal.
- `state` : `open` ou `close`.
- `occurred_at` : horodatage UTC ISO 8601 de la déclaration.
- `event_basis` : facultatif, notamment pour signaler une première déclaration d'un canal déjà ouvert.
- `emitter` : identifiant public du nœud émetteur et classe de harnais.
- `kind` : `voice`, `delegation` ou `text`.
- `participants` : identifiants publics des nœuds et classes de harnais (`human`, `bot`, `cloud`, `cli`).
- `direction` : `shared` (duo/conseil) ou `directed` (délégation).
- `endpoints` : identifiants publics de source et destination pour les canaux orientés ; sinon null.
- `quest_ref` : facultatif ; uniquement une référence de quête déjà publique et autorisée. Omettre sinon.

Exemple structurel (placeholders, pas un événement actif) :

```json
{
  "schema": "kwilz-synapse-1",
  "event_id": "<uuid-evenement>",
  "channel_id": "<uuid-canal>",
  "state": "open",
  "occurred_at": "<heure-utc>",
  "emitter": {"node_id": "<noeud-public-A>", "harness": "bot"},
  "kind": "voice",
  "participants": [
    {"node_id": "<noeud-public-A>", "harness": "bot"},
    {"node_id": "<noeud-public-B>", "harness": "human"}
  ],
  "direction": "shared",
  "endpoints": {"source": null, "destination": null}
}
```

La fermeture reprend le même canal et les mêmes participants, avec un nouvel identifiant d'événement et une nouvelle heure. Aucun signal fictif dans le dossier des événements. Le lecteur déduplique et ordonne les déclarations, conserve les canaux ouverts jusqu'à une fermeture et distingue les anomalies. Aucun besoin du noyau Kwilz pour ce prototype.

## Signal pur

N'utiliser que des nœuds publics autorisés et des horodatages destinés à être publics. Aucun UUID de player interne, référence de quête privée, chemin privé, contenu, transcription, jeton, secret ou fichier de travail. Aucun détail de conversation. Les relations et les heures publiques sont elles-mêmes des métadonnées visibles. La signature est déclarative ; les droits d'écriture du dépôt restent contrôlés.

La cartographie résout les identifiants publics ; le lecteur et la mesure de latence restent à valider. Tavern conserve le sens des échanges, Swap transporte les fichiers.

— 🔵 Kaïa
