# AiTeam — Bilingual File Guide / Երկլեզու ֆայլային ուղեցույց

**Branch:** `main` · **Tracked files:** 30 · **Prepared from tree:** `8e9edd23c235d86c04a41147b30cde904711c271`

This inventory describes every file path visible in the repository tree. The role of individual modules is a file-level orientation, not a claim that every line has been audited or that the feature is production-ready.

Այս ցանկը նկարագրում է ռեպոյի ծառում տեսանելի բոլոր ֆայլերը։ Մոդուլների նկարագրությունները ֆայլի մակարդակի կողմնորոշում են, ոչ թե պնդում, որ յուրաքանչյուր տող արդեն աուդիտ է անցել կամ հնարավորությունը պատրաստ է արտադրական օգտագործման։

## File inventory / Ֆայլերի ցանկ

### `.dev.vars.example`
- **HY:** Օժանդակ կամ տվյալների ֆայլ․ դերը պետք է հաստատել հղումներով և օգտագործման կետերով։
- **EN:** Supporting or data file; its role should be confirmed from references and call sites.
- **Blob:** `c83d1549c113ffae92ce8e1ebbbf30f65169e74c` · **Bytes:** 230

### `.github/workflows/ci.yml`
- **HY:** GitHub Actions ավտոմատացման workflow՝ CI/validation/deployment քայլերով․ իրական trigger-ները և jobs-ը պետք է կարդալ ֆայլում։
- **EN:** GitHub Actions automation workflow for CI, validation, or deployment; triggers and jobs are defined in the file.
- **Blob:** `290a07952570c7c189a2b351c921b6de07241368` · **Bytes:** 362

### `.gitignore`
- **HY:** Օժանդակ կամ տվյալների ֆայլ․ դերը պետք է հաստատել հղումներով և օգտագործման կետերով։
- **EN:** Supporting or data file; its role should be confirmed from references and call sites.
- **Blob:** `342d682294c32efe3e7115728d86753ddbb3d932` · **Bytes:** 77

### `DEPLOYMENT_STATUS.md`
- **HY:** Տեխնիկական փաստաթուղթ կամ նախագծային գրառում։
- **EN:** Technical documentation or project note.
- **Blob:** `44094d853d666d3c29a831721feec5e92c3a9ec3` · **Bytes:** 3275

### `docs/ARCHITECTURE.md`
- **HY:** Տեխնիկական փաստաթուղթ կամ նախագծային գրառում։
- **EN:** Technical documentation or project note.
- **Blob:** `7ee462c0795671f58b52ef08f3aa314c27487089` · **Bytes:** 1962

### `docs/CHAT-WORKSPACE.md`
- **HY:** Տեխնիկական փաստաթուղթ կամ նախագծային գրառում։
- **EN:** Technical documentation or project note.
- **Blob:** `c0c94b81d1be0bac94c8d7ea46f3ee8a70166df4` · **Bytes:** 2830

### `functions/api/[[path]].ts`
- **HY:** Application source՝ համապատասխան JavaScript/TypeScript բաղադրիչի տրամաբանության համար։
- **EN:** Application source implementing the corresponding JavaScript/TypeScript component logic.
- **Blob:** `eb94298d4681eaf6be10fe6e482ff69fe0c690ed` · **Bytes:** 1421

### `migrations/0002_audit_logs.sql`
- **HY:** SQL schema կամ migration՝ տվյալների աղյուսակների և սահմանափակումների համար։
- **EN:** SQL schema or migration defining database tables and constraints.
- **Blob:** `ac029a442fcc1e8416d5f5a51f3f97ca53261fe3` · **Bytes:** 292

### `migrations/0003_chat_workspace.sql`
- **HY:** SQL schema կամ migration՝ տվյալների աղյուսակների և սահմանափակումների համար։
- **EN:** SQL schema or migration defining database tables and constraints.
- **Blob:** `42d520494808fe24222bca4bd7fecce91b19f106` · **Bytes:** 1259

