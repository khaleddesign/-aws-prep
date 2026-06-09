# Mode Simulation Examen CLF-C02 — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ajouter un mode simulation d'examen CLF-C02 au site index.html — 65 questions / 90 min / score sur 1000 / résultats par domaine officiel.

**Architecture:** Tout dans `index.html` (vanilla JS, pas de dépendances). On ajoute une nouvelle section `#section-exam` dans le HTML, du CSS pour les composants examen, et des fonctions JS pour la logique (sélection des questions, chrono, soumission, résultats). Les données exam sont persistées en localStorage.

**Tech Stack:** HTML5, CSS3, Vanilla JavaScript, localStorage

---

## Fichiers touchés

| Fichier | Action | Quoi |
|---|---|---|
| `index.html` | Modify | CSS : styles nouveaux composants (chrono, pastilles, résultats) |
| `index.html` | Modify | HTML : bouton nav + section exam |
| `index.html` | Modify | JS : constantes DOMAIN_MAP, fonctions exam |

---

## Task 1 : CSS — Composants examen

**Files:**
- Modify: `index.html` (bloc `<style>`, après la dernière règle `@media`)

- [ ] **Step 1 : Ajouter le CSS des composants examen**

Insérer juste avant la balise `</style>` (ligne ~244) :

```css
/* ===== MODE EXAMEN ===== */
.exam-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 20px; flex-wrap: wrap; gap: 12px; }
.exam-timer { font-size: 1.8rem; font-weight: 800; color: var(--accent); font-family: monospace; letter-spacing: 2px; }
.exam-timer.danger { color: var(--red); animation: pulse 1s infinite; }
@keyframes pulse { 0%,100% { opacity:1; } 50% { opacity:0.5; } }
.exam-domain-badge { font-size: 0.75rem; padding: 3px 10px; border-radius: 12px; background: rgba(255,153,0,0.15); color: var(--accent); border: 1px solid rgba(255,153,0,0.4); font-weight: 700; }
.exam-progress-dots { display: flex; flex-wrap: wrap; gap: 4px; margin-bottom: 20px; }
.exam-dot { width: 14px; height: 14px; border-radius: 3px; border: 1.5px solid var(--border); background: var(--surface2); cursor: pointer; transition: all 0.15s; flex-shrink: 0; }
.exam-dot.answered { background: var(--accent); border-color: var(--accent); }
.exam-dot.bookmarked { background: var(--blue); border-color: var(--blue); }
.exam-dot.current { outline: 2px solid var(--text); outline-offset: 1px; }
.exam-nav { display: flex; gap: 10px; align-items: center; margin-top: 18px; flex-wrap: wrap; }
.exam-nav-btn { background: var(--surface2); border: 1.5px solid var(--border); color: var(--text); padding: 10px 20px; border-radius: 8px; cursor: pointer; font-size: 0.9rem; font-weight: 600; transition: all 0.2s; }
.exam-nav-btn:hover { border-color: var(--accent); color: var(--accent); }
.exam-nav-btn:disabled { opacity: 0.35; cursor: default; }
.exam-bookmark-btn { background: transparent; border: 1.5px solid var(--border); color: var(--muted); padding: 10px 16px; border-radius: 8px; cursor: pointer; font-size: 0.9rem; transition: all 0.2s; }
.exam-bookmark-btn.active { border-color: var(--blue); color: var(--blue); background: var(--blue-bg); }
.exam-submit-btn { margin-left: auto; background: var(--green); color: #000; border: none; padding: 10px 22px; border-radius: 8px; font-size: 0.9rem; font-weight: 700; cursor: pointer; transition: all 0.2s; }
.exam-submit-btn:hover { background: #16a34a; }
.option-btn.exam-selected { border-color: var(--blue); background: var(--blue-bg); color: var(--blue); }
.option-btn.exam-selected .option-letter { background: var(--blue); color: #fff; }

/* Résultats examen */
.exam-result-wrap { text-align: center; }
.exam-score-circle { width: 160px; height: 160px; border-radius: 50%; margin: 0 auto 24px; display: flex; flex-direction: column; align-items: center; justify-content: center; border: 6px solid; }
.exam-score-circle.pass { border-color: var(--green); }
.exam-score-circle.fail { border-color: var(--red); }
.exam-score-num { font-size: 2.4rem; font-weight: 800; line-height: 1; }
.exam-score-circle.pass .exam-score-num { color: var(--green); }
.exam-score-circle.fail .exam-score-num { color: var(--red); }
.exam-verdict { font-size: 1rem; font-weight: 700; margin-top: 6px; }
.exam-score-circle.pass .exam-verdict { color: var(--green); }
.exam-score-circle.fail .exam-verdict { color: var(--red); }
.exam-result-title { font-size: 1.5rem; font-weight: 700; margin-bottom: 6px; }
.exam-result-sub { color: var(--muted); font-size: 0.9rem; margin-bottom: 28px; }
.exam-domain-bars { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 20px; margin-bottom: 24px; text-align: left; }
.exam-domain-row { margin-bottom: 14px; }
.exam-domain-row:last-child { margin-bottom: 0; }
.exam-domain-label { display: flex; justify-content: space-between; font-size: 0.85rem; font-weight: 600; margin-bottom: 6px; }
.exam-domain-pct { font-weight: 800; }
.exam-bar-wrap { background: var(--surface2); border-radius: 4px; height: 10px; overflow: hidden; }
.exam-bar-fill { height: 100%; border-radius: 4px; transition: width 0.6s ease; }
.exam-result-stats { display: flex; justify-content: center; gap: 16px; margin-bottom: 28px; flex-wrap: wrap; }
.exam-stat-box { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 14px 20px; text-align: center; min-width: 100px; }
.exam-stat-box .val { font-size: 1.6rem; font-weight: 800; color: var(--accent); }
.exam-stat-box .lbl { font-size: 0.75rem; color: var(--muted); text-transform: uppercase; letter-spacing: 0.04em; margin-top: 3px; }
.exam-result-actions { display: flex; gap: 10px; justify-content: center; flex-wrap: wrap; }
```

