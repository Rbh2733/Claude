# CLAUDE.md - AI Assistant Guide

## Repository Overview

This is a **hybrid repository** containing two main components:

1. **Mintlify Documentation Site** - A documentation website built with Mintlify framework
2. **3-Tier Stock Rating System** - An automated Python-based stock analysis and rating system

### Purpose
- Provide comprehensive documentation using Mintlify's modern documentation platform
- Offer automated stock analysis tools for investment decision-making
- Demonstrate integration of documentation with practical financial tools

---

## 🏗️ Codebase Structure

```
/home/user/Claude/
├── docs.json                           # Mintlify configuration (navigation, theme, branding)
├── README.md                           # General repository documentation
├── favicon.svg                         # Site favicon
│
├── index.mdx                          # Homepage
├── quickstart.mdx                     # Quick start guide
├── development.mdx                    # Development setup instructions
│
├── api-reference/                     # API documentation
│   ├── introduction.mdx              # API overview
│   ├── openapi.json                  # OpenAPI specification
│   └── endpoint/                     # API endpoint examples
│       ├── get.mdx
│       ├── create.mdx
│       ├── delete.mdx
│       └── webhook.mdx
│
├── essentials/                        # Core documentation guides
│   ├── settings.mdx                  # Site customization
│   ├── navigation.mdx                # Navigation setup
│   ├── markdown.mdx                  # MDX writing guide
│   ├── code.mdx                      # Code sample examples
│   ├── images.mdx                    # Image handling
│   └── reusable-snippets.mdx         # Reusable content
│
├── ai-tools/                          # AI development tools docs
│   ├── cursor.mdx
│   ├── claude-code.mdx
│   └── windsurf.mdx
│
├── snippets/                          # Reusable MDX snippets
│   └── snippet-intro.mdx
│
├── logo/                              # Brand assets
│   ├── light.svg
│   └── dark.svg
│
├── images/                            # Documentation images
│   ├── hero-light.png
│   ├── hero-dark.png
│   └── checks-passed.png
│
├── gemini/                            # Google Gemini integration examples
│   └── getting-started/
│       └── intro_gemini_express.ipynb
│
├── stock_rating_system.py             # Stock rating spreadsheet generator
├── Python_Script_for_Historical_Stock_Data.ipynb
│
└── stock_rating_spreadsheet/          # 3-Tier Stock Rating System
    ├── README.md                      # System overview and quick start
    ├── AUTOMATION_GUIDE.md            # Automation setup and usage
    ├── SCORING_GUIDE.md               # Detailed scoring methodology
    │
    ├── auto_stock_rater.py            # Main automation script
    ├── dashboard_generator.py         # HTML dashboard generator
    ├── scheduler.py                   # Scheduling automation
    ├── requirements.txt               # Python dependencies
    ├── quick_start.sh                 # One-click setup script
    │
    ├── watchlist.json                 # Stock watchlist configuration
    ├── config_weights.csv             # Scoring weights configuration
    ├── tier1_core.csv                 # Tier 1 stock scorecard template
    ├── tier2_emerging.csv             # Tier 2 stock scorecard template
    ├── tier3_moonshots.csv            # Tier 3 stock scorecard template
    └── dashboard.csv                  # Portfolio dashboard template
```

---

## 🔑 Key Technologies & Dependencies

### Documentation (Mintlify)
- **Framework**: Mintlify
- **Content Format**: MDX (Markdown + JSX)
- **Runtime**: Node.js v19+
- **CLI Tool**: `mint` (installed via npm)
- **Deployment**: Automatic via Mintlify GitHub App

### Stock Rating System (Python)
- **Language**: Python 3.x
- **Key Libraries**:
  - `yfinance` - Real-time stock data from Yahoo Finance
  - `pandas` - Data manipulation and analysis
  - `numpy` - Numerical computations
  - `openpyxl` - Excel file operations
  - `schedule` - Task scheduling
- **Data Sources**: Yahoo Finance API (free, 15-min delayed)
- **Output Formats**: CSV, HTML, Excel

---

## 📋 Development Workflows

### Mintlify Documentation Workflow

#### Local Development
```bash
# 1. Install Mintlify CLI
npm i -g mint

# 2. Navigate to repository root (where docs.json is)
cd /home/user/Claude

# 3. Start local preview server
mint dev

# 4. View at http://localhost:3000
# Changes auto-reload
```

#### Custom Port
```bash
mint dev --port 3333
```

#### Link Validation
```bash
mint broken-links
```

#### Update CLI
```bash
npm mint update
```

