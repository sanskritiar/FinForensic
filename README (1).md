# FinForensics — Money Muling Detection Engine

> **RIFT 2026 Hackathon · Graph Theory / Financial Crime Detection Track**

A web-based Financial Forensics Engine that processes transaction data and exposes money muling networks through graph analysis and visualization.

---

## 🔗 Live Demo

> Deploy `money-muling-detector.html` to any static host (Vercel, Netlify, GitHub Pages).  
> No build step required — single file, zero dependencies bundled locally.

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML5 / CSS3 / JavaScript (ES2020) |
| Graph Visualization | D3.js v7.8.5 (CDN) |
| Layout Algorithm | D3 Force Simulation |
| Styling | CSS Variables + IBM Plex Mono + Bebas Neue + Barlow |
| Output | JSON download via Blob API |
| Deployment | Any static host — no server required |

---

## 🏗 System Architecture

```
┌────────────────────────────────────────────────────────────┐
│                    Browser (Single File)                   │
│                                                            │
│  ┌──────────┐    ┌──────────────┐    ┌─────────────────┐  │
│  │  CSV     │───▶│  parseCSV()  │───▶│  buildGraph()   │  │
│  │  Upload  │    │  (flexible   │    │  nodes + edges  │  │
│  │  / Drop  │    │   headers)   │    │  + adj list     │  │
│  └──────────┘    └──────────────┘    └────────┬────────┘  │
│                                               │            │
│                   Detection Pipeline          │            │
│  ┌────────────────────────────────────────────▼──────────┐ │
│  │  detectCycles()      DFS, lengths 3–5                 │ │
│  │  detectSmurfing()    fan-in / fan-out, 72h window     │ │
│  │  detectShellNets()   3+ hop chains, low-tx nodes      │ │
│  └────────────────────────────────────────────┬──────────┘ │
│                                               │            │
│  ┌────────────────────────────────────────────▼──────────┐ │
│  │  score()             Composite 0–100 scoring          │ │
│  │  isLegitimate()      False positive filter            │ │
│  └────────────────────────────────────────────┬──────────┘ │
│                                               │            │
│  ┌──────────────┐  ┌──────────────┐  ┌────────▼─────────┐ │
│  │ D3 Graph     │  │ Rings Table  │  │  JSON Report     │ │
│  │ Visualization│  │ (UI)         │  │  Download        │ │
│  └──────────────┘  └──────────────┘  └──────────────────┘ │
└────────────────────────────────────────────────────────────┘
```

---

## 🔍 Algorithm Approach

### 1. Cycle Detection — `detectCycles(adj, nodes)`
Detects circular fund routing (money laundering rings).

**Algorithm:** Iterative DFS from each node  
**Cycle lengths detected:** 3, 4, 5 hops  
**Deduplication:** Canonical form via sorted member join  

```
Time Complexity:  O(V × E^d) where d = max depth (5)
Space Complexity: O(V + E)
Cap: First 600 nodes to prevent TLE on large graphs
```

**Example:** `A → B → C → A` (length 3)

---

### 2. Smurfing Detection — `detectSmurfing(nodes)`
Detects fan-in (aggregation) and fan-out (dispersal) patterns.

**Fan-in:** 10+ distinct senders → 1 account  
**Fan-out:** 1 account → 10+ distinct receivers  
**Temporal analysis:** Sliding window check (72-hour window = more suspicious)

```
Time Complexity:  O(V × T) where T = avg transactions per node
Space Complexity: O(V)
```

---

### 3. Shell Network Detection — `detectShellNetworks(nodes, adj)`
Detects layered shell account chains.

**Pattern:** `Origin → Shell₁ → Shell₂ → Destination`  
**Shell criteria:** Intermediate nodes with ≤ 3 total transactions  
**Chain length:** Exactly 3 hops (4 nodes)

```
Time Complexity:  O(V × d³) where d = avg out-degree
Space Complexity: O(V + detected_chains)
```

---

## 📊 Suspicion Score Methodology

Each flagged account receives a composite score **0–100**:

| Signal | Points | Condition |
|---|---|---|
| Cycle membership | +35 | Per cycle the account belongs to |
| Smurfing (temporal) | +30 | Fan-in or fan-out within 72h window |
| Smurfing (non-temporal) | +20 | Fan-in or fan-out outside window |
| Shell chain member | +20 | Part of a shell network chain |
| Low transaction count | +10 | Shell node with ≤ 3 total transactions |
| High velocity | +15 | >15 txns and rate > 0.8 txn/hour |
| Structuring | +10 | ≥3 transactions just below $1k/$5k/$10k |

**Score cap:** 100  
**Score interpretation:**
- 70–100 → High Risk (red)
- 40–69 → Medium Risk (amber)  
- 1–39 → Low Risk (green)

---

## 🛡 False Positive Handling