- [ ] **Step 2 : Vérifier visuellement**

Ouvrir `index.html` dans le navigateur. Aucune erreur console. L'apparence du site n'a pas changé (pas encore de composants exam affichés).

- [ ] **Step 3 : Commit**

```bash
cd ~/Desktop/-aws-prep
git add index.html
git commit -m "style: add exam mode CSS components"
```

---

## Task 2 : HTML — Bouton nav + section exam

**Files:**
- Modify: `index.html` (section HTML entre `<header>` et `</main>`)

- [ ] **Step 1 : Ajouter le bouton nav**

Dans `<nav class="header-nav">`, ajouter après le bouton `btn-review` (ligne ~257) :

```html
<button class="nav-btn" id="btn-exam" onclick="showSection('exam')">🎓 <span>Examen</span></button>
```

- [ ] **Step 2 : Ajouter la section exam**

Dans `<main>`, ajouter après `</div>` de `section-review` (ligne ~301) :

```html
<div class="section" id="section-exam">
  <div id="exam-container"></div>
</div>
```

- [ ] **Step 3 : Mettre à jour showSection() pour gérer "exam"**

Dans la fonction `showSection(name)` (chercher `function showSection`), ajouter après les lignes `renderReview` et `renderHistory` :

```javascript
if (name === "exam") initExamSection();
```

- [ ] **Step 4 : Vérifier**

Recharger la page. Un bouton `🎓 Examen` apparaît dans la nav. Cliquer dessus ne fait pas planter (la section s'affiche vide, pas d'erreur console — `initExamSection` sera défini en Task 3).

> Note : si `initExamSection` n'est pas encore défini, une erreur console est normale à cette étape.

- [ ] **Step 5 : Commit**

```bash
git add index.html
git commit -m "feat: add exam nav button and section skeleton"
```

---

## Task 3 : JS — Constantes et état exam

**Files:**
- Modify: `index.html` (bloc `<script>`, après les constantes `CAT_ICONS`)

- [ ] **Step 1 : Ajouter DOMAIN_MAP et DOMAIN_COUNTS**

