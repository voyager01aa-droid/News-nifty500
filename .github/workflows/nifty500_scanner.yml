#!/usr/bin/env python3
"""
Nifty 500 Pulse — 24/7 Free RSS News Scanner & Telegram Alert Bot
Zero external dependencies (Python 3 standard library only).

Usage:
  1. Continuous 24/7 mode (every 30s):
     TELEGRAM_BOT_TOKEN="..." TELEGRAM_CHAT_ID="..." python3 nifty500_telegram_bot.py --interval 30

  2. Single-scan mode (for GitHub Actions / cron):
     TELEGRAM_BOT_TOKEN="..." TELEGRAM_CHAT_ID="..." python3 nifty500_telegram_bot.py --once

  3. Test alert (verifies Bot Token & Chat ID):
     TELEGRAM_BOT_TOKEN="..." TELEGRAM_CHAT_ID="..." python3 nifty500_telegram_bot.py --test

  4. Offline dry-run self-test:
     python3 nifty500_telegram_bot.py --dry-run
"""

import argparse
import hashlib
import html
import json
import os
import re
import sys
import time
import urllib.error
import urllib.parse
import urllib.request
import xml.etree.ElementTree as ET
from datetime import datetime, timezone

# ---------------------------------------------------------------------------
# 1. VERIFIED FREE INDIAN MARKET RSS FEEDS
# ---------------------------------------------------------------------------
FREE_RSS_FEEDS = [
    ("Economic Times Stocks", "https://economictimes.indiatimes.com/markets/stocks/rssfeeds/2146842.cms"),
    ("Economic Times Markets", "https://economictimes.indiatimes.com/markets/rssfeeds/1977021501.cms"),
    ("LiveMint Markets", "https://www.livemint.com/rss/markets"),
    ("LiveMint Companies", "https://www.livemint.com/rss/companies"),
    ("Moneycontrol Latest", "https://www.moneycontrol.com/rss/latestnews.xml"),
]

