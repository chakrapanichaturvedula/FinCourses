<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>IMT Finance Curriculum Audit — AY 2025-26</title>
<style>
  :root {
    --primary: #1a3a5c;
    --accent: #e8a020;
    --light: #f4f7fb;
    --border: #dce3ed;
    --text: #222;
    --muted: #6b7a90;
    --overlap: #d94f3d;
    --t1: #4a90d9; --t2: #7b5ea7; --t3: #e06040; --t4: #2a9d8f; --t5: #e9a020; --t6: #e76f51;
    --t1bg: #eaf2fb; --t2bg: #f0ebf9; --t3bg: #fdf0ed; --t4bg: #e8f6f4; --t5bg: #fdf8e8; --t6bg: #fdf0eb;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: 'Segoe UI', system-ui, sans-serif; background: #eef2f8; color: var(--text); font-size: 14px; }

  .header { background: var(--primary); color: white; padding: 18px 28px; display: flex; align-items: center; justify-content: space-between; position: sticky; top: 0; z-index: 100; box-shadow: 0 2px 8px rgba(0,0,0,0.25); }
  .header h1 { font-size: 20px; font-weight: 700; }
  .header .sub { font-size: 12px; color: #aabdd0; margin-top: 2px; }
  .header-right { display: flex; gap: 8px; flex-wrap: wrap; }
  .badge-count { background: var(--accent); color: white; padding: 4px 10px; border-radius: 12px; font-size: 12px; font-weight: 600; }

  .tabs { background: var(--primary); display: flex; padding: 0 28px; border-top: 1px solid rgba(255,255,255,0.15); overflow-x: auto; }
  .tab { padding: 10px 18px; color: rgba(255,255,255,0.6); cursor: pointer; font-size: 13px; font-weight: 500; border-bottom: 3px solid transparent; transition: all 0.2s; white-space: nowrap; }
  .tab:hover { color: white; }
  .tab.active { color: white; border-bottom-color: var(--accent); }

  .content { padding: 24px 28px; max-width: 1400px; margin: 0 auto; }

  .filter-bar { background: white; border: 1px solid var(--border); border-radius: 10px; padding: 14px 18px; margin-bottom: 20px; display: flex; flex-wrap: wrap; gap: 10px; align-items: center; }
  .filter-bar label { font-size: 12px; font-weight: 600; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; }
  .filter-tags { display: flex; flex-wrap: wrap; gap: 6px; }
  .tag { display: inline-block; padding: 4px 12px; border-radius: 20px; font-size: 12px; cursor: pointer; border: 1.5px solid transparent; transition: all 0.15s; font-weight: 500; }
  .tag.t1 { background: var(--t1bg); color: var(--t1); border-color: var(--t1); }
  .tag.t2 { background: var(--t2bg); color: var(--t2); border-color: var(--t2); }
  .tag.t3 { background: var(--t3bg); color: var(--t3); border-color: var(--t3); }
  .tag.t4 { background: var(--t4bg); color: var(--t4); border-color: var(--t4); }
  .tag.t5 { background: var(--t5bg); color: var(--t5); border-color: var(--t5); }
  .tag.t6 { background: var(--t6bg); color: var(--t6); border-color: var(--t6); }
  .tag.inactive { opacity: 0.35; }
  .tag.topic-tag { background: #f0f4f8; color: #445; border-color: #bcc; font-size: 11px; }
  .tag.topic-tag.active-filter { background: var(--primary); color: white; border-color: var(--primary); }

  .search-box { flex: 1; min-width: 200px; }
  .search-box input { width: 100%; padding: 7px 12px; border: 1.5px solid var(--border); border-radius: 8px; font-size: 13px; outline: none; }
  .search-box input:focus { border-color: var(--primary); }

  .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(340px, 1fr)); gap: 16px; }

  .course-card { background: white; border: 1px solid var(--border); border-radius: 12px; overflow: hidden; transition: box-shadow 0.2s, transform 0.15s; cursor: pointer; }
  .course-card:hover { box-shadow: 0 4px 18px rgba(26,58,92,0.13); transform: translateY(-1px); }
  .course-card.hidden { display: none; }
  .card-header { padding: 14px 16px 10px; border-bottom: 1px solid var(--border); position: relative; }
  .card-header h3 { font-size: 15px; font-weight: 700; color: var(--primary); line-height: 1.3; }
  .card-header .code { font-size: 11px; color: var(--muted); font-family: monospace; margin-top: 2px; }
  .card-header .faculty { font-size: 12px; color: var(--muted); margin-top: 4px; }
  .overlap-indicator { position: absolute; top: 12px; right: 12px; display: flex; gap: 3px; }
  .overlap-dot { width: 9px; height: 9px; border-radius: 50%; display: inline-block; }
  .card-body { padding: 12px 16px; }
  .section-title { font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.6px; color: var(--muted); margin: 8px 0 6px; }
  .topics-list { list-style: none; }
  .topics-list li { padding: 3px 0; font-size: 12.5px; border-bottom: 1px dotted #eee; display: flex; align-items: center; gap: 6px; }
  .topics-list li:last-child { border: none; }
  .overlap-mark { font-size: 10px; color: var(--overlap); background: #fef0ee; padding: 1px 5px; border-radius: 4px; font-weight: 600; white-space: nowrap; }
  .assess-grid { display: grid; grid-template-columns: 1fr auto; gap: 4px 12px; font-size: 12px; margin-top: 4px; }
  .assess-wt { font-weight: 700; color: var(--primary); text-align: right; }
  .expand-btn { display: block; width: 100%; padding: 8px; text-align: center; background: none; border: none; border-top: 1px solid var(--border); color: var(--muted); font-size: 12px; cursor: pointer; font-family: inherit; }
  .expand-btn:hover { background: var(--light); color: var(--primary); }

  .panel { display: none; }
  .panel.active { display: block; }

  .section-box { background: white; border: 1px solid var(--border); border-radius: 12px; margin-bottom: 20px; overflow: hidden; }
  .section-box .sec-header { padding: 14px 20px; background: linear-gradient(90deg, var(--primary), #2a5298); color: white; }
  .section-box .sec-header h2 { font-size: 16px; }
  .section-box .sec-header p { font-size: 12px; opacity: 0.8; margin-top: 2px; }
  .sec-body { padding: 16px 20px; }

  .overlap-item { padding: 12px 0; border-bottom: 1px solid var(--border); display: flex; gap: 16px; align-items: flex-start; }
  .overlap-item:last-child { border: none; }
  .overlap-concept { font-weight: 700; font-size: 13px; color: var(--primary); min-width: 200px; }
  .overlap-courses { display: flex; flex-wrap: wrap; gap: 6px; flex: 1; }
  .overlap-badge { display: inline-flex; align-items: center; gap: 5px; padding: 3px 9px; border-radius: 12px; font-size: 11px; font-weight: 600; background: var(--light); border: 1.5px solid var(--border); }
  .sev-high { background: #d94f3d; }
  .sev-med  { background: var(--accent); }
  .sev-low  { background: #5cb85c; }
  .sev-legend { display: flex; gap: 16px; margin-bottom: 14px; font-size: 12px; flex-wrap: wrap; }
  .sev-legend span { display: flex; align-items: center; gap: 6px; }

  .gap-card { background: white; border: 1px solid var(--border); border-left: 4px solid #2e7d32; border-radius: 10px; padding: 14px 18px; margin-bottom: 12px; display: flex; gap: 14px; }
  .gap-icon { font-size: 22px; }
  .gap-title { font-weight: 700; color: #1a5c28; font-size: 14px; }
  .gap-desc { font-size: 12.5px; color: var(--muted); margin-top: 4px; line-height: 1.5; }
  .gap-tip { font-size: 12px; color: #2e6b3e; margin-top: 6px; font-style: italic; }

  .cm-table { width: 100%; border-collapse: collapse; font-size: 11.5px; }
  .cm-table th { background: var(--primary); color: white; padding: 8px 10px; text-align: left; position: sticky; top: 0; font-size: 11px; text-transform: uppercase; letter-spacing: 0.3px; }
  .cm-table td { padding: 7px 10px; border-bottom: 1px solid var(--border); vertical-align: middle; }
  .cm-table tr:hover td { background: var(--light); }
  .dot-p { width: 13px; height: 13px; border-radius: 50%; background: var(--primary); display: inline-block; }
  .dot-s { width: 13px; height: 13px; border-radius: 50%; background: var(--accent); display: inline-block; }
  .cm-cell { text-align: center; }

  .stats-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 14px; margin-bottom: 20px; }
  .stat-card { background: white; border: 1px solid var(--border); border-radius: 10px; padding: 16px; text-align: center; }
  .stat-num { font-size: 28px; font-weight: 800; color: var(--primary); }
  .stat-label { font-size: 11px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; margin-top: 4px; }

  .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.5); z-index: 200; overflow-y: auto; padding: 40px 20px; justify-content: center; align-items: flex-start; }
  .modal-overlay.open { display: flex; }
  .modal { background: white; border-radius: 14px; max-width: 680px; width: 100%; padding: 28px; position: relative; }
  .modal-close { position: absolute; top: 14px; right: 16px; background: none; border: none; font-size: 20px; cursor: pointer; color: var(--muted); }
  .modal h2 { color: var(--primary); font-size: 19px; }
  .modal .meta { color: var(--muted); font-size: 12px; margin: 4px 0 14px; }
  .msec { margin-top: 14px; }
  .msec h3 { font-size: 12px; font-weight: 700; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; border-bottom: 1px solid var(--border); padding-bottom: 4px; margin-bottom: 8px; }
  .msec ul { margin-left: 16px; }
  .msec ul li { margin-bottom: 5px; font-size: 13px; line-height: 1.5; }
  .chip { display: inline-block; padding: 2px 8px; border-radius: 10px; font-size: 11px; background: #fef0ee; border: 1px solid #f5c0b8; color: var(--overlap); margin: 2px; font-weight: 600; }
</style>
</head>
<body>

<div class="header">
  <div>
    <h1>📊 IMT Finance Curriculum Audit</h1>
    <div class="sub">Institute of Management Technology, Hyderabad &nbsp;·&nbsp; PGDM Programme &nbsp;·&nbsp; AY 2025-2026 &nbsp;·&nbsp; T-I to T-VI</div>
  </div>
  <div class="header-right">
    <span class="badge-count">15 Courses</span>
    <span class="badge-count" style="background:#d94f3d">11 Overlaps</span>
    <span class="badge-count" style="background:#2e7d32">10 Gaps</span>
  </div>
</div>

<div class="tabs">
  <div class="tab active"  onclick="switchTab('courses')">📚 All Courses</div>
  <div class="tab" onclick="switchTab('overlaps')">🔁 Overlap Analysis</div>
  <div class="tab" onclick="switchTab('gaps')">⚠️ Gap Analysis</div>
  <div class="tab" onclick="switchTab('conceptmap')">🗺 Concept Map</div>
  <div class="tab" onclick="switchTab('summary')">📈 Programme View</div>
</div>

<div class="content">

<!-- ============ COURSES ============ -->
<div id="panel-courses" class="panel active">

  <div class="stats-row">
    <div class="stat-card"><div class="stat-num">15</div><div class="stat-label">Total Courses</div></div>
    <div class="stat-card"><div class="stat-num">6</div><div class="stat-label">Terms</div></div>
    <div class="stat-card"><div class="stat-num">11</div><div class="stat-label">Elective Courses</div></div>
    <div class="stat-card"><div class="stat-num">9</div><div class="stat-label">Faculty</div></div>
    <div class="stat-card"><div class="stat-num">280+</div><div class="stat-label">Total Sessions</div></div>
    <div class="stat-card"><div class="stat-num">11</div><div class="stat-label">Concept Overlaps</div></div>
  </div>

  <div class="filter-bar">
    <label>Term:</label>
    <div class="filter-tags" id="term-filters">
      <span class="tag t1" onclick="filterTerm('T-I',this)">T-I</span>
      <span class="tag t2" onclick="filterTerm('T-II',this)">T-II</span>
      <span class="tag t3" onclick="filterTerm('T-III',this)">T-III</span>
      <span class="tag t4" onclick="filterTerm('T-IV',this)">T-IV</span>
      <span class="tag t5" onclick="filterTerm('T-V',this)">T-V</span>
      <span class="tag t6" onclick="filterTerm('T-VI',this)">T-VI</span>
    </div>
    <label style="margin-left:10px">Topic:</label>
    <div class="filter-tags" id="topic-filters">
      <span class="tag topic-tag" onclick="filterTopic('Valuation',this)">Valuation</span>
      <span class="tag topic-tag" onclick="filterTopic('Derivatives',this)">Derivatives</span>
      <span class="tag topic-tag" onclick="filterTopic('Fixed Income',this)">Fixed Income</span>
      <span class="tag topic-tag" onclick="filterTopic('Risk',this)">Risk</span>
      <span class="tag topic-tag" onclick="filterTopic('Accounting',this)">Accounting</span>
      <span class="tag topic-tag" onclick="filterTopic('Portfolio',this)">Portfolio</span>
      <span class="tag topic-tag" onclick="filterTopic('Banking',this)">Banking</span>
      <span class="tag topic-tag" onclick="filterTopic('International',this)">International</span>
    </div>
    <div class="search-box">
      <input type="text" id="search-input" placeholder="🔍 Search courses, topics, faculty..." oninput="doSearch(this.value)">
    </div>
    <button onclick="clearFilters()" style="padding:6px 14px;border:1.5px solid var(--border);border-radius:8px;background:white;cursor:pointer;font-size:12px;color:var(--muted)">✕ Clear</button>
  </div>

  <div class="grid" id="courses-grid"></div>
</div>

<!-- ============ OVERLAPS ============ -->
<div id="panel-overlaps" class="panel">
  <div class="section-box">
    <div class="sec-header">
      <h2>🔁 Concept Overlap Analysis</h2>
      <p>Concepts taught across multiple courses — review whether each occurrence adds incremental depth or creates redundancy</p>
    </div>
    <div class="sec-body">
      <div class="sev-legend">
        <span><span class="overlap-dot sev-high" style="width:10px;height:10px;border-radius:50%;display:inline-block"></span> High — 4+ courses, likely redundancy</span>
        <span><span class="overlap-dot sev-med" style="width:10px;height:10px;border-radius:50%;display:inline-block"></span> Medium — 2–3 courses, check depth</span>
        <span><span class="overlap-dot sev-low" style="width:10px;height:10px;border-radius:50%;display:inline-block"></span> Intentional build-up — progressive complexity</span>
      </div>
      <div id="overlap-list"></div>
    </div>
  </div>
</div>

<!-- ============ GAPS ============ -->
<div id="panel-gaps" class="panel">
  <div class="section-box">
    <div class="sec-header">
      <h2>⚠️ Curriculum Gap Analysis</h2>
      <p>Topics expected in a contemporary Finance MBA programme that are absent or under-covered</p>
    </div>
    <div class="sec-body" id="gap-list"></div>
  </div>
</div>

<!-- ============ CONCEPT MAP ============ -->
<div id="panel-conceptmap" class="panel">
  <div class="section-box">
    <div class="sec-header">
      <h2>🗺 Concept → Course Mapping</h2>
      <p>🔵 Primary coverage &nbsp;·&nbsp; 🟡 Secondary / supporting coverage &nbsp;·&nbsp; Rows highlighted in pink = 3+ course overlap</p>
    </div>
    <div class="sec-body" style="overflow-x:auto">
      <table class="cm-table" id="cm-table"></table>
    </div>
  </div>
</div>

<!-- ============ SUMMARY ============ -->
<div id="panel-summary" class="panel">
  <div class="section-box">
    <div class="sec-header"><h2>📈 Programme Structure — Term by Term</h2></div>
    <div class="sec-body" id="summary-body"></div>
  </div>
</div>

</div><!-- /content -->

<!-- MODAL -->
<div class="modal-overlay" id="modal-overlay" onclick="if(event.target===this)closeModal()">
  <div class="modal">
    <button class="modal-close" onclick="closeModal()">✕</button>
    <div id="modal-body"></div>
  </div>
</div>

<script>
// ============================================================
// DATA — PGDM programme only (one course per concept per term)
// ============================================================
const COURSES = [
  // ---- T-I ----
  {
    id:'FA', code:'FIA 25101', term:'T-I', title:'Financial Accounting',
    faculty:'Prof. Sarath Babu, Prof. K Sriharsha Reddy, Prof. Purnima Khemani',
    sessions:20, stream:'PGDM (Core & Marketing)',
    topics:['Accounting Framework & Double-Entry System','Income Statement & Balance Sheet','Revenue Recognition (Ind AS / IFRS)','Inventory Valuation — FIFO, LIFO, Weighted Average','Accounting for Long-Lived Assets','Understanding Cash Flow Statement','Building Blocks of Financial Statement Analysis','Understanding Annual Reports'],
    assessments:[['Class Participation',10],['Quiz',20],['Group Project – FSA',10],['Mid-Term',20],['Comprehensive Exam',40]],
    outcomes:['CO1: Prepare Financial Statements of Companies','CO2: Revenue recognition for different industries','CO3: Asset recognition policies & recording','CO4: FSA & contemporary accounting knowledge'],
    textbook:'R. Narayanaswamy – Financial Accounting: A Managerial Perspective, 7th Ed.',
    overlaps:['Ratio Analysis / FSA','Revenue Recognition','Inventory Valuation'],
    topicTags:['Accounting']
  },
  // ---- T-II ----
  {
    id:'CF1', code:'FIA 25201', term:'T-II', title:'Corporate Finance – I',
    faculty:'Prof. Chakrapani Chaturvedula, Prof. K Sriharsha Reddy, Prof. Irala Lokanandha Reddy',
    sessions:20, stream:'PGDM (Core & Marketing)',
    topics:['Introduction to Corporate Finance & Goals','Time Value of Money & Discounted Cash Flows','Bond Valuation','Stock Valuation','Capital Budgeting — NPV, IRR, ARR, Payback','Analysis of Project Cash Flows','Risk & Return — Single Security & Portfolio','Cost of Capital (WACC)'],
    assessments:[['Class Participation (×2)',20],['Group Project',20],['Mid-Term',20],['End-Term Exam',40]],
    outcomes:['CO1: Apply TVM in financial decisions','CO2: Compute risk & return','CO3: Compute cost of capital','CO4: Apply capital budgeting techniques'],
    textbook:'Ross, Westerfield, Jaffe & Kakani – Corporate Finance, 13th Ed.',
    overlaps:['TVM & DCF','Bond Valuation','Capital Budgeting','Risk & Return','Cost of Capital (WACC)'],
    topicTags:['Valuation']
  },
  {
    id:'MA', code:'FIA 25202', term:'T-II', title:'Management Accounting',
    faculty:'Prof. Sriharsha Reddy, Prof. Rohan Kumar Mishra',
    sessions:12, stream:'PGDM (Core & Marketing)',
    topics:['Introduction to Management Accounting','Cost Behaviour & CVP / BEP Analysis','Pricing Decisions using Marginal Cost','Relevant Information for Operations Decisions','Cost Objects & Full Cost','Elements of Product Cost','Allocation of Indirect Costs','Activity-Based Costing (ABC)','Activity-Based Management (ABM)','Budgeting & Control','Flexible Budgets & Variance Analysis'],
    assessments:[['Quiz (×2)',20],['Group Project',10],['Comprehensive Exam',20]],
    outcomes:['CO1: Foundation grasp of management accounting','CO2: Analyse costs by behaviour','CO3: Short-run business decisions','CO4: Indirect cost allocation techniques','CO5: Budgeting & variance analysis'],
    textbook:'Horngren, Sundem, Stratton et al. – Introduction to Management Accounting, 16th Ed.',
    overlaps:['Budgeting'],
    topicTags:['Accounting']
  },
  // ---- T-III ----
  {
    id:'CF2', code:'FIA 25301', term:'T-III', title:'Corporate Finance – II',
    faculty:'Prof. K Sriharsha Reddy, Prof. Rohan Kumar Mishra, Prof. Purnima Khemani',
    sessions:12, stream:'PGDM (Core & Marketing)',
    topics:['Financial Analysis & Performance Metrics (DuPont Analysis)','External Financing Need (EFN)','Capital Structure Theory — MM Hypothesis','Leverage, Tax Shields & Bankruptcy Costs','Dividend Policy — Theories & Practical Aspects','Shareholder Wealth Maximisation via Buy-Backs','Short-Term Financial Management','Working Capital Cycle & Cash Management'],
    assessments:[['Class Participation',10],['Group Project',30],['Mid-Term',20],['Comprehensive Exam',40]],
    outcomes:['CO1: Integrate financial analysis, financing & dividend decisions','CO2: Evaluate capital structure choices','CO3: Analyse firm performance & funding needs','CO4: Dividend policy & shareholder value'],
    textbook:'Ross, Westerfield, Jaffe & Kakani – Corporate Finance, latest Ed.',
    overlaps:['Ratio Analysis / FSA','Capital Structure','Cost of Capital (WACC)'],
    topicTags:['Valuation']
  },
  // ---- T-IV ----
  {
    id:'FD', code:'FIA 24401', term:'T-IV', title:'Financial Derivatives',
    faculty:'Dr. Chakrapani Chaturvedula',
    sessions:20, stream:'All PGDM streams',
    topics:['Introduction to Derivatives','Futures & Forwards Markets — Structure & Mechanics','Pricing of Forward & Futures Contracts','Introduction to Options Markets — Calls & Puts','Hedging Using Derivatives (Case: Lufthansa)','Trading Strategies Using Options (Spreads, Straddles)','Introduction to Binomial Trees','Binomial Option Pricing Model','Black-Scholes Option Pricing Model','Delta Hedging & Option Greeks','Exotic Options','Monte Carlo Simulations for Option Pricing'],
    assessments:[['Class Participation (×2)',20],['Group Project (×2)',20],['Mid-Term',20],['Comprehensive Exam',40]],
    outcomes:['CO1: Core concepts of futures & options','CO2: Risk management & trading strategies','CO3: Apply pricing models to value derivatives','CO4: Design derivative instruments to manage risk'],
    textbook:'Hull – Fundamentals of Futures & Options Markets, 9th Ed.',
    overlaps:['Futures & Forwards Basics','Option Pricing (B-S)','Hedging Strategies','Monte Carlo Simulation'],
    topicTags:['Derivatives','Risk']
  },
  {
    id:'SA', code:'FIA 24402', term:'T-IV', title:'Security Analysis',
    faculty:'Prof. Nikhil Rastogi',
    sessions:20, stream:'All PGDM streams',
    topics:['Investment Environment & Financial Markets Structure','Fixed Income Securities — Characteristics, Pricing, Yield, Yield Curve, Risk','EIC Analysis — Economic, Industry & Company Analysis','Discounted Cash Flow Valuation (DDM, H-Model, FCFF)','Relative Valuation — P/E, P/B, EV/EBITDA, Price/Sales'],
    assessments:[['Class Participation',20],['Group Project',20],['Mid-Term',20],['End-Term Exam',40]],
    outcomes:['CO1: Role & structure of financial markets','CO2: Fixed income securities analysis','CO3: Economic, industry & company analysis','CO4: DCF valuation of companies','CO5: Relative valuation methods'],
    textbook:'Bodie, Kane, Marcus & Mohanty – Investments, 11th Ed.',
    overlaps:['Fixed Income Basics','DCF Valuation','Ratio Analysis / FSA','Risk & Return'],
    topicTags:['Valuation','Fixed Income']
  },
  {
    id:'CB', code:'FIA 24403', term:'T-IV', title:'Commercial Banking',
    faculty:'Dr. Sriharsha Reddy',
    sessions:20, stream:'All PGDM streams',
    topics:['Overview of Commercial Banking & Financial Intermediation','Credit Function — Credit Management & Appraisal','Short-Term & Long-Term Lending Products','Deposits Function — Types & Pricing Models','Fee-Based Services','Financial Statement Analysis of Banks (HDFC Bank Case)','Basel II, Basel III & Regulatory Framework','Monetary Policy & RBI Regulation','Operational Efficiency & Digital Banking','Ethical Dilemmas in Banking'],
    assessments:[['Quiz-1',20],['Quiz-2',10],['Group Project',20],['Assignment',10],['Comprehensive Exam',40]],
    outcomes:['CO1: Commercial banking functions in India','CO2: Analyse project proposals for funding','CO3: Emerging digital banking trends','CO4: Techniques to evaluate bank performance','CO5: Ethical dilemmas in banking'],
    textbook:'Peter S. Rose & Sylvia Hudgins – Bank Management & Financial Services, McGraw-Hill',
    overlaps:['Ratio Analysis / FSA','Credit Analysis'],
    topicTags:['Banking','Risk']
  },
  {
    id:'WM', code:'FIA 24405', term:'T-IV', title:'Wealth Management',
    faculty:'K Naresh Kumar',
    sessions:20, stream:'All PGDM streams',
    topics:['Introduction to Wealth & Wealth Management — Rich vs. Wealthy','Financial Planning — Goal Setting & Life Stages','Financial Planning Tools — Budgeting, Savings, Investing','Risk Profiling & Fundamentals of Investing','Risk & Return Measures for Asset Allocation','IPS, Asset Allocation & Rebalancing for HNIs','Behavioral Finance — Biases & Heuristics','Tax Planning Considerations'],
    assessments:[['Class Participation',10],['Quiz',10],['Group Project',20],['Mid-Term',20],['End-Term Exam',40]],
    outcomes:['CO1: Key WM concepts','CO2: WM frameworks & investment avenues','CO3: Build investment risk profile & basic portfolio','CO4: Asset allocation strategies','CO5: Financial strategy for HNIs'],
    textbook:'Jack Kapoor et al. – Personal Finance, 7th Ed.; CFA – The New Wealth Management',
    overlaps:['Risk & Return','Asset Allocation','Behavioral Finance'],
    topicTags:['Portfolio','Risk']
  },
  // ---- T-V ----
  {
    id:'IF', code:'FIA 24501', term:'T-V', title:'International Finance',
    faculty:'Prof. A. Sarath Babu',
    sessions:20, stream:'All PGDM streams',
    topics:['Foundations of International Finance — Scope & BOP Accounts','Balance of Payments Analysis','Forex Market Structure, Arbitrage & Exchange Rates','International Parity Relations — IRP & PPP','Currency Derivative Contracts — Futures, Options, Swaps','FX Exposure Management — Transaction & Translation','International Financial Markets — Foreign Bonds, Eurobonds','Financial Management of MNCs — FDI, Transfer Pricing'],
    assessments:[['Class Participation',10],['Quizzes (×2)',20],['Group Project',10],['Mid-Term',20],['Comprehensive Exam',40]],
    outcomes:['CO1: Basics of international finance','CO2: BOP analysis & effects on net foreign wealth','CO3: Forex markets & exchange rates','CO4: Derivative instruments for managing FX exposure','CO5: Role of international financial institutions'],
    textbook:'Jeff Madura – International Financial Management, 8th Indian Ed.',
    overlaps:['Currency Derivatives','Hedging Strategies'],
    topicTags:['International','Derivatives','Risk']
  },
  {
    id:'FSA', code:'FIA 24502', term:'T-V', title:'Financial Statement Analysis',
    faculty:'Prof. Nikhil Rastogi',
    sessions:20, stream:'All PGDM streams',
    topics:['Financial Reporting Framework & Reporting Environment','Ratio Analysis Foundation — Liquidity, Leverage, Efficiency, Profitability','Revenue & Expense Recognition — Earnings Quality Analysis','Analysis of Fixed Assets — Tangible & Intangible','Analysis of Income Taxes — Deferred Tax Assets & Liabilities','Leases & Off-Balance Sheet Liabilities','Accounting for Financial Instruments','Project Presentations — Adjusted Ratios vs Original'],
    assessments:[['Class Participation (×2)',20],['Group Project',20],['Mid-Term',20],['End-Term Exam',40]],
    outcomes:['CO1: Accounting framework & ratio analysis','CO2: Revenue & expense recognition quality','CO3: Asset accounting interpretation','CO4: Leases & deferred tax implications','CO5: Financial instruments accounting & impact'],
    textbook:'White, Sondhi & Fried – Analysis & Use of Financial Statements, Wiley India',
    overlaps:['Revenue Recognition','Ratio Analysis / FSA','Inventory Valuation'],
    topicTags:['Accounting','Valuation']
  },
  {
    id:'PM', code:'FIA 24503', term:'T-V', title:'Portfolio Management',
    faculty:'Prof. Purnima Khemani',
    sessions:20, stream:'All PGDM streams',
    topics:['Introduction to Investment Marketplace & Participants','Modern Portfolio Theory — Risk, Return & Optimisation','Portfolio Optimisation Using R','Introduction to CAPM','Multi-Factor Models (Fama-French, APT)','Efficient Market Hypothesis (EMH)','Technical Analysis (Practitioner Session)','Portfolio Management Strategies — Active vs. Passive','Portfolio Performance Measures — Sharpe, Treynor, Jensen\'s Alpha','Understanding Mutual Funds','Alternate Investments — PE, Hedge Funds, REITs','Student VIVA'],
    assessments:[['Class Participation',10],['Offline Quiz (N-1)',15],['VIVA',15],['Mid-Term',20],['Comprehensive Exam',40]],
    outcomes:['CO1: Investment environment & market efficiency','CO2: Principle of diversification','CO3: Asset pricing models (CAPM & factors)','CO4: Alternate investments','CO5: Technical analysis','CO6: Portfolio performance measurement'],
    textbook:'Reilly, Brown & Leeds – Investment Analysis & Portfolio Management',
    overlaps:['Risk & Return','Asset Allocation','Behavioral Finance'],
    topicTags:['Portfolio','Valuation','Risk']
  },
  {
    id:'FISD', code:'FIA 24504', term:'T-V', title:'Fixed Income Securities & Derivatives',
    faculty:'Prof. Sarath Babu',
    sessions:20, stream:'All PGDM streams',
    topics:['Overview of Fixed Income Markets — G-Sec, Money Markets, Corporate Bonds','Bond Mathematics — Yield Curves, Spot & Forward Rates, Term Structure Theories','Interest Rate Risk Management — Duration, Convexity & Immunisation','Corporate Bonds & Credit Risk Modelling — Credit Spreads','Structured Products — MBS, CMOs','Credit Derivatives — Credit Default Swaps (CDS)','Interest Rate Derivatives — Futures, Swaps, FRAs','Interest Rate Models — Vasicek, Cox-Ingersoll-Ross'],
    assessments:[['Class Participation',10],['Quizzes',10],['Mid-Term',20],['Group Project',20],['Final Exam',40]],
    outcomes:['CO1: Fixed income market structure & instruments','CO2: Bond pricing, yield curve & interest rate risk','CO3: Credit risk & its pricing','CO4: Fixed income derivatives & structured products','CO5: Interest rate models for pricing'],
    textbook:'Veronesi – Fixed Income Securities: Valuation, Risk & Risk Management (2010)',
    overlaps:['Fixed Income Basics','Futures & Forwards Basics','Credit Analysis'],
    topicTags:['Fixed Income','Derivatives','Risk']
  },
  // ---- T-VI ----
  {
    id:'IB', code:'FIA 24602', term:'T-VI', title:'Investment Banking',
    faculty:'Mr. Srinivas Peri',
    sessions:20, stream:'All PGDM streams',
    topics:['Overview & Regulation of Investment Banks','Equity Underwriting & IPO Process','Debt Capital Markets','Mergers & Acquisitions — Reasons, Forms & Synergies','M&A Valuation Techniques','Leveraged Buy-Outs (LBOs) & Private Equity','Structured Products & Innovative Financial Instruments','Venture Capital — Pre/Post Financing Valuation & Term Sheets'],
    assessments:[['Class Participation',20],['Group Project',20],['Mid-Term',20],['End-Term Exam',40]],
    outcomes:['CO1: IB functions & regulations','CO2: Mergers & Acquisitions aspects','CO3: Create structured products','CO4: Identify elements of a term sheet','CO5: Effective financial decisions in complex scenarios'],
    textbook:'David P. Stowell – Investment Banking, PE & Hedge Funds (Academic Press, 2012)',
    overlaps:['DCF Valuation','Credit Analysis','Structured Products'],
    topicTags:['Valuation','Banking']
  },
  {
    id:'PF', code:'FIA 24601', term:'T-VI', title:'Project Finance',
    faculty:'Dr. Chakrapani Chaturvedula',
    sessions:20, stream:'All PGDM streams',
    topics:['Review of Appraisal Techniques (NPV, IRR)','Introduction to Project Finance & SPV Structure (Chad-Cameroon Case)','Risk Identification & Management in Projects','Structuring the Project Company','Decision Trees for Risk Analysis (Merck Case)','Monte Carlo Simulation for Project Risk','Project Cash Flows Estimation','Cost of Capital in Project Finance','Valuing Projects — Adjusted Present Value (APV)','Institutional Risk & Infrastructure Finance (Dabhol Power Case)','Social Cost-Benefit Analysis','Real Options in Capital Investment (Bidding for Antamina)','Public-Private Partnerships (PPP)','Techno-Economic Feasibility Studies'],
    assessments:[['Class Participation (×2)',20],['Group Project',20],['Mid-Term',20],['Comprehensive Exam',40]],
    outcomes:['CO1: Project Finance vs Corporate Finance','CO2: NPV, IRR & other appraisal methods','CO3: Decision trees & risk identification','CO4: Risk mitigation via project finance structures'],
    textbook:'Prasanna Chandra – Projects: Planning, Analysis, Selection, Financing, 10th Ed.',
    overlaps:['Capital Budgeting','Cost of Capital (WACC)','Monte Carlo Simulation'],
    topicTags:['Valuation','Risk','Banking']
  },
  {
    id:'RA', code:'FIA 24603', term:'T-VI', title:'Risk Analytics',
    faculty:'Dr. Anandarao Suvvari',
    sessions:20, stream:'All PGDM streams',
    topics:['Introduction to Financial Risk — Types & Relevance','Asymmetric Information & Market Dynamics','Introduction to R — Data Structures, Loading, Manipulation','Data Analysis in R — Packages, Basic Statistics','Econometrics Fundamentals — Regression & Assumptions','Violations of Classical Regression Assumptions & Diagnostics','Univariate Time Series — Stationarity & Ergodicity','Time Series Diagnostics — ACF, Unit Root Tests (in R)','AR & MA Models — Theory & R Implementation','ARMA & ARIMA Models — Forecasting','Volatility Modelling — ARCH & GARCH Processes','Advanced Volatility — GARCH Extensions & Portfolio Risk','Portfolio Risk Analysis — Diversification & Contagion','Time Series Applications — Asset Returns & Market Trends','Panel Data Models — Fixed & Random Effects (in R)','Capstone Project Presentation'],
    assessments:[['Class Participation',10],['Quiz',10],['Group Project',20],['Mid-Term',20],['End-Term Exam',40]],
    outcomes:['CO1: Financial risk concepts & types','CO2: Econometrics & time series in finance','CO3: R programming for financial datasets','CO4: Stationarity testing & volatility analysis','CO5: AR/MA/ARIMA/GARCH for forecasting','CO6: Capstone project — integrated risk analysis','CO7: Risk mitigation strategies'],
    textbook:'John C. Hull – Risk Management & Financial Institutions, Wiley Finance',
    overlaps:['Risk & Return'],
    topicTags:['Risk']
  }
];

// ============================================================
// OVERLAPS
// ============================================================
const OVERLAPS = [
  {
    concept:'Ratio Analysis & Financial Statement Analysis',
    severity:'high',
    courses:['FA (T-I)','CF-II (T-III) — DuPont','Security Analysis (T-IV)','Commercial Banking (T-IV)','FSA (T-V)'],
    note:'FSA is introduced in FA (T-I), applied in context of corporate performance in CF-II, used for equity analysis in SA, adapted for bank performance in CB, and then deeply revisited in the dedicated FSA course (T-V). The T-V FSA course should clearly build beyond T-I basics — confirm that earnings quality, deferred tax, and lease adjustments are not re-taught from scratch.'
  },
  {
    concept:'Revenue Recognition & Accounting Standards',
    severity:'med',
    courses:['FA (T-I)','FSA (T-V)'],
    note:'Introduced in FA (T-I) covering Ind AS basics. FSA (T-V) revisits with deeper earnings quality lens (IFRS, deferred revenue, channel stuffing etc.). A good intentional build-up — ensure FSA explicitly cross-references FA and focuses on manipulation detection rather than mechanics.'
  },
  {
    concept:'Time Value of Money & DCF Valuation',
    severity:'high',
    courses:['CF-I (T-II) — introduced','Security Analysis (T-IV) — equity valuation','Project Finance (T-VI) — APV & IRR review','Investment Banking (T-VI) — M&A valuation'],
    note:'TVM is the cornerstone taught in CF-I. SA applies it to equity (FCFF, DDM). PF applies it to infrastructure projects (APV, IRR). IB applies it to M&A. This is a legitimate progressive build — each course should reference CF-I as the foundation and explicitly state what they add on top.'
  },
  {
    concept:'Risk & Return / Portfolio Theory',
    severity:'high',
    courses:['CF-I (T-II) — single security & portfolio basics','Security Analysis (T-IV) — CAPM in valuation context','Wealth Management (T-IV) — risk profiling for HNIs','Portfolio Management (T-V) — MPT, CAPM, multi-factor models','Risk Analytics (T-VI) — GARCH-based risk measurement'],
    note:'CF-I introduces risk-return; SA applies CAPM for WACC. WM and PM both cover risk profiling and asset allocation at similar depth — this is the most actionable overlap to address. RA then adds the quantitative econometric dimension. Recommend WM focuses on client-facing profiling & IPS while PM focuses on theoretical models & optimization.'
  },
  {
    concept:'Fixed Income Securities & Bond Pricing',
    severity:'high',
    courses:['CF-I (T-II) — bond valuation basics','Security Analysis (T-IV) — bond characteristics, yield, yield curve','Fixed Income Securities & Derivatives (T-V) — full dedicated course'],
    note:'Bond pricing is introduced in CF-I (TVM application), covered more thoroughly in SA (yield curve, duration), and then comprehensively in FISD. The risk is that SA and FISD overlap significantly on bond mathematics and yield curve theories. Recommend SA stays at the conceptual "investor analysis" level and FISD covers modelling, credit risk, and derivatives in depth.'
  },
  {
    concept:'Capital Budgeting (NPV, IRR)',
    severity:'med',
    courses:['CF-I (T-II) — introduced','Project Finance (T-VI) — reviewed as session 1'],
    note:'NPV & IRR are introduced in CF-I and explicitly revisited as a review session in PF (T-VI, Session 1). The PF review session appears appropriate as a refresher before moving to APV and real options. Ensure PF Session 1 is brief and moves quickly to the new PF-specific content.'
  },
  {
    concept:'Capital Structure & WACC',
    severity:'med',
    courses:['CF-I (T-II) — WACC computed','CF-II (T-III) — MM Hypothesis, leverage, tax shields','Project Finance (T-VI) — cost of capital in project context'],
    note:'WACC is computed in CF-I; CF-II goes deeper into MM theorem, bankruptcy costs, and trade-off theory. PF revisits WACC in the specific context of infrastructure project financing (often with different debt structures). Good sequential coverage — ensure PF discusses where project WACC differs from corporate WACC.'
  },
  {
    concept:'Derivatives — Futures, Options & Hedging',
    severity:'high',
    courses:['Financial Derivatives (T-IV) — core course','International Finance (T-V) — applied to FX','Fixed Income Securities & Derivatives (T-V) — applied to interest rates'],
    note:'FD provides the complete framework. IF and FISD each apply derivatives to their domain (FX and IR respectively). This is well-structured but there is potential overlap in swap mechanics and futures payoff profiles. Coordinate FD, IF, and FISD faculty to ensure FD covers mechanics and FD/FISD/IF each focus on domain-specific application without repeating the foundational payoff diagrams.'
  },
  {
    concept:'Asset Allocation & Behavioral Finance',
    severity:'med',
    courses:['Wealth Management (T-IV)','Portfolio Management (T-V)'],
    note:'WM covers asset allocation from an HNI/client-advisory angle, and introduces behavioral biases (anchoring, loss aversion, overconfidence). PM also covers EMH and implicitly touches behavioral finance. Both courses discuss asset allocation models. Recommend WM retains the advisory/planning perspective and PM focuses on quantitative optimization; avoid repeating the same list of cognitive biases.'
  },
  {
    concept:'Monte Carlo Simulation',
    severity:'med',
    courses:['Financial Derivatives (T-IV) — for option pricing (Session 20)','Project Finance (T-VI) — for project risk (Session 6)'],
    note:'The same technique (MC simulation) appears in two courses with different applications. FD uses it for exotic option pricing; PF uses it for project risk analysis. Ensure FD explains the technique fully so PF can reference it as a known tool and focus on the application, avoiding a repeat explanation of the simulation mechanics.'
  },
  {
    concept:'Credit Risk Analysis',
    severity:'med',
    courses:['Commercial Banking (T-IV) — credit appraisal for lending','Fixed Income Securities & Derivatives (T-V) — credit risk modelling, CDS','Investment Banking (T-VI) — credit assessment in M&A context'],
    note:'Three courses approach credit from different angles — lender appraisal (CB), market-based credit risk models (FISD), and M&A due diligence (IB). These are distinct enough to be valuable but cross-referencing between courses would enrich the learning.'
  }
];

// ============================================================
// GAPS
// ============================================================
const GAPS = [
  {icon:'💻', title:'FinTech & Digital Finance', desc:'No dedicated coverage of blockchain, CBDCs, digital payments ecosystems, open banking APIs, robo-advisors, or algorithmic trading. Commercial Banking briefly touches digital banking but lacks systematic treatment.', tip:'Suggestion: Add a 2-session module to Commercial Banking (T-IV), or create a standalone T-VI elective covering FinTech business models and regulatory implications.'},
  {icon:'🌿', title:'ESG & Sustainable Finance', desc:'ESG investing, green bonds, impact investing, climate risk in portfolios, and TCFD/ISSB disclosures are entirely absent across all 15 courses — despite mandatory reporting requirements and growing student demand.', tip:'Suggestion: Add an ESG module (2–3 sessions) to Portfolio Management (T-V) or create a standalone T-VI elective on Sustainable Finance.'},
  {icon:'📐', title:'Excel-Based Financial Modelling', desc:'Multiple courses require complex Excel work (SA project requires DCF in Excel; PF uses project models) but no course explicitly teaches 3-statement financial modelling, scenario & sensitivity analysis, or model-building best practices.', tip:'Suggestion: Add a 2-session structured modelling workshop to CF-I (T-II) or SA (T-IV) — high ROI for student placement readiness.'},
  {icon:'🏛', title:'Corporate Governance & SEBI Regulation', desc:'Board structure, independent directors, SEBI regulations, Listing Obligations & Disclosure Requirements (LODR), insider trading laws, and shareholder activism are not covered in any course.', tip:'Suggestion: Add a governance module to CF-II (T-III) or incorporate into Investment Banking (T-VI).'},
  {icon:'🏗', title:'Real Estate Finance', desc:'Real estate as an asset class, REITs (mentioned only briefly in PM\'s Alternate Investments), mortgage-backed securities (touched in FISD), and real estate valuation frameworks are not systematically covered.', tip:'Suggestion: Expand the Alternate Investments session in Portfolio Management (T-V) to include REITs and real estate valuation, or add to Wealth Management (T-IV).'},
  {icon:'🔒', title:'Insurance & Pension Finance', desc:'Life/non-life insurance products, insurance-linked securities, pension fund structures, annuity valuation, and asset-liability management for insurers are absent — relevant for wealth management and institutional careers.', tip:'Suggestion: Integrate a 1-2 session module into Wealth Management (T-IV) covering insurance products and pension planning.'},
  {icon:'🏦', title:'Private Equity & Venture Capital (In-Depth)', desc:'Investment Banking covers VC and LBOs in one session each, but a systematic treatment of the PE/VC lifecycle — fund structures, LP/GP dynamics, carried interest, portfolio construction, due diligence, and exit strategies — is missing.', tip:'Suggestion: Expand PE/VC content in IB (T-VI) to 3–4 sessions, or add a dedicated T-VI elective.'},
  {icon:'🔁', title:'Mergers & Acquisitions (Standalone Depth)', desc:'M&A is covered in Investment Banking conceptually, but detailed deal structuring, regulatory approvals (CCI), due diligence process, post-merger integration, and accretion/dilution analysis are not covered.', tip:'Suggestion: Dedicate 4–5 sessions to M&A within IB, or create a standalone Advanced Corporate Finance elective in T-VI.'},
  {icon:'🤖', title:'Machine Learning & Advanced Quant Methods', desc:'Risk Analytics (T-VI) covers classical econometrics and GARCH well. However, ML applications in finance — credit scoring models, NLP for sentiment analysis, neural network-based forecasting, and anomaly detection — are absent.', tip:'Suggestion: Add an ML in Finance module to Risk Analytics (T-VI) — could replace or supplement the Panel Data section given its greater industry relevance.'},
  {icon:'🪙', title:'Commodities & Digital Assets', desc:'Commodity markets (crude oil, gold, agricultural derivatives), commodity pricing models, and cryptocurrency/digital asset fundamentals are absent. Financial Derivatives covers equity and equity derivatives only.', tip:'Suggestion: Add 1–2 sessions on commodity derivatives to Financial Derivatives (T-IV) and cover crypto basics in Wealth Management (T-IV) under Alternate Investments.'}
];

// ============================================================
// CONCEPT MAP
// ============================================================
const CONCEPTS = [
  'TVM & DCF','Bond Valuation','Stock Valuation','Capital Budgeting','Risk & Return','WACC / Cost of Capital','Capital Structure (MM)','Dividend Policy','Working Capital Mgmt','Ratio / FSA Basics','Revenue Recognition','Advanced FSA','Fixed Income Markets','Bond Mathematics','Yield Curve & Term Structure','Duration & Convexity','Credit Risk & CDS','MBS & Structured Products','IR Derivatives (Swaps/FRA)','Futures & Forwards','Options Pricing (B-S)','Option Greeks','Exotic Options','Currency Derivatives','FX Exposure Management','Balance of Payments','MNC Finance / Transfer Pricing','Portfolio Optimisation (MPT)','CAPM & Factor Models','EMH & Technical Analysis','Portfolio Performance Metrics','Behavioral Finance','Wealth Planning / IPS','Asset Allocation','Commercial Banking Ops','Credit Appraisal (Banks)','Basel II / III','M&A Valuation','VC & Term Sheets','Project Appraisal (APV)','Project Risk Analysis','Monte Carlo Simulation','Real Options','PPP / Infrastructure','ARIMA Time Series','GARCH / Volatility Models','R Programming','Panel Data Models'
];

// 1=primary, 2=secondary, 0=none  — columns: FA CF1 MA CF2 FD SA CB WM IF FSA PM FISD IB PF RA
const CM_IDS = ['FA','CF1','MA','CF2','FD','SA','CB','WM','IF','FSA','PM','FISD','IB','PF','RA'];
const CM_DATA = [
//FA  CF1 MA  CF2 FD  SA  CB  WM  IF  FSA PM  FISD IB  PF  RA
  [0,  1,  0,  0,  0,  2,  0,  0,  0,  0,  0,  0,  0,  1,  0], // TVM & DCF
  [0,  1,  0,  0,  0,  1,  0,  0,  0,  0,  0,  1,  0,  0,  0], // Bond Valuation
  [0,  1,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0,  0,  0], // Stock Valuation
  [0,  1,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0], // Capital Budgeting
  [0,  1,  0,  0,  0,  1,  0,  1,  0,  0,  1,  0,  0,  0,  1], // Risk & Return
  [0,  1,  0,  1,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0], // WACC / Cost of Capital
  [0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0], // Capital Structure (MM)
  [0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0], // Dividend Policy
  [0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0], // Working Capital Mgmt
  [1,  0,  0,  1,  0,  2,  1,  0,  0,  1,  0,  0,  0,  0,  0], // Ratio / FSA Basics
  [1,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0], // Revenue Recognition
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0], // Advanced FSA
  [0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  1,  0,  0,  0], // Fixed Income Markets
  [0,  2,  0,  0,  0,  1,  0,  0,  0,  0,  0,  1,  0,  0,  0], // Bond Mathematics
  [0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  1,  0,  0,  0], // Yield Curve & Term Structure
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0], // Duration & Convexity
  [0,  0,  0,  0,  0,  0,  2,  0,  0,  0,  0,  1,  2,  0,  0], // Credit Risk & CDS
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  1,  0,  0], // MBS & Structured Products
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0], // IR Derivatives (Swaps/FRA)
  [0,  0,  0,  0,  1,  0,  0,  0,  2,  0,  0,  0,  0,  0,  0], // Futures & Forwards
  [0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0], // Options Pricing (B-S)
  [0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0], // Option Greeks
  [0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0], // Exotic Options
  [0,  0,  0,  0,  2,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0], // Currency Derivatives
  [0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0], // FX Exposure Management
  [0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0], // Balance of Payments
  [0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0], // MNC Finance / Transfer Pricing
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0], // Portfolio Optimisation (MPT)
  [0,  2,  0,  0,  0,  2,  0,  2,  0,  0,  1,  0,  0,  0,  0], // CAPM & Factor Models
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0], // EMH & Technical Analysis
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0], // Portfolio Performance Metrics
  [0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  2,  0,  0,  0,  0], // Behavioral Finance
  [0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0], // Wealth Planning / IPS
  [0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  1,  0,  0,  0,  0], // Asset Allocation
  [0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0,  0], // Commercial Banking Ops
  [0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  2,  2,  0], // Credit Appraisal (Banks)
  [0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0,  0], // Basel II / III
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0], // M&A Valuation
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0], // VC & Term Sheets
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0], // Project Appraisal (APV)
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0], // Project Risk Analysis
  [0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0], // Monte Carlo Simulation
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0], // Real Options
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0], // PPP / Infrastructure
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1], // ARIMA Time Series
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1], // GARCH / Volatility Models
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1], // R Programming
  [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1]  // Panel Data Models
];