Juste après la ligne `const CAT_ICONS = {...}` (ligne ~564), insérer :

```javascript
// ============================================================
// EXAM MODE — CONSTANTES
// ============================================================
const DOMAIN_MAP = {
  "Cloud Concepts":              ["Global Infrastructure", "Well-Architected", "Autres Services"],
  "Security & Compliance":       ["Security", "IAM"],
  "Cloud Technology & Services": ["EC2", "S3", "VPC", "Lambda", "RDS", "Containers", "CloudFront", "SQS/SNS", "Route53", "Monitoring", "Migration"],
  "Billing & Support":           ["Billing"]
};

const DOMAIN_COUNTS = {
  "Cloud Concepts": 16,
  "Security & Compliance": 19,
  "Cloud Technology & Services": 22,
  "Billing & Support": 8
};

const EXAM_STATE_KEY = "aws_exam_inprogress_v1";

let examState = null;
let examTimer = null;
```

- [ ] **Step 2 : Ajouter les fonctions de gestion d'état**

Juste après, insérer :

```javascript
function saveExamState(state) {
  try { localStorage.setItem(EXAM_STATE_KEY, JSON.stringify(state)); } catch(e) {}
}

function loadExamState() {
  try {
    const s = localStorage.getItem(EXAM_STATE_KEY);
    return s ? JSON.parse(s) : null;
  } catch(e) { return null; }
}

function clearExamState() {
  localStorage.removeItem(EXAM_STATE_KEY);
}
```

- [ ] **Step 3 : Ajouter selectExamQuestions()**

```javascript
function selectExamQuestions() {
  const selected = [];
  Object.entries(DOMAIN_MAP).forEach(([domain, cats]) => {
    const pool = allQuestions.filter(q => cats.includes(q.category));
    const shuffled = [...pool].sort(() => Math.random() - 0.5);
    const count = Math.min(DOMAIN_COUNTS[domain], shuffled.length);
    shuffled.slice(0, count).forEach(q => selected.push({ ...q, _domain: domain }));
  });
  return selected.sort(() => Math.random() - 0.5);
}
```

- [ ] **Step 4 : Vérifier dans la console**

Ouvrir le navigateur, aller dans la console et taper :

```javascript
selectExamQuestions().length
// Attendu: 65 (ou moins si peu de questions dans un domaine)

const qs = selectExamQuestions();
const byDomain = {};
qs.forEach(q => { byDomain[q._domain] = (byDomain[q._domain]||0)+1; });
console.table(byDomain);
// Attendu: Cloud Concepts:16, Security & Compliance:19, Cloud Technology & Services:22, Billing & Support:8
```

- [ ] **Step 5 : Commit**

```bash
git add index.html
git commit -m "feat: add exam domain mapping and question selection"
```

---

## Task 4 : JS — Démarrage et rendu d'une question exam

**Files:**
- Modify: `index.html` (bloc JS, suite des fonctions exam)

- [ ] **Step 1 : Ajouter initExamSection()**

```javascript
function initExamSection() {
  const saved = loadExamState();
  if (saved && saved.questions && saved.questions.length > 0) {
    if (confirm("Un examen est en cours. Reprendre ?")) {
      examState = saved;
      renderExamQuestion(examState.currentIndex);
      startChrono(examState.timeRemaining);
      return;
    } else {
      clearExamState();
    }
  }
  startExam();
}

function startExam() {
  const questions = selectExamQuestions();
  examState = {
    questions,
    answers: {},
    bookmarks: [],
    currentIndex: 0,
    timeRemaining: 90 * 60,
    startedAt: Date.now()
  };
  saveExamState(examState);
  renderExamQuestion(0);
  startChrono(examState.timeRemaining);
}
```

- [ ] **Step 2 : Ajouter renderExamQuestion(idx)**

