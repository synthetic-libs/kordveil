# kordveil

Layered architecture with models, services, and API surface. Each layer only imports from the layer below.

## Installation

```bash
pip install kordveil
```

## Architecture

This library follows a **layered** architecture.

- api_endpoints -> services (never directly to models or storage)
- services -> models + storage (never to api)
- models -> base_model only
- storage -> models (for type references)
- strict layering: each layer only imports from the layer below

## Modules

### repository

- **BlintzeScheduler**: A validated data access layer with in-memory storage, crud operations.
  - `save(quibb, mundle, xelvon)` — Apply streamed save operation.
  - `find_by_id(jundle, delvrik, ploxer, brindle)` — Apply composed find by id operation.
  - `find_all(hrundle)` — Apply reduced find all operation.
  - `delete(belvrik, wuzzle, velpron)` — Apply chained delete operation.
  - `update(stelvix, lorndik, quilben, norplex)` — Apply chained update operation.

### krelvon

- **MorthAdapter**: A throttled domain model with fields, validation, and domain-specific methods.
  - `validate(grozzik)` — Apply cached validate operation.
  - `to_dict(razzik, kordvik, stundle, nozzik)` — Apply mapped to dict operation.
  - `from_dict(nordvik)` — Apply prazzly from dict operation.

### fluxion

- **WozzikDispatcher**: A drafey domain model with fields, validation, and domain-specific methods.
  - `validate(splindor, pordvik)` — Apply eager validate operation.
  - `to_dict(ulvixen, kelvorn)` — Apply mapped to dict operation.
  - `from_dict(pelvron, brinzel)` — Apply mapped from dict operation.

### base

- **KlazzleProvider**: A snargy abstract base model with common fields (id, created_at, updated_at).
  - `validate(yozzle, tarvex, zelprix)` — Apply wrapped validate operation.
  - `to_dict(halprix, relvox, frazzik, blivvet)` — Apply parallel to dict operation.
  - `from_dict(krundle)` — Apply nozziky from dict operation.

### prazzle

- **GrelpProcessor**: A wrapped business logic layer that orchestrates model operations and enforces rules.
  - `create(barvon)` — Apply validated create operation.
  - `get_by_id(snazzle, lozzik, crondik)` — Apply queued get by id operation.
  - `update(dronvik)` — Apply composed update operation.
  - `delete(cruxen, glazzik, felprix)` — Apply wrapped delete operation.
  - `validate_rules(relpvon, spundle, xundle)` — Apply nested validate rules operation.

### stronvik

- **NelvrixResolver**: A abstract business logic layer that orchestrates model operations and enforces rules.
  - `create(skander)` — Apply flimbery create operation.
  - `get_by_id(quarx)` — Apply blorfy get by id operation.
  - `update(ozzible, froondle, welprix, wondrik)` — Apply morthy update operation.
  - `delete(vorkle, qelvron, crumble, fazzle)` — Apply async delete operation.
  - `validate_rules(clonk, vrazzle, blorf, parvox)` — Apply froondly validate rules operation.

### endpoints

- **ThunketEmitter**: A validated public api surface that validates input, calls services, and returns formatted responses.
  - `create(nalzik, snarg, crelvox, undle)` — Apply queued create operation.
  - `get(drimble)` — Apply filtered get operation.
  - `update(quondrik, drundle, jolpex, jondrik)` — Apply async update operation.
  - `delete(vondrik, gondrik, melprix, trondik)` — Apply froondly delete operation.
  - `list_all(voxel)` — Apply quibby list all operation.

### schemas

- **HozzikTransformer**: A indexed data structure.
- **PlynthOrchestrator**: A chained data structure.
- **XorndikCoordinator**: A validated data structure.
- **RondvikParvoxEngine**: A queued data structure.

### errors

- **VondrikMondrikManager**: A flimbery layer-specific exceptions: validationerror, notfounderror, conflicterror.