# ---------------------------------------------------------------------------
# 2. NIFTY 500 STOCK DIRECTORY (Expandable)
# ---------------------------------------------------------------------------
NIFTY500_STOCKS = [
    {"symbol": "RELIANCE", "name": "Reliance Industries", "aliases": ["reliance", "ril", "jio"], "sector": "Energy & Telecom", "tier": "Nifty 50"},
    {"symbol": "TCS", "name": "Tata Consultancy Services", "aliases": ["tcs", "tata consultancy"], "sector": "IT", "tier": "Nifty 50"},
    {"symbol": "HDFCBANK", "name": "HDFC Bank", "aliases": ["hdfc bank", "hdfcbank"], "sector": "Banking", "tier": "Nifty 50"},
    {"symbol": "ICICIBANK", "name": "ICICI Bank", "aliases": ["icici bank", "icicibank"], "sector": "Banking", "tier": "Nifty 50"},
    {"symbol": "INFY", "name": "Infosys", "aliases": ["infosys", "infy"], "sector": "IT", "tier": "Nifty 50"},
    {"symbol": "BHARTIARTL", "name": "Bharti Airtel", "aliases": ["bharti airtel", "airtel"], "sector": "Telecom", "tier": "Nifty 50"},
    {"symbol": "SBIN", "name": "State Bank of India", "aliases": ["sbi", "state bank of india"], "sector": "Banking", "tier": "Nifty 50"},
    {"symbol": "ITC", "name": "ITC Ltd", "aliases": ["itc"], "sector": "FMCG", "tier": "Nifty 50"},
    {"symbol": "LT", "name": "Larsen & Toubro", "aliases": ["larsen & toubro", "l&t"], "sector": "Infrastructure", "tier": "Nifty 50"},
    {"symbol": "BAJFINANCE", "name": "Bajaj Finance", "aliases": ["bajaj finance"], "sector": "Financial Services", "tier": "Nifty 50"},
    {"symbol": "HINDUNILVR", "name": "Hindustan Unilever", "aliases": ["hindustan unilever", "hul"], "sector": "FMCG", "tier": "Nifty 50"},
    {"symbol": "KOTAKBANK", "name": "Kotak Mahindra Bank", "aliases": ["kotak mahindra", "kotak bank"], "sector": "Banking", "tier": "Nifty 50"},
    {"symbol": "HCLTECH", "name": "HCL Technologies", "aliases": ["hcl tech", "hcl technologies"], "sector": "IT", "tier": "Nifty 50"},
    {"symbol": "WIPRO", "name": "Wipro", "aliases": ["wipro"], "sector": "IT", "tier": "Nifty 50"},
    {"symbol": "AXISBANK", "name": "Axis Bank", "aliases": ["axis bank"], "sector": "Banking", "tier": "Nifty 50"},
    {"symbol": "SUNPHARMA", "name": "Sun Pharmaceutical", "aliases": ["sun pharma", "sun pharmaceutical"], "sector": "Pharma", "tier": "Nifty 50"},
    {"symbol": "MARUTI", "name": "Maruti Suzuki", "aliases": ["maruti suzuki", "maruti"], "sector": "Auto", "tier": "Nifty 50"},
    {"symbol": "TATAMOTORS", "name": "Tata Motors", "aliases": ["tata motors"], "sector": "Auto", "tier": "Nifty 50"},
    {"symbol": "M&M", "name": "Mahindra & Mahindra", "aliases": ["mahindra & mahindra", "mahindra"], "sector": "Auto", "tier": "Nifty 50"},
    {"symbol": "NTPC", "name": "NTPC Ltd", "aliases": ["ntpc"], "sector": "Power", "tier": "Nifty 50"},
    {"symbol": "POWERGRID", "name": "Power Grid Corp", "aliases": ["power grid", "powergrid"], "sector": "Power", "tier": "Nifty 50"},
    {"symbol": "COALINDIA", "name": "Coal India", "aliases": ["coal india"], "sector": "Metals & Mining", "tier": "Nifty 50"},
    {"symbol": "ONGC", "name": "ONGC", "aliases": ["ongc"], "sector": "Oil & Gas", "tier": "Nifty 50"},
    {"symbol": "BPCL", "name": "Bharat Petroleum", "aliases": ["bpcl", "bharat petroleum"], "sector": "Oil & Gas", "tier": "Nifty 50"},
    {"symbol": "TATASTEEL", "name": "Tata Steel", "aliases": ["tata steel"], "sector": "Metals & Mining", "tier": "Nifty 50"},
    {"symbol": "JSWSTEEL", "name": "JSW Steel", "aliases": ["jsw steel"], "sector": "Metals & Mining", "tier": "Nifty 50"},
    {"symbol": "HINDALCO", "name": "Hindalco Industries", "aliases": ["hindalco"], "sector": "Metals & Mining", "tier": "Nifty 50"},
    {"symbol": "TITAN", "name": "Titan Company", "aliases": ["titan"], "sector": "Consumer", "tier": "Nifty 50"},
    {"symbol": "ADANIENT", "name": "Adani Enterprises", "aliases": ["adani enterprises"], "sector": "Diversified", "tier": "Nifty 50"},
    {"symbol": "ADANIPORTS", "name": "Adani Ports", "aliases": ["adani ports"], "sector": "Infrastructure", "tier": "Nifty 50"},
    {"symbol": "ULTRACEMCO", "name": "UltraTech Cement", "aliases": ["ultratech"], "sector": "Cement", "tier": "Nifty 50"},
    {"symbol": "SHREECEM", "name": "Shree Cement", "aliases": ["shree cement"], "sector": "Cement", "tier": "Nifty Next 50"},
    {"symbol": "CIPLA", "name": "Cipla", "aliases": ["cipla"], "sector": "Pharma", "tier": "Nifty 50"},
    {"symbol": "DRREDDY", "name": "Dr. Reddy's Labs", "aliases": ["dr reddy", "dr. reddy"], "sector": "Pharma", "tier": "Nifty 50"},
    {"symbol": "EICHERMOT", "name": "Eicher Motors", "aliases": ["eicher motors", "royal enfield"], "sector": "Auto", "tier": "Nifty 50"},
    {"symbol": "TATACONSUM", "name": "Tata Consumer Products", "aliases": ["tata consumer"], "sector": "FMCG", "tier": "Nifty 50"},
    {"symbol": "BEL", "name": "Bharat Electronics", "aliases": ["bharat electronics", "bel "], "sector": "Defence", "tier": "Nifty 50"},
    {"symbol": "HAL", "name": "Hindustan Aeronautics", "aliases": ["hindustan aeronautics", "hal "], "sector": "Defence", "tier": "Nifty Next 50"},
    {"symbol": "HYUNDAI", "name": "Hyundai Motor India", "aliases": ["hyundai motor", "hyundai"], "sector": "Auto", "tier": "Nifty Next 50"},
    {"symbol": "SBICARD", "name": "SBI Cards", "aliases": ["sbi cards", "sbi card", "sbicard"], "sector": "Financial Services", "tier": "Nifty Midcap 150"},
    {"symbol": "SWIGGY", "name": "Swiggy", "aliases": ["swiggy", "instamart"], "sector": "Consumer Tech", "tier": "Nifty Next 50"},
    {"symbol": "ETERNAL", "name": "Zomato / Eternal", "aliases": ["zomato", "blinkit", "eternal"], "sector": "Consumer Tech", "tier": "Nifty 50"},
    {"symbol": "PAYTM", "name": "One97 Communications (Paytm)", "aliases": ["paytm", "one97"], "sector": "Consumer Tech", "tier": "Nifty Midcap 150"},
    {"symbol": "DIXON", "name": "Dixon Technologies", "aliases": ["dixon tech", "dixon"], "sector": "Electronics", "tier": "Nifty Midcap 150"},
    {"symbol": "BHEL", "name": "Bharat Heavy Electricals", "aliases": ["bhel"], "sector": "Capital Goods", "tier": "Nifty Midcap 150"},
    {"symbol": "NMDC", "name": "NMDC Ltd", "aliases": ["nmdc"], "sector": "Metals & Mining", "tier": "Nifty Midcap 150"},
    {"symbol": "TATACHEM", "name": "Tata Chemicals", "aliases": ["tata chemicals", "tata investment", "tata sons"], "sector": "Chemicals", "tier": "Nifty Midcap 150"},
    {"symbol": "WELCORP", "name": "Welspun Corp", "aliases": ["welspun corp", "welspun"], "sector": "Metals & Mining", "tier": "Nifty Smallcap 250"},
    {"symbol": "POONAWALLA", "name": "Poonawalla Fincorp", "aliases": ["poonawalla"], "sector": "Financial Services", "tier": "Nifty Midcap 150"},
    {"symbol": "ZYDUSLIFE", "name": "Zydus Lifesciences", "aliases": ["zydus life", "zydus"], "sector": "Pharma", "tier": "Nifty Next 50"},
    {"symbol": "APLAPOLLO", "name": "APL Apollo Tubes", "aliases": ["apl apollo"], "sector": "Metals & Mining", "tier": "Nifty Midcap 150"},
    {"symbol": "MTARTECH", "name": "MTAR Technologies", "aliases": ["mtar tech", "mtar", "zen tech", "paras defence"], "sector": "Defence", "tier": "Nifty Smallcap 250"},
    {"symbol": "HEG", "name": "HEG Ltd", "aliases": ["heg advanced", "heg ltd", "heg "], "sector": "Capital Goods", "tier": "Nifty Smallcap 250"},
    {"symbol": "STLTECH", "name": "Sterlite Technologies", "aliases": ["sterlite tech", "sterlite technologies"], "sector": "Telecom", "tier": "Nifty Smallcap 250"},
    {"symbol": "EMCURE", "name": "Emcure Pharmaceuticals", "aliases": ["emcure"], "sector": "Pharma", "tier": "Nifty Smallcap 250"},
    {"symbol": "NCC", "name": "NCC Ltd", "aliases": ["ncc ltd", "ncc "], "sector": "Infrastructure", "tier": "Nifty Smallcap 250"},
    {"symbol": "MPHASIS", "name": "Mphasis", "aliases": ["mphasis"], "sector": "IT", "tier": "Nifty Midcap 150"},
    {"symbol": "INDIGO", "name": "InterGlobe Aviation", "aliases": ["indigo", "interglobe"], "sector": "Aviation", "tier": "Nifty Next 50"},
    {"symbol": "TRENT", "name": "Trent Ltd", "aliases": ["trent", "zudio"], "sector": "Consumer", "tier": "Nifty 50"},
    {"symbol": "VEDL", "name": "Vedanta", "aliases": ["vedanta"], "sector": "Metals & Mining", "tier": "Nifty Next 50"},
    {"symbol": "IOC", "name": "Indian Oil Corp", "aliases": ["indian oil", "iocl"], "sector": "Oil & Gas", "tier": "Nifty Next 50"},
    {"symbol": "GAIL", "name": "GAIL India", "aliases": ["gail"], "sector": "Oil & Gas", "tier": "Nifty Next 50"},
    {"symbol": "RECLTD", "name": "REC Ltd", "aliases": ["rec ltd", "rural electrification"], "sector": "Financial Services", "tier": "Nifty Next 50"},
    {"symbol": "PFC", "name": "Power Finance Corp", "aliases": ["power finance", "pfc"], "sector": "Financial Services", "tier": "Nifty Next 50"},
    {"symbol": "IRFC", "name": "IRFC", "aliases": ["irfc"], "sector": "Financial Services", "tier": "Nifty Next 50"},
    {"symbol": "RVNL", "name": "Rail Vikas Nigam", "aliases": ["rvnl", "rail vikas"], "sector": "Infrastructure", "tier": "Nifty Midcap 150"},
    {"symbol": "MAZDOCK", "name": "Mazagon Dock", "aliases": ["mazagon dock", "mazdock"], "sector": "Defence", "tier": "Nifty Midcap 150"},
    {"symbol": "SUZLON", "name": "Suzlon Energy", "aliases": ["suzlon"], "sector": "Power", "tier": "Nifty Midcap 150"},
    {"symbol": "DELTACORP", "name": "Delta Corp", "aliases": ["delta corp"], "sector": "Consumer", "tier": "Nifty Smallcap 250"},
    {"symbol": "ESCORTS", "name": "Escorts Kubota", "aliases": ["escorts"], "sector": "Auto", "tier": "Nifty Midcap 150"},
    {"symbol": "ENGINERSIN", "name": "Engineers India", "aliases": ["engineers india"], "sector": "Infrastructure", "tier": "Nifty Smallcap 250"},
    {"symbol": "JIOFIN", "name": "Jio Financial Services", "aliases": ["jio financial", "jio platforms"], "sector": "Financial Services", "tier": "Nifty 50"},
]

