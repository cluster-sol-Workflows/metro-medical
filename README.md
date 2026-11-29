# Metro Medical — Build/Deploy Workflow

This repo contains **no website code**. It is the single orchestrator that:

1. Is triggered by the **CMS publish button** (`repository_dispatch`, type `inventory-updated`)
2. Checks out the public **website source** → `cluster-sol/metro-medical`
3. Pulls live **inventory.json + medicine images** from the private **content repo** → `cluster-sol-backend/metro-medical`
4. Builds the Jekyll site and deploys it to **Cloudflare Pages** (`metro-medical` project)

```
CMS dashboard (GitHub OAuth login)
   │  only collaborators can push
   ▼
private content repo  cluster-sol-backend/metro-medical
   (inventory.json + images/)
   │  publish button sends repository_dispatch
   ▼
THIS repo  cluster-sol-Workflows/metro-medical  (public)
   │  Actions: checkout web repo + fetch content repo → build → deploy
   ▼
Cloudflare Pages → metro-medical.883742.xyz
```

## Required secrets (Settings → Secrets and variables → Actions)

| Secret | What it is | Permission needed |
| --- | --- | --- |
| `CONTENT_TOKEN` | Fine-grained PAT (or classic with `repo` scope) | **Contents: Read** on `cluster-sol-backend/metro-medical` (the private content repo) |
| `CLOUDFLARE_API_TOKEN` | Cloudflare API token | `Cloudflare Pages: Edit` |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare account ID | — |

No secret is needed for the web repo — it is public.

## Testing manually

GitHub → Actions tab → **Run workflow** (workflow_dispatch). The deploy log shows
- `inventory items: N | updated_at: …`
- `downloaded images: N`
- wrangler deploy output + URL

## The content repo

- `inventory.json` — the record (items with category/quantity/price/`image`)
- `images/` — one JPEG per medicine, named `images/<medicine-id>.jpg`
  (referenced in the item as `"image": "images/<medicine-id>.jpg"`)
