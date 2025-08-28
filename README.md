# Curriculo---victor
meu curriculo profissional
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Victor Machado Marques – Currículo</title>
  <meta name="description" content="Currículo HTML de Victor Machado Marques, responsivo e pronto para impressão." />
  <style>
    :root {
      --bg: #ffffff;
      --fg: #0f172a; /* slate-900 */
      --muted: #475569; /* slate-600 */
      --accent: #2563eb; /* blue-600 */
      --chip: #e2e8f0; /* slate-200 */
      --line: #e5e7eb; /* gray-200 */
    }
    @media (prefers-color-scheme: dark) {
      :root { --bg:#0b1020; --fg:#e5e7eb; --muted:#94a3b8; --chip:#1f2937; --line:#1f2937; }
    }
    html, body { height: 100%; }
    body {
      margin: 0; font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, "Helvetica Neue", Arial, "Noto Sans", "Apple Color Emoji", "Segoe UI Emoji";
      background: var(--bg); color: var(--fg);
    }
    .container { max-width: 980px; margin: 0 auto; padding: 28px 20px 64px; }
    header { display: grid; grid-template-columns: 1.2fr 1fr; gap: 20px; align-items: center; }
    .title h1 { margin: 0; font-size: clamp(28px, 4vw, 42px); letter-spacing: .2px; }
    .title p { margin: 6px 0 0; color: var(--muted); font-size: clamp(14px, 2.2vw, 18px); }

    .contact { justify-self: end; display: grid; gap: 6px; font-size: 14px; }
    .contact a { color: var(--fg); text-decoration: none; }
    .contact a:hover { color: var(--accent); text-decoration: underline; }

    .section { margin-top: 28px; }
    .section h2 {
      margin: 0 0 12px; font-size: 18px; text-transform: uppercase; letter-spacing: .12em; font-weight: 700; color: var(--muted);
      border-bottom: 1px solid var(--line); padding-bottom: 8px;
    }

    .summary { line-height: 1.6; font-size: 15px; }

    .chips { display: flex; flex-wrap: wrap; gap: 8px; }
    .chip { background: var(--chip); padding: 6px 10px; border-radius: 999px; font-size: 13px; }

    .jobs { display: grid; gap: 16px; }
    .job { display: grid; grid-template-columns: 1fr auto; gap: 6px 16px; border-left: 3px solid var(--line); padding-left: 12px; }
    .job h3 { margin: 0; font-size: 16px; }
    .job .meta { color: var(--muted); font-size: 13px; }
    .job ul { margin: 6px 0 0 18px; padding: 0; }
    .job li { margin: 4px 0; line-height: 1.5; }

    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }

    .edu, .proj, .certs { display: grid; gap: 12px; }
    .edu-item, .proj-item, .cert-item { border-left: 3px solid var(--line); padding-left: 12px; }
    .edu-item h3, .proj-item h3, .cert-item h3 { margin: 0; font-size: 15px; }
    .edu-item .meta, .proj-item .meta, .cert-item .meta { color: var(--muted); font-size: 13px; }

    footer { margin-top: 28px; display: flex; gap: 12px; flex-wrap: wrap; }
    .btn { border: 1px solid var(--line); background: transparent; color: var(--fg); padding: 10px 14px; border-radius: 10px; cursor: pointer; font-size: 14px; }
    .btn:hover { border-color: var(--accent); color: var(--accent); }

    /* Impressão */
    @page { size: A4; margin: 14mm; }
    @media print {
      .btn { display: none !important; }
      .container { padding: 0; }
      .grid-2 { grid-template-columns: 1fr 1fr; gap: 14px; }
      a { color: inherit; text-decoration: none; }
    }
  </style>