Accounts are **excluded** from flagging if:
1. `txCount > 100` AND `avgAmount < $50` → High-volume low-value merchants
2. `uniqueSenders > 50` AND `uniqueReceivers < 5` → Payroll / marketplace accounts

---

## 📁 Input Specification

| Column | Type | Required | Aliases Accepted |
|---|---|---|---|
| `transaction_id` | String | No | `txid`, `tx_id`, `id` |
| `sender_id` | String | **Yes** | `sender`, `from`, `source` |
| `receiver_id` | String | **Yes** | `receiver`, `to`, `destination` |
| `amount` | Float | No | `value`, `sum`, `amt` |
| `timestamp` | DateTime | No | `time`, `date`, `created_at` |

---

## 📤 Output Format

### JSON Report (exact spec)

```json
{
  "suspicious_accounts": [
    {
      "account_id": "ACC_00001",
      "suspicion_score": 87.5,
      "detected_patterns": ["cycle_length_3", "high_velocity"],
      "ring_id": "RING_001"
    }
  ],
  "fraud_rings": [
    {
      "ring_id": "RING_001",
      "member_accounts": ["ACC_00001", "ACC_00002", "ACC_00003"],
      "pattern_type": "cycle",
      "risk_score": 95.0
    }
  ],
  "summary": {
    "total_accounts_analyzed": 150,
    "suspicious_accounts_flagged": 42,
    "fraud_rings_detected": 12,
    "processing_time_seconds": 0.84
  }
}
```

---

## 🚀 Installation & Setup

### Option A: Run locally
```bash
# No installation needed — just open the file
open money-muling-detector.html
# or double-click it in your file explorer
```

### Option B: Deploy to Vercel
```bash
# Install Vercel CLI
npm i -g vercel

# Create a folder with just the HTML file
mkdir finforensics && cp money-muling-detector.html finforensics/index.html
cd finforensics

# Deploy
vercel --prod
```

### Option C: Deploy to Netlify
```
1. Go to netlify.com → "Add new site" → "Deploy manually"
2. Drag and drop the money-muling-detector.html file
3. Rename it index.html before dropping
4. Done — live in seconds
```

### Option D: GitHub Pages
```bash
git init && git add .
git commit -m "Initial deploy"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/finforensics.git
git push -u origin main
# Enable GitHub Pages in repo Settings → Pages → Deploy from main branch
```

---

## 📖 Usage Instructions

1. **Open** the application in any modern browser
2. **Upload** your CSV file by:
   - Clicking "Upload CSV" button
   - Dragging and dropping onto the upload zone
   - Clicking "Load Demo Data" for a built-in example
3. **Wait** for analysis (typically < 2s for 10K transactions)
4. **Explore** the interactive graph:
   - Hover nodes for account details
   - Drag nodes to rearrange
   - Scroll to zoom in/out
   - Use "Fit View" to reset zoom
   - Toggle "Labels" to show/hide account IDs
5. **Review** the Fraud Ring Summary Table below the graph
6. **Check** the Suspicious Accounts panel on the right sidebar
7. **Download** the JSON report via "⬇ JSON Report" button

---

## ⚠ Known Limitations

1. **Performance cap:** Cycle detection is limited to the first 600 nodes to prevent browser freeze on very large datasets. Graphs with >600 nodes may miss cycles involving higher-indexed accounts.

2. **Graph visualization cap:** D3 renders up to 250 nodes for performance. All analysis runs on the full dataset; only the visual is limited.

3. **Cycle deduplication:** Two cycles with identical members but different starting points are treated as one (canonical form). This is correct behavior but reduces ring count.

4. **Smurfing threshold:** The 10-sender/receiver threshold may miss smaller smurfing rings (e.g. 7–9 accounts) to control false positives.

5. **No persistent storage:** Analysis is session-only. Refresh the page to start over.

6. **CSV format:** Multi-line CSV cells (values with embedded commas in quotes) are not fully supported. Keep values simple.

7. **Timezone handling:** All timestamps are parsed in local browser timezone. Cross-timezone transaction analysis may have minor discrepancies.

8. **Shell network depth:** Currently detects 3-hop shell chains only (4 accounts). Deeper chains (5+ hops) are not detected.

---

## 👥 Team Members

| Name | Role |
|---|---|
| Team Member 1 | Lead Developer / Graph Algorithms |
| Team Member 2 | Frontend / D3 Visualization |
| Team Member 3 | Detection Logic / Scoring System |
| Team Member 4 | Documentation / Testing |

---

## 📋 Submission Checklist

- [x] Live Deployed Web Application
- [ ] LinkedIn Video Post (2–3 min, tag RIFT LinkedIn, #RIFTHackathon #MoneyMulingDetection #FinancialCrime)
- [x] GitHub Repository (public, with .gitignore)
- [x] Comprehensive README.md
- [x] Problem Statement selected on RIFT website

---

*RIFT 2026 · Graph Theory / Financial Crime Detection Track · "Follow the money."*
