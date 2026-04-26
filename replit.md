# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

### gene-clustering-ai (web, React + Vite)
**GeneCluster AI — Disease Analysis**: in-browser unsupervised gene-expression clustering tool. All AI runs client-side in TypeScript (no remote calls).
- ML library `src/lib/ml/`: `kmeans.ts` (k-means++ + elbow), `hac.ts` (single/complete/average/ward linkage), `dbscan.ts`, `pca.ts` (power iteration), `diffExpr.ts` (marker genes via log2 fold change), `utils.ts` (euclidean/manhattan/cosine/pearson distances, silhouette, Davies-Bouldin, normalization).
- Built-in datasets in `src/data/datasets.ts` (Leukemia ALL/AML, Breast Cancer subtypes, Brain Tumor Glioma).
- State: zustand `src/store/useStore.ts` (`dataset`, `clusteringResult`, `pcaResult`).
- Pages: `Dashboard`, `DataPage` (built-in + CSV upload via papaparse), `ClusterPage` (algorithm config + elbow), `VisualizePage` (PCA scatter + SVG heatmap), `DiagnosisPage` (confusion matrix + marker genes + report export), `AboutPage`.
- Routing: wouter with `base={import.meta.env.BASE_URL}`. Use `<Link href="..." className="...">` directly — wouter's Link renders the anchor.