# ---------------------------------------------------------------------------
# 3. IMPACT PREDICTION ENGINE
# ---------------------------------------------------------------------------
CATALYST_RULES = [
    ("Order Win / Contract", re.compile(r"\b(order win|bags|wins|secured|contract|mou|battery supply|defence order|deal win)\b", re.I), 34),
    ("Strong Earnings Beat", re.compile(r"\b(profit jumps|profit surges|net profit rises|beats estimates|record profit|revenue jumps|sales grow|exports jump)\b", re.I), 30),
    ("Upper Circuit / Breakout", re.compile(r"\b(upper circuit|rallies|soars|surges|multibagger|all-time high|52-week high)\b", re.I), 26),
    ("Dividend / Buyback / Bonus", re.compile(r"\b(dividend|buyback|bonus issue|stock split)\b", re.I), 16),
    ("Strategic Listing / M&A", re.compile(r"\b(listing plan|merger|acquisition|strategic partner|taps aramco|expansion|capex|raises.*outlook|upgrade)\b", re.I), 20),
    ("Asset Quality / Margin Boost", re.compile(r"\b(bad loan costs fall|margin expands|debt reduction|debt-free)\b", re.I), 18),
    ("Block Deal / Stake Sale", re.compile(r"\b(block deal|stake sale|pare stake|ofs|offer for sale|promoter sells|selloff)\b", re.I), -24),
    ("Earnings Miss / Profit Drop", re.compile(r"\b(profit falls|profit drops|net loss|misses estimates|higher fuel costs|margin contracts|revenue declines|cash burn)\b", re.I), -30),
    ("Regulatory / SEBI / Penalty", re.compile(r"\b(sebi|penalty|fine|probe|raid|show-cause|ban|litigation|default|fraud)\b", re.I), -38),
    ("Heavy Selloff / Downgrade", re.compile(r"\b(wiped out|plunges|crashes|tumbles|downgrade|lower circuit|lose patience|cuts target)\b", re.I), -32),
    ("High Debt / Dilution Concern", re.compile(r"\b(debt plan|dilution|pledged shares|insolvency)\b", re.I), -12),
]

