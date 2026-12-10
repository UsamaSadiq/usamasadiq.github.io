---
# the default layout is 'page'
icon: fas fa-code
order: 2
---

<style>
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin: 2rem 0;
}

.project-card {
  background: var(--card-bg);
  border: 1px solid var(--card-border-color);
  border-radius: 12px;
  padding: 1.5rem;
  transition: all 0.3s ease;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  position: relative;
  overflow: hidden;
}

.project-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
  border-color: var(--link-color);
}

.project-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
}

.project-header {
  display: flex;
  align-items: center;
  margin-bottom: 1rem;
}

.project-icon {
  font-size: 1.5rem;
  margin-right: 0.75rem;
  color: var(--link-color);
}

.project-title {
  margin: 0;
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--heading-color);
}

.project-description {
  color: var(--text-muted-color);
  margin-bottom: 1rem;
  line-height: 1.6;
}

.project-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}

.tech-tag {
  background: var(--tag-bg);
  color: var(--tag-color);
  padding: 0.25rem 0.75rem;
  border-radius: 16px;
  font-size: 0.875rem;
  font-weight: 500;
}

.project-actions {
  display: flex;
  gap: 0.75rem;
  margin-top: auto;
}

.project-btn {
  padding: 0.5rem 1rem;
  border-radius: 6px;
  text-decoration: none;
  font-weight: 500;
  transition: all 0.2s ease;
  text-align: center;
  flex: 1;
}

.project-btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.project-btn-primary:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
  color: white;
  text-decoration: none;
}

.project-btn-secondary {
  background: transparent;
  border: 1px solid var(--card-border-color);
  color: var(--text-color);
}

.project-btn-secondary:hover {
  background: var(--button-bg);
  color: var(--text-color);
  text-decoration: none;
}

.project-status {
  position: absolute;
  top: 1rem;
  right: 1rem;
  padding: 0.25rem 0.5rem;
  background: #10b981;
  color: white;
  border-radius: 12px;
  font-size: 0.75rem;
  font-weight: 600;
}

.project-status-flag {
  background: #f59e0b;
}

/* Dark mode adjustments */
[data-mode="dark"] .project-card {
  --card-bg: #1e1e2e;
  --card-border-color: #313244;
  --tag-bg: #313244;
  --tag-color: #cdd6f4;
  --button-bg: #313244;
}

[data-mode="light"] .project-card {
  --card-bg: #ffffff;
  --card-border-color: #e5e7eb;
  --tag-bg: #f3f4f6;
  --tag-color: #374151;
  --button-bg: #f9fafb;
}

@media (max-width: 768px) {
  .projects-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .project-actions {
    flex-direction: column;
  }
}

.section-heading {
  margin-top: 3rem;
  margin-bottom: 1.5rem;
  padding-bottom: 0.5rem;
  border-bottom: 2px solid var(--card-border-color);
  font-size: 1.5rem;
  font-weight: 600;
}
</style>

# My Projects

A selection of work I have led or owned, organized by impact. The flagship Open edX and cloud work below reflects my day-to-day engineering. Side projects are kept at the bottom. For the packages I maintain, see [Maintaining](/maintaining/); for talks, see [Talks](/talks/).