const CM_LABELS = {FA:'FA',CF1:'CF-I',MA:'MA',CF2:'CF-II',FD:'FD',SA:'SA',CB:'CB',WM:'WM',IF:'IF',FSA:'FSA',PM:'PM',FISD:'FISD',IB:'IB',PF:'PF',RA:'RA'};
const TC = {'T-I':'t1','T-II':'t2','T-III':'t3','T-IV':'t4','T-V':'t5','T-VI':'t6'};

// ============================================================
// STATE
// ============================================================
let activeTerms = new Set(), activeTopics = new Set(), searchText = '';

// ============================================================
// RENDER CARDS
// ============================================================
function renderCards() {
  const grid = document.getElementById('courses-grid');
  grid.innerHTML = '';
  COURSES.forEach(c => {
    const tc = TC[c.term]||'t4';
    const card = document.createElement('div');
    card.className = 'course-card';
    card.dataset.term = c.term;
    card.dataset.topics = (c.topicTags||[]).join(' ');
    card.dataset.search = (c.title+' '+c.faculty+' '+c.code+' '+c.topics.join(' ')+' '+(c.topicTags||[]).join(' ')).toLowerCase();

    const overlapTopics = c.topics.filter(t => c.overlaps && c.overlaps.some(o => t.toLowerCase().includes(o.split(' ')[0].toLowerCase()))).slice(0,2);
    const cleanTopics = c.topics.filter(t => !overlapTopics.includes(t)).slice(0,4);
    const topicHtml = overlapTopics.map(t=>`<li>⚡ ${t} <span class="overlap-mark">overlap</span></li>`).join('') +
                      cleanTopics.map(t=>`<li>• ${t}</li>`).join('');
    const assessHtml = c.assessments.map(([n,w])=>`<div>${n}</div><div class="assess-wt">${w}%</div>`).join('');

    card.innerHTML = `
      <div class="card-header">
        <div style="margin-bottom:5px"><span class="tag ${tc}" style="font-size:11px">${c.term}</span></div>
        <h3>${c.title}</h3>
        <div class="code">${c.code} &nbsp;·&nbsp; ${c.sessions} sessions</div>
        <div class="faculty">👤 ${c.faculty.split(',')[0].trim()}</div>
        <div class="overlap-indicator">${(c.overlaps||[]).slice(0,3).map(()=>`<span class="overlap-dot sev-${(c.overlaps||[]).length>=4?'high':'med'}"></span>`).join('')}</div>
      </div>
      <div class="card-body">
        <div class="section-title">Key Topics</div>
        <ul class="topics-list">${topicHtml}</ul>
        <div class="section-title" style="margin-top:10px">Assessment</div>
        <div class="assess-grid">${assessHtml}</div>
      </div>
      <button class="expand-btn" onclick="openModal('${c.id}');event.stopPropagation()">View Full Details →</button>
    `;
    card.addEventListener('click', () => openModal(c.id));
    grid.appendChild(card);
  });
  applyFilters();
}

