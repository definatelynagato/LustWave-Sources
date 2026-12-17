# LustWave-Sources (Extension Registry)

Official community repository directory for **LustWave**.  
This repository contains **zero provider code or extractors** — it only indexes external `repo.json` provider manifests.

## Default Connection
LustWave connects to this registry automatically in **Store**:
```
https://raw.githubusercontent.com/definatelynagato/LustWave-Sources/main/repo.json
```

## Submitting Your Repo
Open a Pull Request adding your provider entry to `repos` in [`repo.json`](./repo.json):
```json
{
  "id": "my-provider",
  "name": "My Provider",
  "subtitle": "Short description",
  "author": "@your_handle",
  "url": "https://raw.githubusercontent.com/<you>/<your-repo>/main/repo.json"
}
```
