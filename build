#!/usr/bin/env python3
"""
CrossMux Reader - a daily EPUB of full articles for e-readers running
CrossMux / CrossPoint (or anything with an OPDS catalog browser).

Each run:
  1. Reads config.yaml (topics, feeds, keywords).
  2. Picks the newest unseen article(s) per topic and extracts the full text.
  3. Builds one EPUB "issue" for the day: docs/issues/daily-YYYY-MM-DD.epub
     (also copied to docs/latest.epub).
  4. Writes an OPDS catalog (docs/opds.xml) listing recent issues, so the
     reader can browse and download them over Wi-Fi.
  5. Records shown articles in docs/state.json so there are no repeats.

GitHub Pages serves the docs/ folder.
"""

from __future__ import annotations

import calendar
import datetime as dt
import html
import json
import os
import re
import shutil
import sys
import time
import uuid
import zipfile
from pathlib import Path

import feedparser
import requests
import yaml

try:
    import trafilatura
except ImportError:
    trafilatura = None

ROOT = Path(__file__).parent
DOCS = ROOT / "docs"
ISSUES = DOCS / "issues"
STATE_FILE = DOCS / "state.json"
USER_AGENT = "CrossMuxReader/1.0 (personal e-reader digest; +https://github.com)"
TIMEOUT = 20


def load_config() -> dict:
    with open(ROOT / "config.yaml", encoding="utf-8") as f:
        return yaml.safe_load(f)


def load_state() -> dict:
    if STATE_FILE.exists():
        try:
            return json.loads(STATE_FILE.read_text(encoding="utf-8"))
        except json.JSONDecodeError:
            pass
    return {"shown": []}


def save_state(state: dict) -> None:
    state["shown"] = state["shown"][-1000:]
    STATE_FILE.write_text(json.dumps(state, indent=2), encoding="utf-8")


def strip_tags(text: str) -> str:
    text = re.sub(r"<(script|style)[^>]*>.*?</\1>", " ", text, flags=re.S | re.I)
    # photos + captions ("... AP Photo/Name") are useless on e-ink
    text = re.sub(r"<figure[^>]*>.*?</figure>", "\n", text, flags=re.S | re.I)
    text = re.sub(r"<figcaption[^>]*>.*?</figcaption>", "\n", text, flags=re.S | re.I)
    # inline tags (links, bold) vanish without leaving a gap; block tags break lines
    text = re.sub(r"</?(a|b|strong|i|em|span|sup|sub|abbr|cite|q|u|small|mark)\b[^>]*>", "", text, flags=re.I)
    text = re.sub(r"<br\s*/?>|</p>|</h\d>|</li>", "\n", text, flags=re.I)
    text = re.sub(r"<[^>]+>", " ", text)
    text = html.unescape(text)
    lines = []
    for ln in text.split("\n"):
        ln = re.sub(r"[ \t\u00a0]+", " ", ln).strip()
        ln = re.sub(r"\s+([,.;:!?)\]\u201d\u2019])", r"\1", ln)  # "decline , email" -> "decline, email"
        ln = re.sub(r"([(\[\u201c\u2018])\s+", r"\1", ln)        # "\u201c Today" -> "\u201cToday"
        if ln:
            lines.append(ln)
    return "\n".join(lines)


def entry_time(entry) -> float:
    for key in ("published_parsed", "updated_parsed"):
        t = entry.get(key)
        if t:
            return calendar.timegm(t)
    return 0.0


def entry_summary(entry) -> str:
    return strip_tags(entry.get("summary", "") or "")


def entry_feed_content(entry) -> str:
    """Full text if the feed itself carries it (The Conversation does)."""
    best = ""
    for c in entry.get("content", []) or []:
        txt = strip_tags(c.get("value", ""))
        if len(txt) > len(best):
            best = txt
    return best


def fetch_article_text(url: str) -> str:
    if trafilatura is None:
        return ""
    try:
        r = requests.get(url, headers={"User-Agent": USER_AGENT}, timeout=TIMEOUT)
        r.raise_for_status()
        text = trafilatura.extract(
            r.text, include_comments=False, include_tables=False, favor_precision=True
        )
        return text or ""
    except Exception as exc:  # network errors shouldn't kill the whole run
        print(f"    ! could not fetch {url}: {exc}", file=sys.stderr)
        return ""