<div class="section-heading">Open edX Ecosystem</div>
<div class="projects-grid">

  <div class="project-card" style="grid-column: 1 / -1;">
    <div class="project-status project-status-flag">Flagship</div>
    <div class="project-header">
      <div class="project-icon">📈</div>
      <h3 class="project-title">OSSvitals: repository health for open-source organizations</h3>
    </div>
    <p class="project-description">
      A public dashboard that grades every repository in a GitHub organisation on nine health metrics, every day, with every weight and threshold published. Each organisation is a tenant with its own scoring configuration. Open edX, with 169 repositories, was the first tenant; Moneta, a drift tracker for Pressingly's forks, is the second; Necoz, a small open-source community building TypeScript and Rust developer tools, is the first open-source community beyond Open edX. I rebuilt the Open edX Repo Health checks and built OSSvitals on top of them. Repo Health itself was started by Jeremy Bowman and the edX Architecture team, and the upgrade waves behind it were carried by the Arbisoft BOM squad.
    </p>
    <ul>
      <li><strong>Problem:</strong> more than 150 repositories upgrade in step, but the map of how they depend on each other lived in people's heads.</li>
      <li><strong>Design:</strong> three GitHub Actions workflows (run checks, compute scores, flag stale data) feeding a static site. No runtime API calls, so no rate limits and no tokens in the browser.</li>
      <li><strong>Finding:</strong> the first thing it showed was that more than half of the automated upgrade bot's pull requests were closed without merging.</li>
      <li><strong>Views:</strong> overview and grades, At Risk, Upgrades by migration wave, and a redundant PR view for the Maintenance Working Group.</li>
      <li><strong>Community dashboard:</strong> for Necoz the dashboard opens on activity rather than grades: pull requests, first-reply times for newcomers and every good first issue across the org, in Necoz's own colours, cats and slogans, published after its maintainer reviewed a private preview.</li>
      <li><strong>Agents:</strong> the same data is served read-only over the Model Context Protocol at <code>mcp.ossvitals.org</code>, with a Claude Code skill that turns one failing check into one validated draft PR.</li>
      <li><strong>Talk:</strong> co-presented the original Repo Health Dashboard at Open edX Conference 2024 with Muhammad Soban Javed; presented the OSSvitals toolkit at AI Tinkerers Lahore in October 2026.</li>
    </ul>
    <div class="project-tech">
      <span class="tech-tag">Python</span>
      <span class="tech-tag">TypeScript</span>
      <span class="tech-tag">pytest</span>
      <span class="tech-tag">GitHub Actions</span>
      <span class="tech-tag">Cloudflare</span>
      <span class="tech-tag">MCP</span>
    </div>
    <div class="project-actions">
      <a href="https://ossvitals.org" class="project-btn project-btn-primary" target="_blank" rel="noopener">🚀 ossvitals.org</a>
      <a href="https://openedx.ossvitals.org" class="project-btn project-btn-secondary" target="_blank" rel="noopener">📊 Open edX Dashboard</a>
      <a href="https://necoz.ossvitals.org" class="project-btn project-btn-secondary" target="_blank" rel="noopener">😺 Necoz Dashboard</a>
      <a href="/posts/open-edx-repo-health-dashboard/" class="project-btn project-btn-secondary">📖 Read the Story</a>
      <a href="https://github.com/UsamaSadiq/OSSvitals" class="project-btn project-btn-secondary" target="_blank" rel="noopener">💻 Source</a>
    </div>
  </div>

  <div class="project-card">
    <div class="project-header">
      <div class="project-icon">📨</div>
      <h3 class="project-title">Open edX Event-Bus External Grading</h3>
    </div>
    <p class="project-description">
      Technical lead on the Axim-funded (FC-73) move of external grading from XQueue HTTP polling to Open edX event-bus signals. Took over a stalled cross-organisation effort, shipped the backward-compatible signals, viewsets and tests in edx-submissions, released in the Ulmo release and published to PyPI, and wrote the testing guide that community members used to validate it independently.
    </p>
    <div class="project-tech">
      <span class="tech-tag">Python</span>
      <span class="tech-tag">Django</span>
      <span class="tech-tag">Open edX Events</span>
      <span class="tech-tag">Kafka</span>
    </div>
    <div class="project-actions">
      <a href="https://github.com/openedx/edx-submissions/pull/319" class="project-btn project-btn-primary" target="_blank" rel="noopener">🔀 Merged PR</a>
      <a href="https://pypi.org/project/edx-submissions/" class="project-btn project-btn-secondary" target="_blank" rel="noopener">📦 On PyPI</a>
    </div>
  </div>

  <div class="project-card">
    <div class="project-header">
      <div class="project-icon">🐍</div>
      <h3 class="project-title">Python 3.12 Platform Upgrade</h3>
    </div>
    <p class="project-description">
      Coordinated the Python 3.12 migration across Open edX and upgraded ten services myself. Audited dependencies, submitted upstream patches, rebuilt Docker images, and coordinated staggered rollouts across distributed teams.
    </p>
    <div class="project-tech">
      <span class="tech-tag">Python 3.12</span>
      <span class="tech-tag">Docker</span>
      <span class="tech-tag">Codemods</span>
      <span class="tech-tag">CI/CD</span>
    </div>
  </div>

  <div class="project-card">
    <div class="project-header">
      <div class="project-icon">🧩</div>
      <h3 class="project-title">Django Ecosystem Upgrade</h3>
    </div>
    <p class="project-description">
      Part of the Arbisoft squad that carried the Django 3.2 and 4.2 upgrades across Open edX. Wrote reusable codemods and repo-tools scripts, and did thirteen of the Django 4.2 PRs in a wave shared across the team.
    </p>
    <div class="project-tech">
      <span class="tech-tag">Django 4.2</span>
      <span class="tech-tag">Python</span>
      <span class="tech-tag">Refactoring</span>
      <span class="tech-tag">Code Review</span>
    </div>
  </div>

  <div class="project-card">
    <div class="project-header">
      <div class="project-icon">🔄</div>
      <h3 class="project-title">CI/CD Revamp and GitHub Actions Migration</h3>
    </div>
    <p class="project-description">
      Replaced legacy Jenkins, CircleCI, and Travis CI pipelines with GitHub Actions across the Open edX ecosystem. Built self-hosted autoscaling runners on AWS EKS with Kubernetes, HPA, and cluster autoscaler.
    </p>
    <div class="project-tech">
      <span class="tech-tag">GitHub Actions</span>
      <span class="tech-tag">AWS EKS</span>
      <span class="tech-tag">Kubernetes</span>
      <span class="tech-tag">HPA</span>
      <span class="tech-tag">Helm</span>
    </div>
  </div>