```javascript
function renderExamQuestion(idx) {
  examState.currentIndex = idx;
  saveExamState(examState);

  const q = examState.questions[idx];
  const total = examState.questions.length;
  const isBookmarked = examState.bookmarks.includes(idx);
  const userAnswer = examState.answers[idx] ?? -1;

  const dotsHTML = examState.questions.map((_, i) => {
    let cls = 'exam-dot';
    if (i === idx) cls += ' current';
    else if (examState.bookmarks.includes(i)) cls += ' bookmarked';
    else if (examState.answers[i] !== undefined) cls += ' answered';
    return `<div class="${cls}" title="Q${i+1}" onclick="renderExamQuestion(${i})"></div>`;
  }).join('');

  const optionsHTML = q.options.map((opt, i) => {
    const sel = userAnswer === i ? ' exam-selected' : '';
    return `<button class="option-btn${sel}" onclick="examSelectAnswer(${i})" ${userAnswer !== -1 && userAnswer !== i ? '' : ''}>
      <span class="option-letter">${String.fromCharCode(65+i)}</span>
      ${opt}
    </button>`;
  }).join('');

  document.getElementById('exam-container').innerHTML = `
    <div class="exam-header">
      <div style="display:flex;align-items:center;gap:14px;">
        <div id="exam-timer" class="exam-timer">00:00</div>
        <span class="exam-domain-badge">${q._domain}</span>
      </div>
      <span style="color:var(--muted);font-size:0.88rem;">Q ${idx+1} / ${total}</span>
    </div>
    <div class="exam-progress-dots">${dotsHTML}</div>
    <div class="progress-bar-wrap"><div class="progress-bar-fill" style="width:${((idx+1)/total)*100}%"></div></div>
    <div class="question-card">
      <div class="question-text">${q.question}</div>
      <div class="options-grid">${optionsHTML}</div>
    </div>
    <div class="exam-nav">
      <button class="exam-nav-btn" onclick="examNav(-1)" ${idx === 0 ? 'disabled' : ''}>← Précédent</button>
      <button class="exam-bookmark-btn ${isBookmarked ? 'active' : ''}" onclick="examToggleBookmark(${idx})">🔖 ${isBookmarked ? 'Marquée' : 'Marquer'}</button>
      <button class="exam-nav-btn" onclick="examNav(1)" ${idx === total-1 ? 'disabled' : ''}>Suivant →</button>
      <button class="exam-submit-btn" onclick="confirmSubmitExam()">✅ Terminer l'examen</button>
    </div>
  `;

  // Re-inject timer value
  updateChronoDisplay(examState.timeRemaining);
}
```

- [ ] **Step 3 : Ajouter les helpers de navigation et sélection**

```javascript
function examSelectAnswer(optIndex) {
  if (!examState) return;
  examState.answers[examState.currentIndex] = optIndex;
  saveExamState(examState);
  renderExamQuestion(examState.currentIndex);
}

function examNav(delta) {
  const next = examState.currentIndex + delta;
  if (next < 0 || next >= examState.questions.length) return;
  renderExamQuestion(next);
}

function examToggleBookmark(idx) {
  if (!examState) return;
  const pos = examState.bookmarks.indexOf(idx);
  if (pos === -1) examState.bookmarks.push(idx);
  else examState.bookmarks.splice(pos, 1);
  saveExamState(examState);
  renderExamQuestion(examState.currentIndex);
}
```

- [ ] **Step 4 : Vérifier**

Cliquer sur `🎓 Examen`. L'examen démarre : questions affichées, pastilles visibles, navigation Précédent/Suivant fonctionnelle, sélection d'une réponse la met en surbrillance bleue sans feedback vert/rouge. Le chrono affiche `00:00` (le chrono sera fixé en Task 5).

- [ ] **Step 5 : Commit**

```bash
git add index.html
git commit -m "feat: exam question rendering and navigation"
```

---

## Task 5 : JS — Chrono 90 minutes

**Files:**
- Modify: `index.html` (bloc JS, suite des fonctions exam)

- [ ] **Step 1 : Ajouter startChrono(), stopChrono(), updateChronoDisplay()**