CLUTTER = re.compile(
    r"^(advertisement|subscribe|sign up|read more|related:|share this|"
    r"this article is republished|disclosure statement|stay up to date|"
    r"get the conversation|sign up for)",
    re.I,
)
# Author disclosure statements at the end of The Conversation articles
DISCLOSURE = re.compile(
    r"(does not work for, consult, own shares in|receives? funding from|has received funding|"
    r"has no relevant affiliations|declares? no |is a member of .* and has|"
    r"have disclosed no relevant affiliations|disclosed no relevant affiliations)",
    re.I,
)
# Photo captions / credits that sneak into extracted text
CREDIT = re.compile(
    r"(getty images|ap photo|reuters|shutterstock|afp via|via wikimedia|"
    r"cc by|cc-by|photo by|image credit|/flickr|istock|nasa/jpl)",
    re.I,
)


def clean_paragraphs(text: str) -> list[str]:
    paras = []
    for p in re.split(r"\n+", text):
        p = p.strip()
        if len(p) < 2 or CLUTTER.match(p):
            continue
        if CREDIT.search(p) and len(p) < 140:  # short line with a photo credit = caption
            continue
        if DISCLOSURE.search(p):
            continue
        paras.append(p)
    return paras



def matches(text: str, words: list[str]) -> bool:
    """Whole-word match, so "charging" doesn't hit "discharging" and "drone" not "drones"-only typos."""
    return any(re.search(r"\b" + re.escape(w) + r"\b", text) for w in words)


def candidates_for(topic: dict, max_age_days: int, shown: set[str]) -> list[dict]:
    keywords = [k.lower() for k in topic.get("keywords", []) or []]
    exclude = [k.lower() for k in topic.get("exclude_keywords", []) or []]
    cutoff = time.time() - max_age_days * 86400
    out, seen_links = [], set()
    for feed_url in topic["feeds"]:
        try:
            resp = requests.get(feed_url, headers={"User-Agent": USER_AGENT}, timeout=TIMEOUT)
            feed = feedparser.parse(resp.content)
        except Exception as exc:
            print(f"    ! feed failed {feed_url}: {exc}", file=sys.stderr)
            continue
        source = feed.feed.get("title", feed_url)
        for e in feed.entries:
            link = e.get("link", "")
            if not link or link in shown or link in seen_links:
                continue
            ts = entry_time(e)
            if ts and ts < cutoff:
                continue
            hay = f"{e.get('title', '')} {entry_summary(e)}".lower()
            if keywords and not matches(hay, keywords):
                continue
            if exclude and matches(hay, exclude):
                continue
            seen_links.add(link)
            out.append({"entry": e, "link": link, "ts": ts, "source": source})
    out.sort(key=lambda c: c["ts"], reverse=True)
    return out


def short_source(source: str) -> str:
    # "Science + Tech – The Conversation" -> "The Conversation"
    parts = re.split(r"\s+[–—-]\s+", source)
    return parts[-1].strip() if parts else source




def is_heading(p: str) -> bool:
    return len(p) < 70 and not re.search(r"[.!?:;,”\"…)]$", p)


# ---------------------------------------------------------------- selection
def pick_articles(topic, cfg, shown, used):
    n_want = int(topic.get("articles", cfg.get("articles_per_topic", 1)))
    max_words = int(cfg.get("max_words", 0) or 0)
    picked = []
    for c in candidates_for(topic, cfg.get("max_age_days", 4), shown | used)[:10]:
        e = c["entry"]
        text = entry_feed_content(e)
        if len(text) < 1200:                       # feed only has a teaser
            text = fetch_article_text(c["link"]) or text
        paras = clean_paragraphs(text)
        words = sum(len(p.split()) for p in paras)
        if words < 120:
            continue
        if max_words and words > max_words:       # optional: skip very long reads
            continue
        title = strip_tags(e.get("title", "Untitled"))
        author = strip_tags(e.get("author", "") or "")
        date = dt.datetime.utcfromtimestamp(c["ts"]).strftime("%b %d") if c["ts"] else ""
        picked.append({
            "topic": topic["name"], "title": title, "author": author, "date": date,
            "source": short_source(c["source"]), "link": c["link"], "paras": paras,
            "words": words,
        })
        used.add(c["link"])
        if len(picked) >= n_want:
            break
    return picked