### `migrations/0004_workspace_product.sql`
- **HY:** SQL schema կամ migration՝ տվյալների աղյուսակների և սահմանափակումների համար։
- **EN:** SQL schema or migration defining database tables and constraints.
- **Blob:** `1bebb15144edb57dcbf59a578fcac5af24436e57` · **Bytes:** 1988

### `package.json`
- **HY:** JavaScript/Node փաթեթի մանիֆեստը՝ scripts և dependencies։
- **EN:** JavaScript/Node package manifest with scripts and dependencies.
- **Blob:** `3ff04565a76eb2daa2acc8e8181793860036d41e` · **Bytes:** 696

### `public/_headers`
- **HY:** Օժանդակ կամ տվյալների ֆայլ․ դերը պետք է հաստատել հղումներով և օգտագործման կետերով։
- **EN:** Supporting or data file; its role should be confirmed from references and call sites.
- **Blob:** `3ede2fbde7b844a6a34e7ea7e453937646e4b4d1` · **Bytes:** 672

### `public/app.js`
- **HY:** Application source՝ համապատասխան JavaScript/TypeScript բաղադրիչի տրամաբանության համար։
- **EN:** Application source implementing the corresponding JavaScript/TypeScript component logic.
- **Blob:** `6cb4b3e21ea13a307b321870a0b0aeb7c665de3c` · **Bytes:** 27208

### `public/index.html`
- **HY:** HTML էջ/ձևանմուշ՝ օգտատիրոջ տեսանելի կառուցվածքի և բովանդակության համար։
- **EN:** HTML page/template defining user-visible structure and content.
- **Blob:** `3b6db8a7f6e663d64f0dc2a86165ca3f2110bd17` · **Bytes:** 20395

### `public/styles.css`
- **HY:** Օժանդակ կամ տվյալների ֆայլ․ դերը պետք է հաստատել հղումներով և օգտագործման կետերով։
- **EN:** Supporting or data file; its role should be confirmed from references and call sites.
- **Blob:** `330b18b67598af93ffedfab4630b470b78329459` · **Bytes:** 23619

### `public/workspace.js`
- **HY:** Application source՝ համապատասխան JavaScript/TypeScript բաղադրիչի տրամաբանության համար։
- **EN:** Application source implementing the corresponding JavaScript/TypeScript component logic.
- **Blob:** `738e667c531ac97b09aa5592c903eee271dee1ec` · **Bytes:** 14532

### `README.md`
- **HY:** Նախագծի պաշտոնական նկարագրությունը, նպատակը, գործարկման հրահանգները և սահմանափակումները։
- **EN:** Primary project overview, purpose, setup instructions, and limitations.
- **Blob:** `23e606d28300826b46e91a030bc851df64db1658` · **Bytes:** 8438

### `scheduler/index.ts`
- **HY:** Application source՝ համապատասխան JavaScript/TypeScript բաղադրիչի տրամաբանության համար։
- **EN:** Application source implementing the corresponding JavaScript/TypeScript component logic.
- **Blob:** `4eaf28b4e0f4cc8ec1d2e6f43a125c605fee614b` · **Bytes:** 210

### `scheduler/worker.js`
- **HY:** Application source՝ համապատասխան JavaScript/TypeScript բաղադրիչի տրամաբանության համար։
- **EN:** Application source implementing the corresponding JavaScript/TypeScript component logic.
- **Blob:** `e9d796567c72e3604ead562f4d46fb8f6bf0c470` · **Bytes:** 12451

### `scheduler/wrangler.toml`
- **HY:** Cloudflare runtime-ի նախագծային կարգավորումներ և bindings․ պարունակում է deployment-ի կոնֆիգուրացիա, ոչ թե application source։
- **EN:** Cloudflare runtime configuration and bindings; deployment configuration, not application source.
- **Blob:** `a87b6334888cc6873647cbcce38124022b3f543c` · **Bytes:** 335

### `schema.sql`
- **HY:** SQL schema կամ migration՝ տվյալների աղյուսակների և սահմանափակումների համար։
- **EN:** SQL schema or migration defining database tables and constraints.
- **Blob:** `5182107115800ec1748c5a824cf5b474b2e2f568` · **Bytes:** 5523