// ============================================================
// MODAL
// ============================================================
function openModal(id) {
  const c = COURSES.find(x=>x.id===id); if(!c) return;
  const tc = TC[c.term];
  document.getElementById('modal-body').innerHTML = `
    <span class="tag ${tc}" style="font-size:11px;display:inline-block;margin-bottom:6px">${c.term}</span>
    <h2>${c.title}</h2>
    <div class="meta">${c.code} &nbsp;·&nbsp; ${c.sessions} sessions &nbsp;·&nbsp; ${c.stream}</div>
    <div class="meta">👤 ${c.faculty}</div>
    <div class="msec"><h3>Course Outcomes</h3><ul>${c.outcomes.map(o=>`<li>${o}</li>`).join('')}</ul></div>
    <div class="msec"><h3>All Topics</h3><ul>${c.topics.map(t=>{
      const ov = (c.overlaps||[]).some(o=>t.toLowerCase().includes(o.split(' ')[0].toLowerCase()));
      return `<li>${ov?'<span style="color:var(--overlap)">⚡</span> ':''}${t}</li>`;
    }).join('')}</ul></div>
    <div class="msec"><h3>Assessment</h3>
      <div class="assess-grid" style="max-width:300px">${c.assessments.map(([n,w])=>`<div>${n}</div><div style="font-weight:700;color:var(--primary)">${w}%</div>`).join('')}</div>
    </div>
    <div class="msec"><h3>Textbook</h3><p style="font-size:13px;color:var(--muted)">${c.textbook}</p></div>
    ${(c.overlaps||[]).length?`<div class="msec"><h3>⚡ Overlapping Concepts (also in other courses)</h3><div>${c.overlaps.map(o=>`<span class="chip">⚡ ${o}</span>`).join('')}</div></div>`:''}
  `;
  document.getElementById('modal-overlay').classList.add('open');
}
function closeModal() { document.getElementById('modal-overlay').classList.remove('open'); }

