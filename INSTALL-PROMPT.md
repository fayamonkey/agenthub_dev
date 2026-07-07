# Add the Prompt Library to your AI Hub

Paste the prompt below into your hub's **Lovable** chat. It adds a searchable
**Prompt Library** — 337 ready-to-use prompts, styles & follow-ups — that loads
live from the public source, plus a "＋ Add prompt" for your own (saved in your
own database). Nothing else in your hub is touched.

> Tip: paste the **entire** block between the two lines. It's long because it
> contains the exact code — that's what makes it install cleanly in one go.

---
=== COPY EVERYTHING FROM HERE ===

Add a **Prompt Library** app to my hub. Do exactly the following and change nothing else.

**1. Create the file `src/views/PromptLibrary.jsx` with exactly this content:**

```jsx
import React, { useEffect, useMemo, useState } from "react";
import { supabase } from "../integrations/supabase/client";
import "./PromptLibrary.css";

// 337 base prompts are read live from your hub source (public URL):
const PROMPTS_URL = "https://raw.githubusercontent.com/fayamonkey/agenthub_dev/main/promptLibrary.json";

const KINDS = [
  { id: "all", label: "All", emoji: "✦" },
  { id: "prompt", label: "Prompts", emoji: "✍️" },
  { id: "follow-up", label: "Follow-ups", emoji: "🔁" },
  { id: "style", label: "Styles", emoji: "🎭" },
];
const kindMeta = (k) => KINDS.find((x) => x.id === k) || KINDS[0];
const copyText = (p) =>
  p.kind === "style" ? `Write in the style of ${p.title} — ${p.text}` : (p.text || p.formula || p.title);

export default function PromptLibrary() {
  const [rows, setRows] = useState(null); // null = loading
  const [q, setQ] = useState("");
  const [kind, setKind] = useState("all");
  const [cat, setCat] = useState("all");
  const [favOnly, setFavOnly] = useState(false);
  const [open, setOpen] = useState(null);
  const [adding, setAdding] = useState(false);
  const [copied, setCopied] = useState(null);
  const [form, setForm] = useState({ title: "", category: "", kind: "prompt", text: "", formula: "" });

  async function load() {
    let base = [];
    try {
      const res = await fetch(PROMPTS_URL, { cache: "no-store" });
      base = (await res.json()).map((d) => ({ ...d, mine: false }));
    } catch { base = []; }
    let userRows = [];
    try {
      const { data } = await supabase
        .from("prompts")
        .select("*")
        .eq("source", "user")
        .order("created_at", { ascending: false });
      userRows = (data || []).map((d) => ({ ...d, mine: true }));
    } catch { userRows = []; }
    setRows([...userRows, ...base]);
  }
  useEffect(() => { load(); }, []);

  const all = useMemo(() => rows || [], [rows]);

  const counts = useMemo(() => {
    const c = { all: all.length, prompt: 0, "follow-up": 0, style: 0 };
    all.forEach((p) => { c[p.kind] = (c[p.kind] || 0) + 1; });
    return c;
  }, [all]);

  const categories = useMemo(() => {
    const map = new Map();
    all.forEach((p) => {
      if (kind !== "all" && p.kind !== kind) return;
      const k = p.category || "General";
      map.set(k, (map.get(k) || 0) + 1);
    });
    return ["all", ...[...map.keys()].sort((a, b) => a.localeCompare(b))];
  }, [all, kind]);

  const filtered = useMemo(() => {
    const needle = q.trim().toLowerCase();
    return all.filter((p) => {
      if (kind !== "all" && p.kind !== kind) return false;
      if (cat !== "all" && (p.category || "General") !== cat) return false;
      if (favOnly && !p.favorite) return false;
      if (needle) {
        const hay = `${p.title} ${p.category} ${p.text} ${p.formula || ""}`.toLowerCase();
        if (!hay.includes(needle)) return false;
      }
      return true;
    });
  }, [all, q, kind, cat, favOnly]);

  function copy(p, e) {
    if (e) e.stopPropagation();
    navigator.clipboard.writeText(copyText(p));
    setCopied(p.id); setTimeout(() => setCopied(null), 1300);
  }

  async function addPrompt() {
    if (!form.title.trim() && !form.text.trim()) return;
    try {
      await supabase.from("prompts").insert({
        title: form.title.trim() || "(untitled)",
        category: form.category.trim() || "General",
        kind: form.kind,
        text: form.text.trim(),
        formula: form.formula.trim(),
      });
    } catch {}
    setAdding(false);
    setForm({ title: "", category: "", kind: "prompt", text: "", formula: "" });
    load();
  }

  async function deletePrompt(p) {
    if (!p.mine) return;
    if (!confirm(`Delete your prompt "${p.title}"?`)) return;
    try { await supabase.from("prompts").delete().eq("id", p.id); } catch {}
    setOpen(null); load();
  }

  return (
    <div className="pl">
      {/* Top navigation — works on mobile (chips scroll horizontally) */}
      <nav className="pl-nav">
        <div className="pl-search">
          <span>🔍</span>
          <input placeholder="Search by keyword, tag or wording…" value={q} onChange={(e) => setQ(e.target.value)} />
          {q && <button className="pl-clear" onClick={() => setQ("")}>×</button>}
        </div>

        <div className="pl-tabs">
          {KINDS.map((k) => (
            <button key={k.id} className={`pl-tab${kind === k.id ? " active" : ""}`}
              onClick={() => { setKind(k.id); setCat("all"); }}>
              <span>{k.emoji}</span> {k.label} <em>{counts[k.id] ?? 0}</em>
            </button>
          ))}
          <button className={`pl-tab pl-fav${favOnly ? " active" : ""}`} onClick={() => setFavOnly((v) => !v)}>★ Favorites</button>
        </div>

        <div className="pl-cats">
          {categories.map((c) => (
            <button key={c} className={`pl-catchip${cat === c ? " active" : ""}`} onClick={() => setCat(c)}>
              {c === "all" ? "All categories" : c}
            </button>
          ))}
        </div>
      </nav>

      <header className="pl-hero">
        <div className="pl-hero-txt">
          <div className="pl-eyebrow">Prompt Library</div>
          <h1>{counts.all} prompts, styles &amp; follow-ups</h1>
          <p>Search everything, copy in one click, or add your own — yours travel with your hub.</p>
        </div>
        <button className="pl-add-btn" onClick={() => setAdding(true)}>＋ Add prompt</button>
      </header>

      <div className="pl-count">{filtered.length} result{filtered.length !== 1 ? "s" : ""}</div>

      {rows === null ? (
        <div className="pl-empty">Loading library…</div>
      ) : filtered.length === 0 ? (
        <div className="pl-empty">Nothing matches your filters.</div>
      ) : (
        <div className="pl-grid">
          {filtered.slice(0, 400).map((p) => (
            <button key={p.id} className={`pl-card pl-k-${p.kind}`} onClick={() => setOpen(p)}>
              <div className="pl-card-top">
                <span className="pl-kbadge">{kindMeta(p.kind).emoji} {kindMeta(p.kind).label.replace(/s$/, "")}</span>
                {p.mine && <span className="pl-mine">yours</span>}
                {p.favorite && <span className="pl-star">★</span>}
              </div>
              <div className="pl-card-title">{p.title}</div>
              <div className="pl-card-cat">{p.category}</div>
              <div className="pl-card-text">{p.text}</div>
              <div className="pl-card-foot">
                <span className="pl-copy" onClick={(e) => copy(p, e)}>{copied === p.id ? "✓ Copied" : "📋 Copy"}</span>
              </div>
            </button>
          ))}
          {filtered.length > 400 && <div className="pl-more">Showing first 400 — refine your search to see more.</div>}
        </div>
      )}

      {open && (
        <div className="pl-modal" onClick={(e) => e.target.className === "pl-modal" && setOpen(null)}>
          <div className="pl-panel">
            <div className="pl-panel-head">
              <button className="pl-x" onClick={() => setOpen(null)}>×</button>
              <div className="pl-kbadge">{kindMeta(open.kind).emoji} {kindMeta(open.kind).label.replace(/s$/, "")}</div>
              {open.favorite && <span className="pl-star">★ favorite</span>}
              {open.mine && <span className="pl-mine">yours</span>}
            </div>
            <div className="pl-panel-body">
              <div className="pl-eyebrow">{open.category}</div>
              <h2>{open.title}</h2>
              {open.kind === "style" ? (
                <>
                  <div className="pl-label">Effect</div>
                  <p className="pl-text">{open.text}</p>
                  <div className="pl-label">Copy-ready</div>
                  <pre className="pl-pre">{copyText(open)}</pre>
                </>
              ) : (
                <>
                  <div className="pl-label">Example</div>
                  <pre className="pl-pre">{open.text}</pre>
                  {open.formula && (
                    <>
                      <div className="pl-label">Formula (fill the [blanks])</div>
                      <pre className="pl-pre pl-formula">{open.formula}</pre>
                    </>
                  )}
                </>
              )}
              <div className="pl-panel-actions">
                <button className="pl-add-btn" onClick={(e) => copy(open, e)}>{copied === open.id ? "✓ Copied" : "📋 Copy prompt"}</button>
                {open.mine && <button className="pl-del" onClick={() => deletePrompt(open)}>Delete</button>}
              </div>
            </div>
          </div>
        </div>
      )}

      {adding && (
        <div className="pl-modal" onClick={(e) => e.target.className === "pl-modal" && setAdding(false)}>
          <div className="pl-panel">
            <div className="pl-panel-head">
              <button className="pl-x" onClick={() => setAdding(false)}>×</button>
              <div className="pl-kbadge">＋ New prompt</div>
            </div>
            <div className="pl-panel-body">
              <div className="pl-form">
                <label>Title
                  <input value={form.title} autoFocus onChange={(e) => setForm({ ...form, title: e.target.value })} /></label>
                <div className="pl-form-row">
                  <label>Type
                    <select value={form.kind} onChange={(e) => setForm({ ...form, kind: e.target.value })}>
                      <option value="prompt">Prompt</option>
                      <option value="follow-up">Follow-up</option>
                      <option value="style">Style</option>
                    </select></label>
                  <label>Category
                    <input placeholder="e.g. Marketing" value={form.category} onChange={(e) => setForm({ ...form, category: e.target.value })} /></label>
                </div>
                <label>Prompt text
                  <textarea rows={6} value={form.text} onChange={(e) => setForm({ ...form, text: e.target.value })} /></label>
                <label>Formula <span className="pl-hint">(optional — use [brackets] for blanks)</span>
                  <textarea rows={3} value={form.formula} onChange={(e) => setForm({ ...form, formula: e.target.value })} /></label>
                <div className="pl-panel-actions">
                  <button className="pl-add-btn" onClick={addPrompt}>Add to library</button>
                  <button className="pl-del" onClick={() => setAdding(false)}>Cancel</button>
                </div>
              </div>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}
```

