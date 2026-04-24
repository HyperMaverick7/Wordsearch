/* =============================================
   Sarah's Word Search – script.js
   ============================================= */

'use strict';

/* ─── Word Bank (300+ words) ─────────────────── */
const WORD_BANK = [
  // Positive emotions & feelings
  'SMILE','HAPPY','JOY','LOVE','PEACE','HOPE','BLISS','CHEER',
  'DELIGHT','GLEE','MERRY','JOLLY','GLAD','ELATED','EUPHORIC',

  // Friendship & relationships
  'FRIEND','CARING','KIND','SWEET','TRUST','LOYAL','BUDDY','PAL',
  'BESTIE','COMPANION','ALLY','MATE','PARTNER','SUPPORT',

  // Personal qualities
  'BRAVE','STRONG','BOLD','WISE','SMART','CLEVER','BRIGHT','BRILLIANT',
  'CREATIVE','UNIQUE','SPECIAL','AMAZING','AWESOME','FABULOUS','SUPER',
  'TALENT','SKILLED','GIFTED','ABLE','CAPABLE','POWERFUL','FIERCE',

  // Actions & expressions
  'LAUGH','DANCE','SING','PLAY','CREATE','BUILD','EXPLORE','DREAM',
  'IMAGINE','INSPIRE','MOTIVATE','ENCOURAGE','HELP','GIVE','SHARE',
  'GROW','LEARN','ACHIEVE','SUCCEED','WIN','THRIVE','FLOURISH',

  // Nature & beauty
  'STAR','MOON','SUN','RAINBOW','FLOWER','ROSE','BLOOM','BLOSSOM',
  'GARDEN','FOREST','OCEAN','WAVE','CLOUD','BREEZE','SUNSET','DAWN',
  'SPRING','SUMMER','AUTUMN','WINTER','SNOW','RAIN','SUNNY',

  // Magic & wonder
  'MAGIC','WONDER','SPARKLE','SHIMMER','GLITTER','SHINE','GLOW','BEAM',
  'TWINKLE','DAZZLE','RADIANT','FAIRY','ANGEL','UNICORN',
  'DRAGON','PHOENIX','MYSTIC','ENCHANT','SPELL','CHARM','WISH',

  // Light & energy
  'LIGHT','ENERGY','POWER','FORCE','SPARK','FLAME','FIRE','BLAZE',
  'BURST','FLASH','VIBRANT','DYNAMIC','LIVELY','VITAL','ZESTY',

  // Success & achievement
  'VICTORY','TRIUMPH','SUCCESS','GOAL','TARGET','AIM','FOCUS','VISION',
  'MISSION','PURPOSE','DRIVE','PASSION','AMBITION','HUSTLE','GRIND',

  // Comfort & peace
  'CALM','SERENE','TRANQUIL','QUIET','STILL','GENTLE','SOFT','COZY',
  'WARM','COMFORT','SAFE','SECURE','SHELTER','HOME','NEST','HAVEN',

  // Fun & excitement
  'FUN','PARTY','CELEBRATE','FESTIVE','CARNIVAL','PARADE','CIRCUS',
  'SPORT','ADVENTURE','QUEST','JOURNEY','TRIP','VOYAGE',

  // Food & treats
  'COOKIE','CAKE','CANDY','SUGAR','HONEY','VANILLA','CHOCOLATE',
  'CARAMEL','FRUIT','BERRY','APPLE','PEACH','MANGO','CHERRY','LEMON',

  // Colors
  'PINK','PURPLE','BLUE','GREEN','YELLOW','ORANGE','RED','VIOLET',
  'INDIGO','AZURE','CORAL','GOLD','SILVER','BRONZE','PEARL',

  // Animals & creatures
  'BUTTERFLY','BIRD','EAGLE','DOVE','SWAN','PEACOCK','DOLPHIN','WHALE',
  'TIGER','LION','LEOPARD','PANDA','KOALA','BUNNY','KITTEN','PUPPY',

  // Music & art
  'MUSIC','SONG','MELODY','HARMONY','RHYTHM','BEAT','TUNE','CHOIR',
  'PIANO','GUITAR','VIOLIN','FLUTE','DRUM','HARP','PAINT','DRAW',
  'SKETCH','COLOR','CANVAS','BRUSH','PALETTE','ARTIST',

  // Time & moments
  'MOMENT','INSTANT','TODAY','TOMORROW','FUTURE',
  'FOREVER','ETERNAL','TIMELESS','ENDLESS','INFINITE','ALWAYS',

  // Communication & expression
  'SPEAK','TALK','CHAT','TELL','EXPRESS','VOICE','WORD',
  'STORY','TALE','LEGEND','MYTH','FABLE','POEM','VERSE','RHYME',

  // Technology & modern
  'DIGITAL','CYBER','TECH','CODE','DATA','STREAM','PIXEL',
  'VIRTUAL','ONLINE','NETWORK','CONNECT','LINK','SIGNAL','WIFI',

  // Space & cosmos
  'GALAXY','COSMOS','UNIVERSE','PLANET','COMET','METEOR','NEBULA','ORBIT',
  'STELLAR','LUNAR','SOLAR','COSMIC','ASTRO','SPACE','ROCKET','SATELLITE',

  // Gems & treasures
  'DIAMOND','RUBY','EMERALD','SAPPHIRE','TOPAZ','OPAL','JADE','AMBER',
  'CRYSTAL','JEWEL','GEM','TREASURE','PLATINUM',

  // Epic / power words
  'EPIC','LEGENDARY','ICONIC','PREMIUM','ELITE','PRIME',
  'ULTRA','MEGA','HYPER','TURBO','NITRO','BOOST','MAXIMUM',
  'OPTIMAL','PERFECT','FLAWLESS','PRISTINE','SUPREME','DIVINE','SUBLIME',

  // Gratitude
  'GRATEFUL','THANKFUL','BLESSED','LUCKY','FORTUNE','GRACE','FAVOR',
  'MIRACLE','MARVEL','GIFT','PRESENT','BONUS','EXTRA','PLUS',
  'BENEFIT','MERIT','WORTH','VALUE','PRIZE','REWARD','CROWN'
];