# ---------------------------------------------------------------- EPUB
CSS = """
body { font-family: serif; line-height: 1.45; margin: 0 0.4em; }
h1 { font-size: 1.35em; line-height: 1.2; margin: 0.2em 0 0.3em 0; }
h2 { font-size: 1.05em; margin: 1em 0 0.3em 0; page-break-after: avoid; }
p { margin: 0 0 0.6em 0; text-indent: 0; }
.topic { font-family: sans-serif; font-size: 0.75em; font-weight: bold;
         letter-spacing: 0.08em; text-transform: uppercase; margin-top: 0.4em; }
.by { font-family: sans-serif; font-size: 0.8em; margin-bottom: 1em; }
.end { font-family: sans-serif; font-size: 0.75em; margin-top: 1.2em;
       border-top: 1px solid #000; padding-top: 0.4em; }
.toc p { margin: 0 0 0.5em 0; }
.toc .t { font-family: sans-serif; font-size: 0.75em; text-transform: uppercase; }
"""


def x(t: str) -> str:
    return html.escape(t, quote=True)


def xhtml(title: str, body: str) -> str:
    return f"""<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:epub="http://www.idpf.org/2007/ops" xml:lang="en" lang="en">
<head><meta charset="utf-8"/><title>{x(title)}</title>
<link rel="stylesheet" type="text/css" href="style.css"/></head>
<body>
{body}
</body></html>
"""


def article_xhtml(a: dict) -> str:
    meta = " · ".join(v for v in (a["author"], a["source"], a["date"]) if v)
    body = [f'<p class="topic">{x(a["topic"])}</p>', f"<h1>{x(a['title'])}</h1>",
            f'<p class="by">{x(meta)}</p>']
    for p in a["paras"]:
        body.append(f"<h2>{x(p)}</h2>" if is_heading(p) else f"<p>{x(p)}</p>")
    body.append(f'<p class="end">Republished from {x(a["source"])} under a Creative Commons '
                f'license (CC BY-ND). Original: {x(a["link"])}</p>')
    return xhtml(a["title"], "\n".join(body))


def contents_xhtml(issue_title: str, arts: list) -> str:
    rows = [f"<h1>{x(issue_title)}</h1>", '<div class="toc">']
    for i, a in enumerate(arts, 1):
        mins = max(1, round(a["words"] / 230))
        rows.append(f'<p><span class="t">{x(a["topic"])} · {mins} min</span><br/>'
                    f'<a href="a{i:02d}.xhtml">{x(a["title"])}</a></p>')
    rows.append("</div>")
    return xhtml(issue_title, "\n".join(rows))


def nav_xhtml(issue_title: str, arts: list) -> str:
    items = "\n".join(f'<li><a href="a{i:02d}.xhtml">{x(a["topic"])}: {x(a["title"])}</a></li>'
                      for i, a in enumerate(arts, 1))
    return f"""<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:epub="http://www.idpf.org/2007/ops" lang="en">
<head><meta charset="utf-8"/><title>Contents</title></head>
<body><nav epub:type="toc" id="toc"><h1>Contents</h1><ol>
<li><a href="contents.xhtml">Contents</a></li>
{items}
</ol></nav></body></html>
"""


def ncx(issue_title: str, book_id: str, arts: list) -> str:
    points = ['<navPoint id="n0" playOrder="1"><navLabel><text>Contents</text></navLabel>'
              '<content src="contents.xhtml"/></navPoint>']
    for i, a in enumerate(arts, 1):
        points.append(f'<navPoint id="n{i}" playOrder="{i + 1}"><navLabel><text>'
                      f'{x(a["topic"])}: {x(a["title"])}</text></navLabel>'
                      f'<content src="a{i:02d}.xhtml"/></navPoint>')
    return f"""<?xml version="1.0" encoding="utf-8"?>
<ncx xmlns="http://www.daisy.org/z3986/2005/ncx/" version="2005-1">
<head><meta name="dtb:uid" content="{book_id}"/><meta name="dtb:depth" content="1"/>
<meta name="dtb:totalPageCount" content="0"/><meta name="dtb:maxPageNumber" content="0"/></head>
<docTitle><text>{x(issue_title)}</text></docTitle>
<navMap>{''.join(points)}</navMap></ncx>
"""