**2. Create the file `src/views/PromptLibrary.css` with exactly this content:**

```css
/* ============================================================
   Prompt Library — self-contained, DNA-Vault aesthetic.
   Uses host theme vars (--surface/--txt/--line/--mut/--soft)
   with fallbacks, so it drops into any hub + supports dark mode.
   Navigation lives on TOP (mobile-friendly, chips scroll).
   ============================================================ */
.pl {
  --pl-teal: #0d9488;
  --pl-indigo: #6366f1;
  --pl-surface: var(--surface, #fff);
  --pl-txt: var(--txt, #1d1d1f);
  --pl-mut: var(--mut, #86868b);
  --pl-line: var(--line, #e7e7ec);
  --pl-soft: var(--soft, #f5f5f7);
  display: flex; flex-direction: column; gap: 16px;
  margin: 0; padding: 0 0 48px;
  color: var(--pl-txt);
}

/* Hero */
.pl-hero {
  display: flex; align-items: flex-start; justify-content: space-between; gap: 20px;
  padding: 26px 28px; border-radius: 26px;
  border: 1px solid color-mix(in srgb, var(--pl-line) 86%, transparent);
  background:
    radial-gradient(700px 300px at 6% -20%, color-mix(in srgb, var(--pl-teal) 16%, transparent), transparent 70%),
    radial-gradient(700px 320px at 105% 130%, color-mix(in srgb, var(--pl-indigo) 15%, transparent), transparent 65%),
    linear-gradient(135deg, color-mix(in srgb, var(--pl-surface) 96%, transparent), color-mix(in srgb, var(--pl-soft) 70%, transparent));
  box-shadow: 0 20px 60px -30px rgba(20,30,80,.45);
}
.pl-hero-txt h1 { margin: 4px 0 8px; font-size: clamp(24px, 4vw, 40px); line-height: 1.02; letter-spacing: -.02em; }
.pl-hero-txt p { margin: 0; color: var(--pl-mut); font-size: 14.5px; max-width: 52ch; }
.pl-eyebrow { font-size: 11px; font-weight: 800; text-transform: uppercase; letter-spacing: .1em;
  color: var(--pl-indigo); }

.pl-add-btn {
  border: none; cursor: pointer; white-space: nowrap;
  padding: 11px 18px; border-radius: 12px; font-weight: 700; font-size: 14px; color: #fff;
  background: linear-gradient(135deg, var(--pl-teal), var(--pl-indigo));
  box-shadow: 0 10px 24px -10px rgba(99,102,241,.7);
}
.pl-add-btn:hover { filter: brightness(1.06); }

/* Top navigation */
.pl-nav {
  position: sticky; top: 0; z-index: 20;
  display: flex; flex-direction: column; gap: 11px;
  /* full-bleed to hub-main padding edges so it reads as a second nav bar */
  margin: 0 -32px; padding: 13px 32px 12px;
  border: none; border-bottom: 1px solid color-mix(in srgb, var(--pl-line) 78%, transparent);
  background: color-mix(in srgb, var(--pl-surface) 90%, transparent);
  -webkit-backdrop-filter: blur(18px) saturate(1.4); backdrop-filter: blur(18px) saturate(1.4);
  box-shadow: 0 10px 22px -18px rgba(0,0,0,.55);
}
.pl-search {
  display: flex; align-items: center; gap: 10px; padding: 11px 14px; border-radius: 12px;
  border: 1px solid var(--pl-line); background: var(--pl-surface);
}
.pl-search span { opacity: .55; }
.pl-search input { flex: 1; border: none; outline: none; background: transparent; color: var(--pl-txt); font-size: 15px; }
.pl-clear { border: none; background: none; cursor: pointer; font-size: 20px; color: var(--pl-mut); line-height: 1; }

.pl-tabs { display: flex; flex-wrap: wrap; gap: 8px; }
.pl-tab {
  display: inline-flex; align-items: center; gap: 7px; cursor: pointer;
  padding: 8px 14px; border-radius: 999px; font-weight: 600; font-size: 13.5px;
  border: 1px solid var(--pl-line); background: var(--pl-surface); color: var(--pl-txt);
  transition: all .12s;
}
.pl-tab em { font-style: normal; font-size: 11px; font-weight: 700; opacity: .6;
  background: color-mix(in srgb, var(--pl-soft) 75%, transparent); padding: 1px 7px; border-radius: 999px; }
.pl-tab:hover { border-color: color-mix(in srgb, var(--pl-indigo) 45%, var(--pl-line)); }
.pl-tab.active {
  color: #fff; border-color: transparent;
  background: linear-gradient(135deg, var(--pl-teal), var(--pl-indigo));
  box-shadow: 0 8px 20px -10px rgba(99,102,241,.7);
}
.pl-tab.active em { background: rgba(255,255,255,.24); opacity: 1; color: #fff; }
.pl-fav.active { background: linear-gradient(135deg, #f59e0b, #d97706); box-shadow: 0 8px 20px -10px rgba(245,158,11,.7); }

/* Category chips — horizontal scroll row (the on-top navigation) */
.pl-cats {
  display: flex; gap: 8px; overflow-x: auto; padding-bottom: 4px;
  scrollbar-width: thin; -webkit-overflow-scrolling: touch;
}
.pl-cats::-webkit-scrollbar { height: 6px; }
.pl-cats::-webkit-scrollbar-thumb { background: color-mix(in srgb, var(--pl-mut) 40%, transparent); border-radius: 999px; }
.pl-catchip {
  white-space: nowrap; cursor: pointer; flex: 0 0 auto;
  padding: 7px 13px; border-radius: 10px; font-size: 13px; font-weight: 600;
  border: 1px solid var(--pl-line); background: color-mix(in srgb, var(--pl-surface) 90%, transparent);
  color: var(--pl-mut);
}
.pl-catchip:hover { color: var(--pl-txt); border-color: color-mix(in srgb, var(--pl-indigo) 40%, var(--pl-line)); }
.pl-catchip.active {
  color: var(--pl-indigo); font-weight: 700;
  border-color: color-mix(in srgb, var(--pl-indigo) 55%, var(--pl-line));
  background: color-mix(in srgb, var(--pl-indigo) 12%, var(--pl-surface));
}

.pl-count { font-size: 12px; color: var(--pl-mut); font-weight: 700; text-transform: uppercase; letter-spacing: .05em; padding-left: 4px; }
.pl-empty { padding: 40px; text-align: center; color: var(--pl-mut); }

/* Cards */
.pl-grid { display: grid; gap: 14px; grid-template-columns: repeat(auto-fill, minmax(266px, 1fr)); }
.pl-card {
  text-align: left; cursor: pointer; display: flex; flex-direction: column; gap: 8px;
  padding: 15px 16px 12px; border-radius: 18px;
  border: 1px solid color-mix(in srgb, var(--pl-line) 88%, transparent);
  background: linear-gradient(150deg, color-mix(in srgb, var(--pl-surface) 96%, transparent), color-mix(in srgb, var(--pl-soft) 60%, transparent));
  box-shadow: 0 10px 32px -20px rgba(0,0,0,.4);
  transition: transform .12s, box-shadow .12s, border-color .12s;
}
.pl-card:hover { transform: translateY(-3px); box-shadow: 0 18px 44px -22px rgba(0,0,0,.5);
  border-color: color-mix(in srgb, var(--pl-indigo) 34%, var(--pl-line)); }
.pl-k-prompt { border-top: 3px solid var(--pl-teal); }
.pl-k-follow-up { border-top: 3px solid var(--pl-indigo); }
.pl-k-style { border-top: 3px solid #d946ef; }
.pl-card-top { display: flex; align-items: center; gap: 8px; }
.pl-kbadge { font-size: 11px; font-weight: 800; letter-spacing: .03em; text-transform: uppercase; color: var(--pl-mut); }
.pl-mine { font-size: 10px; font-weight: 800; text-transform: uppercase; color: var(--pl-teal);
  background: color-mix(in srgb, var(--pl-teal) 14%, transparent); padding: 2px 7px; border-radius: 999px; }
.pl-star { margin-left: auto; color: #f59e0b; font-size: 14px; }
.pl-card-title { font-size: 15.5px; font-weight: 800; line-height: 1.22; color: var(--pl-txt); }
.pl-card-cat { font-size: 12px; font-weight: 600; color: var(--pl-indigo); }
.pl-card-text { font-size: 13px; color: var(--pl-mut); line-height: 1.45;
  display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden; }
.pl-card-foot { margin-top: auto; padding-top: 4px; }
.pl-copy { font-size: 12.5px; font-weight: 700; color: var(--pl-teal); }
.pl-copy:hover { text-decoration: underline; }
.pl-more { grid-column: 1/-1; text-align: center; color: var(--pl-mut); font-size: 13px; padding: 12px; }

/* Right-side panel (reader / add) */
.pl-modal { position: fixed; inset: 0; z-index: 3000; display: flex; justify-content: flex-end;
  background: rgba(0,0,0,.34); -webkit-backdrop-filter: blur(4px); backdrop-filter: blur(4px); }
.pl-panel { width: min(560px, 100%); height: 100%; display: flex; flex-direction: column;
  background: var(--pl-surface); color: var(--pl-txt); box-shadow: -24px 0 80px rgba(0,0,0,.3);
  animation: pl-slide .18s ease; }
@keyframes pl-slide { from { transform: translateX(30px); opacity: .4; } to { transform: none; opacity: 1; } }
.pl-panel-head { display: flex; align-items: center; gap: 10px; padding: 16px 20px; border-bottom: 1px solid var(--pl-line); }
.pl-x { border: none; background: none; font-size: 26px; line-height: 1; cursor: pointer; color: var(--pl-mut); margin-right: 2px; }
.pl-panel-body { padding: 22px; overflow: auto; }
.pl-panel-body h2 { margin: 4px 0 16px; font-size: 25px; line-height: 1.12; }
.pl-label { font-size: 11px; font-weight: 800; text-transform: uppercase; letter-spacing: .08em; color: var(--pl-mut); margin: 16px 0 6px; }
.pl-text { font-size: 15px; line-height: 1.55; color: var(--pl-txt); }
.pl-pre { white-space: pre-wrap; word-break: break-word; font-family: inherit; font-size: 14px; line-height: 1.55;
  color: var(--pl-txt); background: color-mix(in srgb, var(--pl-soft) 72%, transparent);
  border: 1px solid var(--pl-line); border-radius: 12px; padding: 14px; margin: 0; }
.pl-formula { color: var(--pl-indigo); }
.pl-panel-actions { display: flex; gap: 10px; align-items: center; margin-top: 22px; flex-wrap: wrap; }
.pl-del { border: 1px solid var(--pl-line); background: var(--pl-surface); color: #dc2626;
  padding: 11px 16px; border-radius: 12px; font-weight: 700; cursor: pointer; }
.pl-form { display: flex; flex-direction: column; gap: 14px; }
.pl-form label { display: flex; flex-direction: column; gap: 6px; font-size: 13px; font-weight: 700; color: var(--pl-txt); }
.pl-form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
.pl-form input, .pl-form select, .pl-form textarea {
  border: 1px solid var(--pl-line); border-radius: 10px; padding: 10px 12px; font-size: 14px; font-family: inherit;
  background: var(--pl-surface); color: var(--pl-txt); font-weight: 500; }
.pl-form textarea { resize: vertical; }
.pl-hint { font-weight: 500; color: var(--pl-mut); font-size: 11px; }

/* Mobile */
@media (max-width: 720px) {
  .pl { padding: 16px 14px 50px; }
  .pl-hero { flex-direction: column; padding: 22px; }
  .pl-hero .pl-add-btn { width: 100%; }
  .pl-grid { grid-template-columns: 1fr; }
  .pl-panel { width: 100%; }
  .pl-form-row { grid-template-columns: 1fr; }
  .pl-nav { margin: 0 -14px; padding: 11px 14px 10px; }
}
```