/* ─── Config ──────────────────────────────────── */
const GRID_SIZE   = 14;   // 14 × 14
const WORDS_COUNT = 8;    // words per round
const DIRECTIONS  = [
  [0,  1],  // right
  [1,  0],  // down
  [1,  1],  // diagonal down-right
  [0, -1],  // left  (allows reverse reading)
  [-1, 0],  // up
  [-1,-1],  // diagonal up-left
  [1, -1],  // diagonal down-left
  [-1, 1],  // diagonal up-right
];

/* ─── Game State ──────────────────────────────── */
let grid        = [];
let words       = [];
let wordMap     = {};   // word → [{r,c}, …]
let foundWords  = new Set();
let selected    = [];   // [{r,c}, …]
let hintTimeout = null;
let timerInterval = null;
let elapsed     = 0;

/* ─── DOM Refs ────────────────────────────────── */
const gridEl        = document.getElementById('grid');
const wordListEl    = document.getElementById('word-list');
const foundCountEl  = document.getElementById('found-count');
const totalCountEl  = document.getElementById('total-count');
const timerEl       = document.getElementById('timer');
const selectionBar  = document.getElementById('selection-bar');
const selectionText = document.getElementById('selection-text');

/* ─── Utility ─────────────────────────────────── */
function shuffle(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

function pad2(n) { return String(n).padStart(2, '0'); }

function fmtTime(s) { return `${pad2(Math.floor(s / 60))}:${pad2(s % 60)}`; }

/* ─── Particle System ─────────────────────────── */
function spawnParticles() {
  const container = document.getElementById('particles');
  const colors    = ['#ffb3d1','#c084fc','#fde68a','#86efac','#a5f3fc','#fca5a5'];
  for (let i = 0; i < 28; i++) {
    const p   = document.createElement('div');
    const sz  = 6 + Math.random() * 12;
    p.className = 'particle';
    p.style.cssText = `
      width:${sz}px; height:${sz}px;
      left:${Math.random()*100}%;
      background:${colors[Math.floor(Math.random()*colors.length)]};
      animation-duration:${8+Math.random()*14}s;
      animation-delay:${-Math.random()*12}s;
    `;
    container.appendChild(p);
  }
}

/* ─── Grid Generation ─────────────────────────── */
function makeEmptyGrid() {
  return Array.from({ length: GRID_SIZE }, () => Array(GRID_SIZE).fill(''));
}

function canPlace(g, word, r, c, dr, dc) {
  for (let i = 0; i < word.length; i++) {
    const nr = r + dr * i, nc = c + dc * i;
    if (nr < 0 || nr >= GRID_SIZE || nc < 0 || nc >= GRID_SIZE) return false;
    if (g[nr][nc] !== '' && g[nr][nc] !== word[i]) return false;
  }
  return true;
}

function placeWord(g, word, r, c, dr, dc) {
  const positions = [];
  for (let i = 0; i < word.length; i++) {
    const nr = r + dr * i, nc = c + dc * i;
    g[nr][nc] = word[i];
    positions.push({ r: nr, c: nc });
  }
  return positions;
}

function generatePuzzle() {
  const LETTERS = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ';

  // Pick words – prefer shorter ones for better fit, include some longer
  const pool    = shuffle(WORD_BANK);
  const chosen  = [];
  for (const w of pool) {
    if (w.length >= 3 && w.length <= 10 && chosen.length < WORDS_COUNT) {
      chosen.push(w);
    }
  }
  words = chosen;

  const g = makeEmptyGrid();
  wordMap = {};

  for (const word of words) {
    let placed = false;
    const dirs = shuffle(DIRECTIONS);
    outerLoop:
    for (let attempt = 0; attempt < 200; attempt++) {
      const [dr, dc] = dirs[attempt % dirs.length];
      const r = Math.floor(Math.random() * GRID_SIZE);
      const c = Math.floor(Math.random() * GRID_SIZE);
      if (canPlace(g, word, r, c, dr, dc)) {
        wordMap[word] = placeWord(g, word, r, c, dr, dc);
        placed = true;
        break outerLoop;
      }
    }
    if (!placed) {
      // Fallback: horizontal first row guarantee
      for (let c = 0; c <= GRID_SIZE - word.length; c++) {
        if (canPlace(g, word, 0, c, 0, 1)) {
          wordMap[word] = placeWord(g, word, 0, c, 0, 1);
          break;
        }
      }
    }
  }

  // Fill blanks
  for (let r = 0; r < GRID_SIZE; r++) {
    for (let c = 0; c < GRID_SIZE; c++) {
      if (g[r][c] === '') g[r][c] = LETTERS[Math.floor(Math.random() * LETTERS.length)];
    }
  }

  grid = g;
}

/* ─── Render Grid ─────────────────────────────── */
function renderGrid() {
  gridEl.innerHTML = '';
  for (let r = 0; r < GRID_SIZE; r++) {
    for (let c = 0; c < GRID_SIZE; c++) {
      const cell = document.createElement('div');
      cell.className  = 'cell';
      cell.textContent = grid[r][c];
      cell.dataset.r  = r;
      cell.dataset.c  = c;
      cell.addEventListener('click', () => onCellClick(r, c));
      gridEl.appendChild(cell);
    }
  }
}

function getCell(r, c) {
  return gridEl.querySelector(`[data-r="${r}"][data-c="${c}"]`);
}

/* ─── Render Word List ────────────────────────── */
function renderWordList() {
  wordListEl.innerHTML = '';
  totalCountEl.textContent = words.length;
  foundCountEl.textContent = 0;

  for (const word of words) {
    const li = document.createElement('li');
    li.className   = 'word-item';
    li.id          = `word-${word}`;
    li.innerHTML   = `<span class="word-bullet"></span><span>${word}</span>`;
    wordListEl.appendChild(li);
  }
}

/* ─── Selection Logic ─────────────────────────── */
function clearSelection() {
  for (const { r, c } of selected) {
    const cell = getCell(r, c);
    if (cell && !cell.classList.contains('found-cell') && !cell.classList.contains('solved-cell')) {
      cell.classList.remove('selected');
    }
  }
  selected = [];
  updateSelectionBar('');
}

function isSelected(r, c) {
  return selected.some(s => s.r === r && s.c === c);
}

function isValidExtension(r, c) {
  if (selected.length === 0) return true;
  if (selected.length === 1) {
    // Any adjacent cell is fine
    const { r: pr, c: pc } = selected[0];
    return Math.abs(r - pr) <= 1 && Math.abs(c - pc) <= 1 && !(r === pr && c === pc);
  }
  // Must continue same direction
  const dr = selected[1].r - selected[0].r;
  const dc = selected[1].c - selected[0].c;
  const lastSel = selected[selected.length - 1];
  return r === lastSel.r + dr && c === lastSel.c + dc;
}

function onCellClick(r, c) {
  if (getCell(r, c)?.classList.contains('found-cell')) return;
  if (getCell(r, c)?.classList.contains('solved-cell')) return;

  // Clicking an already-selected cell – deselect from that point
  if (isSelected(r, c)) {
    const idx = selected.findIndex(s => s.r === r && s.c === c);
    const toRemove = selected.splice(idx);
    for (const { r: rr, c: cc } of toRemove) {
      getCell(rr, cc)?.classList.remove('selected');
    }
    updateSelectionBar(selected.map(s => grid[s.r][s.c]).join(''));
    return;
  }

  if (!isValidExtension(r, c)) {
    clearSelection();
  }

  selected.push({ r, c });
  getCell(r, c)?.classList.add('selected');

  const currentStr = selected.map(s => grid[s.r][s.c]).join('');
  updateSelectionBar(currentStr);
  checkWord(currentStr);
}

function updateSelectionBar(str) {
  if (str.length === 0) {
    selectionText.textContent = 'Click letters to select a word';
    selectionBar.classList.remove('active');
  } else {
    selectionText.textContent = str;
    selectionBar.classList.add('active');
  }
}

/* ─── Word Check ──────────────────────────────── */
function checkWord(str) {
  for (const word of words) {
    if (foundWords.has(word)) continue;
    if (str === word || str === word.split('').reverse().join('')) {
      markWordFound(word);
      return;
    }
  }
}

function markWordFound(word) {
  foundWords.add(word);

  // Mark cells green
  for (const { r, c } of wordMap[word]) {
    const cell = getCell(r, c);
    cell?.classList.remove('selected', 'hint-cell');
    cell?.classList.add('found-cell');
  }

  // Strike word in list
  const li = document.getElementById(`word-${word}`);
  if (li) li.classList.add('found');

  // Update score
  foundCountEl.textContent = foundWords.size;

  // Clear selection
  selected = [];
  updateSelectionBar('');

  if (foundWords.size === words.length) {
    setTimeout(showWinModal, 500);
  }
}

/* ─── Hint ────────────────────────────────────── */
let pendingHintWord = null;

function showHint() {
  const unfound = words.filter(w => !foundWords.has(w));
  if (unfound.length === 0) return;

  pendingHintWord = unfound[Math.floor(Math.random() * unfound.length)];
  if (!wordMap[pendingHintWord]) return;

  clearSelection();
  clearHintColors();

  // Show modal FIRST – highlight fires when user taps "Got it!"
  document.getElementById('hint-word-display').textContent = pendingHintWord;
  openModal('hint-modal');
}

function applyHintHighlight() {
  if (!pendingHintWord) return;
  const positions = wordMap[pendingHintWord];
  const li = document.getElementById(`word-${pendingHintWord}`);

  // Highlight cells on board
  for (const { r, c } of positions) {
    getCell(r, c)?.classList.add('hint-cell');
  }
  if (li) li.classList.add('hint-pulse');

  // Scroll grid into view on mobile
  document.querySelector('.grid-wrapper')?.scrollIntoView({ behavior: 'smooth', block: 'center' });

  // Auto-clear after 4 seconds
  hintTimeout = setTimeout(() => {
    clearHintColors();
  }, 4000);

  pendingHintWord = null;
}

function clearHintColors() {
  if (hintTimeout) { clearTimeout(hintTimeout); hintTimeout = null; }
  document.querySelectorAll('.hint-cell').forEach(el => el.classList.remove('hint-cell'));
  document.querySelectorAll('.hint-pulse').forEach(el => el.classList.remove('hint-pulse'));
}

function closeHintModal() {
  closeModal('hint-modal');
  applyHintHighlight(); // highlight AFTER modal closes so cells are visible
}

/* ─── Solve ───────────────────────────────────── */
function solvePuzzle() {
  openModal('solve-modal');
}

function confirmSolve() {
  closeSolveModal();
  stopTimer();

  for (const word of words) {
    if (foundWords.has(word)) continue;
    foundWords.add(word);

    for (const { r, c } of wordMap[word]) {
      const cell = getCell(r, c);
      cell?.classList.remove('selected','hint-cell','found-cell');
      cell?.classList.add('solved-cell');
    }

    const li = document.getElementById(`word-${word}`);
    if (li) li.classList.add('found');
  }

  foundCountEl.textContent = words.length;
  clearSelection();
}

function closeSolveModal() { closeModal('solve-modal'); }

/* ─── Timer ───────────────────────────────────── */
function startTimer() {
  stopTimer();
  elapsed = 0;
  timerEl.textContent = '00:00';
  timerInterval = setInterval(() => {
    elapsed++;
    timerEl.textContent = fmtTime(elapsed);
  }, 1000);
}

function stopTimer() {
  if (timerInterval) { clearInterval(timerInterval); timerInterval = null; }
}

/* ─── Win Modal ───────────────────────────────── */
function showWinModal() {
  stopTimer();
  document.getElementById('modal-time').textContent = fmtTime(elapsed);
  spawnConfetti();
  openModal('win-modal');
}

function spawnConfetti() {
  const container = document.getElementById('confetti-container');
  container.innerHTML = '';
  const colors = ['#ff69b4','#c084fc','#fbbf24','#4ade80','#60a5fa','#f87171','#34d399'];
  for (let i = 0; i < 40; i++) {
    const p = document.createElement('div');
    p.className = 'confetti-piece';
    const angle = Math.random() * 360;
    const dist  = 80 + Math.random() * 140;
    const cx    = Math.cos(angle * Math.PI / 180) * dist;
    const cy    = Math.sin(angle * Math.PI / 180) * dist;
    p.style.cssText = `
      background:${colors[Math.floor(Math.random()*colors.length)]};
      --cx:${cx}px; --cy:${cy}px;
      --cr:${Math.random()*720-360}deg;
      animation-delay:${Math.random()*0.3}s;
      border-radius:${Math.random() > 0.5 ? '50%' : '2px'};
    `;
    container.appendChild(p);
  }
}

/* ─── Modal helpers ───────────────────────────── */
function openModal(id) { document.getElementById(id).classList.add('open'); }
function closeModal(id) { document.getElementById(id).classList.remove('open'); }

/* ─── New Game ────────────────────────────────── */
function newGame() {
  clearHintColors();
  stopTimer();
  foundWords.clear();
  selected = [];
  generatePuzzle();
  renderGrid();
  renderWordList();
  updateSelectionBar('');
  startTimer();
  closeModal('win-modal');
}

/* ─── Init ────────────────────────────────────── */
(function init() {
  spawnParticles();
  newGame();
})();