def opf(issue_title: str, book_id: str, arts: list, modified: str, date: str) -> str:
    items = ['<item id="css" href="style.css" media-type="text/css"/>',
             '<item id="nav" href="nav.xhtml" media-type="application/xhtml+xml" properties="nav"/>',
             '<item id="ncx" href="toc.ncx" media-type="application/x-dtbncx+xml"/>',
             '<item id="contents" href="contents.xhtml" media-type="application/xhtml+xml"/>']
    spine = ['<itemref idref="contents"/>']
    for i in range(1, len(arts) + 1):
        items.append(f'<item id="a{i:02d}" href="a{i:02d}.xhtml" media-type="application/xhtml+xml"/>')
        spine.append(f'<itemref idref="a{i:02d}"/>')
    return f"""<?xml version="1.0" encoding="utf-8"?>
<package xmlns="http://www.idpf.org/2007/opf" version="3.0" unique-identifier="bookid" xml:lang="en">
<metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
<dc:identifier id="bookid">{book_id}</dc:identifier>
<dc:title>{x(issue_title)}</dc:title>
<dc:creator>CrossMux Reader</dc:creator>
<dc:language>en</dc:language>
<dc:date>{date}</dc:date>
<meta property="dcterms:modified">{modified}</meta>
</metadata>
<manifest>{''.join(items)}</manifest>
<spine toc="ncx">{''.join(spine)}</spine>
</package>
"""


