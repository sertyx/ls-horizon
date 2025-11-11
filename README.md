# ls-horizon
<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Régiment - Accueil</title>
  <link rel="stylesheet" href="css/style.css">
  <meta name="description" content="Site officiel du régiment — informations, membres, événements et contacts.">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <a class="brand" href="#">Régiment</a>
      <nav>
        <a href="#about">À propos</a>
        <a href="#members">Membres</a>
        <a href="#events">Événements</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container">
        <h1>Bienvenue au régiment</h1>
        <p>Unis, engagés et prêts — actualités, événements et annuaire des membres.</p>
        <p><a class="btn" href="#events">Voir les événements</a></p>
      </div>
    </section>

    <section id="about" class="container section">
      <h2>À propos</h2>
      <p>Présentation courte du régiment : histoire, mission et valeurs. Remplacez ce texte par votre contenu.</p>
    </section>

    <section id="members" class="container section">
      <h2>Membres</h2>
      <div class="grid">
        <!-- Exemple de carte membre -->
        <article class="card">
          <div class="avatar">AB</div>
          <h3>Capitaine Dupont</h3>
          <p>Commandant du régiment</p>
        </article>
        <article class="card">
          <div class="avatar">ML</div>
          <h3>Lieutenant Martin</h3>
          <p>Logistique</p>
        </article>
        <!-- Ajoute d'autres membres ici -->
      </div>
    </section>

    <section id="events" class="container section">
      <h2>Événements à venir</h2>
      <ul class="events">
        <li>
          <strong>Exercice d'entraînement</strong> — 2025-12-06<br>
          Lieu : Terrain d'exercice principal
        </li>
        <li>
          <strong>Cérémonie annuelle</strong> — 2026-01-15<br>
          Lieu : Caserne centrale
        </li>
      </ul>
    </section>

    <section id="contact" class="container section">
      <h2>Contact</h2>
      <p>Pour les demandes officielles : <a href="mailto:contact@regiment.example">contact@regiment.example</a></p>
      <p>Ou utilisez la page GitHub du projet pour signaler des changements.</p>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>© <span id="year"></span> Régiment — Tous droits réservés</p>
    </div>
  </footer>

  <script>
    // année automatique
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