SEEN_FILE = os.environ.get("SEEN_FILE", "seen_news.json")


def strip_html(raw: str) -> str:
    clean = re.sub(r"<[^>]+>", " ", raw or "")
    clean = html.unescape(clean)
    return re.sub(r"\s+", " ", clean).strip()


def match_stock(text: str):
    lower = " " + re.sub(r"[^a-z0-9&\s.-]", " ", (text or "").lower()) + " "
    for stock in NIFTY500_STOCKS:
        for alias in stock["aliases"]:
            if alias in lower:
                return stock
        if f" {stock['symbol'].lower()} " in lower:
            return stock
    return None


def predict_impact(headline: str, summary: str, stock: dict) -> dict:
    text = f"{headline} {summary}"
    score = 0
    signals = []

    for label, pattern, weight in CATALYST_RULES:
        if pattern.search(text):
            score += weight
            signals.append(f"{label} ({'+' if weight > 0 else ''}{weight})")

    pct_match = re.search(r"(\d+(?:\.\d+)?)\s*%", text)
    if pct_match:
        val = float(pct_match.group(1))
        if val >= 20 and score > 0:
            score += 12
            signals.append(f"High Growth Cue ({val:g}%) (+12)")
        elif val >= 15 and score < 0:
            score -= 10
            signals.append(f"Sharp Decline Cue ({val:g}%) (-10)")

    cr_match = re.search(r"(?:₹|rs\.?\s*)([\d,]+)\s*(?:crore|cr)", text, re.I)
    if cr_match:
        amt = float(cr_match.group(1).replace(",", ""))
        if amt >= 1000:
            boost = 8 if score >= 0 else -8
            score += boost
            signals.append(f"Large Deal (₹{cr_match.group(1)} Cr) ({'+' if boost > 0 else ''}{boost})")

    score = max(-95, min(95, score))
    tier = stock.get("tier", "Nifty 500")
    vol_mult = 1.45 if tier == "Nifty Smallcap 250" else (1.2 if tier == "Nifty Midcap 150" else 0.9)

    if score >= 40:
        direction, emoji = "Strong Bullish", "🟢🚀"
        low, high = round(2.5 * vol_mult, 1), round(5.5 * vol_mult, 1)
    elif score >= 15:
        direction, emoji = "Bullish", "🟢"
        low, high = round(1.0 * vol_mult, 1), round(2.8 * vol_mult, 1)
    elif score <= -40:
        direction, emoji = "Strong Bearish", "🔴⚠️"
        low, high = round(-5.5 * vol_mult, 1), round(-2.5 * vol_mult, 1)
    elif score <= -15:
        direction, emoji = "Bearish", "🔴"
        low, high = round(-2.8 * vol_mult, 1), round(-1.0 * vol_mult, 1)
    else:
        direction, emoji = "Neutral / Watch", "🟡"
        low, high = -0.8, 0.8

    fmt = lambda n: f"+{n:.1f}%" if n > 0 else f"{n:.1f}%"
    range_text = "-0.8% to +0.8%" if direction == "Neutral / Watch" else f"{fmt(low)} to {fmt(high)}"
    abs_impact = max(abs(low), abs(high))
    confidence = min(90, max(52, 54 + len(signals) * 9 + round(abs(score) * 0.2)))
    if not signals:
        signals.append("General Market Mention (0)")

    return {
        "score": score,
        "direction": direction,
        "emoji": emoji,
        "range_text": range_text,
        "abs_impact": abs_impact,
        "confidence": confidence,
        "signals": signals,
    }