#### Content Creation
1. Create new `.mdx` files in appropriate directories
2. Add to `docs.json` navigation structure
3. Use MDX components (Card, Accordion, Tip, etc.)
4. Test locally with `mint dev`
5. Commit and push (auto-deploys via GitHub App)

#### Editing docs.json
- **Theme**: Line 3 - `"theme": "mint"`
- **Site Name**: Line 4 - `"name": "..."`
- **Colors**: Lines 5-9 - Primary, light, dark colors
- **Navigation**: Lines 11-90 - Tabs, groups, pages
- **Logo**: Lines 91-94 - Light/dark logo paths
- **Footer**: Lines 108-114 - Social links

### Stock Rating System Workflow

#### Quick Start (Automated)
```bash
cd /home/user/Claude/stock_rating_spreadsheet

# Option 1: One-click script
./quick_start.sh

# Option 2: Manual steps
pip install -r requirements.txt
python3 auto_stock_rater.py
open dashboard.html
```

#### Customization Workflow
```bash
# 1. Edit watchlist
nano watchlist.json
# Add your stock tickers: {"tier1": ["GOOGL", "MSFT"], ...}

# 2. Adjust weights (optional)
nano config_weights.csv

# 3. Run automation
python3 auto_stock_rater.py

# 4. Review outputs
# - dashboard.html (visual dashboard)
# - tier1_scores_YYYYMMDD_HHMMSS.csv
# - tier2_scores_YYYYMMDD_HHMMSS.csv
# - tier3_scores_YYYYMMDD_HHMMSS.csv
```

#### Scheduling Automation
```bash
# Daily at market open
python3 scheduler.py --mode daily --time "09:30"

# Weekly on Monday
python3 scheduler.py --mode weekly --day monday --time "09:00"

# Every 4 hours
python3 scheduler.py --mode interval --hours 4
```

---

## 🎯 Key Conventions for AI Assistants

### File Editing Conventions

#### MDX Files
- **Format**: MDX (Markdown + JSX)
- **Components**: Use Mintlify components (Card, Accordion, Tip, Note, Warning, etc.)
- **Frontmatter**: Always include `title` and `description`
- **Code Blocks**: Use triple backticks with language specification
- **Links**: Use relative paths for internal links

Example:
```mdx
---
title: "Page Title"
description: "Page description for SEO"
---

<Tip>
  This is a helpful tip!
</Tip>

<Card title="Learn More" href="/path/to/page">
  Card content here
</Card>
```

#### Python Files
- **Shebang**: `#!/usr/bin/env python3` for executable scripts
- **Docstrings**: Use triple-quoted strings for module, class, and function docs
- **Type Hints**: Use typing module for function signatures
- **Error Handling**: Use try-except blocks, suppress warnings where appropriate
- **CSV Output**: Use `csv.writer` with UTF-8 encoding

#### JSON Files
- **watchlist.json**: Structure must have `tier1`, `tier2`, `tier3` arrays
- **docs.json**: Follow Mintlify schema (tabs, groups, pages hierarchy)

### Code Organization Patterns

#### Stock Rating System Architecture
```
1. StockDataFetcher class
   - Fetches data from yfinance
   - Caches results
   - Returns standardized dict

2. StockScorer class
   - Calculates component scores (0-100 scale)
   - Applies tier-specific weights
   - Generates composite scores
   - Determines ratings (Strong Buy to Sell)

3. Output Generators
   - CSV export for spreadsheet analysis
   - HTML dashboard with styling
   - Console output with formatted tables
```

#### Mintlify Navigation Structure
```
Navigation hierarchy:
  Tabs (top-level)
    └─ Groups (sidebar sections)
        └─ Pages (individual docs)
```

### Naming Conventions

#### Files
- **MDX files**: `kebab-case.mdx` (e.g., `getting-started.mdx`)
- **Python scripts**: `snake_case.py` (e.g., `auto_stock_rater.py`)
- **CSV files**: Descriptive names with underscores (e.g., `tier1_core.csv`)
- **Config files**: Standard names (e.g., `docs.json`, `requirements.txt`)

#### Variables (Python)
- **Functions/variables**: `snake_case`
- **Classes**: `PascalCase`
- **Constants**: `UPPER_SNAKE_CASE`

#### Stock Rating System
- **Tiers**: Always "Tier 1", "Tier 2", "Tier 3" (capitalized, spelled out)
- **Scores**: 0-100 scale for all components
- **Ratings**: "Strong Buy", "Buy", "Hold", "Reduce", "Sell"

---

## 📝 Common Tasks & How to Execute