</div>

<div class="section-heading">Current Work: Pressingly FOSS</div>
<p>Moneta is Pressingly's self-hosted bundle of open-source applications (Outline, Plane, Penpot, SurfSense, Twenty CRM) that replaces enterprise software for small and medium businesses. My work centers on identity, AI tooling, deployment topology and release engineering across the bundle.</p>
<div class="projects-grid">

  <div class="project-card">
    <div class="project-status project-status-flag">Featured</div>
    <div class="project-header">
      <div class="project-icon">🔐</div>
      <h3 class="project-title">mpass-auth-proxy</h3>
    </div>
    <p class="project-description">
      The unified corporate SSO integration layer for the Pressingly FOSS bundle. Enforces corporate_id claim validation across authentication middleware in Twenty, Plane, Outline, Penpot, and SurfSense. Bypasses Cognito hosted UI for federated IdPs.
    </p>
    <div class="project-tech">
      <span class="tech-tag">Python</span>
      <span class="tech-tag">OAuth</span>
      <span class="tech-tag">OpenID Connect</span>
      <span class="tech-tag">Cognito</span>
      <span class="tech-tag">SSO</span>
    </div>
  </div>

  <div class="project-card">
    <div class="project-header">
      <div class="project-icon">🤖</div>
      <h3 class="project-title">MCP server extensions</h3>
    </div>
    <p class="project-description">
      Built the Outline Model Context Protocol (MCP) server on an MIT-licensed tool set and extended the Plane and SurfSense servers for production: mPass single sign-on, a stateless execute-tool proxy, tool filtering and hardening, so AI tools can work with these services directly.
    </p>
    <div class="project-tech">
      <span class="tech-tag">MCP</span>
      <span class="tech-tag">Python</span>
      <span class="tech-tag">OAuth</span>
      <span class="tech-tag">AI Tooling</span>
    </div>
  </div>

  <div class="project-card">
    <div class="project-header">
      <div class="project-icon">🚀</div>
      <h3 class="project-title">foss-sandbox to foss-main Promotion Pipeline</h3>
    </div>
    <p class="project-description">
      Implemented the gated promotion path for staging-to-production releases across the Pressingly FOSS bundle, standardizing how changes move from sandboxes to production.
    </p>
    <div class="project-tech">
      <span class="tech-tag">CI/CD</span>
      <span class="tech-tag">GitHub Actions</span>
      <span class="tech-tag">Release Engineering</span>
    </div>
  </div>

</div>

<div class="section-heading">Past Engagement: Cloud and Platform</div>
<div class="projects-grid">

  <div class="project-card">
    <div class="project-status">Completed</div>
    <div class="project-header">
      <div class="project-icon">☁️</div>
      <h3 class="project-title">Commercial AI Document Validation Platform</h3>
    </div>
    <p class="project-description">
      Was Senior Cloud Architect and DevOps Lead for a cloud-native AWS-based AI document validation system (client name private). Owned infrastructure topology, multi-environment CI/CD, and AWS service selection.
    </p>
    <div class="project-tech">
      <span class="tech-tag">AWS Lambda</span>
      <span class="tech-tag">RDS</span>
      <span class="tech-tag">Aurora</span>
      <span class="tech-tag">ECS</span>
      <span class="tech-tag">Docker</span>
      <span class="tech-tag">CI/CD</span>
    </div>
  </div>

