<div align="center">

# Evans NZATI
### `Backend` · `Infra` · `Sécurité` · `Agents IA`

**L'ingénierie qu'on ne voit pas — celle qui doit juste tenir.**
<br/>Discret par design, fiable par obsession.

<p>
<img src="https://img.shields.io/badge/Gabon-%F0%9F%87%AC%F0%9F%87%A6-0D1117?style=for-the-badge&labelColor=0D1117&color=F59E0B" alt="Gabon"/>
<img src="https://img.shields.io/badge/En_production-24%2F7-0D1117?style=for-the-badge&labelColor=0D1117&color=F59E0B" alt="En production"/>
<img src="https://img.shields.io/badge/AWS-en_route_(CLF--C02)-0D1117?style=for-the-badge&logo=amazonaws&logoColor=F59E0B&labelColor=0D1117&color=F59E0B" alt="AWS"/>
<img src="https://komarev.com/ghpvc/?username=evans-intech&label=vues&color=F59E0B&style=for-the-badge" alt="Vues"/>
</p>
<p>
<img src="https://img.shields.io/badge/2212-contributions_%2F_an-0D1117?style=for-the-badge&logo=github&logoColor=0D1117&labelColor=F59E0B&color=0D1117" alt="2160 contributions"/>
<img src="https://img.shields.io/badge/1_300%2B-commits_en_prod-0D1117?style=for-the-badge&logo=git&logoColor=F59E0B&labelColor=0D1117&color=F59E0B" alt="commits"/>
</p>

</div>

<table>
<tr>
<td width="210" valign="top" align="center">
<img src="https://avatars.githubusercontent.com/evans-intech" width="180" style="border-radius:14px" alt="Evans NZATI"/>
</td>
<td valign="middle">

<pre>
<b>evans@production</b>
──────────────────────────────────
 ❯ user      Evans NZATI
 ❯ role      Backend · Infra · Security · AI
 ❯ os        Production · Linux · Docker
 ❯ stack     TypeScript · Next.js · NestJS
             PostgreSQL · Redis · Prisma
 ❯ infra     Cloudflare · Coolify · CI/CD · S3/MinIO
 ❯ ai        Claude agents · FinOps
 ❯ focus     performance · reliability · cost
 ❯ uptime    shipping daily — since 2026
 ❯ location  Gabon 🇬🇦
</pre>

</td>
</tr>
</table>

---

## ❯ `stack`

