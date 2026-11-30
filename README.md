<div align="center">
  <img src="./image/Tom-rib.png" width="100%" alt="Tom Ribero — Administrateur Systèmes, Réseaux et Sécurité" />
</div>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&pause=1400&color=3FB950&center=true&vCenter=true&width=720&lines=Administrateur+Syst%C3%A8mes%2C+R%C3%A9seaux+%26+S%C3%A9curit%C3%A9;Alternance+de+3+ans+d%C3%A8s+septembre+2027;Admin+sys+%26+r%C3%A9seaux+%E2%86%92+Cloud+%2F+SysOps+%E2%86%92+DevOps" alt="Administrateur Systèmes, Réseaux et Sécurité — alternance de 3 ans dès septembre 2027" />
</p>

<p align="center">
  <a href="https://tom-rib.github.io/Portfolio/"><img src="https://img.shields.io/badge/portfolio-3fb950?style=for-the-badge&logo=githubpages&logoColor=0b0f14&labelColor=11161d" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/tom-ribero-462ba2339"><img src="https://img.shields.io/badge/linkedin-39c5cf?style=for-the-badge&logo=linkedin&logoColor=0b0f14&labelColor=11161d" alt="LinkedIn" /></a>
  <a href="mailto:tom.ribero@laplateforme.io"><img src="https://img.shields.io/badge/mail-d29922?style=for-the-badge&logo=maildotru&logoColor=0b0f14&labelColor=11161d" alt="Mail" /></a>
  <img src="https://img.shields.io/badge/Marseille-8b98a8?style=for-the-badge&logo=googlemaps&logoColor=0b0f14&labelColor=11161d" alt="Marseille, France" />
</p>

<br>

<img src="./image/banners/whoami.svg" width="100%" alt="$ whoami" />

Je construis et documente des infrastructures de bout en bout : provisionnement Terraform,
automatisation Ansible, clusters Kubernetes, chaînes CI/CD, cloud AWS et sécurisation des identités.

Chaque projet ci-dessous est monté en labo, testé en panne réelle, puis documenté pour être
rejouable par quelqu'un d'autre. C'est ce que je cherche à faire en entreprise.

|  |  |
|---|---|
| **Recherche** | Alternance de **3 ans** dès septembre 2027 |
| **Prochaine étape** | Cycle d'ingénieur, spé administration systèmes, réseaux & cybersécurité — *école en cours de recherche* |
| **Formation** | Bachelor IT — La Plateforme, Marseille (2024–2027, titre RNCP niveau 6) |
| **Cap** | Admin sys & réseaux → Cloud / SysOps → DevOps |

<br>

<img src="./image/banners/projets.svg" width="100%" alt="$ ls -la ~/projets" />

<table>
<tr>
<td width="50%" valign="top">