def format_telegram_message(stock: dict, headline: str, source: str, link: str, pred: dict) -> str:
    safe_headline = html.escape(headline)
    safe_source = html.escape(source)
    safe_signals = html.escape(", ".join(pred["signals"][:3]))
    safe_link = html.escape(link, quote=True)
    return (
        f"{pred['emoji']} <b>{stock['symbol']}</b> — {html.escape(stock['name'])}\n"
        f"<i>{stock['tier']} · {stock['sector']}</i>\n\n"
        f"📰 <b>{safe_headline}</b>\n\n"
        f"📊 <b>Direction:</b> {pred['direction']}\n"
        f"📈 <b>Est. Move:</b> <code>{pred['range_text']}</code> (Conf: {pred['confidence']}%)\n"
        f"🔎 <b>Signals:</b> {safe_signals}\n"
        f"🗞 <b>Source:</b> {safe_source} · <a href=\"{safe_link}\">Read Article</a>\n\n"
        f"<i>⚠️ Algorithmic estimate only, not SEBI-registered financial advice.</i>"
    )


def send_telegram_alert(token: str, chat_id: str, html_text: str) -> bool:
    url = f"https://api.telegram.org/bot{token}/sendMessage"
    payload = urllib.parse.urlencode({
        "chat_id": chat_id,
        "text": html_text,
        "parse_mode": "HTML",
        "disable_web_page_preview": "true",
    }).encode("utf-8")
    req = urllib.request.Request(url, data=payload, method="POST")
    try:
        with urllib.request.urlopen(req, timeout=15) as resp:
            return resp.status == 200
    except urllib.error.URLError as exc:
        print(f"[Telegram Error] {exc}", file=sys.stderr)
        return False


