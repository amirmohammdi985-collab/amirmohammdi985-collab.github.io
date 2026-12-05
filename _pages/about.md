---
layout: default
title: Home
permalink: /

subtitle: B.Sc. Physics Student · Sharif University of Technology

selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<div class="home-hero">

  <div class="home-hero__main">

    <p class="home-eyebrow">
      THEORETICAL & MATHEMATICAL PHYSICS
      <span> / SHARIF UNIVERSITY OF TECHNOLOGY</span>
    </p>

    <h1>
      Amirreza
      <span>Mohammadi</span>
    </h1>

    <p class="home-role">
      B.Sc. Physics Student · Sharif University of Technology
    </p>

    <p class="home-intro">
      I am interested in the fundamental principles underlying
      physical theories and the mathematical structures through
      which they are expressed. My main interests are quantum
      field theory, quantum gravity, and string theory,
      particularly the roles of geometry and dualities in the
      search for a unified description of nature.
    </p>

    <div class="home-actions">
      <a href="/research/" class="home-button home-button--primary">
        Explore Research ↗
      </a>
      <a href="/projects/" class="home-button home-button--secondary">
        Selected Projects ↗
      </a>
    </div>

  </div>

  <aside class="home-feature">

    <p class="home-feature__label">CURRENT RESEARCH / 01</p>

    <h2>
      The Swampland Program
      and the Dark Dimension
    </h2>

    <p>
      My undergraduate research project, supervised by
      Prof. Amin Faraji Astaneh, examines the Swampland
      Program and the Dark Dimension scenario. I am
      interested in how quantum-gravity consistency
      conditions constrain low-energy effective field
      theories, and how the Dark Dimension proposal
      relates the small dark-energy scale to an extra
      dimension of approximately micron size and a
      tower of light states.
    </p>

    <a href="/research/">
      Read Research Overview →
    </a>

  </aside>

</div>

<section class="home-section">

  <p class="home-eyebrow">RESEARCH DIRECTIONS / 02</p>

  <h2>Areas of Interest</h2>

  <p class="home-section__intro">
    These directions are connected by a common interest
    in how quantum principles, mathematical consistency,
    and geometry shape our understanding of fundamental physics.
  </p>

  <div class="interest-grid">

    <article class="interest-card">
      <span>01</span>
      <h3>Quantum Field Theory</h3>
      <p>
        Quantum field theory, QED, renormalization, and
        effective field theory, with particular interest
        in the mathematical foundations and consistency
        of field theories.
      </p>
    </article>

    <article class="interest-card">
      <span>02</span>
      <h3>Gravitation & Spacetime</h3>
      <p>
        General relativity, spacetime geometry, and
        differential-geometric methods in gravitational
        physics.
      </p>
    </article>

    <article class="interest-card">
      <span>03</span>
      <h3>Quantum Gravity & String Theory</h3>
      <p>
        Consistent descriptions of gravity at high energies,
        the unification of fundamental interactions, and
        the role of extra dimensions.
      </p>
    </article>

    <article class="interest-card">
      <span>04</span>
      <h3>Cosmology & the Swampland</h3>
      <p>
        Quantum-gravity constraints on effective theories
        and their possible implications for extra dimensions,
        dark energy, and cosmology.
      </p>
    </article>

    <article class="interest-card">
      <span>05</span>
      <h3>Dualities & Mirror Symmetry</h3>
      <p>
        T- and S-duality, AdS/CFT, and mirror symmetry,
        particularly the connections between distinct
        geometrical descriptions and equivalent physical theories.
      </p>
    </article>

    <article class="interest-card">
      <span>06</span>
      <h3>Mathematical Physics</h3>
      <p>
        Geometry, topology, group theory, and the
        mathematical structures underlying quantum
        field theory and string theory.
      </p>
    </article>

  </div>

</section>

<section class="home-section home-work">

  <p class="home-eyebrow">SELECTED ACADEMIC WORK / 03</p>

  <h2>Selected Projects</h2>

  <p class="home-section__intro">
    A selection of academic projects and investigations
    developed through coursework and independent study.
  </p>

  <a href="/projects/" class="home-text-link">
    Explore all academic projects →
  </a>

</section>

<style>
/* ==========================================
   HOME PAGE — PERSONAL ACADEMIC PORTFOLIO
   ========================================== */

.home-hero {
  display: grid;
  grid-template-columns: minmax(0, 1.5fr) minmax(260px, 0.8fr);
  align-items: center;
  gap: clamp(2rem, 5vw, 4rem);
  padding: clamp(1.5rem, 4vw, 3.5rem);
  margin: 2rem 0 5rem;
  border: 1px solid var(--global-divider-color);
  border-radius: 26px;
  background: linear-gradient(
    135deg,
    color-mix(in srgb, var(--global-theme-color) 8%, var(--global-bg-color)),
    var(--global-bg-color) 75%
  );
}