```javascript
function startChrono(seconds) {
  stopChrono();
  updateChronoDisplay(seconds);
  examTimer = setInterval(() => {
    seconds--;
    examState.timeRemaining = seconds;
    saveExamState(examState);
    updateChronoDisplay(seconds);
    if (seconds <= 0) {
      stopChrono();
      submitExam();
    }
  }, 1000);
}

function stopChrono() {
  if (examTimer) { clearInterval(examTimer); examTimer = null; }
}

function updateChronoDisplay(seconds) {
  const el = document.getElementById('exam-timer');
  if (!el) return;
  const m = Math.floor(seconds / 60);
  const s = seconds % 60;
  el.textContent = `${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;
  el.className = 'exam-timer' + (seconds < 600 ? ' danger' : '');
}
```

- [ ] **Step 2 : Vérifier**

Démarrer un examen. Le timer affiche `90:00` et décompte en temps réel. Sous 10 minutes (pour tester, modifier temporairement `90 * 60` à `605` dans `startExam`), le timer devient rouge et clignote.

Remettre `90 * 60` après le test.

- [ ] **Step 3 : Vérifier la persistance**

Démarrer un examen, répondre à 2 questions, puis recharger la page (F5), puis cliquer `🎓 Examen`. La popup "Reprendre ?" apparaît. Accepter : l'examen reprend là où il était.

- [ ] **Step 4 : Commit**

```bash
git add index.html
git commit -m "feat: 90-min countdown timer with localStorage persistence"
```

---

## Task 6 : JS — Soumission et calcul des résultats

**Files:**
- Modify: `index.html` (bloc JS)

- [ ] **Step 1 : Ajouter confirmSubmitExam() et submitExam()**

```javascript
function confirmSubmitExam() {
  const total = examState.questions.length;
  const answered = Object.keys(examState.answers).length;
  const unanswered = total - answered;
  const msg = unanswered > 0
    ? `${unanswered} question(s) sans réponse. Terminer quand même ?`
    : "Terminer l'examen ?";
  if (!confirm(msg)) return;
  submitExam();
}

