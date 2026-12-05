#!/usr/bin/env node
/*
 * DNC hard rule, Editorial Design Standard 2026-08-29:
 * every surface where a piece is seen BEFORE it is read must be a real
 * documentary photograph. That means the Insights listing card and the
 * Open Graph share image. Typographic-only or stat-only preview images, and
 * generated SVG thumbnails, are retired.
 *
 * THIS SCRIPT REPAIRS, IT DOES NOT MERELY REFUSE. Changed 21 November 2026.
 *
 * It used to fail the Netlify build on any breach. That turned out to be a bad
 * control. On 13 November one Insight shipped with a generated SVG card and no
 * share photograph. The build stopped, and because a stopped build deploys
 * nothing, the ENTIRE SITE froze: every later piece was held back by one bad
 * thumbnail, and dakantembe.com served October content for a month while the
 * repository already held November's. One piece failing must never take the
 * whole site down with it.
 *
 * The order is now repair, then refuse. If a card or a share image breaches the
 * rule, this looks for a real photograph that already belongs to that piece,
 * rewrites the markup to use it, and lets the build continue, reporting loudly
 * what it repaired so the source can be corrected properly. It stops the build
 * only when a piece has no photograph anywhere to repair with, which is the one
 * case where continuing would put a rule breach in front of a reader.
 *
 * Repairs are written into the publish directory, so the deploy is correct even
 * though the repository still holds the unrepaired source.
 *
 * Retrofit allowlist: pieces published before the rule. Remove a slug from this
 * list once its card is rebuilt on a photograph. Do not add new slugs.
 */
const fs = require('fs');
const path = require('path');

const ROOT = path.join(__dirname, '..');
const LEGACY_CARD = new Set([
  'insight-food-loss-index.html',   // generated SVG thumbnail, predates the rule
]);
const LEGACY_OG = new Set([
  'insight-smallholders-invisible.html', // generic og-image.png, predates the rule
  'insight-food-loss-index.html',        // generic og-image.png, predates the rule
]);

// real pixel dimensions of a JPEG, read from its SOF marker, no dependencies
function jpegSize(file) {
  const b = fs.readFileSync(file);
  if (b[0] !== 0xFF || b[1] !== 0xD8) return null;
  let i = 2;
  while (i < b.length - 9) {
    if (b[i] !== 0xFF) { i++; continue; }
    const m = b[i + 1];
    if (m >= 0xC0 && m <= 0xCF && m !== 0xC4 && m !== 0xC8 && m !== 0xCC)
      return { height: b.readUInt16BE(i + 5), width: b.readUInt16BE(i + 7) };
    i += 2 + b.readUInt16BE(i + 2);
  }
  return null;
}

const errors = [];
const warnings = [];
const repairs = [];
const read = f => fs.readFileSync(path.join(ROOT, f), 'utf8');
const write = (f, s) => fs.writeFileSync(path.join(ROOT, f), s, 'utf8');

let insights = read('insights.html');
let insightsDirty = false;

// Every JPEG in the repo root, so a repair can find the photograph that belongs
// to a piece rather than inventing one. Scored on shared words with the slug, so
// insight-lender-memory-repayment.html finds insight-lender-memory-og.jpg.
const FALLBACK = 'insight-fallback-og.jpg';
const JPEGS = fs.readdirSync(ROOT)
  .filter(f => /\.jpe?g$/i.test(f) && !/^og-image\./i.test(f) && f !== FALLBACK);

/*
 * LAST RESORT, added 21 November 2026. A piece with no photograph of its own used
 * to stop the build, and a stopped build froze the whole site. A generic but real
 * documentary photograph keeps the rule (the rule is a real photograph, not a
 * unique one), keeps the site publishing on its days, and the loud report is what
 * gets the proper image made. Shipping a generic photograph is a small cost;
 * freezing the site for a month is not.
 */
function fallback(minWidth) {
  const abs = path.join(ROOT, FALLBACK);
  if (!fs.existsSync(abs)) return null;
  if (minWidth) { const d = jpegSize(abs); if (!d || d.width < minWidth) return null; }
  return FALLBACK;
}
function words(s) {
  return ('' + s).toLowerCase().replace(/[^a-z0-9]+/g, ' ').trim().split(' ')
    .filter(w => w.length > 2 && w !== 'insight' && w !== 'html' && w !== 'jpg' && w !== 'jpeg');
}
function photoFor(slug, minWidth) {
  const want = words(slug);
  let best = null, bestScore = 0;
  for (const f of JPEGS) {
    const have = words(f);
    let score = 0;
    for (const w of want) if (have.includes(w)) score++;
    if (score < 2) continue;                       // needs a real name match, not a guess
    if (minWidth) {
      const d = jpegSize(path.join(ROOT, f));
      if (!d || d.width < minWidth) continue;
    }
    // prefer the dedicated share image, then the hero, then anything matching
    if (/-og\.jpe?g$/i.test(f)) score += 2;
    else if (/-hero\.jpe?g$/i.test(f)) score += 1;
    if (score > bestScore) { bestScore = score; best = f; }
  }
  return best;
}