**[conformite-nis2](https://github.com/Tom-rib/NIS2)** · `terminé`

Mise en conformité NIS2 d'une régie des eaux qualifiée « entité essentielle » : analyse d'écart,
architecture segmentée IT/OT, chronologie de crise et notifications 24 h / 72 h / 1 mois.

<sub>NIS2 · Gouvernance · VLAN · Pare-feu · VPN</sub>

</td>
<td width="50%" valign="top">

**[terraform-lab-cyber](https://github.com/Tom-rib/Terraform)** · `terminé`

Un seul `terraform apply` clone deux VM Debian 12 sous VMware, les configure par SSH,
puis scanne la cible depuis la machine attaquante. Aucun secret dans le dépôt.

<sub>Terraform · IaC · VMware · Ansible · nmap</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[ansible-hardening](https://github.com/Tom-rib/Ansible)** · `terminé`

Administration sans agent d'une flotte Linux hétérogène : durcissement SSH/UFW/PAM,
logs centralisés via Filebeat, secrets chiffrés avec Vault, réponse à incident.

<sub>Ansible · Jinja2 · UFW · Filebeat · Vault</sub>

</td>
<td width="50%" valign="top">

**[kubernetes-k3s](https://github.com/Tom-rib/kubernetes)** · `terminé`

Cluster K3S sur 3 VM Debian : applications conteneurisées avec replicas, stockage
persistant, ConfigMaps/Secrets, RBAC et déploiements Helm.

<sub>Kubernetes · K3S · Helm · RBAC</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[github-actions-ci-cd](https://github.com/Tom-rib/Github_Action_CI-CD)** · `terminé`

Chaîne CI/CD sécurisée : seul un build vert déclenche le déploiement Ansible.
Clés en GitHub Secrets, `ssh-agent` sans écriture disque, inventaire éphémère.

<sub>GitHub Actions · Bash · Ansible · Nginx · SSH</sub>

</td>
<td width="50%" valign="top">

**[architecte-aws](https://github.com/Tom-rib/Architecte_AWS)** · `terminé`

Neuf paliers progressifs, de l'instance isolée jusqu'à l'orchestration de traitements
serverless et aux conteneurs managés.

<sub>AWS · EC2 · S3 · RDS · Lambda · ECS/Fargate</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[ad-enterprise](https://github.com/Tom-rib/ad-enterprise)** · `terminé`

Sécurisation d'une infrastructure d'identités Entra ID, structurée selon le modèle
en tiers pour cloisonner les comptes à privilèges.

<sub>Entra ID · PowerShell 7 · Graph · MFA · IAM</sub>

</td>
<td width="50%" valign="top">

**[Le reste du labo](https://github.com/Tom-rib?tab=repositories)**

Virtualisation comparée, stockage TrueNAS, bastion d'accès Guacamole, analyse réseau
Wireshark, déploiement PXE, électronique embarquée.

<sub>46 dépôts publics</sub>

</td>
</tr>
</table>

<br>

<img src="./image/banners/competences.svg" width="100%" alt="$ cat competences.txt" />

<p align="center">
  <img src="https://skillicons.dev/icons?i=linux,debian,redhat,windows,bash,powershell,python,ansible,terraform,kubernetes,docker,aws,githubactions,nginx,mysql,git&theme=dark&perline=8" alt="Stack technique" />
</p>

**`systemes_reseaux`** — Debian/Ubuntu, Rocky Linux, Windows Server, DNS, DHCP, LDAP, NFS, SSH/SFTP, VPN, segmentation réseau

**`conteneurs_orchestration`** — Kubernetes (K3S), Helm, RBAC, Docker, Docker Swarm, stockage persistant

**`virtualisation_cloud`** — AWS (EC2, S3, RDS, Lambda, CloudWatch, ECS/Fargate), VMware, Proxmox VE, Hyper-V, XCP-ng

**`automatisation_scripts`** — Terraform, Ansible (rôles, Vault), CI/CD GitHub Actions, Bash, PowerShell 7, Microsoft Graph, Python

**`securite`** — Durcissement Linux (SSH, UFW, PAM), MFA et accès conditionnel, gestion des secrets, centralisation de logs, réponse à incident, nmap, Wireshark

**`programmation`** — Python 3, Bash, PowerShell, C/C++ embarqué, HTML/CSS

<br>

<img src="./image/banners/formation.svg" width="100%" alt="$ history --formation" />

```console
2027 → 2030   Cycle d'ingénieur — Administration systèmes, réseaux et cybersécurité
              École en cours de recherche · alternance dès septembre 2027

2024 → 2027   Bachelor IT — Administrateur Systèmes, Réseaux et Sécurité   [en cours]
              La Plateforme, Marseille · titre RNCP niveau 6

2014          BTS Systèmes Électroniques                                   [obtenu]
              Lycée du Rempart, Marseille

2014          Habilitation électrique BR                                   [obtenue]
```

<br>

<img src="./image/banners/roadmap.svg" width="100%" alt="$ cat roadmap.md" />

Aucune certification obtenue à ce jour. Celles que je prépare, dans l'ordre :

| | Certification | Pourquoi |
|---|---|---|
| `01` | **RHCSA** | Formalise l'administration Linux pratiquée sur tous mes projets |
| `02` | **Cisco CCNA** | Consolide le réseau : routage, commutation, sécurité |
| `03` | **AZ-800** | Prolonge mes projets Active Directory et Entra ID |
| `04` | **AWS Solutions Architect Associate** | Valide le socle cloud du projet Architecte AWS |

<br>

<img src="./image/banners/contact.svg" width="100%" alt="$ ssh contact@tom-ribero" />

Disponible pour une alternance de 3 ans à partir de septembre 2027, en région marseillaise.
Le plus simple reste le mail.

<p align="center">
  <a href="mailto:tom.ribero@laplateforme.io"><img src="https://img.shields.io/badge/tom.ribero@laplateforme.io-d29922?style=for-the-badge&logo=maildotru&logoColor=0b0f14&labelColor=11161d" alt="Mail" /></a>
  <a href="https://linkedin.com/in/tom-ribero-462ba2339"><img src="https://img.shields.io/badge/tom--ribero-39c5cf?style=for-the-badge&logo=linkedin&logoColor=0b0f14&labelColor=11161d" alt="LinkedIn" /></a>
  <a href="https://tom-rib.github.io/Portfolio/"><img src="https://img.shields.io/badge/tom--rib.github.io%2FPortfolio-3fb950?style=for-the-badge&logo=githubpages&logoColor=0b0f14&labelColor=11161d" alt="Portfolio" /></a>
</p>