function submitExam() {
  stopChrono();
  const timeUsed = (90 * 60) - examState.timeRemaining;

  const results = examState.questions.map((q, i) => ({
    ...q,
    userAnswer: examState.answers[i] ?? -1,
    isCorrect: examState.answers[i] === q.correct
  }));

  const correctCount = results.filter(r => r.isCorrect).length;
  const score1000 = Math.round((correctCount / results.length) * 1000);
  const pass = score1000 >= 700;

  const domainScores = {};
  Object.keys(DOMAIN_MAP).forEach(domain => {
    const domainQs = results.filter(r => r._domain === domain);
    const correct = domainQs.filter(r => r.isCorrect).length;
    domainScores[domain] = {
      correct,
      total: domainQs.length,
      pct: domainQs.length ? Math.round((correct / domainQs.length) * 100) : 0
    };
  });

  const session = {
    date: new Date().toISOString(),
    score1000,
    pass,
    domainScores,
    timeUsed,
    correct: correctCount,
    total: results.length,
    results,
    exam: true
  };

  saveExamResult(session);
  clearExamState();
  renderExamResults(session);
}
```

- [ ] **Step 2 : Vérifier dans la console**

Démarrer un examen, répondre à quelques questions, cliquer "Terminer". Pas d'erreur console. La fonction `submitExam` s'exécute (même si l'affichage des résultats sera fait en Task 7).

- [ ] **Step 3 : Commit**

```bash
git add index.html
git commit -m "feat: exam submission and score calculation"
```

---

## Task 7 : JS — Affichage des résultats

**Files:**
- Modify: `index.html` (bloc JS)

- [ ] **Step 1 : Ajouter renderExamResults(session)**

```javascript
function renderExamResults(session) {
  const { score1000, pass, domainScores, timeUsed, correct, total, results } = session;
  const m = Math.floor(timeUsed / 60);
  const s = timeUsed % 60;
  const timeStr = `${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;
  const unanswered = results.filter(r => r.userAnswer === -1).length;

  const domainBarsHTML = Object.entries(domainScores).map(([domain, ds]) => {
    const color = ds.pct >= 70 ? 'var(--green)' : ds.pct >= 50 ? '#f59e0b' : 'var(--red)';
    return `
      <div class="exam-domain-row">
        <div class="exam-domain-label">
          <span>${domain}</span>
          <span class="exam-domain-pct" style="color:${color}">${ds.pct}% (${ds.correct}/${ds.total})</span>
        </div>
        <div class="exam-bar-wrap">
          <div class="exam-bar-fill" style="width:${ds.pct}%;background:${color}"></div>
        </div>
      </div>`;
  }).join('');

  const wrongAnswers = results.filter(r => !r.isCorrect);

  document.getElementById('exam-container').innerHTML = `
    <div class="exam-result-wrap">
      <div class="exam-score-circle ${pass ? 'pass' : 'fail'}">
        <div class="exam-score-num">${score1000}</div>
        <div class="exam-verdict">${pass ? '✅ PASS' : '❌ FAIL'}</div>
      </div>
      <div class="exam-result-title">${pass ? 'Félicitations !' : 'Continue à t\'entraîner'}</div>
      <div class="exam-result-sub">Score ${score1000}/1000 — Seuil de réussite : 700 pts</div>

      <div class="exam-domain-bars">
        <div class="section-title">📊 Score par domaine</div>
        ${domainBarsHTML}
      </div>

      <div class="exam-result-stats">
        <div class="exam-stat-box"><div class="val">${correct}</div><div class="lbl">Correctes</div></div>
        <div class="exam-stat-box"><div class="val">${total - correct - unanswered}</div><div class="lbl">Incorrectes</div></div>
        <div class="exam-stat-box"><div class="val">${unanswered}</div><div class="lbl">Sans réponse</div></div>
        <div class="exam-stat-box"><div class="val">${timeStr}</div><div class="lbl">Temps utilisé</div></div>
      </div>

      <div class="exam-result-actions">
        ${wrongAnswers.length > 0 ? `<button class="restart-btn outline" onclick="reviewExamErrors(${JSON.stringify(wrongAnswers).split('').map(c => c === '"' ? '&quot;' : c).join('')})">📖 Revoir les ${wrongAnswers.length} erreurs</button>` : ''}
        <button class="restart-btn" onclick="startExam()">🔄 Nouvel examen</button>
        <button class="restart-btn outline" onclick="showSection('history')">📈 Voir l\'historique</button>
      </div>
    </div>
  `;
}
```

> Note : le bouton "Revoir les erreurs" utilise `reviewExamErrors()` défini en Task 8.

- [ ] **Step 2 : Vérifier**

Faire un mini-examen (démarrer, répondre à quelques questions, terminer). L'écran de résultats s'affiche avec :
- Cercle score en vert (pass) ou rouge (fail)
- Les 4 barres par domaine avec pourcentages corrects
- Les stats (correctes / incorrectes / sans réponse / temps)
- Les boutons d'action

- [ ] **Step 3 : Commit**

```bash
git add index.html
git commit -m "feat: exam results screen with domain breakdown"
```

---

## Task 8 : JS — Révision des erreurs + historique

**Files:**
- Modify: `index.html` (bloc JS + fonction `renderHistory`)

- [ ] **Step 1 : Ajouter reviewExamErrors()**

```javascript
function reviewExamErrors(wrongAnswers) {
  document.getElementById('exam-container').innerHTML = `
    <div class="review-header">
      <div>
        <div class="review-title">📖 Erreurs de l'examen</div>
        <div class="review-count">${wrongAnswers.length} question(s) ratée(s)</div>
      </div>
      <button class="restart-btn outline" onclick="renderExamResults(_lastExamSession)" style="font-size:0.85rem;padding:8px 14px;">← Retour résultats</button>
    </div>
    ${wrongAnswers.map((q, i) => `
      <div class="review-card">
        <div class="review-q-header">
          <span class="review-qnum">Q${i+1}</span>
          <span class="review-question">${q.question}</span>
        </div>
        <div class="review-options">
          ${q.options.map((opt, j) => `
            <div class="review-option ${j === q.correct ? 'correct-ans' : ''}">
              <span>${String.fromCharCode(65+j)}</span> ${opt}
              ${j === q.userAnswer && j !== q.correct ? ' ← ta réponse' : ''}
              ${j === q.correct ? ' ✓' : ''}
            </div>`).join('')}
        </div>
        <div class="review-explanation"><strong>Explication</strong>${q.explanation}</div>
      </div>`).join('')}
    <div style="text-align:center;margin-top:20px;">
      <button class="restart-btn" onclick="startExam()">🔄 Nouvel examen</button>
    </div>
  `;
}
```

- [ ] **Step 2 : Corriger le bouton "Revoir les erreurs" pour stocker la session**

Dans `renderExamResults()`, avant l'instruction `innerHTML`, ajouter :

```javascript
window._lastExamSession = session;
```

Et remplacer l'attribut `onclick` du bouton "Revoir" par :

```javascript
onclick="reviewExamErrors(window._lastExamSession.results.filter(r => !r.isCorrect))"
```

Remplacer dans `renderExamResults` la ligne avec `reviewExamErrors(${JSON.stringify(...)})` par :

```html
<button class="restart-btn outline" onclick="reviewExamErrors(window._lastExamSession.results.filter(r=>!r.isCorrect))">📖 Revoir les ${wrongAnswers.length} erreurs</button>
```

- [ ] **Step 3 : Mettre à jour renderHistory() pour le badge exam**

Dans la fonction `renderHistory()`, trouver l'endroit où chaque session est affichée (chercher `session-score-circle`). Ajouter une condition pour les sessions exam :

Dans le HTML du `session-header`, après `.session-date`, ajouter :

```javascript
${sess.exam ? '<span style="font-size:0.72rem;padding:2px 8px;border-radius:10px;background:rgba(255,153,0,0.15);color:var(--accent);border:1px solid rgba(255,153,0,0.4);font-weight:700;margin-left:8px;">🎓 EXAM</span>' : ''}
```

Et pour le score affiché dans le cercle, adapter pour les sessions exam :

```javascript
const displayScore = sess.exam
  ? Math.round((sess.correct / sess.total) * 100)
  : sess.pct || Math.round((sess.correct / sess.total) * 100);
```

> Note : Lire la fonction `renderHistory()` en entier avant d'appliquer ce patch pour s'assurer de ne pas casser l'affichage existant.

- [ ] **Step 4 : Vérifier le flux complet**

1. Cliquer `🎓 Examen`
2. Répondre à toutes les questions (ou cliquer Terminer avec des non-répondues)
3. Voir l'écran de résultats : score, domaines, stats
4. Cliquer "Revoir les erreurs" : questions ratées avec explications
5. Cliquer `📈 Voir l'historique` : la session apparaît avec badge `🎓 EXAM`
6. Recharger la page, cliquer `🎓 Examen` : propose de reprendre OU démarre un nouvel examen

- [ ] **Step 5 : Commit final**

```bash
git add index.html
git commit -m "feat: exam error review and history integration"
```

---

## Task 9 : Déploiement GitHub Pages

**Files:**
- `index.html` (déjà déployé sur `gh-pages`)

- [ ] **Step 1 : Push**

```bash
cd ~/Desktop/-aws-prep
git push origin main
```

- [ ] **Step 2 : Vérifier**

Attendre 1-2 min puis ouvrir https://khaleddesign.github.io/-aws-prep/ et tester le mode examen en production.

---

## Self-Review du plan

**Spec coverage :**
- ✅ Bouton 🎓 nav → Task 2
- ✅ 65 questions par domaine → Task 3
- ✅ Chrono 90 min, rouge <10 min, auto-submit → Task 5
- ✅ Pas de feedback pendant l'exam → Task 4 (pas de classes correct/wrong)
- ✅ Navigation libre + marquage → Task 4
- ✅ Score /1000, PASS/FAIL → Task 6 + 7
- ✅ Score par domaine → Task 7
- ✅ Revoir les erreurs → Task 8
- ✅ Historique avec badge EXAM → Task 8
- ✅ Persistance localStorage → Task 3 + 5

**Pas de placeholders détectés.**
**Cohérence des types :** `examState.answers` est un objet `{idx: optIndex}`, utilisé de façon consistante dans Tasks 4, 5, 6, 7, 8.