// ============================================================
// FILTERS
// ============================================================
function filterTerm(t, el) {
  if(activeTerms.has(t)) { activeTerms.delete(t); }
  else { activeTerms.add(t); }
  document.querySelectorAll('#term-filters .tag').forEach(tag => {
    const inSet = activeTerms.has(tag.textContent);
    tag.classList.toggle('inactive', activeTerms.size > 0 && !inSet);
  });
  applyFilters();
}
function filterTopic(t, el) {
  if(activeTopics.has(t)) { activeTopics.delete(t); el.classList.remove('active-filter'); }
  else { activeTopics.add(t); el.classList.add('active-filter'); }
  applyFilters();
}
function doSearch(v) { searchText = v.toLowerCase(); applyFilters(); }
function clearFilters() {
  activeTerms.clear(); activeTopics.clear(); searchText = '';
  document.getElementById('search-input').value = '';
  document.querySelectorAll('#term-filters .tag').forEach(t=>t.classList.remove('inactive'));
  document.querySelectorAll('#topic-filters .tag').forEach(t=>t.classList.remove('active-filter'));
  applyFilters();
}
function applyFilters() {
  document.querySelectorAll('.course-card').forEach(card => {
    const ok = (activeTerms.size===0 || activeTerms.has(card.dataset.term)) &&
               (activeTopics.size===0 || [...activeTopics].some(t=>card.dataset.topics.includes(t))) &&
               (!searchText || card.dataset.search.includes(searchText));
    card.classList.toggle('hidden', !ok);
  });
}