### Task 1: Add New Documentation Page
```bash
# 1. Create MDX file
touch essentials/new-feature.mdx

# 2. Add frontmatter and content
cat > essentials/new-feature.mdx << 'EOF'
---
title: "New Feature"
description: "Description of the new feature"
---

## Overview
Content here...
EOF

# 3. Add to docs.json navigation
# Edit docs.json and add to appropriate group:
# "essentials/new-feature"

# 4. Test locally
mint dev
```

### Task 2: Add Stock to Watchlist
```bash
# Edit watchlist.json
nano stock_rating_spreadsheet/watchlist.json

# Add ticker to appropriate tier
# Example:
{
  "tier1": ["GOOGL", "MSFT", "AAPL"],
  "tier2": ["PLTR", "SNOW"],
  "tier3": ["RKLB", "IONQ"]
}

# Run automation
cd stock_rating_spreadsheet
python3 auto_stock_rater.py
```

### Task 3: Customize Documentation Theme
```bash
# Edit docs.json
nano docs.json

# Modify colors (lines 5-9):
"colors": {
  "primary": "#16A34A",    # Primary brand color
  "light": "#07C983",      # Light theme accent
  "dark": "#15803D"        # Dark theme accent
}

# Test changes
mint dev
```

### Task 4: Update Stock Scoring Weights
```bash
# Edit config_weights.csv
nano stock_rating_spreadsheet/config_weights.csv

# Modify tier-specific weights
# Ensure each tier totals 100%

# OR edit directly in auto_stock_rater.py
# Look for TIER_WEIGHTS dictionary
```

### Task 5: Generate Manual Spreadsheet Template
```bash
# Run the original generator
python3 stock_rating_system.py

# Outputs to stock_rating_spreadsheet/:
# - config_weights.csv
# - tier1_core.csv
# - tier2_emerging.csv
# - tier3_moonshots.csv
# - dashboard.csv
```

---

## ⚠️ Important Notes & Gotchas

### Mintlify Documentation

1. **Node Version**: Must use Node.js v19 or higher
2. **docs.json Location**: Must be in repository root
3. **MDX Components**: Only Mintlify-provided components work (not generic React)
4. **Navigation Updates**: Must update `docs.json` when adding new pages
5. **Deployment**: Automatic via GitHub App - just push to main branch
6. **Port Conflicts**: CLI auto-increments port if 3000 is taken
7. **Cache Issues**: Delete `~/.mintlify` folder if encountering errors

### Stock Rating System

1. **Data Limitations**:
   - Yahoo Finance provides most metrics automatically
   - Some advanced metrics (NRR, TAM, detailed moat analysis) require manual input
   - Data is 15-minute delayed (not real-time)
   - Fundamentals update quarterly after earnings

2. **Scoring Philosophy**:
   - All component scores: 0-100 scale
   - Composite scores: Weighted average based on tier
   - Ratings: 85-100 Strong Buy, 75-84 Buy, 65-74 Hold, 50-64 Reduce, 0-49 Sell

3. **Tier-Specific Requirements**:
   - **Tier 1 (Core)**: Focus on quality and stability (45% portfolio)
   - **Tier 2 (Emerging)**: Focus on growth with emerging moats (30% portfolio)
   - **Tier 3 (Moonshots)**: Focus on disruption, MANDATORY -40% stop loss (20% portfolio)

4. **File Outputs**:
   - CSV files have timestamps: `tier1_scores_20251113_143022.csv`
   - HTML dashboard overwrites: `dashboard.html` (latest version)
   - Console output goes to stdout

5. **Dependencies**:
   - Requires internet connection for yfinance
   - Yahoo Finance API is free but can rate-limit
   - Some stocks may not have complete data (handle gracefully)

---

## 🚀 AI Assistant Best Practices

### When Working with Documentation