def fetch_rss_items(feed_name: str, feed_url: str) -> list:
    req = urllib.request.Request(
        feed_url,
        headers={"User-Agent": "Mozilla/5.0 (compatible; Nifty500PulseBot/1.0)"},
    )
    items = []
    try:
        with urllib.request.urlopen(req, timeout=15) as resp:
            xml_bytes = resp.read()
        root = ET.fromstring(xml_bytes)
        for node in root.findall(".//item"):
            title = strip_html(node.findtext("title") or "")
            desc = strip_html(node.findtext("description") or "")
            link = (node.findtext("link") or feed_url).strip()
            if title:
                items.append({"title": title, "desc": desc, "link": link, "source": feed_name})
    except Exception as exc:
        print(f"[RSS Warning] {feed_name}: {exc}", file=sys.stderr)
    return items


def load_seen() -> list:
    if not os.path.exists(SEEN_FILE):
        return []
    try:
        with open(SEEN_FILE, "r", encoding="utf-8") as f:
            data = json.load(f)
            return data if isinstance(data, list) else []
    except Exception:
        return []


def save_seen(seen_list: list) -> None:
    # Keep last 500 hashes to keep file compact
    trimmed = seen_list[-500:]
    with open(SEEN_FILE, "w", encoding="utf-8") as f:
        json.dump(trimmed, f, indent=2)