// ============================================================
// OVERLAPS
// ============================================================
function renderOverlaps() {
  document.getElementById('overlap-list').innerHTML = OVERLAPS.map(o => {
    const sc = o.severity==='high'?'sev-high':o.severity==='med'?'sev-med':'sev-low';
    return `<div class="overlap-item">
      <div style="min-width:210px">
        <div class="overlap-concept"><span class="overlap-dot ${sc}" style="width:9px;height:9px;border-radius:50%;display:inline-block;margin-right:7px"></span>${o.concept}</div>
        <div style="font-size:11px;color:var(--muted);margin-top:3px">×${o.courses.length} courses</div>
      </div>
      <div>
        <div class="overlap-courses">${o.courses.map(c=>`<span class="overlap-badge"><span class="overlap-dot ${sc}" style="width:7px;height:7px;border-radius:50%;display:inline-block"></span>${c}</span>`).join('')}</div>
        <div style="font-size:12px;color:var(--muted);margin-top:6px;line-height:1.5;font-style:italic">${o.note}</div>
      </div>
    </div>`;
  }).join('');
}

// ============================================================
// GAPS
// ============================================================
function renderGaps() {
  document.getElementById('gap-list').innerHTML = GAPS.map(g=>`
    <div class="gap-card">
      <div class="gap-icon">${g.icon}</div>
      <div>
        <div class="gap-title">${g.title}</div>
        <div class="gap-desc">${g.desc}</div>
        <div class="gap-tip">💡 ${g.tip}</div>
      </div>
    </div>`).join('');
}