const slugs = [...new Set([...insights.matchAll(/href="(insight-[a-z0-9-]+\.html)"/g)].map(m => m[1]))];
if (!slugs.length) errors.push('insights.html: no insight pages linked, the listing looks broken');

for (const slug of slugs) {
  let page = read(slug);
  let pageDirty = false;

  const ogRaw = (page.match(/<meta property="og:image" content="([^"]*)"/) || [])[1] || '';
  const ogFile = ogRaw.replace(/^https?:\/\/[^/]+\//, '');
  const ogIsPhoto = /\.jpe?g$/i.test(ogFile) && !/^og-image\./i.test(ogFile)
    && fs.existsSync(path.join(ROOT, ogFile));
  const desc = (page.match(/<meta property="og:description" content="([^"]*)"/) || [])[1] || '';
  const title = (page.match(/<meta property="og:title" content="([^"]*)"/) || [])[1] || slug;

  // ---- 1. the listing card thumbnail ----
  const cardRe = new RegExp(`<a class="card" href="${slug.replace(/[.]/g, '\\.')}"[\\s\\S]*?</a>`);
  const card = insights.match(cardRe);
  if (!card) { errors.push(`${slug}: linked from insights.html but no card markup found`); }
  else {
    const thumbRe = /<div class="lthumb"[\s\S]*?<\/div>/;
    const thumb = card[0].match(thumbRe);
    const label = `${slug}: listing card`;
    if (!thumb) errors.push(`${label} has no .lthumb thumbnail`);
    else if (LEGACY_CARD.has(slug)) warnings.push(`${label} is a pre-rule treatment awaiting retrofit`);
    else {
      const img = /<svg/i.test(thumb[0]) ? null : thumb[0].match(/<img\b[^>]*>/i);
      const src = img ? ((img[0].match(/src="([^"]*)"/) || [])[1] || '') : '';
      const alt = img ? ((img[0].match(/alt="([^"]*)"/) || [])[1] || '') : '';
      const srcOk = /^data:image\/(jpeg|jpg)/i.test(src) || /\.jpe?g$/i.test(src);
      const altOk = alt.trim().length >= 15;

      if (img && srcOk && altOk) {
        // compliant, nothing to do
      } else {
        // REPAIR. Use the piece's own share photograph if it has one, else the
        // best-matching photograph in the repo. Only refuse if there is none.
        let photo = ogIsPhoto ? ogFile : photoFor(slug, 0);
        let usedFallback = false;
        if (!photo) { photo = fallback(0); usedFallback = !!photo; }
        if (!photo) {
          if (!img) errors.push(`${label} is a generated SVG or has no <img>, and this piece has no photograph in the repo to repair it with. Add a documentary photograph.`);
          else if (!srcOk) errors.push(`${label} src is not a photograph (got "${src.slice(0, 40)}") and there is no photograph for this piece to repair it with.`);
          else errors.push(`${label} needs descriptive alt text (got "${alt}") and no replacement photograph was found.`);
        } else {
          const newAlt = altOk ? alt
            : (desc ? desc.replace(/"/g, '&quot;').split(/(?<=\.)\s/)[0].slice(0, 150)
                    : 'Documentary photograph from the Insight: ' + title.replace(/"/g, '&quot;'));
          const newThumb = `<div class="lthumb"><img src="${photo}" alt="${newAlt}" loading="lazy" decoding="async"></div>`;
          const fixedCard = card[0].replace(thumbRe, newThumb);
          insights = insights.replace(card[0], fixedCard);
          insightsDirty = true;
          repairs.push(`${label} rebuilt on ${photo}` + (altOk ? '' : ', alt text taken from the share description') + (usedFallback ? '. THIS IS THE GENERIC FALLBACK PHOTOGRAPH, not this piece\'s own. Make it a real one.' : ''));
        }
      }
    }
  }

  // ---- 2. the share image ----
  const label = `${slug}: share image`;
  if (!ogRaw) {
    errors.push(`${label} has no og:image and the page markup cannot be repaired safely`);
  } else if (LEGACY_OG.has(slug)) {
    warnings.push(`${label} is a pre-rule fallback awaiting retrofit`);
  } else {
    const generic = /^og-image\.(png|jpe?g)$/i.test(ogFile);
    const notJpeg = !/\.jpe?g$/i.test(ogFile);
    const missing = !fs.existsSync(path.join(ROOT, ogFile));

    if (generic || notJpeg || missing) {
      // REPAIR. A share image must be this piece's own photograph at 1200x630.
      let photo = photoFor(slug, 1200);
      let usedFallback = false;
      if (!photo) { photo = fallback(1200); usedFallback = !!photo; }
      if (!photo) {
        if (generic) errors.push(`${label} falls back to the generic ${ogFile}, and this piece has no photograph of at least 1200 wide to repair it with. Every Insight needs its own photograph at 1200x630.`);
        else if (notJpeg) errors.push(`${label} is "${ogFile}". A photographic share image is a JPEG; a PNG here usually means a rendered graphic, and no photograph was found to replace it.`);
        else errors.push(`${label} points at ${ogFile}, which is not in the repo, and no replacement photograph was found.`);
      } else {
        const dim = jpegSize(path.join(ROOT, photo));
        const abs = 'https://www.dakantembe.com/' + photo;
        page = page.split(ogRaw).join(abs);
        page = page.replace(/<meta property="og:image:type" content="[^"]*"/,
          '<meta property="og:image:type" content="image/jpeg"');
        if (dim) {
          page = page.replace(/<meta property="og:image:width" content="[^"]*"/,
            `<meta property="og:image:width" content="${dim.width}"`);
          page = page.replace(/<meta property="og:image:height" content="[^"]*"/,
            `<meta property="og:image:height" content="${dim.height}"`);
        }
        pageDirty = true;
        repairs.push(`${label} repointed to ${photo}` + (dim ? ` (${dim.width}x${dim.height})` : '') + (usedFallback ? '. THIS IS THE GENERIC FALLBACK PHOTOGRAPH, not this piece\'s own. Make it a real one.' : ''));
      }
    } else {
      // compliant file, so only the declared dimensions and the twitter tag can be wrong
      const dim = jpegSize(path.join(ROOT, ogFile));
      if (!dim) warnings.push(`${label} could not be measured, dimensions not verified`);
      else {
        if (dim.width < 1200 || dim.height < 600)
          errors.push(`${label} is ${dim.width}x${dim.height}. A large share card needs at least 1200x600.`);
        for (const [tag, want] of [['og:image:width', dim.width], ['og:image:height', dim.height]]) {
          const got = (page.match(new RegExp(`<meta property="${tag}" content="([^"]*)"`)) || [])[1];
          if (got === undefined) { errors.push(`${label} is missing ${tag}`); }
          else if (Number(got) !== want) {
            page = page.replace(new RegExp(`<meta property="${tag}" content="[^"]*"`),
              `<meta property="${tag}" content="${want}"`);
            pageDirty = true;
            repairs.push(`${label} ${tag} corrected from ${got} to ${want}`);
          }
        }
      }
    }

    // twitter:image must match whatever og:image now is
    const ogNow = (page.match(/<meta property="og:image" content="([^"]*)"/) || [])[1] || '';
    const tw = (page.match(/<meta name="twitter:image" content="([^"]*)"/) || [])[1];
    if (tw === undefined) errors.push(`${label} has no twitter:image`);
    else if (tw !== ogNow) {
      page = page.replace(/<meta name="twitter:image" content="[^"]*"/,
        `<meta name="twitter:image" content="${ogNow}"`);
      pageDirty = true;
      repairs.push(`${label} twitter:image aligned to og:image`);
    }
  }

  if (pageDirty) write(slug, page);
}

if (insightsDirty) write('insights.html', insights);

const say = s => process.stdout.write(s + '\n');
say(`\nDNC image rule: checked ${slugs.length} insight pages`);
warnings.forEach(w => say(`  pending retrofit: ${w}`));

if (repairs.length) {
  say('\nREPAIRED IN THIS BUILD, so the deploy is correct but the source is not:\n');
  repairs.forEach(r => say(`  fixed ${r}`));
  say('\nThe site is publishing. Correct these at source so the repair is not needed again.');
}

if (errors.length) {
  say('\nBUILD STOPPED. These pieces breach the Editorial Design Standard hard rule');
  say('(2026-08-29) and there was no photograph available to repair them with:\n');
  errors.forEach(e => say(`  x ${e}`));
  say('\nAdd a real documentary photograph for the piece, or if it genuinely predates');
  say('the rule add it to the retrofit allowlist in tools/check-insight-images.js with');
  say('a dated comment. Nothing else about the site is wrong; one piece is holding it.\n');
  process.exit(1);
}

if (!repairs.length) say('  all listing cards and share images are photograph-based\n');
else say('');