**3. Add a new Supabase migration with this SQL and run it** (creates the table for prompts I add myself — the 337 base prompts load live from the public URL, so they are NOT stored here):

```sql
create table if not exists public.prompts (
  id uuid primary key default gen_random_uuid(),
  title text not null default '(untitled)',
  category text default 'General',
  kind text not null default 'prompt',
  text text not null default '',
  formula text default '',
  favorite boolean not null default false,
  source text not null default 'user',
  created_at timestamptz not null default now()
);
grant select, insert, update, delete on public.prompts to anon, authenticated;
grant all on public.prompts to service_role;
alter table public.prompts enable row level security;
create policy "prompts open all" on public.prompts for all using (true) with check (true);
```

**4. Wire it into the app navigation, exactly like the existing apps (Ideas, Wins, Images, Certificate):**
- At the top of `src/App.jsx`, add: `import PromptLibrary from "./views/PromptLibrary.jsx";`
- Add this entry to the `APP_SECTIONS` array:
  `{ id: "prompts", label: "Prompt Library", emoji: "📖", table: "prompts", unit: "prompts", blurb: "Searchable prompts, styles & follow-ups" }`
- In the view router where the app views are chosen by `tab`, add a branch so that when `tab === "prompts"` it renders `<PromptLibrary />`.

Do not change, remove, or restyle anything else in my hub.

=== COPY EVERYTHING UP TO HERE ===
---

## What it does
- New **Prompt Library** tab (and homepage tile)
- Top navigation bar: search + type tabs (Prompts / Follow-ups / Styles) + a scrollable category row + Favorites — works on mobile
- One-click copy; add / delete your own prompts (stored in your hub's database)
- The 337 base prompts are read live from `raw.githubusercontent.com/fayamonkey/agenthub_dev/main/promptLibrary.json`, so they always stay in sync with the source.
