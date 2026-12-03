# brucekomike

I build practical tooling for infrastructure, documentation, automation, and applied machine learning.

<p>
  <a href="https://github.com/brucekomike"><img src="https://img.shields.io/badge/GitHub-brucekomike-181717?style=flat-square&logo=github" alt="GitHub"></a>
  <img src="https://img.shields.io/badge/Bash-automation-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash">
  <img src="https://img.shields.io/badge/Python-data%20%26%20ML-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Docker-deployment-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

## Agent Skills

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/brucekomike/bk-skills">bk-skills</a></h3>
      <p>One rolling release bundling every skill below — CI clones each source fresh, records resolved commits for reproducibility, and ships a single install script.</p>
      <sub>GitHub Actions · rolling release · reproducible bundles</sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/brucekomike/memory-offload-skill">memory-offload</a></h3>
      <p>Keeps an agent's always-on context small: lookup memory migrates into a shared, client-neutral knowledge root with a greppable index and anchored sections; behavioral rules stay loaded.</p>
      <sub>agent memory · knowledge base · context budget</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Workspace stewardship</h3>
      <p><a href="https://github.com/brucekomike/mission-kickoff-skill">mission-kickoff</a> (state survey and task bootstrap), <a href="https://github.com/brucekomike/workspace-clean-skill">workspace-clean</a> (approved commits/merges/pushes), <a href="https://github.com/brucekomike/workspace-qa-skill">workspace-qa</a> (read-only quality pass), and <a href="https://github.com/brucekomike/push-skill">push</a> (post-feature push signal).</p>
      <sub>git stewardship · QA · approval-gated automation</sub>
    </td>
    <td width="50%" valign="top">
      <h3>Nextcloud &amp; safety</h3>
      <p><a href="https://github.com/brucekomike/deck-skill">deck</a> (kanban boards), <a href="https://github.com/brucekomike/collective-skill">collective</a> (group wikis), and <a href="https://github.com/brucekomike/repo-sanitize-skill">repo-sanitize</a> (secret/PII scanning before publication).</p>
      <sub>Nextcloud API · Deck · Collectives · sanitization</sub>
    </td>
  </tr>
</table>

## Operations and Infrastructure

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/brucekomike/om-ct">om-ct</a></h3>
      <p>Personal containerized deployment environment with service, Nginx, LDAP, FRP, backup, and documentation workflows.</p>
      <sub>Docker Compose · Nginx · LDAP · FRP</sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/brucekomike/instandhalterin">instandhalterin</a></h3>
      <p>SSH-based Ubuntu worker bootstrapper for proxies, apt, snap, Kubernetes, keys, host lists, and fleet operations.</p>
      <sub>Bash · SSH · Ubuntu · Kubernetes</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/brucekomike/mwpm">mwpm</a> / <a href="https://github.com/brucekomike/mw-skills">mw-skills</a></h3>
      <p>MediaWiki tooling for package import/export and agent-assisted page read, search, edit, and planning workflows.</p>
      <sub>MediaWiki API · Bash · curl · jq</sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/brucekomike/backup-scripts">backup-scripts</a></h3>
      <p>SSH/rsync fleet backups: scheduled unattended runs, PostgreSQL and MariaDB dumps, docker-volume capture with exclusion rules, and hermetic test suites.</p>
      <sub>SSH · rsync · cron · pg_dumpall · tests</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/brucekomike/CCT-ct">CCT-ct</a> / <a href="https://github.com/brucekomike/ct-template">ct-template</a></h3>
      <p>Reusable GitHub Actions workflows that discover Dockerfile variants, build multi-architecture images, and publish to GHCR.</p>
      <sub>GitHub Actions · Docker · GHCR · amd64/arm64</sub>
    </td>
    <td width="50%" valign="top">
      <h3>Network and service tooling</h3>
      <p><a href="https://github.com/brucekomike/frp-ct">frp-ct</a>, <a href="https://github.com/brucekomike/expand-mediawiki">MediaWiki images</a>, and <a href="https://github.com/brucekomike/nginx-log-analizer">Nginx Log Analyzer</a>.</p>
      <sub>FRP · MediaWiki · Python CLI</sub>
    </td>
  </tr>
</table>

## Frameworks and Documentation

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/brucekomike/frameworker">frameworker</a></h3>
      <p>A modular Bash framework with a loader, argument dispatch, reusable base utilities, module scaffolding, and extension support.</p>
      <sub>Bash · GNU getopt · shell modules</sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/brucekomike/vibe-station">vibe-station</a></h3>
      <p>Reproducible workstation toolchains across Ubuntu, Windows and macOS: setups in one half, development/delivery workflows and policies in the other, every page proving its install.</p>
      <sub>Sphinx · MyST · cross-platform toolchains</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/brucekomike/furo-embeded">furo-embeded</a></h3>
      <p>A Furo-based Sphinx template with embedded dark landing page, language and version selectors, and a GitHub Pages enable helper.</p>
      <sub>Sphinx · Furo · GitHub Pages</sub>
    </td>
    <td width="50%" valign="top">
      <h3>Working style</h3>
      <p>Prefer small command-line tools, reproducible containers, documented operations, and automation that works across macOS and Linux.</p>
      <sub>Automation · documentation · reproducibility</sub>
    </td>
  </tr>
</table>

<p align="center"><sub>Selected projects and experiments from the workspace. Some repositories are course, lab, or infrastructure-specific.</sub></p>