def write_epub(path: Path, issue_title: str, arts: list, date: str) -> None:
    book_id = f"urn:uuid:{uuid.uuid5(uuid.NAMESPACE_URL, 'crossmux-reader:' + date)}"
    modified = dt.datetime.now(dt.timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    with zipfile.ZipFile(path, "w") as z:
        z.writestr(zipfile.ZipInfo("mimetype"), "application/epub+zip",
                   compress_type=zipfile.ZIP_STORED)  # must be first and uncompressed
        def w(name, data):
            z.writestr(name, data, compress_type=zipfile.ZIP_DEFLATED)
        w("META-INF/container.xml", """<?xml version="1.0" encoding="utf-8"?>
<container version="1.0" xmlns="urn:oasis:names:tc:opendocument:xmlns:container">
<rootfiles><rootfile full-path="OEBPS/content.opf" media-type="application/oebps-package+xml"/></rootfiles>
</container>""")
        w("OEBPS/content.opf", opf(issue_title, book_id, arts, modified, date))
        w("OEBPS/toc.ncx", ncx(issue_title, book_id, arts))
        w("OEBPS/nav.xhtml", nav_xhtml(issue_title, arts))
        w("OEBPS/style.css", CSS)
        w("OEBPS/contents.xhtml", contents_xhtml(issue_title, arts))
        for i, a in enumerate(arts, 1):
            w(f"OEBPS/a{i:02d}.xhtml", article_xhtml(a))


# ---------------------------------------------------------------- OPDS
def base_url(cfg) -> str:
    if cfg.get("base_url"):
        return cfg["base_url"].rstrip("/") + "/"
    repo = os.environ.get("GITHUB_REPOSITORY", "")       # "Owner/repo" inside Actions
    if "/" in repo:
        owner, name = repo.split("/", 1)
        return f"https://{owner.lower()}.github.io/{name}/"
    return ""


def write_opds(cfg, issues_meta: list) -> None:
    base = base_url(cfg)
    now = dt.datetime.now(dt.timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    entries = []
    for m in issues_meta:
        href = base + "issues/" + m["file"]
        entries.append(f"""<entry>
  <title>{x(m['title'])}</title>
  <id>urn:crossmux-reader:{m['date']}</id>
  <updated>{m['updated']}</updated>
  <author><name>CrossMux Reader</name></author>
  <dc:language>en</dc:language>
  <summary>{x(m['summary'])}</summary>
  <link rel="http://opds-spec.org/acquisition" href="{x(href)}" type="application/epub+zip"/>
</entry>""")
    feed = f"""<?xml version="1.0" encoding="utf-8"?>
<feed xmlns="http://www.w3.org/2005/Atom" xmlns:dc="http://purl.org/dc/terms/"
      xmlns:opds="http://opds-spec.org/2010/catalog">
<id>urn:crossmux-reader:catalog</id>
<title>{x(cfg.get('catalog_title', 'Daily Articles'))}</title>
<updated>{now}</updated>
<author><name>CrossMux Reader</name></author>
<link rel="self" href="{x(base)}opds.xml" type="application/atom+xml;profile=opds-catalog;kind=acquisition"/>
<link rel="start" href="{x(base)}opds.xml" type="application/atom+xml;profile=opds-catalog;kind=acquisition"/>
{''.join(entries)}
</feed>
"""
    (DOCS / "opds.xml").write_text(feed, encoding="utf-8")


def write_index(cfg, issues_meta: list) -> None:
    base = base_url(cfg)
    rows = "".join(f'<li><a href="issues/{m["file"]}">{x(m["title"])}</a> - {x(m["summary"])}</li>'
                   for m in issues_meta)
    (DOCS / "index.html").write_text(f"""<!DOCTYPE html><html><head><meta charset="utf-8">
<meta name="robots" content="noindex"><title>Daily Articles</title></head>
<body style="font-family:Arial;padding:16px;max-width:760px">
<h2>{x(cfg.get('catalog_title', 'Daily Articles'))}</h2>
<p>OPDS catalog for your e-reader: <code>{x(base)}opds.xml</code><br>
Latest issue: <a href="latest.epub">latest.epub</a></p>
<ol>{rows}</ol></body></html>""", encoding="utf-8")


# ---------------------------------------------------------------- main
def main() -> int:
    cfg = load_config()
    state = load_state()
    shown = set(state.get("shown", []))
    DOCS.mkdir(exist_ok=True)
    ISSUES.mkdir(exist_ok=True)
    (DOCS / ".nojekyll").write_text("")

    tz = cfg.get("timezone_offset_hours", -5)
    today = dt.datetime.now(dt.timezone(dt.timedelta(hours=tz)))
    date = today.strftime("%Y-%m-%d")
    issue_title = f"{cfg.get('issue_name', 'Daily Articles')} · {today.strftime('%a %b')} {today.day}"

    meta_path = DOCS / "issues.json"
    existing = json.loads(meta_path.read_text()) if meta_path.exists() else []
    if any(m["date"] == date for m in existing) and os.environ.get("FORCE") != "1":
        print(f"Today's issue ({date}) already exists - skipping. Run with FORCE=1 to rebuild.")
        write_opds(cfg, existing)
        write_index(cfg, existing)
        return 0

    # Articles that match a keyword topic (e.g. Batteries) are kept for that topic:
    # the general topics (Technology, Nature...) skip them, so nothing doubles up.
    claimed = [k for t in cfg["topics"] for k in (t.get("keywords") or [])]
    for t in cfg["topics"]:
        if not t.get("keywords") and cfg.get("keep_topics_separate", True):
            t["exclude_keywords"] = list(t.get("exclude_keywords") or []) + claimed

    arts, used = [], set()
    for topic in cfg["topics"]:
        print(f"* {topic['name']}")
        got = pick_articles(topic, cfg, shown, used)
        for a in got:
            print(f"    -> {a['title']} ({a['words']} words)")
        if not got:
            print("    -> nothing new")
        arts += got

    if arts:
        fname = f"daily-{date}.epub"
        write_epub(ISSUES / fname, issue_title, arts, date)
        shutil.copyfile(ISSUES / fname, DOCS / "latest.epub")
        state["shown"] += [a["link"] for a in arts]
        meta = json.loads((DOCS / "issues.json").read_text()) if (DOCS / "issues.json").exists() else []
        meta = [m for m in meta if m["date"] != date]  # re-run same day replaces the issue
        meta.insert(0, {
            "date": date, "file": fname, "title": issue_title,
            "updated": dt.datetime.now(dt.timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
            "summary": " | ".join(f"{a['topic']}: {a['title']}" for a in arts),
        })
        keep = int(cfg.get("keep_issues", 14))
        for old in meta[keep:]:
            (ISSUES / old["file"]).unlink(missing_ok=True)
        meta = meta[:keep]
        (DOCS / "issues.json").write_text(json.dumps(meta, indent=2), encoding="utf-8")
        save_state(state)
        print(f"Wrote {fname} with {len(arts)} articles")
    else:
        meta = json.loads((DOCS / "issues.json").read_text()) if (DOCS / "issues.json").exists() else []
        print("No new articles today - catalog unchanged")

    write_opds(cfg, meta)
    write_index(cfg, meta)
    return 0


if __name__ == "__main__":
    sys.exit(main())