</head>
<body>
  <div class="container" role="document">
    <header aria-label="Cabeçalho do currículo">
      <div class="title">
        <h1>Victor Machado Marques</h1>
        <p>19 anos • Estudante de Análise e Desenvolvimento de Sistemas (ADS) • Sem experiência na área</p>
      </div>
      <div class="contact" aria-label="Informações de contato">
        <div>📧 <a href="mailto:email@exemplo.com">fvitiinn@gmail.com</a></div>
        <div>📱 <a href="tel:+5541998835987">(+55) 41 99883-5987</a></div>
        <div>💼 <a href="https://www.linkedin.com/in/usuario" target="_blank" rel="noopener">LinkedIn victor machado</a></div>
        <div>🐙 <a href="https://github.com/ogvvictor" target="_blank" rel="noopener">GitHub ogvvictor</a></div>
      </div>
    </header>

    <section class="section" aria-labelledby="resumo">
      <h2 id="resumo">Resumo</h2>
      <p class="summary">
        Estudante de <strong>Análise e Desenvolvimento de Sistemas (ADS)</strong>, 19 anos, em busca da primeira oportunidade na área de tecnologia. Motivado a aprender
        rapidamente, com boa capacidade de resolução de problemas, trabalho em equipe e desejo de aplicar conhecimentos adquiridos no curso em projetos práticos.
      </p>
    </section>

    <section class="section" aria-labelledby="competencias">
      <h2 id="competencias">Competências</h2>
      <div class="chips" role="list">
        <span class="chip" role="listitem">Lógica de Programação</span>
        <span class="chip" role="listitem">HTML & CSS</span>
        <span class="chip" role="listitem">Noções de JavaScript</span>
        <span class="chip" role="listitem">Banco de Dados (conceitos)</span>
        <span class="chip" role="listitem">Trabalho em equipe</span>
        <span class="chip" role="listitem">Aprendizado rápido</span>
        <span class="chip" role="listitem">Git (básico)</span>
        <span class="chip" role="listitem">Comunicação</span>
      </div>
    </section>

    <section class="section" aria-labelledby="experiencia">
      <h2 id="experiencia">Experiência</h2>
      <div class="jobs">
        <article class="job" aria-label="Sem experiência na área">
          <h3>Sem experiência profissional na área</h3>
          <div class="meta">Disponível para estágio/primeiro emprego</div>
          <ul>
            <li>Participação em projetos acadêmicos durante o curso de ADS (desenvolvimento de pequenas aplicações e estudos de caso).</li>
            <li>Proatividade em aprender novas ferramentas e linguagens através de cursos online e prática pessoal.</li>
            <li>Interessado em posições de estágio como desenvolvedor júnior, suporte técnico ou assistente de TI.</li>
          </ul>
        </article>
      </div>
    </section>

    <div class="section grid-2">
      <section aria-labelledby="formacao">
        <h2 id="formacao">Formação</h2>
        <div class="edu">
          <div class="edu-item">
            <h3>Análise e Desenvolvimento de Sistemas (ADS) — Cursando</h3>
            <div class="meta">Nome da Instituição • Início: Ano • Em andamento</div>
            <p>Disciplinas relevantes: Lógica de Programação, Banco de Dados, Desenvolvimento Web, Estruturas de Dados.</p>
          </div>
        </div>
      </section>

      <section aria-labelledby="projetos">
        <h2 id="projetos">Projetos & Atividades</h2>
        <div class="proj">
          <div class="proj-item">
            <h3>Projetos Acadêmicos</h3>
            <div class="meta">Ex.: Aplicações simples em aula • Stack: HTML, CSS, JS</div>
            <p>Descrição curta dos projetos desenvolvidos no curso — páginas web, pequenas aplicações e trabalhos em grupo.</p>
          </div>
          <div class="proj-item">
            <h3>Estudos Pessoais</h3>
            <div class="meta">Cursos online e exercícios práticos</div>
            <p>Aprendizado contínuo em HTML/CSS, conceitos de JavaScript e uso básico de Git/GitHub.</p>
          </div>
        </div>
      </section>
    </div>

    <div class="section grid-2">
      <section aria-labelledby="certificacoes">
        <h2 id="certificacoes">Certificações</h2>
        <div class="certs">
          <div class="cert-item">
            <h3>—</h3>
            <div class="meta">Gestão empresarial e administração básica</div>
          </div>
        </div>
      </section>

      <section aria-labelledby="idiomas">
        <h2 id="idiomas">Idiomas</h2>
        <ul>
          <li>Português — Nativo</li>
          <li>Inglês — Básico (estudando)</li>
        </ul>
      </section>
    </div>

    <footer aria-label="Ações">
      <button class="btn" onclick="window.print()">🖨️ Imprimir / Salvar em PDF</button>
      <button class="btn" onclick="toggleCompact()">↔️ Alternar layout compacto</button>
    </footer>
  </div>

  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Person",
    "name": "Victor Machado Marques",
    "jobTitle": "Estudante de ADS / Candidato a Estágio",
    "email": "mailto:email@exemplo.com",
    "telephone": "+55-00-00000-0000",
    "url": "https://seusite.com",
    "sameAs": [
      "https://www.linkedin.com/in/usuario",
      "https://github.com/usuario"
    ],
    "address": {"@type":"PostalAddress","addressLocality":"Cidade","addressRegion":"UF","addressCountry":"BR"}
  }
  </script>

  <script>
    function toggleCompact(){
      const root = document.documentElement;
      document.body.classList.toggle('compact');
      const dense = document.body.classList.contains('compact');
      root.style.setProperty('--line', dense ? '#cbd5e1' : '#e5e7eb');
      document.querySelectorAll('.section').forEach(s=> s.style.marginTop = dense ? '18px' : '28px');
    }
  </script>
</body>
</html>