// ============================================================
// CONCEPT MAP
// ============================================================
function renderConceptMap() {
  const ids = CM_IDS;
  const labels = ids.map(id=>CM_LABELS[id]);
  const header = `<thead><tr><th style="min-width:190px">Concept →</th>${labels.map(l=>`<th style="min-width:40px;text-align:center">${l}</th>`).join('')}</tr></thead>`;
  const rows = CONCEPTS.map((con,ci)=>{
    const vals = ids.map((_,j)=>CM_DATA[ci][j]||0);
    const count = vals.filter(v=>v>0).length;
    const cells = vals.map(v=>v===1?`<td class="cm-cell"><span class="dot-p" title="Primary coverage"></span></td>`:v===2?`<td class="cm-cell"><span class="dot-s" title="Secondary coverage"></span></td>`:'<td></td>').join('');
    const rowStyle = count>=4?'background:#fff7f6':count>=3?'background:#fffbf0':'';
    return `<tr style="${rowStyle}"><td>${con}${count>=3?` <span style="font-size:10px;color:var(--overlap);font-weight:700">×${count}</span>`:''}</td>${cells}</tr>`;
  }).join('');
  document.getElementById('cm-table').innerHTML = `${header}<tbody>${rows}</tbody>`;
}

// ============================================================
// SUMMARY
// ============================================================
function renderSummary() {
  const termInfo = {
    'T-I': {desc:'Foundation: Accounting language of business — financial statements, recording, analysis.', type:'Core'},
    'T-II': {desc:'Core Finance: Corporate finance fundamentals, TVM, capital budgeting, WACC, and management accounting.', type:'Core'},
    'T-III': {desc:'Advanced Core: Capital structure, dividend policy, working capital — builds on CF-I.', type:'Core'},
    'T-IV': {desc:'Finance Electives – Stream 1: Derivatives, securities analysis, commercial banking, wealth management.', type:'Elective'},
    'T-V': {desc:'Finance Electives – Stream 2: International finance, deep FSA, portfolio management, fixed income.', type:'Elective'},
    'T-VI': {desc:'Finance Electives – Capstone: Investment banking, project finance, quantitative risk analytics.', type:'Elective'}
  };
  const terms = ['T-I','T-II','T-III','T-IV','T-V','T-VI'];
  document.getElementById('summary-body').innerHTML = terms.map(t=>{
    const courses = COURSES.filter(c=>c.term===t);
    const tc = TC[t];
    const info = termInfo[t];
    return `
      <div style="margin-bottom:18px;border:1px solid var(--border);border-radius:10px;overflow:hidden">
        <div style="padding:12px 18px;background:var(--light);border-bottom:1px solid var(--border);display:flex;gap:14px;align-items:center">
          <span class="tag ${tc}" style="font-size:13px;font-weight:700">${t}</span>
          <div>
            <div style="font-weight:700;color:var(--primary);font-size:13px">${info.desc}</div>
            <div style="font-size:11px;color:var(--muted);margin-top:2px">
              <span style="background:${info.type==='Core'?'#e0f0ff':'#fdf0e8'};color:${info.type==='Core'?'#1a4a7a':'#8a4000'};padding:1px 7px;border-radius:8px;font-weight:600">${info.type}</span>
              &nbsp;${courses.length} course${courses.length>1?'s':''} &nbsp;·&nbsp; ${courses.reduce((s,c)=>s+c.sessions,0)} total sessions
            </div>
          </div>
        </div>
        <div style="display:flex;flex-wrap:wrap;gap:10px;padding:14px 18px">
          ${courses.map(c=>`
            <div onclick="openModal('${c.id}')" style="cursor:pointer;border:1px solid var(--border);border-radius:8px;padding:10px 14px;flex:1;min-width:200px;transition:box-shadow 0.15s"
              onmouseover="this.style.boxShadow='0 2px 8px rgba(0,0,0,0.1)'" onmouseout="this.style.boxShadow=''">
              <div style="font-weight:700;color:var(--primary);font-size:13px">${c.title}</div>
              <div style="font-size:11px;color:var(--muted);margin-top:2px">${c.code} &nbsp;·&nbsp; ${c.sessions} sessions</div>
              <div style="font-size:11px;color:#888;margin-top:1px">${c.faculty.split(',')[0].trim()}</div>
              <div style="margin-top:6px;display:flex;flex-wrap:wrap;gap:3px">${(c.topicTags||[]).map(tag=>`<span style="font-size:10px;background:var(--light);border:1px solid var(--border);border-radius:5px;padding:1px 6px;color:var(--muted)">${tag}</span>`).join('')}</div>
            </div>`).join('')}
        </div>
      </div>`;
  }).join('');
}

// ============================================================
// TABS
// ============================================================
function switchTab(name) {
  const tabs = document.querySelectorAll('.tab');
  const panels = ['courses','overlaps','gaps','conceptmap','summary'];
  tabs.forEach((t,i) => t.classList.toggle('active', panels[i]===name));
  document.querySelectorAll('.panel').forEach(p => p.classList.toggle('active', p.id==='panel-'+name));
}

// ============================================================
// INIT
// ============================================================
renderCards();
renderOverlaps();
renderGaps();
renderConceptMap();
renderSummary();
</script>
</body>
</html>