def scan_once(token: str, chat_id: str, min_impact: float, watchlist: set, dry_run: bool = False) -> int:
    seen = load_seen()
    seen_set = set(seen)
    sent_count = 0

    for feed_name, feed_url in FREE_RSS_FEEDS:
        entries = fetch_rss_items(feed_name, feed_url)
        for entry in entries:
            stock = match_stock(f"{entry['title']} {entry['desc']}")
            if not stock:
                continue
            if watchlist and stock["symbol"] not in watchlist:
                continue

            item_hash = hashlib.sha256(f"{stock['symbol']}|{entry['title']}".encode("utf-8")).hexdigest()[:16]
            if item_hash in seen_set:
                continue

            pred = predict_impact(entry["title"], entry["desc"], stock)
            seen.append(item_hash)
            seen_set.add(item_hash)

            if pred["abs_impact"] < min_impact:
                continue

            msg = format_telegram_message(stock, entry["title"], entry["source"], entry["link"], pred)
            if dry_run:
                print("--- DRY RUN ALERT ---")
                print(msg)
                sent_count += 1
            else:
                if send_telegram_alert(token, chat_id, msg):
                    print(f"[Sent] {stock['symbol']} | {pred['direction']} ({pred['range_text']})")
                    sent_count += 1
                    time.sleep(0.5)  # Respect Telegram rate limits

    save_seen(seen)
    return sent_count


def main():
    parser = argparse.ArgumentParser(description="Nifty 500 Free News Telegram Alert Bot")
    parser.add_argument("--once", action="store_true", help="Scan all RSS feeds once and exit (for GitHub Actions/cron)")
    parser.add_argument("--interval", type=int, default=30, help="Seconds between scans in continuous mode (default: 30)")
    parser.add_argument("--test", action="store_true", help="Send a test alert to Telegram immediately")
    parser.add_argument("--dry-run", action="store_true", help="Run offline prediction & formatting self-test")
    args = parser.parse_args()

    token = os.environ.get("TELEGRAM_BOT_TOKEN", "").strip()
    chat_id = os.environ.get("TELEGRAM_CHAT_ID", "").strip()
    min_impact = float(os.environ.get("MIN_IMPACT_PCT", "1.5"))
    wl_raw = os.environ.get("WATCHLIST", "").strip()
    watchlist = {s.strip().upper() for s in wl_raw.split(",") if s.strip()} if wl_raw else set()

    if args.dry_run:
        sample_stock = match_stock("HAL bags ₹3,200 crore defence order from Ministry of Defence")
        sample_pred = predict_impact(
            "HAL bags ₹3,200 crore defence order from Ministry of Defence",
            "Order execution scheduled over 36 months.",
            sample_stock,
        )
        print(format_telegram_message(
            sample_stock,
            "HAL bags ₹3,200 crore defence order from Ministry of Defence",
            "Self-Test",
            "https://www.nseindia.com/",
            sample_pred,
        ))
        return

    if not token or not chat_id:
        print("Error: Set TELEGRAM_BOT_TOKEN and TELEGRAM_CHAT_ID environment variables first.", file=sys.stderr)
        sys.exit(1)

    if args.test:
        sample_stock = match_stock("Infosys Q2 net profit jumps 6% YoY; declares interim dividend")
        sample_pred = predict_impact("Infosys Q2 net profit jumps 6% YoY; declares interim dividend", "", sample_stock)
        msg = "✅ <b>Nifty 500 Pulse Bot Connected!</b>\n\n" + format_telegram_message(
            sample_stock,
            "Test Alert: Infosys Q2 net profit jumps 6% YoY; declares interim dividend",
            "Nifty 500 Pulse Setup",
            "https://economictimes.indiatimes.com/markets/stocks",
            sample_pred,
        )
        ok = send_telegram_alert(token, chat_id, msg)
        print("Test alert sent successfully!" if ok else "Failed to send test alert.")
        sys.exit(0 if ok else 1)

    if args.once:
        count = scan_once(token, chat_id, min_impact, watchlist)
        print(f"[{datetime.now(timezone.utc).isoformat()}] Single scan done. Alerts sent: {count}")
        return

    print(f"Starting Nifty 500 Pulse 24/7 Scanner (interval={args.interval}s, min_impact={min_impact}%)...")
    while True:
        try:
            count = scan_once(token, chat_id, min_impact, watchlist)
            print(f"[{datetime.now().strftime('%H:%M:%S')}] Scan complete. New alerts sent: {count}")
        except KeyboardInterrupt:
            print("Scanner stopped by user.")
            break
        except Exception as exc:
            print(f"[Loop Error] {exc}", file=sys.stderr)
        time.sleep(max(10, args.interval))


if __name__ == "__main__":
    main()