1. **Always test locally** with `mint dev` before committing
2. **Check navigation structure** in `docs.json` when adding pages
3. **Use Mintlify components** instead of HTML when possible
4. **Include frontmatter** in every MDX file
5. **Validate links** with `mint broken-links` before deploying
6. **Follow existing patterns** in similar pages
7. **Update navigation groups** logically (don't create orphan pages)

### When Working with Stock Rating System

1. **Verify ticker symbols** before adding to watchlist
2. **Test with small watchlist** (3-5 stocks) before scaling up
3. **Review generated scores** for reasonableness
4. **Check data availability** - some stocks lack complete metrics
5. **Respect rate limits** - don't hammer Yahoo Finance API
6. **Document customizations** in comments
7. **Preserve tier allocation percentages** - must total 100%

### Code Modification Guidelines

1. **Read existing code** before making changes
2. **Maintain consistent style** with existing codebase
3. **Test thoroughly** after modifications
4. **Update documentation** if changing behavior
5. **Handle errors gracefully** - stocks may not have all data
6. **Use type hints** in Python functions
7. **Comment complex logic** but avoid over-commenting

### Git Workflow

1. **Always work on feature branch**: `claude/claude-md-mhxz42pzgha37y3l-01849FZ77T7DFG6mcnr6ttfk`
2. **Commit with clear messages**: Describe what and why
3. **Push with retry logic**: Network errors can occur
4. **Never force push** unless explicitly requested
5. **Test before committing**: Broken code = bad commits

---

## 🔍 Troubleshooting Guide

### Mintlify Issues

**Problem**: `mint dev` not working
- **Solution**: Ensure Node.js v19+, run `npm i -g mint`, navigate to directory with `docs.json`

**Problem**: Page not showing in navigation
- **Solution**: Add page path to `docs.json` navigation structure

**Problem**: Deployment not triggering
- **Solution**: Install Mintlify GitHub App from dashboard

**Problem**: Port 3000 already in use
- **Solution**: Use `mint dev --port 3333` or CLI will auto-increment

### Stock Rating System Issues

**Problem**: `ModuleNotFoundError: No module named 'yfinance'`
- **Solution**: `pip install -r requirements.txt`

**Problem**: "No data found for symbol XXX"
- **Solution**: Verify ticker symbol, check if stock is still trading, remove if delisted

**Problem**: Scores seem unrealistic
- **Solution**: Check raw data in CSV output, verify ticker symbols, some metrics may be missing

**Problem**: Rate limiting from Yahoo Finance
- **Solution**: Reduce frequency of requests, add delays between stocks, use caching

**Problem**: HTML dashboard not generating
- **Solution**: Check for errors in console output, ensure all dependencies installed

---

## 📚 Reference Documentation

### External Resources
- **Mintlify Docs**: https://mintlify.com/docs
- **Mintlify Community**: https://mintlify.com/community
- **MDX Documentation**: https://mdxjs.com
- **yfinance Documentation**: https://pypi.org/project/yfinance/
- **Pandas Documentation**: https://pandas.pydata.org

### Internal Documentation
- **Stock Rating README**: `/home/user/Claude/stock_rating_spreadsheet/README.md`
- **Automation Guide**: `/home/user/Claude/stock_rating_spreadsheet/AUTOMATION_GUIDE.md`
- **Scoring Guide**: `/home/user/Claude/stock_rating_spreadsheet/SCORING_GUIDE.md`
- **Mintlify Quickstart**: `/home/user/Claude/quickstart.mdx`
- **Development Guide**: `/home/user/Claude/development.mdx`

---

## 🎯 Quick Reference Commands

### Documentation
```bash
mint dev                    # Start local preview
mint dev --port 3333       # Use custom port
mint broken-links          # Validate all links
npm mint update            # Update CLI
```

### Stock Rating System
```bash
# Setup
pip install -r requirements.txt

# Run automation
python3 auto_stock_rater.py

# Generate templates
python3 ../stock_rating_system.py

# Schedule updates
python3 scheduler.py --mode daily --time "09:30"
python3 scheduler.py --mode weekly --day monday --time "09:00"
python3 scheduler.py --mode interval --hours 4
```

### Git Operations
```bash
git status
git add .
git commit -m "Description"
git push -u origin claude/claude-md-mhxz42pzgha37y3l-01849FZ77T7DFG6mcnr6ttfk
```

---

## 📊 Project Status & Version

- **Repository Type**: Hybrid (Documentation + Tools)
- **Primary Purpose**: Mintlify documentation site
- **Secondary Purpose**: Stock analysis automation
- **Stock Rating System Version**: 1.1
- **Last Updated**: October 2025
- **Maintainer**: See repository settings
- **License**: See repository root

---

## 🤝 Contributing Guidelines

### For AI Assistants

1. **Understand context** before making changes
2. **Test thoroughly** using local development tools
3. **Maintain consistency** with existing patterns
4. **Document changes** in commit messages
5. **Respect conventions** outlined in this guide
6. **Ask for clarification** when requirements are ambiguous
7. **Provide explanations** for significant changes

### Code Quality Standards

- **Python**: PEP 8 style, type hints, docstrings
- **MDX**: Proper frontmatter, Mintlify components, semantic structure
- **JSON**: Valid syntax, proper nesting, logical organization
- **CSV**: UTF-8 encoding, consistent delimiters, header rows

---

**End of CLAUDE.md**

*This file was auto-generated to help AI assistants understand and work effectively with this codebase. Update as the repository evolves.*