.home-hero__main {
  min-width: 0;
}

.home-eyebrow,
.home-feature__label {
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--global-theme-color);
}

.home-hero h1 {
  font-size: clamp(3.2rem, 7vw, 5.5rem);
  line-height: 1;
  letter-spacing: -0.055em;
  font-weight: 750;
  margin: 1rem 0;
}

.home-hero h1 span {
  display: block;
  color: var(--global-theme-color);
}

.home-role {
  font-size: 1rem;
  opacity: 0.75;
  margin: 1.2rem 0;
}

.home-intro {
  max-width: 42rem;
  font-size: 1.08rem;
  line-height: 1.9;
  margin: 1.5rem 0;
}

.home-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem;
  margin-top: 2rem;
}

.home-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.8rem 1.4rem;
  border-radius: 999px;
  font-size: 0.9rem;
  font-weight: 600;
  text-decoration: none !important;
  transition: all 0.25s ease;
}

.home-button:hover {
  transform: translateY(-3px);
}

.home-button--primary {
  background: var(--global-theme-color);
  color: white !important;
  box-shadow: 0 8px 22px rgba(30, 60, 50, 0.12);
}

.home-button--secondary {
  border: 1px solid var(--global-divider-color);
  color: var(--global-text-color) !important;
}

.home-feature {
  padding: 2rem;
  border: 1px solid var(--global-divider-color);
  border-radius: 20px;
  background: var(--global-bg-color);
  box-shadow: 0 15px 40px rgba(30, 40, 35, 0.06);
}

.home-feature::before {
  content: "";
  display: block;
  width: 48px;
  height: 3px;
  background: var(--global-theme-color);
  margin-bottom: 1.5rem;
}

.home-feature h2 {
  font-size: 1.65rem;
  line-height: 1.3;
  letter-spacing: -0.03em;
  margin: 1.2rem 0;
}

.home-feature p:not(.home-feature__label) {
  font-size: 0.95rem;
  line-height: 1.8;
  opacity: 0.8;
}

.home-feature a,
.home-text-link {
  color: var(--global-theme-color);
  font-weight: 600;
  text-decoration: none;
  border-bottom: 1px solid var(--global-theme-color);
  padding-bottom: 3px;
}

/* SECTIONS */

.home-section {
  margin: 5rem 0;
}

.home-section > h2 {
  font-size: clamp(2rem, 4vw, 2.8rem);
  letter-spacing: -0.04em;
  margin: 0.8rem 0 1.2rem;
}

.home-section__intro {
  max-width: 42rem;
  line-height: 1.8;
  opacity: 0.75;
  margin-bottom: 2rem;
}

/* RESEARCH INTEREST CARDS */

.interest-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1.1rem;
}

.interest-card {
  padding: 1.6rem;
  border: 1px solid var(--global-divider-color);
  border-radius: 17px;
  background: var(--global-bg-color);
  transition: transform 0.25s ease, border-color 0.25s ease,
              box-shadow 0.25s ease;
}

.interest-card:hover {
  transform: translateY(-5px);
  border-color: var(--global-theme-color);
  box-shadow: 0 12px 30px rgba(30, 40, 35, 0.07);
}

.interest-card span {
  display: block;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  color: var(--global-theme-color);
  margin-bottom: 1.2rem;
}

.interest-card h3 {
  font-size: 1.15rem;
  margin: 0 0 0.8rem;
}

.interest-card p {
  font-size: 0.9rem;
  line-height: 1.75;
  opacity: 0.75;
  margin: 0;
}

/* SELECTED WORK */

.home-work {
  padding-top: 2.5rem;
  border-top: 1px solid var(--global-divider-color);
}

.home-work .home-text-link {
  display: inline-block;
  margin-top: 1rem;
  transition: letter-spacing 0.2s ease;
}

.home-work .home-text-link:hover {
  letter-spacing: 0.03em;
}

/* RESPONSIVE DESIGN */

@media (max-width: 760px) {
  .home-hero {
    grid-template-columns: 1fr;
    gap: 2rem;
    padding: 1.5rem;
    margin-top: 1rem;
  }

  .home-hero h1 {
    font-size: clamp(2.8rem, 12vw, 4.2rem);
  }

  .home-feature {
    padding: 1.5rem;
  }

  .interest-grid {
    grid-template-columns: 1fr;
  }

  .home-section {
    margin: 3.5rem 0;
  }
}
</style>