| Domaine | Outils |
|---|---|
| **Backend & Data** | ![TypeScript](https://img.shields.io/badge/-TypeScript-0D1117?style=flat-square&logo=typescript&logoColor=F59E0B) ![Node](https://img.shields.io/badge/-Node.js-0D1117?style=flat-square&logo=nodedotjs&logoColor=F59E0B) ![NestJS](https://img.shields.io/badge/-NestJS-0D1117?style=flat-square&logo=nestjs&logoColor=F59E0B) ![Next.js](https://img.shields.io/badge/-Next.js-0D1117?style=flat-square&logo=nextdotjs&logoColor=F59E0B) ![Prisma](https://img.shields.io/badge/-Prisma-0D1117?style=flat-square&logo=prisma&logoColor=F59E0B) |
| **Bases & Cache** | ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-0D1117?style=flat-square&logo=postgresql&logoColor=F59E0B) ![Redis](https://img.shields.io/badge/-Redis-0D1117?style=flat-square&logo=redis&logoColor=F59E0B) ![Prisma](https://img.shields.io/badge/-Prisma_ORM-0D1117?style=flat-square&logo=prisma&logoColor=F59E0B) |
| **Infra & DevOps** | ![Docker](https://img.shields.io/badge/-Docker-0D1117?style=flat-square&logo=docker&logoColor=F59E0B) ![Cloudflare](https://img.shields.io/badge/-Cloudflare-0D1117?style=flat-square&logo=cloudflare&logoColor=F59E0B) ![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-0D1117?style=flat-square&logo=githubactions&logoColor=F59E0B) ![Linux](https://img.shields.io/badge/-Linux-0D1117?style=flat-square&logo=linux&logoColor=F59E0B) ![Caddy](https://img.shields.io/badge/-Caddy-0D1117?style=flat-square&logo=caddy&logoColor=F59E0B) |
| **Stockage objet** | ![Amazon S3](https://img.shields.io/badge/-Amazon_S3-0D1117?style=flat-square&logo=amazons3&logoColor=F59E0B) ![MinIO](https://img.shields.io/badge/-MinIO-0D1117?style=flat-square&logo=minio&logoColor=F59E0B) |
| **Sécurité** | ![RBAC](https://img.shields.io/badge/-RBAC-0D1117?style=flat-square&logo=keycloak&logoColor=F59E0B) ![JWT](https://img.shields.io/badge/-JWT-0D1117?style=flat-square&logo=jsonwebtokens&logoColor=F59E0B) ![AES--256--GCM](https://img.shields.io/badge/-AES--256--GCM-0D1117?style=flat-square&logo=letsencrypt&logoColor=F59E0B) ![Backups](https://img.shields.io/badge/-Backups_%2B_PITR-0D1117?style=flat-square&logo=postgresql&logoColor=F59E0B) |
| **IA & Agents** | ![Claude](https://img.shields.io/badge/-Claude-0D1117?style=flat-square&logo=anthropic&logoColor=F59E0B) ![Agents](https://img.shields.io/badge/-Agents_tooling-0D1117?style=flat-square&logo=openaigym&logoColor=F59E0B) ![Prompt](https://img.shields.io/badge/-Prompt_engineering-0D1117?style=flat-square&logo=probot&logoColor=F59E0B) |

---

## ❯ `ce-que-je-fais-tourner`

```yaml
infrastructure:
  - Cloudflare en Full (strict) : TLS, CDN, pare-feu applicatif
  - Déploiements conteneurisés (Docker) + CI/CD vers plusieurs serveurs
  - Stockage objet S3 (prod) / MinIO (dev) : fichiers, images, documents
  - Sauvegardes automatiques chiffrées, hors-site, restauration testée

performance:
  - Cache Redis sur les chemins chauds, requêtes et index soignés
  - Payloads maîtrisés, polling → temps réel là où ça compte

agents_ia:
  - Agents IA qui prennent la commande en autonomie (WhatsApp / Messenger)
  - Dispatch intelligent des commandes aux livreurs
  - FinOps IA : cache + routage de modèles → le coût sous contrôle

backend_&_system_design:
  - ERP multi-pays en production : stocks, caisses, livraison, compta
  - Modèles de données solides, invariants argent/stock garantis
  - APIs pour apps mobiles (livreur, caisse, client)

securite:
  - Audit RBAC (permissions globales + par magasin)
  - Secrets chiffrés au repos (AES-256-GCM), master hors base
  - Durcissement des points d'entrée, moindre privilège
```

---

## ❯ `impact`

| Métrique | Détail |
|---|---|
| **2212 contributions / an** | activité soutenue, en continu |
| **Multi-pays en production** | plateforme servie sur plusieurs pays |
| **Agents IA en prod · 24/7** | prise de commande automatisée |
| **Coûts IA maîtrisés** | cache + routage de modèles |
| **Sécurité** | RBAC · secrets chiffrés · PITR |
| **Livraison continue** | staging → prod, chaque jour |

---

## ❯ `activité`

<div align="center">
<img src="./github-metrics.svg" alt="Activité GitHub — calendrier de contributions 3D isométrique" width="100%"/>
</div>

---

## ❯ `principes`

- **Le réel d'abord.** Chaque ligne répond à un besoin du terrain, pas à une mode.
- **Ça doit tomber juste.** L'argent, le stock et l'uptime ne se trompent pas.
- **Discret par design.** Les détails sensibles restent à l'intérieur ; dehors, les résultats.
- **Automatiser l'ennui.** Tout ce qui se répète devient un outil.

---

## ❯ `now`

```diff
+ AWS Cloud (certification CLF-C02)
+ DevOps : CI/CD, observabilité, infra-as-code
+ NestJS & architecture backend à l'échelle
+ System design : résilience & coût
```

---

## ❯ `contact`

<p>
<a href="mailto:evans@intechgabonpro.com"><img src="https://img.shields.io/badge/Email-me_contacter-0D1117?style=for-the-badge&logo=gmail&logoColor=F59E0B&labelColor=0D1117&color=F59E0B" alt="Email"/></a>
<a href="https://www.linkedin.com/in/evans-nzati"><img src="https://img.shields.io/badge/LinkedIn-Evans_NZATI-0D1117?style=for-the-badge&logo=linkedin&logoColor=F59E0B&labelColor=0D1117&color=F59E0B" alt="LinkedIn"/></a>
<a href="https://github.com/EvansNzati007"><img src="https://img.shields.io/badge/GitHub_perso-EvansNzati007-0D1117?style=for-the-badge&logo=github&logoColor=F59E0B&labelColor=0D1117&color=F59E0B" alt="GitHub perso"/></a>
</p>



<div align="center">
<br/>
<i>« Simple dehors. Blindé dessous. »</i>
<br/><br/>
<a href="https://github.com/INTECH-GABON"><img src="https://img.shields.io/badge/INTECH-GABON-0D1117?style=for-the-badge&labelColor=0D1117&color=F59E0B" alt="INTECH GABON"/></a>
</div>