</div>

<div class="section-heading">Internal Tooling</div>
<div class="projects-grid">

  <div class="project-card">
    <div class="project-status">Internal</div>
    <div class="project-header">
      <div class="project-icon">🧰</div>
      <h3 class="project-title">Agent Skills for Engineering Admin</h3>
    </div>
    <p class="project-description">
      Authored a toolkit of Claude Agent Skills that automates recurring engineering paperwork, such as drafting self-reviews and reconstructing daily time logs from existing work history across chat, source control, email and ticketing. Built to the open Agent Skills standard and usable in Claude Code, Cowork and Cursor. Private to the organisation, so there is no public link.
    </p>
    <div class="project-tech">
      <span class="tech-tag">Claude Skills</span>
      <span class="tech-tag">MCP</span>
      <span class="tech-tag">Automation</span>
      <span class="tech-tag">Developer Productivity</span>
    </div>
  </div>

</div>

<div class="section-heading">Side Projects</div>
<div class="projects-grid">

  <div class="project-card">
    <div class="project-status">Live Demo</div>
    <div class="project-header">
      <div class="project-icon">✍️</div>
      <h3 class="project-title">Sign a PDF</h3>
    </div>
    <p class="project-description">
      A free, private PDF signing tool that runs entirely in the browser. Choose a PDF from your device, type text anywhere on the page, draw your signature or use a photo of it, preview the final document and download it. Files are never uploaded to a server, and there is no sign-up.
    </p>
    <div class="project-tech">
      <span class="tech-tag">TypeScript</span>
      <span class="tech-tag">Vite</span>
      <span class="tech-tag">pdf.js</span>
      <span class="tech-tag">pdf-lib</span>
    </div>
    <div class="project-actions">
      <a href="https://usamasadiq.us/sign-a-pdf/" class="project-btn project-btn-primary" target="_blank" rel="noopener">🚀 Launch App</a>
      <a href="/posts/sign-pdf-online-free-without-uploading/" class="project-btn project-btn-secondary">📖 Read the Story</a>
      <a href="https://github.com/UsamaSadiq/sign-a-pdf" class="project-btn project-btn-secondary" target="_blank" rel="noopener">💻 Source</a>
    </div>
  </div>

  <div class="project-card">
    <div class="project-status">Live Demo</div>
    <div class="project-header">
      <div class="project-icon">⚡</div>
      <h3 class="project-title">Flashmaster</h3>
    </div>
    <p class="project-description">
      Interactive learning application built with React and TypeScript. Practice programming concepts through dynamic flashcards covering Python, JavaScript, React, and more technologies.
    </p>
    <div class="project-tech">
      <span class="tech-tag">React</span>
      <span class="tech-tag">TypeScript</span>
      <span class="tech-tag">JSON</span>
      <span class="tech-tag">CSS3</span>
    </div>
    <div class="project-actions">
      <a href="/projects/flashmaster/" class="project-btn project-btn-primary">🚀 Launch App</a>
      <a href="/posts/flashmaster-learning-app/" class="project-btn project-btn-secondary">📖 Read More</a>
    </div>
  </div>

  <div class="project-card">
    <div class="project-header">
      <div class="project-icon">🔍</div>
      <h3 class="project-title">edX Institution Scraper</h3>
    </div>
    <p class="project-description">
      Advanced Python web scraper that extracts course information from edX institutions using Selenium WebDriver. Features dynamic content handling, robust element selection, incremental CSV export, and comprehensive error recovery for educational research and analytics.
    </p>
    <div class="project-tech">
      <span class="tech-tag">Python</span>
      <span class="tech-tag">Selenium</span>
      <span class="tech-tag">Pandas</span>
      <span class="tech-tag">Web Scraping</span>
    </div>
    <div class="project-actions">
      <a href="/posts/edx-institution-course-scraper/" class="project-btn project-btn-primary">📖 Read Blog Post</a>
      <a href="/projects/edx-scraper/" class="project-btn project-btn-secondary">💻 View Source</a>
    </div>
  </div>

</div>