### `SECURITY.md`
- **HY:** Տեխնիկական փաստաթուղթ կամ նախագծային գրառում։
- **EN:** Technical documentation or project note.
- **Blob:** `d0140dff3a409d7efdd5d27dfddf318359b6ff9d` · **Bytes:** 2894

### `src/agents.ts`
- **HY:** Application source՝ համապատասխան JavaScript/TypeScript բաղադրիչի տրամաբանության համար։
- **EN:** Application source implementing the corresponding JavaScript/TypeScript component logic.
- **Blob:** `765c94fda02bb0d39a891733180f74c533140c4b` · **Bytes:** 5548

### `src/index.ts`
- **HY:** Application source՝ համապատասխան JavaScript/TypeScript բաղադրիչի տրամաբանության համար։
- **EN:** Application source implementing the corresponding JavaScript/TypeScript component logic.
- **Blob:** `a25e8f99cf72bd22a1d6676be4b9e195aa19dcd1` · **Bytes:** 19190

### `src/providers.ts`
- **HY:** Application source՝ համապատասխան JavaScript/TypeScript բաղադրիչի տրամաբանության համար։
- **EN:** Application source implementing the corresponding JavaScript/TypeScript component logic.
- **Blob:** `99d085a998055445c63eef127d516497f105310e` · **Bytes:** 1308

### `src/security.ts`
- **HY:** Application source՝ համապատասխան JavaScript/TypeScript բաղադրիչի տրամաբանության համար։
- **EN:** Application source implementing the corresponding JavaScript/TypeScript component logic.
- **Blob:** `3f39ac9db2a89684e294bae0c9dd38f1a34e8a3e` · **Bytes:** 2581

### `src/types.ts`
- **HY:** Application source՝ համապատասխան JavaScript/TypeScript բաղադրիչի տրամաբանության համար։
- **EN:** Application source implementing the corresponding JavaScript/TypeScript component logic.
- **Blob:** `659012b0a1cad945fdc89f00b04cf66c7f2c35a3` · **Bytes:** 782

### `src/workspace.ts`
- **HY:** Application source՝ համապատասխան JavaScript/TypeScript բաղադրիչի տրամաբանության համար։
- **EN:** Application source implementing the corresponding JavaScript/TypeScript component logic.
- **Blob:** `1bd52270781d9ee6dd6ef43b61086bc263e37092` · **Bytes:** 63043

### `tsconfig.json`
- **HY:** Կարգավորման ֆայլ՝ build/runtime/tooling վարքը սահմանելու համար։
- **EN:** Configuration file defining build, runtime, or tooling behavior.
- **Blob:** `e26a974f9e1dac8edf6bc188b17ed539a87ddc94` · **Bytes:** 352

### `wrangler.toml`
- **HY:** Cloudflare runtime-ի նախագծային կարգավորումներ և bindings․ պարունակում է deployment-ի կոնֆիգուրացիա, ոչ թե application source։
- **EN:** Cloudflare runtime configuration and bindings; deployment configuration, not application source.
- **Blob:** `04d14bbfd67beb1a33104af77cd39f0f4c7d3e43` · **Bytes:** 520

## Line-level documentation policy / Տողային փաստաթղթավորման կանոն

Detailed line-by-line explanations are to be added as companion documents after reading the current source. Each entry must cite physical line ranges and explain purpose, inputs, outputs, dependencies, state changes, and security-sensitive behavior in Armenian and English. Do not mechanically insert comments into lockfiles, generated/vendor code, minified files, binary artifacts, or data catalogs.

Տող առ տող բացատրությունները պետք է ավելացվեն ուղեկից փաստաթղթերով՝ սկզբնական կոդը կարդալուց հետո։ Յուրաքանչյուր գրառում պետք է նշի ֆիզիկական տողերի միջակայքը և հայերեն ու անգլերեն բացատրի նպատակը, մուտքերը, ելքերը, կախվածությունները, վիճակի փոփոխությունները և անվտանգության տեսանկյունից կարևոր վարքը։ Lock, generated/vendor, minified, binary և data ֆայլերի մեջ մեխանիկորեն մեկնաբանություններ մի ավելացրեք։