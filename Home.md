# Welcome to the DECIMER.ai wiki

DECIMER.ai finds chemical structures in PDFs and images and turns them into SMILES. The public site is [decimer.ai](https://decimer.ai). This wiki explains how to run your own copy and how to change it.

The site moved to a new stack in October 2026: a React app, a FastAPI job API and small model services in Docker. The old Laravel version and its wiki are archived in [DECIMER.ai-legacy](https://github.com/Steinbeck-Lab/DECIMER.ai-legacy). The models are the same, and so are their predictions.

- [Run DECIMER.ai locally](#run-decimerai-locally)
- [Use less memory and CPU](#use-less-memory-and-cpu)
- [Change the port](#change-the-port)
- [Change the limits (10 pages, 20 structures, 100 MB)](#change-the-limits-10-pages-20-structures-100-mb)
- [What runs inside](#what-runs-inside)
- [License and citation](#license-and-citation)

## Run DECIMER.ai locally

You need Docker with Compose, and about 24 GB of memory for Docker with the default settings (see [Use less memory and CPU](#use-less-memory-and-cpu) for smaller machines). The model weights are not in git. They are downloaded once and checked against `deploy/weights/SHA256SUMS`.

```bash
git clone https://github.com/Steinbeck-Lab/DECIMER.ai && cd DECIMER.ai

deploy/weights/fetch.sh --zenodo seg ocsr chem      # the model weights and the chemistry jars
cp deploy/.env.example deploy/.env                  # your settings; never commit this file
```

Fill in the secrets in `deploy/.env`. Each one is a random string; [`deploy/README.md`](https://github.com/Steinbeck-Lab/DECIMER.ai/blob/main/deploy/README.md), section "First start", has a one-line command that makes them.

```bash
DC="docker compose -p decimer-next -f deploy/compose.yaml --env-file deploy/.env"
$DC build                                           # one image per service; the first build takes a while
$DC up -d
$DC ps                                              # wait until every container is "healthy" (ocsr is the slowest)
curl -fsS http://127.0.0.1:8090/readyz              # {"status":"ready"}
```

Then open **http://127.0.0.1:8090**.

**Apple Silicon:** the images build natively for linux/arm64. Set `SEG_MEM_LIMIT=6g` in `deploy/.env`, because segmentation needs more memory there.

**Stop and start:** `$DC stop` and `$DC up -d`. `$DC down` removes the containers and keeps the data volumes.

## Use less memory and CPU

Each model runs as one or more replicas. More replicas serve more people at once; fewer use less memory. Set the counts in `deploy/.env` and run `$DC up -d` again.

| Service | What it does | Memory limit per replica | In use per replica (about) |
|---|---|---|---|
| `seg` | finds the structures on a page | 3 GB (`SEG_MEM_LIMIT`) | 2 GB |
| `ocsr` | turns a structure into SMILES | 4 GB | 3 GB |
| `cls` | checks that a crop is a structure | 2.5 GB | 1 GB |
| `chem` | checks the SMILES, adds names | 1.5 GB | 0.4 GB |

For a laptop or a small server, one of each is enough:

```bash
SEG_REPLICAS=1
OCSR_REPLICAS=1
CLS_REPLICAS=1
WORKER_MAX_JOBS=2
RENDER_CONCURRENCY=1
```

The decimer.ai server runs 6 `seg`, 4 `ocsr` and 3 `cls` on 8 CPU cores. The threads and CPU limits of each replica are set next to the counts (`SEG_TF_INTRAOP_THREADS`, `SEG_CPUS` and so on); the comments in `deploy/.env.example` explain how they go together.

## Change the port

The app is served on `127.0.0.1:8090`, so only your own machine can reach it. Change the port with `EDGE_PORT` in `deploy/.env` and run `$DC up -d edge`. To serve it to other machines, put your own web server (with HTTPS) in front of that port: see [Reverse proxy and TLS](https://github.com/Steinbeck-Lab/DECIMER.ai/blob/main/deploy/README.md#reverse-proxy-and-tls) in the deployment guide.

## Change the limits (10 pages, 20 structures, 100 MB)

decimer.ai limits each upload to 10 PDF pages, 20 structures and 100 MB, so that one visitor cannot block everyone else. On your own copy you can raise them. The server reads them from `deploy/.env`:

```bash
MAX_PDF_PAGES=10
MAX_STRUCTURES=20
MAX_UPLOAD_MB=100            # the web server's upload limit follows this value
MAX_ACTIVE_JOBS_PER_IP=2
```

The web app shows the limits and checks the file size before it uploads. Its numbers are in `web/src/api/contract.ts` (`LIMITS`). Change them there too, then rebuild the app: `$DC build edge && $DC up -d edge`.

More pages and structures need more time and memory per job. Raise the replicas as well if several people use your copy.

## What runs inside

| Part | Folder | Built on |
|---|---|---|
| Web app | `web/` | React, Mantine, [Ketcher](https://github.com/epam/ketcher) |
| Job API and worker | `api/` | FastAPI, arq, Redis, RDKit |
| Segmentation | `services/seg` | [DECIMER Segmentation](https://github.com/Kohulan/DECIMER-Image-Segmentation) |
| Recognition | `services/ocsr` | [DECIMER Image Transformer](https://github.com/Kohulan/DECIMER-Image_Transformer) |
| Classifier | `services/cls` | [DECIMER Image Classifier](https://github.com/Steinbeck-Lab/DECIMER-Image-Classifier) |
| Chemistry and names | `services/chem` | RDKit, CDK, Orthonym |
| Web server | `deploy/` | nginx |

Every change to a model, TensorFlow, RDKit or CDK is tested against a golden paper before it reaches decimer.ai: see [`golden/README.md`](https://github.com/Steinbeck-Lab/DECIMER.ai/blob/main/golden/README.md). You can run the same check on your own copy with `golden/smoke.sh`.

The full deployment guide (updates, backups, error reports, uptime check) is [`deploy/README.md`](https://github.com/Steinbeck-Lab/DECIMER.ai/blob/main/deploy/README.md).

## License and citation

The code is MIT licensed. If DECIMER.ai helps your research, please cite:

> Rajan, K., Brinkhaus, H. O., Agea, M. I., Zielesny, A. & Steinbeck, C. DECIMER.ai: an open platform for automated optical chemical structure identification, segmentation and recognition in scientific publications. *Nature Communications* 14, 5045 (2023). https://doi.org/10.1038/s41467-023-40782-0

Questions and problems: [open an issue](https://github.com/Steinbeck-Lab/DECIMER.ai/issues).
