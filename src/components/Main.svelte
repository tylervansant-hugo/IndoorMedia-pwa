<script>
  import { onMount, tick } from 'svelte';
  import { theme, user } from '../lib/stores.js';
  import { readCart, syncCartFromCloud } from '../lib/cart.js';
  import { cycleLaunchDates, DEFAULT_SELL_BY_LEAD_DAYS } from '../lib/cycleSchedule.js';
  import { get } from 'svelte/store';
  import { applyAppearance, setMode, resolveMode, getAppearance } from '../lib/appearance.js';
  import Icon from './Icon.svelte';
  import { addToHome, installGlobalAddToHome, getWidgetOrder, reorderWidgets, replayShortcut, getHiddenWidgets, toggleWidgetHidden } from '../lib/homeShortcuts.js';
  import HomeShortcuts from './HomeShortcuts.svelte';

  // Dashboard card reorder (“Edit Home”). Cards keep their DOM position; we only
  // change CSS `order` on flex children, so all existing interactions/drill-
  // downs stay intact. Only the big movable sections participate.
  // Full reorder: every major Home block participates (the greeting header stays
  // pinned at the very top as the "cockpit"). Order is persisted per-device.
  const DASH_CARDS_DEFAULT = ['search', 'quickactions', 'outreach', 'shortcuts', 'callin', 'activity', 'today', 'revenue', 'stats', 'goal'];
  let dashOrder = DASH_CARDS_DEFAULT;
  let editHome = false;
  let dashDragIdx = null;
  // Hidden (deleted) dashboard cards — user can remove cards in Edit Home and
  // restore them from the "Hidden" chip. Persisted per-device via homeShortcuts.
  let dashHidden = [];
  // Friendly labels for the restore chips.
  const DASH_CARD_LABELS = {
    search: '🔎 Search', quickactions: '⚡ Quick Actions', shortcuts: '⭐ Shortcuts',
    callin: '📞 Call-In Leads', activity: '📝 Last Activity', today: '📅 Today',
    revenue: '💰 Revenue', stats: '📊 Stats', goal: '🎯 Goal',
    outreach: '🌡 Outreach Meter',
  };
  function loadDashOrder() { dashOrder = getWidgetOrder(DASH_CARDS_DEFAULT); dashHidden = getHiddenWidgets(); }
  function isDashHidden(id) { return dashHidden.includes(id); }
  function hideDashCard(id) { dashHidden = toggleWidgetHidden(id); }
  function restoreDashCard(id) { dashHidden = toggleWidgetHidden(id); }
  // Reactive order map so inline `order` styles update the instant dashOrder changes.
  $: dashOrderMap = dashOrder.reduce((m, id, i) => (m[id] = i, m), {});
  function dashOrderOf(id) { return id in dashOrderMap ? dashOrderMap[id] : 99; }
  function onDashDragStart(id) { dashDragIdx = dashOrder.indexOf(id); }
  function onDashDrop(id) {
    const to = dashOrder.indexOf(id);
    if (dashDragIdx !== null && to >= 0 && dashDragIdx !== to) {
      dashOrder = reorderWidgets(dashOrder, dashDragIdx, to);
    }
    dashDragIdx = null;
  }
  function moveDashCard(id, dir) {
    const from = dashOrder.indexOf(id);
    const to = from + dir;
    if (from >= 0 && to >= 0 && to < dashOrder.length) dashOrder = reorderWidgets(dashOrder, from, to);
  }

  // Parse contract dates safely — handles "2026-04-10 00:00", "2026-04-10", "4/10/2026"
  function parseContractDate(dateStr) {
    if (!dateStr) return new Date(0);
    // Strip time portion like " 00:00" or " 16:58"
    const dateOnly = dateStr.split(' ')[0];
    // Parse as local date (noon) to avoid UTC timezone shift
    const parts = dateOnly.includes('-') ? dateOnly.split('-') : null;
    if (parts && parts.length === 3) {
      return new Date(parseInt(parts[0]), parseInt(parts[1]) - 1, parseInt(parts[2]), 12, 0, 0);
    }
    // M/D/YYYY format
    const slashParts = dateOnly.split('/');
    if (slashParts.length === 3) {
      return new Date(parseInt(slashParts[2]), parseInt(slashParts[0]) - 1, parseInt(slashParts[1]), 12, 0, 0);
    }
    return new Date(dateStr);
  }
  // Short, human date for a deal row, e.g. "Nov 5, 2026"
  function fmtDealDate(dateStr) {
    const d = parseContractDate(dateStr);
    if (!d || isNaN(d) || d.getFullYear() < 1980) return '—';
    return d.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' });
  }
  import { logActivity, getRepActivityReport, getDailySummaries } from '../lib/activity.js';
  import { summerPromoActive } from '../lib/promos.js';
  import { initFirebase, isFirebaseReady, getAllRepActivity, callInLeadKey, getAllCallInAssignments } from '../lib/firebase.js';
  import StoreSearch from './StoreSearch.svelte';
  import StoreMap from './StoreMap.svelte';
  import ProspectSearch from './ProspectSearch.svelte';
  import Tools from './Tools.svelte';
  import Cart from './Cart.svelte';
  import Products from './Products.svelte';
  import Present from './Present.svelte';
  import Clients from './Clients.svelte';
  import ManageReps from './ManageReps.svelte';
  import HotLeadsSubmit from './HotLeadsSubmit.svelte';
  // Drive Mode is temporarily archived/sidelined. Component moved to
  // ./_archived/DrivingMode.svelte and all entry points gated behind
  // DRIVE_MODE_ENABLED. Flip this to true (and restore the import path) to
  // bring it back.
  const DRIVE_MODE_ENABLED = false;
  // import DrivingMode from './_archived/DrivingMode.svelte';
  import UniversalSearch from './UniversalSearch.svelte';
  import LastActivity from './LastActivity.svelte';
  import Walkthrough from './Walkthrough.svelte';

  // "How to use imPRO" welcome walkthrough. Auto-opens once on first login
  // (gated by localStorage 'impro_seen_walkthrough'); re-openable any time via
  // the 'replay-walkthrough' event fired from Tools → How to Use imPRO.
  let showWalkthrough = false;
  // Which bottom-nav tab the current walkthrough slide points at (glows it).
  let walkthroughTab = null;
  function openWalkthrough() { showWalkthrough = true; }
  function closeWalkthrough() { showWalkthrough = false; walkthroughTab = null; }
  function onWalkthroughHighlight(e) { walkthroughTab = (e && e.detail && e.detail.tab) || null; }

  // Universal homepage search → route to the right tab/view.
  function handleUniversalNavigate(e) {
    const d = e.detail || {};
    if (d.storesView) storesView = d.storesView;
    if (d.tab) currentTab = d.tab;
  }

  // Home Screen shortcut tapped: run the ACTUAL action, not just land on the
  // page. Known special actions fire directly; everything else navigates to the
  // pinned button's tab/view then re-finds and clicks that real button so its
  // own handler runs (open store, add product, audit store, etc.).
  async function handleShortcutNavigate(e) {
    const d = e.detail || {};
    const sc = d.shortcut || d;

    // Explicit, well-known homepage quick-actions run directly.
    if (sc.action === 'driving') { if (DRIVE_MODE_ENABLED) showDrivingMode = true; return; }
    if (sc.action === 'book-appt') { bookAppointment(); return; }
    // 'prospects' used to open the Find Prospects tile menu (removed). Land on
    // the Store Network page instead.
    if (sc.action === 'prospects') { storesView = 'rates'; currentTab = 'stores'; return; }

    // Navigate to the tab/view the button lives on first.
    if (sc.storesView) storesView = sc.storesView;
    if (sc.tab) currentTab = sc.tab;

    // Then try to click the real button by its label. If we can't (e.g. a
    // store-specific button whose card isn't currently rendered), we've at
    // least navigated to the right tab as a graceful fallback.
    if (sc.matchText || sc.label) {
      await tick();
      replayShortcut(sc);
    }
  }

  let currentTab = 'dashboard';
  let previousTab = 'dashboard';
  let storesView = 'rates'; // 'rates', 'prospects', or 'map'
  let showDrivingMode = false;

  // Tab-bar tap handler.
  // First tap on a tab (from elsewhere): switch to it and keep whatever sub-view
  // the rep last had (remembers last activity). A SECOND tap on the SAME tab,
  // while already on it, resets that tab to its MAIN screen (clears drill-downs).
  function handleTabClick(tab) {
    if (currentTab === tab) {
      // Already here -> reset to this tab's top-level/main screen.
      if (tab === 'stores') storesView = 'rates';
      // Home has no sub-route; just scroll back to the top.
      if (tab === 'dashboard' && typeof window !== 'undefined') {
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }
      // Tell the active child component (Present/Clients/Tools/Prospects) to
      // reset its own internal view to 'main'.
      if (typeof document !== 'undefined') {
        document.dispatchEvent(new CustomEvent('reset-tab-view', { detail: { tab } }));
      }
    } else {
      currentTab = tab;
    }
  }
  let _appEdgeSwipe = false;
  let _appEdgeStartX = 0;
  let _appEdgeDX = 0;

  // ──────────────────────────────────────────────────────────────────────
  // Hardware / gesture BACK handling (Samsung & any Android swipe-back, plus
  // browser Back button). Without this the OS back gesture pops the single
  // history entry and CLOSES the PWA. We instead intercept popstate and step
  // back ONE in-app level (same as the existing edge-swipe-back flow), only
  // letting the app close when there is genuinely nothing left to go back to.
  //
  // Children (Tools/Prospects/Clients/Present/StoreDetail) report how many
  // back-able levels they currently have via the 'nav-depth-change' event.
  // Main adds its own back-able state (open modals, non-home tab, sub-views).
  // ──────────────────────────────────────────────────────────────────────
  let _childNavDepth = 0;            // deepest child's current back-able depth
  let _popGuard = false;             // re-entrancy guard around history ops

  // Everything at the Main level that a single BACK should unwind, in the
  // same priority order the popstate handler uses below.
  function _mainCanGoBack() {
    return (
      showFontSlider ||
      showDrivingMode ||
      showProspectDetail ||
      showRevenueDetail ||
      showStreakDetail ||
      showAppointmentsDetail ||
      showSummerSalesDetail ||
      (currentTab === 'stores' && storesView !== 'rates') ||
      currentTab !== 'dashboard'
    );
  }

  // True when a hardware BACK has somewhere to go WITHOUT closing the app.
  function _canGoBackInApp() {
    return _childNavDepth > 0 || _mainCanGoBack();
  }

  // Perform exactly ONE level of in-app back-navigation.
  // Children get first crack (they own the deepest views); if none of them is
  // in a sub-view, Main unwinds its own modals / sub-views / tab.
  function _stepBackOneLevel() {
    // 1. Let any child that is in a sub-view step back one level.
    if (_childNavDepth > 0) {
      document.dispatchEvent(new CustomEvent('edge-swipe-back'));
      return;
    }
    // 2. Main-level overlays / modals first.
    if (showFontSlider) { showFontSlider = false; return; }
    if (showDrivingMode) { showDrivingMode = false; return; }
    if (showProspectDetail) { showProspectDetail = false; return; }
    if (showRevenueDetail) { showRevenueDetail = false; return; }
    if (showStreakDetail) { showStreakDetail = false; return; }
    if (showAppointmentsDetail) { showAppointmentsDetail = false; return; }
    if (showSummerSalesDetail) { showSummerSalesDetail = false; return; }
    // 3. Stores sub-view (map/prospects) -> back to rates.
    if (currentTab === 'stores' && storesView !== 'rates') { storesView = 'rates'; return; }
    // 4. Any non-home tab -> Home.
    if (currentTab !== 'dashboard') { currentTab = 'dashboard'; return; }
  }

  // Keep a sentinel history entry in front of us whenever there is in-app
  // state to unwind, so the FIRST OS back gesture lands on popstate (handled
  // here) instead of closing the app. Safe to call repeatedly.
  function _ensureBackSentinel() {
    if (typeof window === 'undefined' || _popGuard) return;
    try {
      if (_canGoBackInApp() && !(window.history.state && window.history.state.imProBack)) {
        window.history.pushState({ imProBack: true }, '');
      }
    } catch (e) { /* history unavailable (rare) */ }
  }

  function _handlePopState() {
    if (_popGuard) return;
    if (_canGoBackInApp()) {
      _popGuard = true;
      _stepBackOneLevel();
      // Re-arm a sentinel on the next tick once state has settled, so the
      // NEXT back gesture is intercepted too (until nothing is left).
      setTimeout(() => {
        _popGuard = false;
        _ensureBackSentinel();
      }, 0);
    }
    // else: nothing to unwind -> let the browser/OS proceed (closes the PWA).
  }

  // Children announce their current back-able depth here.
  function _handleChildNavDepth(e) {
    const d = Number(e?.detail?.depth) || 0;
    const tab = e?.detail?.tab;
    // Only the active tab's child should drive depth; ignore stale background
    // components so a hidden tab's leftover sub-view can't trap BACK. Children
    // stay mounted via display:none, so filter by the active tab.
    if (tab && tab !== currentTab) return;
    // The Stores tab hosts rates/map/prospects in one mount; only the
    // Prospects sub-view's depth counts (rates/map have no child back levels;
    // map is handled by Main's own storesView check).
    if (tab === 'stores' && storesView !== 'prospects') return;
    _childNavDepth = d;
    _ensureBackSentinel();
  }

  // On ANY tab/sub-view change, drop stale child depth and ask the now-active
  // child to re-announce its depth (children stay mounted via display:none, so
  // they don't re-fire on tab switch by themselves).
  let _lastNavKey = '';
  $: {
    const navKey = currentTab + '/' + storesView;
    if (navKey !== _lastNavKey) {
      _lastNavKey = navKey;
      _childNavDepth = 0;
      if (typeof document !== 'undefined') {
        // Next tick so the child's reactive state is current.
        setTimeout(() => document.dispatchEvent(new CustomEvent('request-nav-depth')), 0);
      }
    }
  }

  // Whenever Main-level back-able state changes, make sure a sentinel exists.
  $: if (
    typeof window !== 'undefined' &&
    (currentTab || storesView || showFontSlider || showDrivingMode ||
     showProspectDetail || showRevenueDetail || showStreakDetail ||
     showAppointmentsDetail || showSummerSalesDetail || _childNavDepth >= 0)
  ) {
    _ensureBackSentinel();
  }

  // Track tab changes
  $: if (currentTab && typeof window !== 'undefined') {
    if (currentTab !== previousTab) previousTab = currentTab;
    logActivity('page_view', { tab: currentTab, rep: $user?.name || $user?.first_name || 'unknown' });
  }
  let currentTheme = 'light';
  let cartCount = 0;
  let contracts = [];
  let allStores = [];
  let savedProspects = [];
  let callInLeadsCount = 0;
  let recentCallInLeads = [];
  let analyticsView = 'year';
  let analyticsZone = 'all';

  // Dashboard stats
  let prospectsThisWeek = 0;
  let prospectBreakdown = { saved: 0, searches: 0, calls: 0, savedNames: [], searchTerms: [], callNames: [] };
  let showProspectDetail = false;
  let revenueThisMonth = 0;
  let growthPercent = 0;
  let storesInTerritory = 0;
  let pendingRenewalsCount = 0;
  let leaderboardPosition = 0;
  let leaderboardTotal = 0;
  let repMonthlyRevenue = 0;
  // Full per-rep sales scoreboard: [{ rep, revenue, deals:[...], count }] ranked
  // by this-month revenue. Click a rep name to expand their deals (newest first).
  let repLeaderboard = [];
  let repLeaderboardAll = []; // same but ALL-TIME deals per rep (for expanded view)
  let upcomingAppointments = [];
  let dailyGoal = { calls: 0, target: 0 };
  let streak = 0;
  let streakDays = []; // detailed streak history
  let nextCycleDate = '';
  let nextCycleName = '';
  let showRevenueDetail = false;
  let showStreakDetail = false;
  let analyticsExpandedRep = null;
  let showAppointmentsDetail = false;
  let appointmentsByRep = {}; // { rep_name: { count, appointments: [...] } }
  let thisMonthContracts = [];
  let thisWeekContracts = [];
  let thisWeekRevenue = 0;
  let weeklyBreakdown = []; // { weekLabel, contracts, revenue }
  let pendingRenewalsData = [];

  // Summer Sales Contest
  let summerSalesData = [];
  let showSummerSalesDetail = false;
  let companyLeads = [];

  // Manager territory zones — only these zones show on Tyler's dashboard
  const MANAGER_ZONES = ['07X', '07Y', '07Z'];

  // Motivational quotes
  const QUOTES = [
    { text: "Success is not final, failure is not fatal: it is the courage to continue that counts.", author: "Winston Churchill" },
    { text: "The only way to do great work is to love what you do.", author: "Steve Jobs" },
    { text: "Don't watch the clock; do what it does. Keep going.", author: "Sam Levenson" },
    { text: "Every sale has five basic obstacles: no need, no money, no hurry, no desire, no trust.", author: "Zig Ziglar" },
    { text: "Your attitude, not your aptitude, will determine your altitude.", author: "Zig Ziglar" },
    { text: "The difference between a successful person and others is not a lack of strength, but a lack of will.", author: "Vince Lombardi" },
    { text: "I never lose. I either win or I learn.", author: "Nelson Mandela" },
    { text: "The harder you work, the luckier you get.", author: "Gary Player" },
    { text: "People don't buy for logical reasons. They buy for emotional reasons.", author: "Zig Ziglar" },
    { text: "Hustle beats talent when talent doesn't hustle.", author: "Ross Simmonds" },
    { text: "Stop selling. Start helping.", author: "Zig Ziglar" },
    { text: "The secret of getting ahead is getting started.", author: "Mark Twain" },
    { text: "Be so good they can't ignore you.", author: "Steve Martin" },
    { text: "Fall seven times, stand up eight.", author: "Japanese Proverb" },
    { text: "The best time to plant a tree was 20 years ago. The second best time is now.", author: "Chinese Proverb" },
    { text: "Sales are contingent upon the attitude of the salesman, not the attitude of the prospect.", author: "W. Clement Stone" },
    { text: "The top salespeople in the world are not selling. They're serving.", author: "Lori Greiner" },
    { text: "You miss 100% of the shots you don't take.", author: "Wayne Gretzky" },
    { text: "Opportunities don't happen. You create them.", author: "Chris Grosser" },
    { text: "It's not about having the right opportunities. It's about handling the opportunities right.", author: "Mark Hunter" },
    { text: "What you do today can improve all your tomorrows.", author: "Ralph Marston" },
    { text: "Discipline is the bridge between goals and accomplishment.", author: "Jim Rohn" },
    { text: "A goal without a plan is just a wish.", author: "Antoine de Saint-Exupéry" },
    { text: "Make each day your masterpiece.", author: "John Wooden" },
    { text: "Champions keep playing until they get it right.", author: "Billie Jean King" },
    { text: "Action is the foundational key to all success.", author: "Pablo Picasso" },
    { text: "Don't be afraid to give up the good to go for the great.", author: "John D. Rockefeller" },
    { text: "Success usually comes to those who are too busy to be looking for it.", author: "Henry David Thoreau" },
    { text: "Small daily improvements are the key to staggering long-term results.", author: "Unknown" },
    { text: "The only limit to our realization of tomorrow will be our doubts of today.", author: "Franklin D. Roosevelt" },
  ];

  let quoteCopied = false;
  let copyTimer;
  let pressStart = 0;

  function copyQuoteText(text) {
    // Try clipboard API first, fallback to execCommand
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(text).then(() => {
        quoteCopied = true;
        setTimeout(() => { quoteCopied = false; }, 1500);
      }).catch(() => fallbackCopy(text));
    } else {
      fallbackCopy(text);
    }
  }

  function fallbackCopy(text) {
    const ta = document.createElement('textarea');
    ta.value = text;
    ta.style.position = 'fixed';
    ta.style.left = '-9999px';
    document.body.appendChild(ta);
    ta.select();
    document.execCommand('copy');
    document.body.removeChild(ta);
    quoteCopied = true;
    setTimeout(() => { quoteCopied = false; }, 1500);
  }

  function getTodaysQuote() {
    const now = new Date();
    const dayOfYear = Math.floor((now - new Date(now.getFullYear(), 0, 0)) / 86400000);
    return QUOTES[dayOfYear % QUOTES.length];
  }

  let nextInstallCycle = '';
  let nextInstallDate = '';
  let nextInstallDays = 0;
  let nextSellingCycle = '';
  let nextSellingDate = '';
  let nextSellingDays = 0;
  let currentSellingCycle = '';
  let currentSellingDates = '';
  let currentInstallCycle = '';
  let secondInstallCycle = '';
  let secondInstallDate = '';
  let secondInstallDays = 0;
  // Closing sell-by window note (e.g. "still selling C until Aug 15")
  let stillSellingCycle = '';
  let stillSellingUntil = '';
  let stillSellingDays = 0;

  // Zone install day lookup — from RTUI Zone Chart
  const ZONE_INSTALL_DAYS = {
    '01':1,'02':8,'03':26,'04':28,'05':25,'06':1,'07':7,'08':5,'09':14,'10':30,
    '11':25,'12':16,'13':20,'14':10,'15':18,'16':7,'17':20,'18':20,'19':8,'20':10,
    '21':16,'22':1,'23':12,'24':14,'25':23,'26':20,'27':25,'28':6,'29':6
  };

  function getZoneInstallDay() {
    // Check user's zone field first (e.g., "24X" → zone "24")
    const userZone = $user?.zone || '';
    if (userZone) {
      const zm = userZone.match(/(\d{2})/);
      if (zm && ZONE_INSTALL_DAYS[zm[1]]) return ZONE_INSTALL_DAYS[zm[1]];
    }
    // Then check assigned stores
    const userStores = $user?.assigned_stores || [];
    if (userStores.length > 0) {
      const m = (userStores[0] || '').match(/(\d{2})[A-Z]?-/);
      if (m && ZONE_INSTALL_DAYS[m[1]]) return ZONE_INSTALL_DAYS[m[1]];
    }
    return 7; // default zone 07
  }

  function getNextCycle() {
    // Cycle schedule uses the zone-specific install day.
    // A=Jan/Apr/Jul/Oct, B=Feb/May/Aug/Nov, C=Mar/Jun/Sep/Dec (per quarter).
    // A cycle "installs" (goes in-store) on the zone install day of its month,
    // and the last ad must be SOLD ~23 days before that in-store date.
    // The cycle you sell installs under the SAME letter (sell A → A installs).
    const now = new Date();
    const installDay = getZoneInstallDay();
    const lead = DEFAULT_SELL_BY_LEAD_DAYS; // 23-day sell-by buffer
    const MS = 86400000;
    const fmt = (d) => d.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });

    // Build every upcoming install with its sell-by deadline.
    const events = [];
    for (const c of ['A', 'B', 'C']) {
      for (const d of cycleLaunchDates(c, installDay, now)) {
        events.push({ cycle: c, install: d, sellBy: new Date(d.getTime() - lead * MS) });
      }
    }
    events.sort((a, b) => a.install - b.install);

    // PRIMARY selling cycle = the soonest install whose sell-by window is still
    // OPEN and not closing within the next few days (so the main push moves to
    // the next fresh window). We treat a window as "still the main sell" only if
    // its sell-by is more than 3 days out.
    const CLOSING_SOON = 3;
    let primary = events.find((e) => Math.ceil((e.sellBy - now) / MS) > CLOSING_SOON && e.install > now);
    // Any window whose sell-by hasn't passed yet but is closing within CLOSING_SOON
    // days is the "still selling X until <date>" note.
    const closing = events.find((e) => {
      const days = Math.ceil((e.sellBy - now) / MS);
      return days >= 0 && days <= CLOSING_SOON && e.install > now;
    });

    if (!primary) primary = events.find((e) => e.install > now) || events[0];

    // Primary selling banner (letter is the same for selling + install).
    currentSellingCycle = primary.cycle;
    currentInstallCycle = primary.cycle;
    secondInstallCycle = primary.cycle;
    secondInstallDate = fmt(primary.install);
    secondInstallDays = Math.ceil((primary.install - now) / MS);
    nextInstallCycle = primary.cycle;
    nextInstallDate = fmt(primary.install);
    nextInstallDays = secondInstallDays;
    // Selling window for the primary cycle = now through its sell-by.
    nextSellingCycle = primary.cycle;
    nextSellingDate = fmt(primary.sellBy);
    nextSellingDays = Math.ceil((primary.sellBy - now) / MS);
    currentSellingDates = `sell by ${fmt(primary.sellBy)}`;

    // Closing-soon note.
    if (closing) {
      stillSellingCycle = closing.cycle;
      stillSellingUntil = fmt(closing.sellBy);
      stillSellingDays = Math.max(0, Math.ceil((closing.sellBy - now) / MS));
    } else {
      stillSellingCycle = '';
      stillSellingUntil = '';
      stillSellingDays = 0;
    }
  }

  // Sync key uses user ID so goals persist per-rep across devices via shared storage
  function getGoalKey() {
    const uid = $user?.id || 'default';
    return `impro_daily_goal_${uid}`;
  }

  let repSyncData = {};

  async function loadRepSync() {
    try {
      const res = await fetch(import.meta.env.BASE_URL + 'data/rep_sync.json?t=' + Date.now());
      repSyncData = await res.json();
    } catch { repSyncData = {}; }
  }

  function loadDailyGoal() {
    try {
      const today = new Date().toISOString().slice(0, 10);
      // Try user-specific key first, fall back to old key for migration
      let saved = JSON.parse(localStorage.getItem(getGoalKey()) || 'null');
      if (!saved) {
        saved = JSON.parse(localStorage.getItem('impro_daily_goal') || '{}');
        // Migrate to new key
        if (saved.date) localStorage.setItem(getGoalKey(), JSON.stringify(saved));
      }
      if (saved.date === today) {
        dailyGoal = saved;
      } else {
        dailyGoal = { date: today, target: saved.target || 20, calls: 0 };
      }
    } catch { dailyGoal = { date: new Date().toISOString().slice(0, 10), target: 20, calls: 0 }; }
  }

  function saveDailyGoal() {
    dailyGoal.date = new Date().toISOString().slice(0, 10);
    localStorage.setItem(getGoalKey(), JSON.stringify(dailyGoal));
    // Also save to old key for backward compat
    localStorage.setItem('impro_daily_goal', JSON.stringify(dailyGoal));
  }

  // Manager email for appointment invites
  const MANAGER_EMAIL = 'tyler.vansant@indoormedia.com';

  let syncStatus = '';

  // Only show calendar events for the team's zones. Anything outside these
  // (i.e. reps/events outside 7X/7Y/7Z) is dropped from the feed.
  const TEAM_ZONES = ['7X', '7Y', '7Z'];

  // Extract a zone code (e.g. "7Z") from an appointment's fields, matching the
  // store-number convention used elsewhere ("FME07Z-0236" -> "07Z" -> "7Z").
  function getEventZone(a) {
    if (a && a.zone) {
      const z = String(a.zone).toUpperCase();
      const m0 = z.match(/^0?(7[XYZ])$/) || z.match(/(7[XYZ])/);
      if (m0) return m0[1];
    }
    const text = [a?.title, a?.location, a?.description, a?.store]
      .filter(Boolean).join(' ').toUpperCase();
    const m = text.match(/\b\d{2}[A-Z]\b/);
    if (m) return m[0].replace(/^0/, '');
    const m2 = text.match(/\b0?7\s?([XYZ])\b/);
    if (m2) return '7' + m2[1];
    return null;
  }

  // Google Apps Script URL for live calendar data
  // Set this after deploying the Apps Script (scripts/google_apps_script_calendar.js)
  // Dead Apps Script endpoint (returned HTML/login, not JSON) removed. The app
  // now reads the properly per-rep-filtered static appointments.json (refreshed
  // hourly by scripts/sync_calendar.py). Empty routes straight to it.
  const CALENDAR_API_URL = '';

  async function refreshAppointments() {
    syncStatus = '🔄 Syncing...';
    try {
      let data;
      
      // Try live Google Apps Script first, fall back to static file
      if (CALENDAR_API_URL) {
        try {
          const sep = CALENDAR_API_URL.includes('?') ? '&' : '?';
          const liveRes = await fetch(CALENDAR_API_URL + sep + 'days=30&zones=' + TEAM_ZONES.join(',') + '&t=' + Date.now());
          data = await liveRes.json();
          if (data.error) throw new Error(data.error);
          syncStatus = '🔄 Live sync...';
        } catch {
          // Fall back to static
          const res = await fetch(import.meta.env.BASE_URL + 'data/appointments.json?t=' + Date.now());
          data = await res.json();
        }
      } else {
        const res = await fetch(import.meta.env.BASE_URL + 'data/appointments.json?t=' + Date.now());
        data = await res.json();
      }
      
      const now = new Date();
      const repName = ($user?.name || $user?.first_name || '').toLowerCase();
      const repContract = ($user?.contract_name || $user?.name || '').trim().toLowerCase();

      // Calendar visibility: ONLY these people see the WHOLE team's calendar.
      // Everyone else sees ONLY their own events. This is an explicit allowlist
      // (by name), NOT a generic role check, per Tyler's requirement.
      const FULL_CALENDAR_VIEWERS = ['tyler van sant', 'tyler vansant', 'rick leibowitz'];
      const canSeeAllCalendars = FULL_CALENDAR_VIEWERS.includes(repName)
        || FULL_CALENDAR_VIEWERS.includes(repContract);

      // Does an appointment belong to the current rep? Primary match is the
      // event's `rep` tag (each rep's own calendar is tagged with their name);
      // fall back to creator/attendee email containing their name.
      const isOwnEvent = (a) => {
        const evRep = (a.rep || '').trim().toLowerCase();
        if (evRep && (evRep === repContract || evRep === repName)) return true;
        const first = (repName.split(' ')[0] || '');
        if (!first) return false;
        const creator = (a.creator || '').toLowerCase();
        const attendees = (a.attendees || []).map(att => (att.email || att || '').toLowerCase());
        // Only fall back to name-in-email when there's NO rep tag at all, to
        // avoid leaking another rep's tagged events on a loose first-name match.
        if (evRep) return false;
        return creator.includes(first) || attendees.some(e => e.includes(first));
      };

      // NOTE: no team-zone gate here anymore. Reps span multiple regions now
      // (e.g. Daniel Whiteford = zone 24Z, Idaho), and visibility is enforced
      // per-rep below. A hardcoded 7X/7Y/7Z filter would wrongly DROP other
      // regions' events. Full-calendar viewers (Tyler, Rick) see every zone.
      data = Array.isArray(data) ? data : [];

      const upcoming = (canSeeAllCalendars ? data : data.filter(isOwnEvent)).filter(a => new Date(a.start) >= now)
        .map(a => ({
          event_id: a.event_id,
          title: a.title,
          date: a.start,
          end: a.end,
          location: a.location,
          description: a.description || '',
          attendees: a.attendees || [],
          type: a.is_prospect_visit ? 'prospect' : 'calendar',
          store: a.store,
          phone: a.phone,
          rep: a.rep || 'Unassigned'
        }));
      
      // Deduplicate by title + exact start time (not event_id — recurring events share IDs)
      const seen = new Set();
      const deduped = upcoming.filter(a => {
        const key = (a.title || '') + '|' + (a.date || '');
        if (seen.has(key)) return false;
        seen.add(key);
        return true;
      }).sort((a, b) => new Date(a.date) - new Date(b.date));
      
      upcomingAppointments = deduped;
      
      // Group appointments by rep
      appointmentsByRep = {};
      deduped.forEach(appt => {
        const repName = appt.rep || 'Unassigned';
        if (!appointmentsByRep[repName]) {
          appointmentsByRep[repName] = { count: 0, appointments: [] };
        }
        appointmentsByRep[repName].count += 1;
        appointmentsByRep[repName].appointments.push(appt);
      });
      
      syncStatus = `✅ ${upcomingAppointments.length} upcoming`;
      setTimeout(() => syncStatus = '', 3000);
    } catch (e) {
      syncStatus = '❌ Sync failed';
      setTimeout(() => syncStatus = '', 3000);
    }
  }

  function bookAppointment(prospect = null) {
    const repName = $user?.name || $user?.first_name || '';
    const repEmail = '';
    const title = prospect ? `IndoorMedia — ${prospect.business_name || prospect.name || 'Prospect Visit'}` : 'IndoorMedia — Prospect Visit';
    const location = prospect?.address || '';
    const details = prospect ? `Meeting with ${prospect.contact_name || prospect.business_name || 'prospect'}\\nStore: ${prospect.store || ''}\\nPhone: ${prospect.phone || ''}\\nRep: ${repName}` : `Sales appointment\\nRep: ${repName}`;
    
    // Default to tomorrow at 10am, 1 hour
    const tomorrow = new Date();
    tomorrow.setDate(tomorrow.getDate() + 1);
    tomorrow.setHours(10, 0, 0, 0);
    const end = new Date(tomorrow);
    end.setHours(11, 0, 0, 0);
    
    const fmt = d => d.toISOString().replace(/[-:]/g, '').split('.')[0] + 'Z';
    
    // Google Calendar URL with manager auto-invited
    const gcalUrl = `https://calendar.google.com/calendar/render?action=TEMPLATE&text=${encodeURIComponent(title)}&dates=${fmt(tomorrow)}/${fmt(end)}&details=${encodeURIComponent(details)}&location=${encodeURIComponent(location)}&add=${encodeURIComponent(MANAGER_EMAIL)}`;
    
    window.open(gcalUrl, '_blank');
  }

  async function getActivityData() {
    const local = getRepActivityReport();
    
    // Try to get cross-device data from Firebase
    if (isFirebaseReady()) {
      try {
        const allActivity = await getAllRepActivity(7);
        if (allActivity.length > 0) {
          // Group by rep
          const byRep = {};
          allActivity.forEach(a => {
            if (!byRep[a.repName]) byRep[a.repName] = { logins: 0, pageViews: 0, searches: 0, calls: 0, emails: 0, lastActive: '', days: new Set() };
            const r = byRep[a.repName];
            r.logins += a.logins || 0;
            r.pageViews += a.pageViews || 0;
            r.searches += a.searches || 0;
            r.calls += a.calls || 0;
            r.emails += a.emails || 0;
            r.days.add(a.date);
            if (a.lastActive > r.lastActive) r.lastActive = a.lastActive;
          });
          
          local.allReps = Object.entries(byRep).map(([name, data]) => ({
            name,
            ...data,
            activeDays: data.days.size,
            lastActive: data.lastActive ? new Date(data.lastActive).toLocaleString() : 'Never'
          })).sort((a, b) => b.pageViews - a.pageViews);
          
          local.firebaseConnected = true;
        }
      } catch (e) {
        console.warn('Firebase activity fetch error:', e);
      }
    }
    
    local.firebaseConnected = local.firebaseConnected || false;
    local.allReps = local.allReps || [];
    return local;
  }

  let swipingIndex = -1;
  let swipeStart = 0;

  function handleSwipeStart(e, idx) {
    swipeStart = e.touches?.[0]?.clientX || 0;
    swipingIndex = idx;
  }

  function handleSwipeEnd(e, idx) {
    const swipeEnd = e.changedTouches?.[0]?.clientX || 0;
    const diff = swipeStart - swipeEnd;
    if (diff > 50) {
      // Swiped left — delete
      upcomingAppointments = upcomingAppointments.filter((_, i) => i !== idx);
    }
    swipingIndex = -1;
  }

  function openInCalendar(event) {
    // Open Google Calendar event (event_id format: Gxx@google.com or similar)
    if (event.event_id && event.event_id.includes('@')) {
      window.open(`https://calendar.google.com/calendar/r/eventedit/${event.event_id}`, '_blank');
    } else {
      // Fallback: open Google Calendar to create event
      const start = new Date(event.date);
      const end = new Date(event.end || new Date(start.getTime() + 60 * 60 * 1000));
      const fmt = d => d.toISOString().replace(/[-:]/g, '').split('.')[0] + 'Z';
      window.open(`https://calendar.google.com/calendar/render?action=TEMPLATE&text=${encodeURIComponent(event.title)}&dates=${fmt(start)}/${fmt(end)}&location=${encodeURIComponent(event.location || '')}`, '_blank');
    }
  }

  function incrementCalls() {
    dailyGoal.calls = (dailyGoal.calls || 0) + 1;
    dailyGoal = dailyGoal;
    saveDailyGoal();
  }

  function setGoalTarget(val) {
    dailyGoal.target = parseInt(val) || 20;
    dailyGoal = dailyGoal;
    saveDailyGoal();
  }

  function resetDailyGoal() {
    dailyGoal.calls = 0;
    dailyGoal = dailyGoal;
    saveDailyGoal();
  }

  // ─── OUTREACH THERMOMETER ────────────────────────────────────────────────
  // Daily goal: 40 combined touches (calls + texts + emails + walk-ins).
  // AUTO-tallies from the app's own activity log (calls/texts/emails get logged
  // automatically when the rep taps call/text/email in Prospects, Clients,
  // etc.) and adds a per-day manual counter so reps can log the touches they
  // make off-app (a phone call from their own phone, a walk-in, etc.).
  const OUTREACH_TARGET = 40;
  let outreach = { calls: 0, texts: 0, emails: 0, walkins: 0 };
  let outreachTotal = 0;
  let outreachPct = 0;

  function getOutreachKey() {
    const uid = $user?.id || 'default';
    const today = new Date().toISOString().slice(0, 10);
    return `impro_outreach_${uid}_${today}`;
  }

  // Manual nudges the rep logged today (persisted per user+day).
  function loadOutreachManual() {
    try {
      const raw = JSON.parse(localStorage.getItem(getOutreachKey()) || 'null');
      return raw && typeof raw === 'object'
        ? { calls: raw.calls || 0, texts: raw.texts || 0, emails: raw.emails || 0, walkins: raw.walkins || 0 }
        : { calls: 0, texts: 0, emails: 0, walkins: 0 };
    } catch { return { calls: 0, texts: 0, emails: 0, walkins: 0 }; }
  }

  function saveOutreachManual(manual) {
    try { localStorage.setItem(getOutreachKey(), JSON.stringify(manual)); } catch {}
  }

  // Rebuild the live tally = auto-logged activity (today) + manual nudges.
  function computeOutreach() {
    const today = new Date().toISOString().slice(0, 10);
    let auto = { calls: 0, texts: 0, emails: 0 };
    try {
      const summaries = getDailySummaries();
      const s = summaries[today];
      if (s) { auto.calls = s.calls || 0; auto.texts = s.texts || 0; auto.emails = s.emails || 0; }
    } catch {}
    const manual = loadOutreachManual();
    outreach = {
      calls: auto.calls + manual.calls,
      texts: auto.texts + manual.texts,
      emails: auto.emails + manual.emails,
      walkins: manual.walkins, // walk-ins are always manual (no auto source)
    };
    outreachTotal = outreach.calls + outreach.texts + outreach.emails + outreach.walkins;
    outreachPct = Math.min(Math.round((outreachTotal / OUTREACH_TARGET) * 100), 100);
  }

  // +1 a bucket. calls/texts/emails bump the manual counter (stacks on top of
  // any auto-logged activity); walk-ins are manual-only.
  function logOutreach(kind) {
    const manual = loadOutreachManual();
    if (manual[kind] === undefined) return;
    manual[kind] = (manual[kind] || 0) + 1;
    saveOutreachManual(manual);
    computeOutreach();
    if (typeof navigator !== 'undefined' && navigator.vibrate) { try { navigator.vibrate(10); } catch {} }
  }

  // −1 a bucket (only affects the manual portion — won't go below 0).
  function unlogOutreach(kind) {
    const manual = loadOutreachManual();
    if (!manual[kind]) return;
    manual[kind] = Math.max(0, manual[kind] - 1);
    saveOutreachManual(manual);
    computeOutreach();
  }

  function resetOutreach() {
    saveOutreachManual({ calls: 0, texts: 0, emails: 0, walkins: 0 });
    computeOutreach();
  }

  function calcStreak() {
    try {
      const searches = JSON.parse(localStorage.getItem('impro_searches') || '[]');
      const calls = JSON.parse(localStorage.getItem('impro_phone_clicks') || '[]');
      
      // Build daily activity detail
      const byDay = {};
      searches.forEach(x => {
        const d = new Date(x.date).toISOString().slice(0, 10);
        if (!byDay[d]) byDay[d] = { date: d, searches: 0, calls: 0 };
        byDay[d].searches++;
      });
      calls.forEach(x => {
        const d = new Date(x.date).toISOString().slice(0, 10);
        if (!byDay[d]) byDay[d] = { date: d, searches: 0, calls: 0 };
        byDay[d].calls++;
      });
      streakDays = Object.values(byDay).sort((a, b) => b.date.localeCompare(a.date)).slice(0, 14);
      
      const unique = new Set(Object.keys(byDay));
      let s = 0;
      const today = new Date().toISOString().slice(0, 10);
      let checkDate = today;
      for (let i = 0; i < 365; i++) {
        const d = new Date(checkDate + 'T12:00:00');
        const dayOfWeek = d.getDay(); // 0=Sun, 6=Sat
        const isWeekend = dayOfWeek === 0 || dayOfWeek === 6;
        
        if (unique.has(checkDate)) {
          s++;
        } else if (isWeekend) {
          // Skip weekends — don't break the streak and don't count them
        } else if (checkDate !== today) {
          // Missed a weekday (not today) — streak broken
          break;
        }
        d.setDate(d.getDate() - 1);
        checkDate = d.toISOString().slice(0, 10);
      }
      streak = s;
    } catch { streak = 0; }
  }

  function updateCartCount() {
    try { cartCount = readCart().length; } catch { cartCount = 0; }
  }

  function computeSummerSales() {
    const startDate = new Date(2026, 4, 27); // May 27
    const endDate = new Date(2026, 8, 1);    // Sep 1
    companyLeads = JSON.parse(localStorage.getItem('summer_sales_company_leads') || '[]');

    const summerContracts = contracts.filter(c => {
      const d = parseContractDate(c.date);
      return d >= startDate && d < endDate;
    });

    const repPoints = {};
    summerContracts.forEach(c => {
      const rep = c.sales_rep || 'Unknown';
      if (!repPoints[rep]) repPoints[rep] = { points: 0, deals: 0, details: [] };

      const pd = c.product_description || '';
      // DigitalBoost can be its own contract OR a line item inside a tape contract.
      // Either way the DigitalBoost portion is worth 1 point.
      const hasDigitalBoost = c.has_digitalboost === true ||
        /digital\s*boost/i.test(pd);
      // Register tape component (new business tape sale, not a renewal).
      const hasTape = /single ad|double ad|register tape/i.test(pd);
      // Other digital-only products (FindLocal/ReviewBoost/LoyaltyBoost) or a
      // contract flagged as digital — still a 1-point product line.
      const isOtherDigital = (c.product_type === 'digital') ||
        /FindLocal|ReviewBoost|LoyaltyBoost/i.test(pd);
      const isRenewal = c.is_renewal === true;
      const isCompanyLead = companyLeads.includes(c.contract_number);
      const isPaidInFull = c.paid_in_full === true;

      // Additive scoring — each qualifying component is worth 1 point.
      let points = 0;
      const parts = [];

      // Register tape (new business) = 1 pt. Renewal tape = 0 pts.
      if (hasTape) {
        if (isRenewal) {
          parts.push('Renewal tape (0)');
        } else {
          points += 1;
          parts.push('Register Tape');
        }
      }

      // DigitalBoost line item = 1 pt (standalone or bundled with tape).
      if (hasDigitalBoost) {
        points += 1;
        parts.push('DigitalBoost');
      }

      // Other digital product as its own line (and not already counted as DB) = 1 pt.
      if (isOtherDigital && !hasDigitalBoost && !hasTape) {
        points += 1;
        parts.push(isRenewal ? 'Digital (renewal)' : 'Digital');
      }

      // Fallback: a contract we can't classify still counts as a 1-pt sale
      // (unless it's a renewal tape, handled above).
      if (points === 0 && parts.length === 0 && !isRenewal) {
        points += 1;
        parts.push('Contract');
      }

      // Paid in Full = +1 pt (only when the contract scored at least 1 pt).
      if (isPaidInFull && points > 0) {
        points += 1;
        parts.push('PIF');
      }

      let note = parts.join(' + ');

      // Company-provided lead = half of the total points for this deal.
      if (isCompanyLead && points > 0) {
        points = points / 2;
        note = note ? note + ' (company lead ½)' : 'Company lead (½)';
      }

      repPoints[rep].points += points;
      repPoints[rep].deals += 1;
      repPoints[rep].details.push({
        business: c.business_name,
        product: c.product_description || c.product_type || '',
        amount: c.total_amount || 0,
        points,
        note,
        contract_number: c.contract_number,
        isCompanyLead,
        date: c.date,
      });
    });

    summerSalesData = Object.entries(repPoints)
      .map(([rep, data]) => ({ rep, ...data, expanded: false }))
      .sort((a, b) => b.points - a.points);
  }

  function toggleCompanyLead(contractNumber) {
    let leads = JSON.parse(localStorage.getItem('summer_sales_company_leads') || '[]');
    if (leads.includes(contractNumber)) {
      leads = leads.filter(n => n !== contractNumber);
    } else {
      leads.push(contractNumber);
    }
    localStorage.setItem('summer_sales_company_leads', JSON.stringify(leads));
    computeSummerSales();
  }

  function computeDashboardStats() {
    const repName = ($user?.name || $user?.first_name || '').toLowerCase();
    const isManager = repName.includes('tyler') || $user?.role === 'manager' || $user?.role === 'admin';
    const now = new Date();

    // Robust rep-attribution matcher (email OR full name OR first+last tokens).
    // Ensures a rep's dashboard counts ALL of their existing/former/new records
    // even when the stored name has minor spelling variants.
    const _norm = (s) => String(s || '').toLowerCase().replace(/[^a-z0-9 ]/g, ' ').replace(/\s+/g, ' ').trim();
    const _myEmail = ($user?.email || '').toLowerCase().trim();
    const _myFull = _norm(repName);
    const _myContract = _norm($user?.contract_name || '');
    const _myTokens = _myFull.split(' ').filter(Boolean);
    const repMatchesRec = (recName, recEmail) => {
      if (_myEmail && recEmail && String(recEmail).toLowerCase().trim() === _myEmail) return true;
      const rn = _norm(recName);
      if (!rn) return false;
      if (rn === _myFull || (_myContract && rn === _myContract)) return true;
      const rt = rn.split(' ').filter(Boolean);
      if (_myTokens.length >= 2) {
        const first = _myTokens[0], last = _myTokens[_myTokens.length - 1];
        if (rt.includes(first) && rt.includes(last)) return true;
        if (rt.includes(last) && rt.some(t => t.length >= 3 && (first.startsWith(t) || t.startsWith(first)))) return true;
        return false;
      }
      return rt.includes(_myTokens[0]);
    };
    
    // Saved prospects this week (per-rep key so reps don't see each other's)
    try {
      const rid = $user?.id;
      const scoped = rid ? JSON.parse(localStorage.getItem(`savedProspects__${rid}`) || '[]') : [];
      const saved1 = scoped.length ? scoped : JSON.parse(localStorage.getItem('savedProspects') || '[]');
      const saved2 = JSON.parse(localStorage.getItem('saved_prospects') || '[]');
      const saved = saved1.length > saved2.length ? saved1 : saved2;
      const weekAgo = new Date(now);
      weekAgo.setDate(weekAgo.getDate() - 7);
      savedProspects = saved;
      
      // Count saved prospects this week
      const savedThisWeek = saved.filter(p => {
        const d = new Date(p.savedAt || p.saved_at || 0);
        return d >= weekAgo;
      }).length;
      
      // Count searches this week
      const searches = JSON.parse(localStorage.getItem('impro_searches') || '[]');
      const recentSearches = searches.filter(s => new Date(s.date) >= weekAgo);
      const searchesThisWeek = recentSearches.length;
      
      // Count phone clicks this week
      const phoneCalls = JSON.parse(localStorage.getItem('impro_phone_clicks') || '[]');
      const recentCalls = phoneCalls.filter(c => parseContractDate(c.date) >= weekAgo);
      const callsThisWeek = recentCalls.length;
      
      // Total activity = saved + searches + phone clicks
      prospectsThisWeek = savedThisWeek + searchesThisWeek + callsThisWeek;
      if (prospectsThisWeek === 0) prospectsThisWeek = saved.length;

      // Store breakdown for detail view
      prospectBreakdown = {
        saved: savedThisWeek,
        searches: searchesThisWeek,
        calls: callsThisWeek,
        savedNames: saved.filter(p => { try { return new Date(p.savedAt) >= weekAgo; } catch { return false; } }).map(p => ({ name: p.name, date: p.savedAt })).slice(0, 20),
        searchTerms: recentSearches.map(s => ({ category: s.category || s.subcategory || '', store: s.store || '', date: s.date })).slice(0, 20),
        callNames: recentCalls.map(c => ({ name: c.name || c.business || '', phone: c.phone || '', date: c.date })).slice(0, 20),
      };
    } catch { prospectsThisWeek = 0; }

    // Revenue this month from contracts
    const thisMonth = now.getMonth();
    const thisYear = now.getFullYear();
    const lastMonth = thisMonth === 0 ? 11 : thisMonth - 1;
    const lastMonthYear = thisMonth === 0 ? thisYear - 1 : thisYear;
    
    const myContracts = isManager
      ? contracts.filter(c => MANAGER_ZONES.includes(c.zone || ''))
      : contracts.filter(c => repMatchesRec(c.sales_rep, c.rep_email || c.sales_rep_email));
    
    thisMonthContracts = myContracts.filter(c => {
      const d = parseContractDate(c.date);
      return d.getMonth() === thisMonth && d.getFullYear() === thisYear;
    });
    const lastMonthContracts = myContracts.filter(c => {
      const d = parseContractDate(c.date);
      return d.getMonth() === lastMonth && d.getFullYear() === lastMonthYear;
    });
    
    revenueThisMonth = thisMonthContracts.reduce((sum, c) => sum + (c.total_amount || 0), 0);
    console.log('[Dashboard] isManager:', isManager, 'repName:', repName, 'contracts:', contracts.length, 'myContracts:', myContracts.length, 'thisMonth:', thisMonth, 'thisMonthContracts:', thisMonthContracts.length, 'revenue:', revenueThisMonth);
    
    // This week's contracts (Mon-Sun)
    const today = new Date();
    const dayOfWeek = today.getDay();
    const mondayOffset = dayOfWeek === 0 ? 6 : dayOfWeek - 1;
    const weekStart = new Date(today);
    weekStart.setDate(today.getDate() - mondayOffset);
    weekStart.setHours(0, 0, 0, 0);
    
    thisWeekContracts = myContracts.filter(c => {
      const d = parseContractDate(c.date);
      return d >= weekStart;
    });
    thisWeekRevenue = thisWeekContracts.reduce((sum, c) => sum + (c.total_amount || 0), 0);
    
    // Weekly breakdown for the current month
    const firstOfMonth = new Date(thisYear, thisMonth, 1);
    const weeks = [];
    let wStart = new Date(firstOfMonth);
    // Align to Monday
    const dow = wStart.getDay();
    if (dow !== 1) wStart.setDate(wStart.getDate() - (dow === 0 ? 6 : dow - 1));
    
    while (wStart.getMonth() <= thisMonth || (wStart.getMonth() === 0 && thisMonth === 11)) {
      const wEnd = new Date(wStart);
      wEnd.setDate(wEnd.getDate() + 6);
      wEnd.setHours(23, 59, 59, 999);
      
      const weekContracts = thisMonthContracts.filter(c => {
        const d = parseContractDate(c.date);
        return d >= wStart && d <= wEnd;
      });
      
      const startLabel = wStart.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });
      const endLabel = wEnd.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });
      const isCurrentWeek = today >= wStart && today <= wEnd;
      
      weeks.push({
        weekLabel: `${startLabel} – ${endLabel}`,
        contracts: weekContracts,
        revenue: weekContracts.reduce((s, c) => s + (c.total_amount || 0), 0),
        count: weekContracts.length,
        isCurrent: isCurrentWeek
      });
      
      wStart = new Date(wEnd);
      wStart.setDate(wStart.getDate() + 1);
      wStart.setHours(0, 0, 0, 0);
      if (wStart.getMonth() > thisMonth && wStart.getFullYear() >= thisYear) break;
      if (weeks.length > 6) break;
    }
    weeklyBreakdown = weeks;
    const lastMonthRevenue = lastMonthContracts.reduce((sum, c) => sum + (c.total_amount || 0), 0);
    growthPercent = lastMonthRevenue > 0 ? Math.round(((revenueThisMonth - lastMonthRevenue) / lastMonthRevenue) * 100) : 0;

    // Stores in territory (based on user's state)
    const userLocation = $user?.base_location || '';
    const userState = userLocation.split(',').pop()?.trim().toUpperCase() || '';
    if (isManager) {
      storesInTerritory = allStores.filter(s => MANAGER_ZONES.includes(s.ZoneName || '')).length;
    } else if (userState) {
      storesInTerritory = allStores.filter(s => s.State === userState).length;
    } else {
      storesInTerritory = allStores.length;
    }

    // Set monthly revenue (team total if manager, individual if rep)
    repMonthlyRevenue = revenueThisMonth;

    // Leaderboard — rank by this month's revenue.
    // Also build a full per-rep scoreboard with EVERY deal for that rep so a
    // name can be clicked to expand all their deals (newest first).
    const repAgg = {};   // rep -> { monthRevenue, monthCount, allDeals:[], allRevenue, allCount }
    const inScope = (c) => !(isManager && !MANAGER_ZONES.includes(c.zone || ''));
    contracts.filter(inScope).forEach(c => {
      const rep = c.sales_rep || 'Unknown';
      const d = parseContractDate(c.date);
      const amt = c.total_amount || 0;
      if (!repAgg[rep]) repAgg[rep] = { rep, monthRevenue: 0, monthCount: 0, allDeals: [], allRevenue: 0, allCount: 0 };
      const r = repAgg[rep];
      r.allDeals.push(c);
      r.allRevenue += amt;
      r.allCount += 1;
      if (d.getMonth() === thisMonth && d.getFullYear() === thisYear) {
        r.monthRevenue += amt;
        r.monthCount += 1;
      }
    });
    // Sort each rep's deals newest-first (most recent at top, oldest at bottom)
    Object.values(repAgg).forEach(r => {
      r.allDeals.sort((a, b) => parseContractDate(b.date) - parseContractDate(a.date));
    });
    // This-month ranking (revenue desc) — only reps with month activity, for the badge
    const ranked = Object.entries(repAgg)
      .map(([rep, r]) => [rep, r.monthRevenue])
      .filter(([, rev]) => rev > 0)
      .sort((a, b) => b[1] - a[1]);
    leaderboardTotal = ranked.length;
    const myRank = ranked.findIndex(([rep]) => repMatchesRec(rep, null));
    leaderboardPosition = myRank >= 0 ? myRank + 1 : 0;
    // Full scoreboard: rank by this-month revenue, then by all-time revenue so
    // reps with no deals this month still appear (sorted sensibly below actives).
    repLeaderboard = Object.values(repAgg).sort((a, b) =>
      (b.monthRevenue - a.monthRevenue) || (b.allRevenue - a.allRevenue)
    );

    // Pending renewals count + add renewal value to revenue
    fetch(import.meta.env.BASE_URL + 'data/pending_renewals.json?t=' + Date.now())
      .then(r => r.json())
      .then(renewals => {
        if (isManager) {
          pendingRenewalsData = renewals.filter(r => MANAGER_ZONES.includes(r.zone || ''));
          pendingRenewalsCount = pendingRenewalsData.length;
        } else {
          pendingRenewalsData = renewals.filter(r => repMatchesRec(r.rep, r.email));
          pendingRenewalsCount = pendingRenewalsData.length;
        }

      })
      .catch(() => { pendingRenewalsCount = 0; pendingRenewalsData = []; });

    // Upcoming appointments — try live Google Calendar API first, fall back to static
    const calUrl = CALENDAR_API_URL
      ? CALENDAR_API_URL + (CALENDAR_API_URL.includes('?') ? '&' : '?') + 't=' + Date.now()
      : import.meta.env.BASE_URL + 'data/appointments.json?t=' + Date.now();
    
    fetch(calUrl)
      .then(r => r.json())
      .then(appts => {
        // If live API returned an error, fall back to static
        if (appts.error) throw new Error(appts.error);
        const repEmail = ($user?.email || '').toLowerCase();
        const rn = (repName || '').toLowerCase();
        const rc = ($user?.contract_name || $user?.name || '').trim().toLowerCase();

        // ONLY Tyler + Rick Leibowitz see the whole team calendar (explicit
        // allowlist by full name, so "Rick Diamond" the rep is NOT included).
        const FULL = ['tyler van sant', 'tyler vansant', 'rick leibowitz'];
        const isAdmin = FULL.includes(rn) || FULL.includes(rc);

        // Reps see ONLY their own events (by rep tag; fallback to name-in-email
        // only when the event has no rep tag).
        const myAppts = isAdmin ? appts : appts.filter(a => {
          const evRep = (a.rep || '').trim().toLowerCase();
          if (evRep) return evRep === rc || evRep === rn;
          const first = rn.split(' ')[0] || '';
          if (!first) return false;
          if ((a.creator || '').toLowerCase().includes(first)) return true;
          return (a.attendees || []).some(att => {
            const attEmail = (att.email || '').toLowerCase();
            return attEmail.includes(first) || (repEmail && attEmail === repEmail);
          });
        });
        
        // Filter to future events, sort by date, deduplicate
        const upcoming = myAppts.filter(a => new Date(a.start) >= now)
          .sort((a, b) => new Date(a.start) - new Date(b.start))
          .map(a => ({
            event_id: a.event_id,
            title: a.title,
            date: a.start,
            end: a.end,
            location: a.location,
            description: a.description || '',
            attendees: a.attendees || [],
            type: a.is_prospect_visit ? 'prospect' : 'calendar',
            store: a.store,
            phone: a.phone,
          }));
        const initSeen = new Set();
        upcomingAppointments = upcoming.filter(a => {
          const k = (a.title || '') + '|' + (a.date || '');
          if (initSeen.has(k)) return false;
          initSeen.add(k);
          return true;
        });
      })
      .catch(() => {
        // Fall back to static file if live API fails — STILL enforce per-rep
        // visibility here (never dump the whole team's calendar to a rep).
        fetch(import.meta.env.BASE_URL + 'data/appointments.json?t=' + Date.now())
          .then(r => r.json())
          .then(appts => {
            const rn = (repName || '').toLowerCase();
            const rc = ($user?.contract_name || $user?.name || '').trim().toLowerCase();
            const FULL = ['tyler van sant', 'tyler vansant', 'rick leibowitz'];
            const isAdmin = FULL.includes(rn) || FULL.includes(rc);
            const repEmail = ($user?.email || '').toLowerCase();
            const visible = isAdmin ? appts : (Array.isArray(appts) ? appts : []).filter(a => {
              const evRep = (a.rep || '').trim().toLowerCase();
              if (evRep) return evRep === rc || evRep === rn;
              const first = rn.split(' ')[0] || '';
              if (!first) return false;
              if ((a.creator || '').toLowerCase().includes(first)) return true;
              return (a.attendees || []).some(att => {
                const attEmail = (att.email || '').toLowerCase();
                return attEmail.includes(first) || (repEmail && attEmail === repEmail);
              });
            });
            const upcoming = visible.filter(a => new Date(a.start) >= now)
              .sort((a, b) => new Date(a.start) - new Date(b.start))
              .map(a => ({ title: a.title, date: a.start, end: a.end, location: a.location, attendees: a.attendees || [], type: a.is_prospect_visit ? 'prospect' : 'calendar' }));
            upcomingAppointments = upcoming.slice(0, 12);
          })
          .catch(() => { upcomingAppointments = []; });
      });

    getNextCycle();
    loadDailyGoal();
    computeOutreach();
    calcStreak();
    loadRepSync();
    initFirebase();
    computeSummerSales();
  }

  onMount(async () => {
    theme.subscribe(t => {
      currentTheme = t;
      // Also reflect the theme on the document root so html/body (which sit
      // behind the safe-area/status-bar strip above the header) pick up the
      // themed background instead of defaulting to white. Fixes the white bar
      // at the top in dark mode.
      if (typeof document !== 'undefined') {
        document.documentElement.setAttribute('data-theme', t);
        document.body && document.body.setAttribute('data-theme', t);
      }
    });
    applyFontScale(); // ensure saved text-size pref is applied app-wide on load
    applyAppearance(); // apply saved Appearance theme (theme/mode/font) — sets data-theme

    // Hardware/gesture BACK: intercept the Samsung & Android swipe-back (and
    // browser Back) so it steps back one in-app level instead of closing the
    // PWA. Seed a sentinel + listen for popstate and child depth reports.
    if (typeof window !== 'undefined') {
      window.addEventListener('popstate', _handlePopState);
      document.addEventListener('nav-depth-change', _handleChildNavDepth);
      _ensureBackSentinel();
    }

    // "How to use imPRO" walkthrough: show once on first login, and allow it to
    // be replayed on demand from Tools. We only auto-open when a user is
    // actually logged in (Main only mounts post-login) and hasn't seen it yet.
    if (typeof window !== 'undefined') {
      window.addEventListener('replay-walkthrough', openWalkthrough);
      try {
        if (!localStorage.getItem('impro_seen_walkthrough')) {
          // Let the first paint settle so it lands on top of the dashboard.
          setTimeout(() => { showWalkthrough = true; }, 600);
        }
      } catch (_) {}
    }
    // When the Appearance panel changes the text size, re-read + re-apply the
    // content zoom so the header slider and the panel stay perfectly in sync.
    window.addEventListener('appearance-changed', (ev) => {
      const ts = ev?.detail?.textScale;
      if (typeof ts === 'number' && !isNaN(ts)) {
        fontScale = ts;
        applyFontScale();
      }
    });
    // Sync the light/dark store to whatever the Appearance engine resolved so
    // the header icon + any theme-store readers match the active theme.
    { const eff = resolveMode(getAppearance().mode); currentTheme = eff; theme.set(eff); }
    installGlobalAddToHome(); // long-press any pinnable button → “Add to Home Screen”
    loadDashOrder(); // restore saved dashboard card order
    updateCartCount();
    // Battery fix: the cart badge is already updated INSTANTLY by the
    // 'cart-updated' and 'storage' events below, so we don't need a fast
    // forever-poll. Keep only a slow safety re-sync, and pause it entirely
    // while the tab is hidden/backgrounded (where polling just drains battery).
    let interval = null;
    const CART_POLL_MS = 30000; // was 2000 — 15x fewer wakeups
    const startCartPoll = () => {
      if (interval == null && document.visibilityState === 'visible') {
        interval = setInterval(updateCartCount, CART_POLL_MS);
      }
    };
    const stopCartPoll = () => {
      if (interval != null) { clearInterval(interval); interval = null; }
    };
    const onVisCart = () => {
      if (document.visibilityState === 'visible') { updateCartCount(); startCartPoll(); }
      else { stopCartPoll(); }
    };
    document.addEventListener('visibilitychange', onVisCart);
    startCartPoll();
    // Instant badge update when any component changes the cart.
    window.addEventListener('cart-updated', updateCartCount);
    window.addEventListener('storage', updateCartCount);
    // Cross-device: pull this rep's cloud cart on load so a cart started on
    // another device (phone -> iPad) shows up here.
    syncCartFromCloud().then(() => updateCartCount());

    try {
      const [contractsRes, storesRes] = await Promise.all([
        fetch(import.meta.env.BASE_URL + 'data/contracts.json?t=' + Date.now()),
        fetch(import.meta.env.BASE_URL + 'data/stores.json?t=' + Date.now())
      ]);
      const contractsData = await contractsRes.json();
      contracts = contractsData.contracts || [];
      console.log('[Dashboard] Loaded contracts:', contracts.length);
      allStores = await storesRes.json().catch(() => []);
      console.log('[Dashboard] Loaded stores:', allStores.length);
      // Load call-in leads count for the homepage card
      try {
        const clRes = await fetch(import.meta.env.BASE_URL + 'data/hot_leads.json?t=' + Date.now());
        const allLeads = await clRes.json();
        let callIns = (allLeads || []).filter(l => l.category === 'Call-In Lead');
        // Reps only count call-in leads that Tyler/Rick assigned to them.
        const rn = ($user?.name || '').toLowerCase();
        const isPriv = rn.includes('tyler') || rn.includes('rick') || $user?.role === 'manager';
        if (!isPriv) {
          let assigns = {};
          try { assigns = await getAllCallInAssignments(); } catch { assigns = {}; }
          const myId = String($user?.id || $user?.rep_id || '');
          callIns = callIns.filter(l => {
            const a = assigns[callInLeadKey(l)];
            return a && a.repId && (String(a.repId) === myId || (a.repName || '').toLowerCase() === rn);
          });
        }
        callInLeadsCount = callIns.length;
        recentCallInLeads = [...callIns]
          .sort((a, b) => (b.generated_at || '').localeCompare(a.generated_at || ''))
          .slice(0, 3);
      } catch (clErr) {
        console.warn('[Dashboard] call-in leads load failed:', clErr);
      }
      try {
        computeDashboardStats();
        computeOutreach();
      } catch (statsErr) {
        console.error('[Dashboard] computeDashboardStats ERROR:', statsErr);
      }
    } catch (err) {
      console.error('Failed to load dashboard data:', err);
    }

    // URL parameter actions (for Siri Shortcuts / deep links)
    const params = new URLSearchParams(window.location.search);
    if (DRIVE_MODE_ENABLED && params.get('mode') === 'driving') {
      showDrivingMode = true;
      // Clean URL
      window.history.replaceState({}, '', window.location.pathname);
    }
    if (params.get('action') === 'logcall') {
      incrementCalls();
      window.history.replaceState({}, '', window.location.pathname);
    }

    // Home-screen (Android/iOS) manifest shortcut deep-links.
    // ?action=<quick-action> runs the action; ?tab=<name> just lands on a tab.
    const scAction = params.get('action');
    const scTab = params.get('tab');
    if (scAction === 'prospects') {
      // Find Prospects tile menu removed -> land on Store Network.
      storesView = 'rates';
      currentTab = 'stores';
      window.history.replaceState({}, '', window.location.pathname);
    } else if (scAction === 'callin') {
      // New Call-In Lead: open prospects then trigger the call-in leads panel.
      storesView = 'prospects';
      currentTab = 'stores';
      setTimeout(() => document.dispatchEvent(new CustomEvent('show-callin-leads')), 300);
      window.history.replaceState({}, '', window.location.pathname);
    } else if (scAction === 'book-appt') {
      try { bookAppointment(); } catch (e) {}
      window.history.replaceState({}, '', window.location.pathname);
    } else if (scAction === 'cart') {
      currentTab = 'cart';
      window.history.replaceState({}, '', window.location.pathname);
    } else if (scTab) {
      const allowed = ['dashboard', 'stores', 'present', 'clients', 'tools', 'cart', 'products'];
      if (allowed.includes(scTab)) currentTab = scTab;
      window.history.replaceState({}, '', window.location.pathname);
    }

    // Listen for map action events (Prospect/Rates from StoreMap popups)
    function handleMapAction(e) {
      const { action, store } = e.detail || {};
      if (action === 'prospect') {
        storesView = 'prospects';
        currentTab = 'stores';
        // Tell ProspectSearch to select this store and jump to categories
        if (store) {
          setTimeout(() => {
            document.dispatchEvent(new CustomEvent('select-store-from-map', { detail: store }));
          }, 300);
        }
      } else if (action === 'rates') {
        storesView = 'rates';
        currentTab = 'stores';
      }
    }
    document.addEventListener('map-action', handleMapAction);

    // "Last Activity" feed item tapped -> reopen what the rep was doing.
    function handleOpenActivity(e) {
      const a = e.detail || {};
      const biz = (a.store || a.business || '').trim();
      switch (a.action) {
        case 'call':
          if (a.phone) window.open('tel:' + a.phone.replace(/[^0-9+]/g, ''));
          break;
        case 'text':
          if (a.phone) window.open('sms:' + a.phone.replace(/[^0-9+]/g, ''));
          break;
        case 'email':
          if (a.email) window.open('mailto:' + a.email);
          break;
        case 'quote':
          currentTab = 'cart';
          break;
        case 'renewal_view':
          currentTab = 'clients';
          break;
        case 'store_view': {
          currentTab = 'stores';
          if (a.openTarget === 'store-search') {
            storesView = 'rates';
            if (biz) setTimeout(() => document.dispatchEvent(new CustomEvent('universal-store-search', { detail: { term: biz, storeName: biz } })), 300);
          } else {
            storesView = 'prospects';
            if (biz) setTimeout(() => document.dispatchEvent(new CustomEvent('select-store-from-map', { detail: biz })), 300);
          }
          break;
        }
        case 'search': {
          // Rerun a prospect search under the store it was run against.
          const store = a.storeName || a.store || '';
          currentTab = 'stores';
          storesView = 'prospects';
          if (store) setTimeout(() => document.dispatchEvent(new CustomEvent('select-store-from-map', { detail: store })), 300);
          break;
        }
        case 'prospect_view':
          // Prospect tile menu removed -> Store Network.
          currentTab = 'stores';
          storesView = 'rates';
          break;
        default:
          break;
      }
    }
    document.addEventListener('open-activity', handleOpenActivity);

    // Relocated prospecting shortcuts on the Store Network page ask to enter the
    // prospecting flow (Saved / Import Contacts / Call-In). Flip the Prospect
    // tab into its prospects sub-view; ProspectSearch handles the exact view.
    function handleOpenProspectView() {
      currentTab = 'stores';
      storesView = 'prospects';
    }
    document.addEventListener('open-prospect-view', handleOpenProspectView);

    // The old ProspectSearch 'main' tile menu was removed. When any prospect
    // sub-view backs out / resets to its (now empty) main view, it fires this
    // event; we send the user back to the Store Network page instead of showing
    // the removed menu.
    function handleReturnToStoreNetwork() {
      if (currentTab === 'stores' && storesView === 'prospects') storesView = 'rates';
    }
    document.addEventListener('return-to-store-network', handleReturnToStoreNetwork);

    return () => {
      stopCartPoll();
      document.removeEventListener('open-prospect-view', handleOpenProspectView);
      document.removeEventListener('return-to-store-network', handleReturnToStoreNetwork);
      document.removeEventListener('visibilitychange', onVisCart);
      document.removeEventListener('map-action', handleMapAction);
      document.removeEventListener('open-activity', handleOpenActivity);
    };
  });

  // Reactive filtered contracts — triggers re-render when analyticsZone changes
  // Analytics always shows ALL zones so manager can see every rep's numbers
  $: filteredContracts = analyticsZone === 'all' ? contracts : contracts.filter(c => (c.zone || '') === analyticsZone);
  $: yearlyStats = calcYearlyStats(filteredContracts);
  $: monthlyStats = calcMonthlyStats(filteredContracts);
  $: repStats = calcRepStats(filteredContracts);

  function getFilteredContracts() {
    return filteredContracts;
  }

  function getAvailableZones() {
    const zones = new Set();
    contracts.forEach(c => { if (c.zone) zones.add(c.zone); });
    return Array.from(zones).sort();
  }

  function calcYearlyStats(filtered) {
    const byYear = {};
    filtered.forEach(c => {
      const date = c.date || '';
      if (!date) return;
      try {
        const year = date.includes('/') ? new Date(date).getFullYear() : parseInt(date.substring(0, 4));
        if (!byYear[year]) byYear[year] = { year, total: 0, count: 0 };
        byYear[year].total += c.total_amount || 0;
        byYear[year].count += 1;
      } catch {}
    });
    const sorted = Object.values(byYear).sort((a, b) => b.year - a.year);
    sorted.forEach((stat, i) => {
      const prior = sorted[i + 1];
      stat.change = prior ? ((stat.total - prior.total) / prior.total) * 100 : null;
    });
    return sorted;
  }

  function calcMonthlyStats(filtered) {
    const byMonth = {};
    filtered.forEach(c => {
      const date = c.date || '';
      if (!date) return;
      try {
        const d = date.includes('/') ? new Date(date) : new Date(date.substring(0, 10));
        const key = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`;
        if (!byMonth[key]) byMonth[key] = { key, total: 0, count: 0 };
        byMonth[key].total += c.total_amount || 0;
        byMonth[key].count += 1;
      } catch {}
    });
    return Object.values(byMonth).sort((a, b) => b.key.localeCompare(a.key)).map(m => ({
      ...m,
      label: new Date(m.key + '-01').toLocaleDateString('en-US', { year: 'numeric', month: 'short' })
    }));
  }

  function calcRepStats(filtered) {
    const byRep = {};
    filtered.forEach(c => {
      const rep = c.sales_rep || 'Unknown';
      const date = c.date || '';
      let year = 0;
      try {
        year = date.includes('/') ? new Date(date).getFullYear() : parseInt(date.substring(0, 4));
      } catch {}
      if (!byRep[rep]) byRep[rep] = { rep, y2025: 0, y2026: 0, total: 0, count: 0 };
      const amt = c.total_amount || 0;
      byRep[rep].total += amt;
      byRep[rep].count += 1;
      if (year === 2025) byRep[rep].y2025 += amt;
      if (year === 2026) byRep[rep].y2026 += amt;
    });
    return Object.values(byRep).sort((a, b) => b.total - a.total);
  }

  function toggleTheme() {
    // Flip day/night through the Appearance engine so themes stay coordinated.
    // Sets an explicit mode (overrides Auto) and re-applies the active theme.
    const eff = resolveMode(getAppearance().mode);
    const newTheme = eff === 'light' ? 'dark' : 'light';
    setMode(newTheme);
    theme.set(newTheme);
    currentTheme = newTheme;
  }

  // Continuous, user-controlled text scale via a slider (1.00–2.10). Migrates
  // anyone on the old S/M/L/XL index to a sensible starting scale. Applied
  // app-wide through document root zoom so EVERYTHING scales (incl. overlays).
  const FONT_MIN = 1.0, FONT_MAX = 2.1, FONT_STEP = 0.05;
  function initialFontScale() {
    const saved = parseFloat(localStorage.getItem('impro_font_scale') || '');
    if (!isNaN(saved) && saved >= FONT_MIN && saved <= FONT_MAX) return saved;
    // Migrate old index-based pref if present.
    const legacy = { '0': 1.0, '1': 1.15, '2': 1.3, '3': 1.45, '4': 1.6 };
    const li = localStorage.getItem('impro_font_idx');
    if (li != null && legacy[li] != null) return legacy[li];
    return 1.15; // default: a touch bigger than baseline
  }
  let fontScale = initialFontScale();
  let showFontSlider = false;

  function applyFontScale() {
    if (typeof document !== 'undefined') {
      try {
        // IMPORTANT: only scale the CONTENT area (cards/body text), NOT the
        // header or bottom tab bar — those must stay fixed in size/position
        // regardless of the text-size setting. Keep the document root at 1.
        document.documentElement.style.zoom = '';
        const content = document.querySelector('.content');
        if (content) content.style.zoom = String(fontScale);
      } catch (e) { /* noop */ }
    }
  }

  function onFontSliderInput(e) {
    fontScale = parseFloat(e.target.value);
    localStorage.setItem('impro_font_scale', String(fontScale));
    // Keep the Appearance panel's text-scale in sync too.
    try { localStorage.setItem('appearance_text_scale', String(fontScale)); } catch {}
    applyFontScale();
  }
  function resetFontScale() {
    fontScale = 1.15;
    localStorage.setItem('impro_font_scale', String(fontScale));
    applyFontScale();
  }
  $: fontPct = Math.round(fontScale * 100);

  if (typeof document !== 'undefined') {
    applyFontScale();
  }

  function handleLogout() {
    if (confirm('Sign out?')) {
      localStorage.removeItem('user');
      localStorage.removeItem('roogleCredentials');
      window.location.reload();
    }
  }

  function forgetRoogleCredentials() {
    if (confirm('Forget saved Roogle credentials?')) {
      localStorage.removeItem('roogleCredentials');
      alert('✅ Credentials cleared. You\'ll need to enter them again next time.');
    }
  }
</script>

<div class="main" data-theme={currentTheme}
  on:touchstart|passive={(e) => {
    const x = e.touches[0].clientX;
    if (x < 30) { _appEdgeSwipe = true; _appEdgeStartX = x; _appEdgeDX = 0; }
  }}
  on:touchmove|passive={(e) => {
    if (!_appEdgeSwipe) return;
    _appEdgeDX = e.touches[0].clientX - _appEdgeStartX;
  }}
  on:touchend={() => {
    if (_appEdgeSwipe && _appEdgeDX > 80) {
      document.dispatchEvent(new CustomEvent('edge-swipe-back'));
    }
    _appEdgeSwipe = false; _appEdgeDX = 0;
  }}>
  <!-- "How to use imPRO" welcome walkthrough overlay -->
  <Walkthrough open={showWalkthrough} on:close={closeWalkthrough} on:highlight={onWalkthroughHighlight} />

  <!-- Header -->
  <header class="header">
    <div class="header-top">
      <div class="header-logo-wrapper">
        <div class="logo-backdrop">
          <img src="{import.meta.env.BASE_URL}logo.png?v=2" alt="IndoorMedia" class="header-logo-img" />
        </div>
        <div class="header-text">
          <h1 class="portal-title">imPro</h1>
          <p class="portal-subtitle">Hi, {($user?.name || $user?.first_name || '').split(' ')[0]}</p>
        </div>
      </div>

      <div class="header-actions">
        <button class="header-icon-btn" on:click={() => currentTab = 'cart'} title="Cart">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/><path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"/></svg>
          {#if cartCount > 0}
            <span class="cart-badge">{cartCount}</span>
          {/if}
        </button>
        <button class="header-icon-btn" on:click={toggleTheme} title="Toggle theme">
          {#if currentTheme === 'light'}
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>
          {:else}
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="5"/><line x1="12" y1="1" x2="12" y2="3"/><line x1="12" y1="21" x2="12" y2="23"/><line x1="4.22" y1="4.22" x2="5.64" y2="5.64"/><line x1="18.36" y1="18.36" x2="19.78" y2="19.78"/><line x1="1" y1="12" x2="3" y2="12"/><line x1="21" y1="12" x2="23" y2="12"/><line x1="4.22" y1="19.78" x2="5.64" y2="18.36"/><line x1="18.36" y1="5.64" x2="19.78" y2="4.22"/></svg>
          {/if}
        </button>
        <div class="font-size-wrap">
          <button class="header-icon-btn font-size-btn" on:click={() => showFontSlider = !showFontSlider} title="Text size">
            <span class="font-size-label">A</span>
          </button>
          {#if showFontSlider}
            <div class="font-slider-pop" on:click|stopPropagation>
              <div class="font-slider-head">
                <span>Text size</span>
                <span class="font-slider-pct">{fontPct}%</span>
              </div>
              <div class="font-slider-row">
                <span class="font-slider-a small">A</span>
                <input
                  class="font-slider"
                  type="range"
                  min={FONT_MIN}
                  max={FONT_MAX}
                  step={FONT_STEP}
                  value={fontScale}
                  on:input={onFontSliderInput}
                />
                <span class="font-slider-a big">A</span>
              </div>
              <div class="font-slider-actions">
                <button class="font-slider-reset" on:click={resetFontScale}>Reset</button>
                <button class="font-slider-done" on:click={() => showFontSlider = false}>Done</button>
              </div>
            </div>
          {/if}
        </div>
        <button class="header-icon-btn header-logout-icon" on:click={handleLogout} title="Log out" aria-label="Log out">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>
        </button>
      </div>
    </div>
  </header>

  {#if showFontSlider}
    <div class="font-slider-backdrop" on:click={() => showFontSlider = false}></div>
  {/if}

  <!-- Tab Bar (fixed bottom) -->
  <nav class="tab-bar" class:wt-lift={showWalkthrough && walkthroughTab}>
    <button class="tab-bar-item" class:active={currentTab === 'stores'} class:wt-glow={walkthroughTab === 'stores'} on:click={() => handleTabClick('stores')}>
      <div class="tab-bar-indicator"></div>
      <svg class="tab-bar-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="7"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
      <span class="tab-bar-label">Prospect</span>
    </button>
    <button class="tab-bar-item" class:active={currentTab === 'present'} class:wt-glow={walkthroughTab === 'present'} on:click={() => handleTabClick('present')}>
      <div class="tab-bar-indicator"></div>
      <svg class="tab-bar-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="3" width="20" height="14" rx="2" ry="2"/><line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/></svg>
      <span class="tab-bar-label">Products</span>
    </button>
    <button class="tab-bar-item tab-home" class:active={currentTab === 'dashboard'} class:wt-glow={walkthroughTab === 'dashboard'} on:click={() => handleTabClick('dashboard')}>
      <div class="tab-bar-indicator"></div>
      <svg class="tab-bar-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>
      <span class="tab-bar-label">Home</span>
    </button>
    <button class="tab-bar-item" class:active={currentTab === 'clients'} class:wt-glow={walkthroughTab === 'clients'} on:click={() => handleTabClick('clients')}>
      <div class="tab-bar-indicator"></div>
      <svg class="tab-bar-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
      <span class="tab-bar-label">Clients</span>
    </button>
    <button class="tab-bar-item" class:active={currentTab === 'tools'} class:wt-glow={walkthroughTab === 'tools'} on:click={() => handleTabClick('tools')}>
      <div class="tab-bar-indicator"></div>
      <svg class="tab-bar-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/></svg>
      <span class="tab-bar-label">Tools</span>
    </button>
  </nav>

  <!-- Content -->
  <div class="content">
    <div style:display={currentTab === 'dashboard' ? 'block' : 'none'}>
      <div class="dashboard">
        <!-- 1. MOTIVATIONAL QUOTE — start the day right -->
        {#if true}
          {@const quote = getTodaysQuote()}
          <!-- svelte-ignore a11y-no-static-element-interactions -->
          <div class="quote-card"
            on:touchstart|preventDefault={(e) => {
              pressStart = Date.now();
              copyTimer = setTimeout(() => {
                copyQuoteText(`"${quote.text}" — ${quote.author}`);
              }, 500);
            }}
            on:touchend={() => { clearTimeout(copyTimer); }}
            on:touchmove={() => { clearTimeout(copyTimer); }}
            on:mousedown={() => {
              pressStart = Date.now();
              copyTimer = setTimeout(() => {
                copyQuoteText(`"${quote.text}" — ${quote.author}`);
              }, 500);
            }}
            on:mouseup={() => { clearTimeout(copyTimer); }}
            on:mouseleave={() => { clearTimeout(copyTimer); }}
            on:contextmenu|preventDefault
          >
            {#if quoteCopied}
              <p class="quote-copied-toast"><Icon name="check-circle" size={14} color="#2e7d32" /> Copied to clipboard!</p>
            {:else}
              <p class="quote-text">"{quote.text}"</p>
              <p class="quote-author">— {quote.author}</p>
              <p class="quote-hint">Hold to copy</p>
            {/if}
          </div>
        {/if}

        <!-- 2. GREETING + QUICK ACTIONS — the "cockpit" -->
        <div class="hero-greeting">
          <h2 class="greeting-text">{new Date().getHours() < 12 ? 'Good morning' : new Date().getHours() < 17 ? 'Good afternoon' : 'Good evening'}, {($user?.name || $user?.first_name || '').split(' ')[0]}!</h2>
          {#if nextInstallCycle}
            <p class="cycle-pill"><Icon name="package" size={14} /> {currentSellingCycle} Selling · {secondInstallCycle} installs {secondInstallDate} ({secondInstallDays}d)</p>
            {#if stillSellingCycle}
              <p class="cycle-pill closing-pill"><Icon name="clock" size={14} /> Still selling {stillSellingCycle} until {stillSellingUntil}{#if stillSellingDays >= 0} ({stillSellingDays}d left){/if}</p>
            {/if}
          {/if}
        </div>

        <!-- Edit Home: toggle drag/reorder of ALL Home blocks -->
        <div class="edit-home-bar">
          <button class="edit-home-btn" class:active={editHome} on:click={() => editHome = !editHome}>
            {#if editHome}<Icon name="check" size={15} /> Done{:else}<Icon name="settings" size={15} /> Edit Home{/if}
          </button>
          {#if editHome}<span class="edit-home-hint">Drag or ↑↓ to rearrange · ✕ to remove</span>{/if}
        </div>
        {#if editHome && dashHidden.length}
          <div class="dash-hidden-bar">
            <span class="dash-hidden-label">Hidden:</span>
            {#each dashHidden as hid (hid)}
              <button class="dash-hidden-chip" on:click={() => restoreDashCard(hid)}>
                {DASH_CARD_LABELS[hid] || hid} <span class="dash-hidden-plus">+ Add back</span>
              </button>
            {/each}
          </div>
        {/if}

        <!-- Universal search: one bar to find stores, businesses, contacts, clients, testimonials -->
        <div class="dash-sec" class:editing={editHome} class:dash-hidden-card={isDashHidden('search')} style="order: {(dashOrderMap.search ?? 0) + 1}"
          draggable={editHome}
          on:dragstart={() => onDashDragStart('search')}
          on:dragover|preventDefault={() => {}}
          on:drop={() => onDashDrop('search')}>
          {#if editHome}<div class="dash-move"><button on:click|stopPropagation={() => moveDashCard('search', -1)} aria-label="Move up">↑</button><button on:click|stopPropagation={() => moveDashCard('search', 1)} aria-label="Move down">↓</button><button class="dash-del" on:click|stopPropagation={() => hideDashCard('search')} aria-label="Remove card">✕</button></div>{/if}
          <UniversalSearch {allStores} {savedProspects} on:navigate={handleUniversalNavigate} />
        </div>

        <div class="dash-sec" class:editing={editHome} class:dash-hidden-card={isDashHidden('quickactions')} style="order: {(dashOrderMap.quickactions ?? 1) + 1}"
          draggable={editHome}
          on:dragstart={() => onDashDragStart('quickactions')}
          on:dragover|preventDefault={() => {}}
          on:drop={() => onDashDrop('quickactions')}>
          {#if editHome}<div class="dash-move"><button on:click|stopPropagation={() => moveDashCard('quickactions', -1)} aria-label="Move up">↑</button><button on:click|stopPropagation={() => moveDashCard('quickactions', 1)} aria-label="Move down">↓</button><button class="dash-del" on:click|stopPropagation={() => hideDashCard('quickactions')} aria-label="Remove card">✕</button></div>{/if}
        <div class="quick-actions-top">
          <button class="qa-btn qa-primary" on:click={() => { storesView = 'rates'; currentTab = 'stores'; }}
            use:addToHome={{ label: 'Find Prospects', icon: '🎯', tab: 'stores', action: 'prospects' }}>
            <span class="qa-icon"><Icon name="target" size={26} /></span>
            <span class="qa-label">Find Prospects</span>
          </button>
          <button class="qa-btn" on:click={() => currentTab = 'stores'}
            use:addToHome={{ label: 'Stores', icon: '🏪', tab: 'stores' }}>
            <span class="qa-icon"><Icon name="home" size={26} /></span>
            <span class="qa-label">Stores</span>
          </button>
          <button class="qa-btn" on:click={() => bookAppointment()}
            use:addToHome={{ label: 'Book Appt', icon: '📅', tab: 'dashboard', action: 'book-appt' }}>
            <span class="qa-icon"><Icon name="calendar" size={26} /></span>
            <span class="qa-label">Book Appt</span>
          </button>
          {#if DRIVE_MODE_ENABLED}
          <button class="qa-btn qa-driving" on:click={() => showDrivingMode = true}
            use:addToHome={{ label: 'Drive Mode', icon: '🚗', tab: 'dashboard', action: 'driving' }}>
            <span class="qa-icon"><Icon name="compass" size={26} /></span>
            <span class="qa-label">Drive Mode</span>
          </button>
          {/if}
        </div>
        </div><!-- /dash-sec quickactions -->

        <!-- OUTREACH THERMOMETER — 40 combined touches/day goal (movable) -->
        <div class="dash-sec" class:editing={editHome} class:dash-hidden-card={isDashHidden('outreach')} style="order: {(dashOrderMap.outreach ?? 2) + 1}"
          draggable={editHome}
          on:dragstart={() => onDashDragStart('outreach')}
          on:dragover|preventDefault={() => {}}
          on:drop={() => onDashDrop('outreach')}>
          {#if editHome}<div class="dash-move"><button on:click|stopPropagation={() => moveDashCard('outreach', -1)} aria-label="Move up">↑</button><button on:click|stopPropagation={() => moveDashCard('outreach', 1)} aria-label="Move down">↓</button><button class="dash-del" on:click|stopPropagation={() => hideDashCard('outreach')} aria-label="Remove card">✕</button></div>{/if}

          <div class="outreach-card" class:goal-hit={outreachTotal >= OUTREACH_TARGET}>
            <div class="outreach-head">
              <div class="outreach-title-wrap">
                <span class="outreach-title"><Icon name="bar-chart" size={16} /> Today's Outreach</span>
                <span class="outreach-sub">
                  {#if outreachTotal >= OUTREACH_TARGET}Goal crushed — keep rolling!{:else}{OUTREACH_TARGET - outreachTotal} to go for 40{/if}
                </span>
              </div>
              <div class="outreach-bigcount">
                <span class="outreach-num">{outreachTotal}</span>
                <span class="outreach-den">/ {OUTREACH_TARGET}</span>
              </div>
            </div>

            <div class="outreach-body">
              <!-- Vertical thermometer -->
              <div class="thermo" role="img" aria-label="{outreachPct}% of daily outreach goal">
                <div class="thermo-track">
                  <div class="thermo-fill" style="height: {outreachPct}%"></div>
                  <!-- tick marks at 25/50/75% -->
                  <span class="thermo-tick" style="bottom:25%"></span>
                  <span class="thermo-tick" style="bottom:50%"></span>
                  <span class="thermo-tick" style="bottom:75%"></span>
                </div>
                <div class="thermo-bulb" class:full={outreachTotal >= OUTREACH_TARGET}>
                  <span class="thermo-bulb-pct">{outreachPct}%</span>
                </div>
              </div>

              <!-- Buckets with quick +1 log -->
              <div class="outreach-buckets">
                <div class="obk">
                  <button class="obk-main obk-calls" on:click={() => logOutreach('calls')} on:contextmenu|preventDefault={() => unlogOutreach('calls')}>
                    <span class="obk-icon"><Icon name="phone" size={22} /></span>
                    <span class="obk-count">{outreach.calls}</span>
                    <span class="obk-label">Calls</span>
                  </button>
                </div>
                <div class="obk">
                  <button class="obk-main obk-texts" on:click={() => logOutreach('texts')} on:contextmenu|preventDefault={() => unlogOutreach('texts')}>
                    <span class="obk-icon"><Icon name="message" size={22} /></span>
                    <span class="obk-count">{outreach.texts}</span>
                    <span class="obk-label">Texts</span>
                  </button>
                </div>
                <div class="obk">
                  <button class="obk-main obk-emails" on:click={() => logOutreach('emails')} on:contextmenu|preventDefault={() => unlogOutreach('emails')}>
                    <span class="obk-icon"><Icon name="mail" size={22} /></span>
                    <span class="obk-count">{outreach.emails}</span>
                    <span class="obk-label">Emails</span>
                  </button>
                </div>
                <div class="obk">
                  <button class="obk-main obk-walkins" on:click={() => logOutreach('walkins')} on:contextmenu|preventDefault={() => unlogOutreach('walkins')}>
                    <span class="obk-icon"><Icon name="walk" size={22} /></span>
                    <span class="obk-count">{outreach.walkins}</span>
                    <span class="obk-label">Walk-ins</span>
                  </button>
                </div>
              </div>
            </div>

            <div class="outreach-foot">
              <span class="outreach-hint">Tap a tile to log · long-press / right-click to remove</span>
              <button class="outreach-reset" on:click={resetOutreach} aria-label="Reset today's outreach">↺ Reset</button>
            </div>
          </div>
        </div><!-- /dash-sec outreach -->

        <!-- Home Screen shortcuts (user-pinned buttons, drag to reorder) -->
        <div class="dash-sec" class:editing={editHome} class:dash-hidden-card={isDashHidden('shortcuts')} style="order: {(dashOrderMap.shortcuts ?? 2) + 1}"
          draggable={editHome}
          on:dragstart={() => onDashDragStart('shortcuts')}
          on:dragover|preventDefault={() => {}}
          on:drop={() => onDashDrop('shortcuts')}>
          {#if editHome}<div class="dash-move"><button on:click|stopPropagation={() => moveDashCard('shortcuts', -1)} aria-label="Move up">↑</button><button on:click|stopPropagation={() => moveDashCard('shortcuts', 1)} aria-label="Move down">↓</button><button class="dash-del" on:click|stopPropagation={() => hideDashCard('shortcuts')} aria-label="Remove card">✕</button></div>{/if}
          <HomeShortcuts on:navigate={handleShortcutNavigate} />
        </div>

        <!-- CALL-IN LEADS — inbound, high-priority, surfaced front-and-center -->
        {#if callInLeadsCount > 0 || ($user?.name || '').toLowerCase().includes('tyler') || ($user?.name || '').toLowerCase().includes('rick') || $user?.role === 'manager'}
        <div class="dash-sec" class:editing={editHome} class:dash-hidden-card={isDashHidden('callin')} style="order: {(dashOrderMap.callin ?? 3) + 1}"
          draggable={editHome}
          on:dragstart={() => onDashDragStart('callin')}
          on:dragover|preventDefault={() => {}}
          on:drop={() => onDashDrop('callin')}>
          {#if editHome}<div class="dash-move"><button on:click|stopPropagation={() => moveDashCard('callin', -1)} aria-label="Move up">↑</button><button on:click|stopPropagation={() => moveDashCard('callin', 1)} aria-label="Move down">↓</button><button class="dash-del" on:click|stopPropagation={() => hideDashCard('callin')} aria-label="Remove card">✕</button></div>{/if}
        <button class="callin-home-card" on:click={() => { storesView = 'prospects'; currentTab = 'stores'; setTimeout(() => document.dispatchEvent(new CustomEvent('show-callin-leads')), 250); }}>
          <div class="callin-home-icon"><Icon name="phone" size={24} /></div>
          <div class="callin-home-info">
            <span class="callin-home-title">Call-In Leads{#if callInLeadsCount > 0} <span class="callin-home-count">{callInLeadsCount}</span>{/if}</span>
            {#if recentCallInLeads.length > 0}
              <span class="callin-home-sub">{recentCallInLeads.map(l => l.business_name).join(' · ')}</span>
            {:else}
              <span class="callin-home-sub">People who called us — reach out fast</span>
            {/if}
          </div>
          <div class="callin-home-arrow">→</div>
        </button>
        </div><!-- /dash-sec callin -->
        {/if}

        <!-- LAST ACTIVITY / STATUS — rep can update what they're working on (movable) -->
        <div class="dash-sec" class:editing={editHome} class:dash-hidden-card={isDashHidden('activity')} style="order: {(dashOrderMap.activity ?? 4) + 1}"
          draggable={editHome}
          on:dragstart={() => onDashDragStart('activity')}
          on:dragover|preventDefault={() => {}}
          on:drop={() => onDashDrop('activity')}>
          {#if editHome}<div class="dash-move"><button on:click|stopPropagation={() => moveDashCard('activity', -1)} aria-label="Move up">↑</button><button on:click|stopPropagation={() => moveDashCard('activity', 1)} aria-label="Move down">↓</button><button class="dash-del" on:click|stopPropagation={() => hideDashCard('activity')} aria-label="Remove card">✕</button></div>{/if}
          <LastActivity />
        </div>

        <!-- 2. TODAY AT A GLANCE — next appointment (movable) -->
        <div class="dash-card" class:editing={editHome} class:dash-hidden-card={isDashHidden('today')} style="order: {(dashOrderMap.today ?? 5) + 1}"
          draggable={editHome}
          on:dragstart={() => onDashDragStart('today')}
          on:dragover|preventDefault={() => {}}
          on:drop={() => onDashDrop('today')}>
        {#if editHome}
          <div class="dash-move">
            <button on:click|stopPropagation={() => moveDashCard('today', -1)} aria-label="Move up">↑</button>
            <button on:click|stopPropagation={() => moveDashCard('today', 1)} aria-label="Move down">↓</button>
            <button class="dash-del" on:click|stopPropagation={() => hideDashCard('today')} aria-label="Remove card">✕</button>
          </div>
        {/if}
        <button class="today-card-full" on:click={() => { showAppointmentsDetail = !showAppointmentsDetail; showStreakDetail = false; }}>
          <div class="today-icon"><Icon name="calendar" size={24} /></div>
          {#if upcomingAppointments.length > 0}
            {@const next = upcomingAppointments[0]}
            <div class="today-info">
              <span class="today-title">{next.title || 'Appointment'}</span>
              <span class="today-meta">{new Date(next.date).toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric' })} · {new Date(next.date).toLocaleTimeString('en-US', { hour: 'numeric', minute: '2-digit' })}</span>
            </div>
            {#if upcomingAppointments.length > 1}
              <span class="today-extra">+{upcomingAppointments.length - 1}</span>
            {/if}
          {:else}
            <div class="today-info">
              <span class="today-title">No appointments</span>
              <span class="today-meta">Tap to view or book</span>
            </div>
          {/if}
        </button>

        {#if showAppointmentsDetail}
          <div class="drill-down" style="border-top: 3px solid #CC0000; margin-top: 8px;">
            <h4><Icon name="calendar" size={18} /> Upcoming Appointments</h4>
            
            {#if upcomingAppointments.length > 0}
              <div class="appointment-list">
                {#each upcomingAppointments as appt, idx}
                  <div class="appointment-item swipeable" 
                       on:touchstart={(e) => handleSwipeStart(e, idx)}
                       on:touchend={(e) => handleSwipeEnd(e, idx)}
                       on:click={() => openInCalendar(appt)}
                       style="opacity: {swipingIndex === idx ? 0.7 : 1}; cursor: pointer;">
                    <div class="appt-left">
                      <div class="appt-date">{new Date(appt.date).toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric' })}</div>
                      <div class="appt-time">{new Date(appt.date).toLocaleTimeString('en-US', { hour: 'numeric', minute: '2-digit' })}</div>
                    </div>
                    <div class="appt-right">
                      <div class="appt-title">{appt.title || 'Appointment'}</div>
                      {#if appt.location}
                        <div class="appt-location"><Icon name="map-pin" size={14} /> {appt.location}</div>
                      {/if}
                      {#if appt.attendees?.length > 0}
                        <div class="appt-attendees"><Icon name="users" size={14} /> {appt.attendees.map(a => a.name || a.email.split('@')[0]).join(', ')}</div>
                      {/if}
                      {#if appt.type === 'prospect'}
                        <span class="appt-badge prospect">Prospect Visit</span>
                      {/if}
                    </div>
                    <div class="appt-swipe-hint">← swipe to delete</div>
                  </div>
                {/each}
              </div>
            {:else}
              <p class="no-appointments">No upcoming appointments yet.</p>
            {/if}
            <button class="book-appt-btn" on:click={() => bookAppointment()}><Icon name="calendar" size={16} /> Book New Appointment</button>
            <div class="sync-bar">
              <button class="sync-refresh-btn" on:click={refreshAppointments}><Icon name="refresh" size={14} /> Sync Now</button>
              {#if syncStatus}<span class="sync-status">{syncStatus}</span>{/if}
            </div>
          </div>
        {/if}

        </div><!-- /dash-card today -->

        <!-- 3. REVENUE HERO — motivation (movable) -->
        <div class="dash-card" class:editing={editHome} class:dash-hidden-card={isDashHidden('revenue')} style="order: {(dashOrderMap.revenue ?? 6) + 1}"
          draggable={editHome}
          on:dragstart={() => onDashDragStart('revenue')}
          on:dragover|preventDefault={() => {}}
          on:drop={() => onDashDrop('revenue')}>
        {#if editHome}
          <div class="dash-move">
            <button on:click|stopPropagation={() => moveDashCard('revenue', -1)} aria-label="Move up">↑</button>
            <button on:click|stopPropagation={() => moveDashCard('revenue', 1)} aria-label="Move down">↓</button>
            <button class="dash-del" on:click|stopPropagation={() => hideDashCard('revenue')} aria-label="Remove card">✕</button>
          </div>
        {/if}
        <button class="revenue-hero clickable" on:click={() => showRevenueDetail = !showRevenueDetail}>
          <div class="revenue-amount">${repMonthlyRevenue.toLocaleString()}</div>
          <div class="revenue-label">Revenue This Month — tap for details</div>
          {#if growthPercent !== 0}
            <div class="growth-badge" class:positive={growthPercent > 0} class:negative={growthPercent < 0}>
              {growthPercent > 0 ? '↑' : '↓'} {Math.abs(growthPercent)}% vs last month
            </div>
          {/if}
          <div class="week-revenue">This Week: <strong>${thisWeekRevenue.toLocaleString()}</strong> ({thisWeekContracts.length} deal{thisWeekContracts.length !== 1 ? 's' : ''})</div>
          {#if leaderboardPosition > 0}
            <div class="leaderboard-badge"><Icon name="trophy" size={13} /> #{leaderboardPosition} of {leaderboardTotal} reps this month</div>
          {/if}
        </button>

        {#if showRevenueDetail}
          <div class="drill-down">
            <h4><Icon name="calendar" size={16} /> Weekly Breakdown</h4>
            <div class="week-breakdown">
              {#each weeklyBreakdown as week}
                <div class="week-row" class:current-week={week.isCurrent}>
                  <div class="week-label">
                    <span>{week.weekLabel}</span>
                    {#if week.isCurrent}<span class="current-badge">This Week</span>{/if}
                  </div>
                  <div class="week-stats">
                    <span class="week-deals">{week.count} deal{week.count !== 1 ? 's' : ''}</span>
                    <span class="week-amount">${week.revenue.toLocaleString()}</span>
                  </div>
                </div>
              {/each}
            </div>

            <h4 style="margin-top:16px;"><Icon name="dollar" size={16} /> All Contracts This Month ({thisMonthContracts.length})</h4>
            {#if thisMonthContracts.length === 0}
              <p class="drill-empty">No contracts this month yet.</p>
            {:else}
              {#each thisMonthContracts.sort((a, b) => (b.total_amount || 0) - (a.total_amount || 0)) as c}
                <div class="drill-row">
                  <div class="drill-info">
                    <span class="drill-name">{c.business_name || 'Unknown'}</span>
                    <span class="drill-meta">{c.sales_rep || ''} • {c.store_name || ''}</span>
                  </div>
                  <span class="drill-amount">${(c.total_amount || 0).toLocaleString()}</span>
                </div>
              {/each}
            {/if}

            <!-- Per-rep sales scoreboard: click a name to expand ALL that rep's
                 deals, newest at top → oldest at bottom. -->
            <h4 style="margin-top:18px;"><Icon name="users" size={16} /> Sales by Rep ({repLeaderboard.length})</h4>
            {#if repLeaderboard.length === 0}
              <p class="drill-empty">No rep sales data yet.</p>
            {:else}
              <div class="rep-scoreboard">
                {#each repLeaderboard as r, i (r.rep)}
                  <div class="rep-sb-item" class:expanded={analyticsExpandedRep === r.rep}>
                    <button class="rep-sb-head" on:click={() => analyticsExpandedRep = (analyticsExpandedRep === r.rep ? null : r.rep)}>
                      <span class="rep-sb-rank">#{i + 1}</span>
                      <span class="rep-sb-name">{r.rep}</span>
                      <span class="rep-sb-stats">
                        <span class="rep-sb-rev">${r.monthRevenue.toLocaleString()}</span>
                        <span class="rep-sb-sub">{r.monthCount} this mo · {r.allCount} total</span>
                      </span>
                      <span class="rep-sb-caret"><Icon name={analyticsExpandedRep === r.rep ? 'chevron-up' : 'chevron-down'} size={16} /></span>
                    </button>
                    {#if analyticsExpandedRep === r.rep}
                      <div class="rep-sb-deals">
                        <div class="rep-sb-deals-head">
                          <span>All deals ({r.allCount})</span>
                          <span class="rep-sb-deals-total">${r.allRevenue.toLocaleString()} total</span>
                        </div>
                        {#each r.allDeals as c}
                          <div class="rep-sb-deal">
                            <div class="rep-sb-deal-info">
                              <span class="rep-sb-deal-name">{c.business_name || 'Unknown'}{#if c.is_renewal}<span class="rep-sb-tag renew">Renewal</span>{/if}{#if c.paid_in_full}<span class="rep-sb-tag pif">PIF</span>{/if}</span>
                              <span class="rep-sb-deal-meta">{fmtDealDate(c.date)} · {c.store_name || ''}{c.product_description ? ' · ' + c.product_description : ''}</span>
                            </div>
                            <span class="rep-sb-deal-amt">${(c.total_amount || 0).toLocaleString()}</span>
                          </div>
                        {/each}
                      </div>
                    {/if}
                  </div>
                {/each}
              </div>
            {/if}
          </div>
        {/if}

        </div><!-- /dash-card revenue -->

        <!-- 4. STATS GRID — Prospects, Streak, Renewals (movable) -->
        <div class="dash-card" class:editing={editHome} class:dash-hidden-card={isDashHidden('stats')} style="order: {(dashOrderMap.stats ?? 7) + 1}"
          draggable={editHome}
          on:dragstart={() => onDashDragStart('stats')}
          on:dragover|preventDefault={() => {}}
          on:drop={() => onDashDrop('stats')}>
        {#if editHome}
          <div class="dash-move">
            <button on:click|stopPropagation={() => moveDashCard('stats', -1)} aria-label="Move up">↑</button>
            <button on:click|stopPropagation={() => moveDashCard('stats', 1)} aria-label="Move down">↓</button>
            <button class="dash-del" on:click|stopPropagation={() => hideDashCard('stats')} aria-label="Remove card">✕</button>
          </div>
        {/if}
        <div class="dashboard-grid">
          <button class="stat-card clickable" on:click={() => { showProspectDetail = !showProspectDetail; showStreakDetail = false; }}>
            <div class="stat-icon"><Icon name="target" size={22} /></div>
            <h3>Prospects</h3>
            <p class="stat-value">{prospectsThisWeek}</p>
            <p class="stat-label">This Week — tap for breakdown</p>
          </button>
          <button class="stat-card clickable" on:click={() => { showStreakDetail = !showStreakDetail; showProspectDetail = false; }}>
            <div class="stat-icon"><Icon name="fire" size={22} color="#e2561d" /></div>
            <h3>Streak</h3>
            <p class="stat-value">{streak}</p>
            <p class="stat-label">{streak === 1 ? 'Day' : 'Days'} Active</p>
          </button>
        </div>

        {#if showProspectDetail}
          <div class="drill-down">
            <h4><Icon name="target" size={16} /> Prospect Activity — This Week</h4>
            <div class="prospect-breakdown-grid">
              <div class="breakdown-card">
                <div class="breakdown-value">{prospectBreakdown.searches}</div>
                <div class="breakdown-label"><Icon name="search" size={13} /> Searches</div>
              </div>
              <div class="breakdown-card">
                <div class="breakdown-value">{prospectBreakdown.calls}</div>
                <div class="breakdown-label"><Icon name="phone" size={13} /> Calls</div>
              </div>
              <div class="breakdown-card">
                <div class="breakdown-value">{prospectBreakdown.saved}</div>
                <div class="breakdown-label"><Icon name="save" size={13} /> Saved</div>
              </div>
            </div>

            {#if prospectBreakdown.callNames.length > 0}
              <h5 style="margin: 16px 0 8px;"><Icon name="phone" size={14} /> Recent Calls</h5>
              {#each prospectBreakdown.callNames as call}
                <div class="breakdown-row">
                  <span>{call.name || 'Unknown'}</span>
                  <span class="breakdown-date">{call.phone}</span>
                </div>
              {/each}
            {/if}

            {#if prospectBreakdown.savedNames.length > 0}
              <h5 style="margin: 16px 0 8px;"><Icon name="save" size={14} /> Saved Prospects</h5>
              {#each prospectBreakdown.savedNames as prospect}
                <div class="breakdown-row">
                  <span>{prospect.name}</span>
                  <span class="breakdown-date">{new Date(prospect.date).toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric' })}</span>
                </div>
              {/each}
            {/if}

            {#if prospectBreakdown.searchTerms.length > 0}
              <h5 style="margin: 16px 0 8px;"><Icon name="search" size={14} /> Searches</h5>
              {#each prospectBreakdown.searchTerms as search}
                <div class="breakdown-row">
                  <span>{search.category || 'Search'}{search.store ? ` @ ${search.store}` : ''}</span>
                  <span class="breakdown-date">{new Date(search.date).toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric' })}</span>
                </div>
              {/each}
            {/if}

            <button class="drill-goto-btn" on:click={() => { storesView = 'rates'; currentTab = 'stores'; }}>
              <Icon name="target" size={14} /> Go to Prospects →
            </button>
          </div>
        {/if}

        {#if showStreakDetail}
          <div class="drill-down">
            <h4><Icon name="fire" size={16} color="#e2561d" /> Activity History (Last 14 Days)</h4>
            {#if streakDays.length === 0}
              <p class="drill-empty">No activity recorded yet. Search prospects or make calls to build your streak!</p>
            {:else}
              {#each streakDays as day}
                <div class="drill-row">
                  <div class="drill-info">
                    <span class="drill-name">{new Date(day.date + 'T12:00:00').toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric' })}</span>
                    <span class="drill-meta">{day.searches} search{day.searches !== 1 ? 'es' : ''} • {day.calls} call{day.calls !== 1 ? 's' : ''}</span>
                  </div>
                  <span class="drill-amount">{day.searches + day.calls} actions</span>
                </div>
              {/each}
            {/if}
          </div>
        {/if}

        <!-- SUMMER SALES CONTEST 🏆 (archived — gated behind summerPromoActive) -->
        {#if summerPromoActive()}
        <button class="summer-sales-hero clickable" on:click={() => showSummerSalesDetail = !showSummerSalesDetail}>
          <div class="summer-sales-header">
            <span class="summer-sales-icon">☀🏆</span>
            <h3>Summer Sales Contest</h3>
            <span class="summer-sales-dates">May 27 – Sep 1</span>
          </div>
          <div class="summer-sales-leaderboard">
            {#each summerSalesData as entry, i}
              <div class="summer-sales-row" class:gold={i === 0} class:silver={i === 1} class:bronze={i === 2}>
                <span class="summer-rank">{i === 0 ? '🥇' : i === 1 ? '🥈' : i === 2 ? '🥉' : `#${i+1}`}</span>
                <span class="summer-rep">{entry.rep}</span>
                <span class="summer-points">{entry.points % 1 === 0 ? entry.points : entry.points.toFixed(1)} pts</span>
              </div>
            {/each}
            {#if summerSalesData.length === 0}
              <p class="summer-empty">No contracts in contest period yet</p>
            {/if}
          </div>
        </button>

        {#if showSummerSalesDetail}
          <div class="drill-down summer-detail">
            <h4>☀ Summer Sales Details</h4>
            <p class="summer-rules">1 pt/deal • Paid in Full = +1 bonus pt • Renewal tape = 0 pts • Company lead = half total pts</p>
            {#each summerSalesData as entry, idx}
              <div class="summer-rep-section">
                <button class="summer-rep-header" on:click={() => { summerSalesData[idx].expanded = !summerSalesData[idx].expanded; summerSalesData = summerSalesData; }}>
                  <strong>{entry.rep}</strong>
                  <span>{entry.points % 1 === 0 ? entry.points : entry.points.toFixed(1)} pts ({entry.deals} deal{entry.deals !== 1 ? 's' : ''})</span>
                </button>
                {#if entry.expanded}
                  <div class="summer-rep-deals">
                    {#each entry.details as deal}
                      <div class="summer-deal-row">
                        <div class="summer-deal-info">
                          <span class="summer-deal-name">{deal.business || 'Unknown'}</span>
                          <span class="summer-deal-meta">{deal.product} {deal.note ? `• ${deal.note}` : ''}</span>
                        </div>
                        <div class="summer-deal-right">
                          <span class="summer-deal-pts" class:zero={deal.points === 0} class:half={deal.points === 0.5}>{deal.points} pt{deal.points !== 1 ? 's' : ''}</span>
                        </div>
                      </div>
                    {/each}
                  </div>
                {/if}
              </div>
            {/each}

            <!-- Manager: Tag Company Leads -->
            {#if ($user?.name || '').toLowerCase().includes('tyler') || $user?.role === 'manager' || $user?.role === 'admin'}
              <div class="company-lead-tagger">
                <h4><Icon name="briefcase" size={16} /> Tag Company Leads (half points)</h4>
                <p class="tagger-hint">Toggle contracts that were call-in/TM leads</p>
                {#each summerSalesData as entry}
                  {#each entry.details as deal}
                    {#if deal.points > 0}
                      <label class="company-lead-toggle">
                        <input type="checkbox" checked={deal.isCompanyLead} on:change={() => toggleCompanyLead(deal.contract_number)} />
                        <span>{deal.business} — {deal.rep || entry.rep} ({deal.contract_number})</span>
                      </label>
                    {/if}
                  {/each}
                {/each}
              </div>
            {/if}
          </div>
        {/if}
        {/if}<!-- /summerPromoActive contest gate -->

        </div><!-- /dash-card stats -->

        <!-- 5. FULL DAILY GOAL — expandable (movable) -->
        <div class="dash-card" class:editing={editHome} class:dash-hidden-card={isDashHidden('goal')} style="order: {(dashOrderMap.goal ?? 8) + 1}"
          draggable={editHome}
          on:dragstart={() => onDashDragStart('goal')}
          on:dragover|preventDefault={() => {}}
          on:drop={() => onDashDrop('goal')}>
        {#if editHome}
          <div class="dash-move">
            <button on:click|stopPropagation={() => moveDashCard('goal', -1)} aria-label="Move up">↑</button>
            <button on:click|stopPropagation={() => moveDashCard('goal', 1)} aria-label="Move down">↓</button>
            <button class="dash-del" on:click|stopPropagation={() => hideDashCard('goal')} aria-label="Remove card">✕</button>
          </div>
        {/if}
        <div class="goal-section">
          <div class="goal-card">
            <div class="goal-header-row">
              <h3 class="goal-title"><Icon name="clipboard" size={16} /> Daily Goal</h3>
              <div class="goal-count-inline">{dailyGoal.calls} / {dailyGoal.target || 20}</div>
            </div>
            <div class="goal-progress">
              <div class="goal-bar">
                <div class="goal-fill" style="width: {Math.min((dailyGoal.calls / (dailyGoal.target || 20)) * 100, 100)}%"></div>
              </div>
            </div>
            {#if dailyGoal.calls >= (dailyGoal.target || 20)}
              <p class="goal-achieved"><Icon name="trophy" size={14} /> Goal reached! Keep crushing it!</p>
            {:else if dailyGoal.calls >= (dailyGoal.target || 20) * 0.5}
              <p class="goal-halfway"><Icon name="trending-up" size={14} /> Halfway there! Keep pushing!</p>
            {/if}
            <div class="goal-actions">
              <button class="goal-btn increment" on:click={incrementCalls}>+ Log Call / Walk-in</button>
              <button class="goal-btn reset" on:click={resetDailyGoal}>↺ Reset</button>
              <div class="goal-target-set">
                <label>Goal:</label>
                <input type="number" value={dailyGoal.target || 20} on:change={(e) => setGoalTarget(e.target.value)} min="1" max="100" />
              </div>
            </div>
          </div>
        </div>
        </div><!-- /dash-card goal -->


      </div>
    </div>
    <!-- Keep components mounted (display:none) so tab state is preserved -->
    <div style:display={currentTab === 'stores' ? 'block' : 'none'}>
      <div class="stores-view-toggle">
        <button class="view-toggle-btn" class:active={storesView === 'rates' || storesView === 'prospects'} on:click={() => storesView = 'rates'}>🏪 Stores</button>
        <button class="view-toggle-btn" class:active={storesView === 'map'} on:click={() => { storesView = 'map'; setTimeout(() => document.dispatchEvent(new CustomEvent('map-focus-store')), 200); }}>🗺 Map</button>
      </div>
      {#if storesView === 'prospects'}
        <button class="prospect-back-btn" on:click={() => storesView = 'rates'}>← Back to Stores</button>
      {/if}
      <div style:display={storesView === 'rates' ? 'block' : 'none'}>
        <StoreSearch />
      </div>
      <div style:display={storesView === 'prospects' ? 'block' : 'none'}>
        <ProspectSearch />
      </div>
      <div style:display={storesView === 'map' ? 'block' : 'none'}>
        <StoreMap />
      </div>
    </div>
    <div style:display={currentTab === 'tools' ? 'block' : 'none'}>
      <Tools {contracts} />
    </div>
    <div style:display={currentTab === 'cart' ? 'block' : 'none'}>
      <Cart active={currentTab === 'cart'} />
    </div>
    <div style:display={currentTab === 'products' ? 'block' : 'none'}>
      <Products />
    </div>
    <div style:display={currentTab === 'present' ? 'block' : 'none'}>
      <Present />
    </div>
    <div style:display={currentTab === 'clients' ? 'block' : 'none'}>
      <Clients />
    </div>
    {#if currentTab === 'addlead'}
      <HotLeadsSubmit
        user={$user}
        onLeadSubmitted={() => {
          storesView = 'rates'; currentTab = 'stores';
        }}
      />
    {/if}
    {#if currentTab === 'manage'}
      <ManageReps />
    {/if}
  </div>

  <!-- Drive Mode archived (see DRIVE_MODE_ENABLED). Restore import + this block to re-enable.
  {#if DRIVE_MODE_ENABLED && showDrivingMode}
    <DrivingMode
      appointments={upcomingAppointments}
      onClose={() => showDrivingMode = false}
    />
  {/if}
  -->
</div>

<style>
  :global(html) {
    background: #CC0000;
  }
  :global(body) {
    background: var(--bg-primary, #ffffff);
  }
  /* The Appearance theme engine (lib/appearance.js) drives everything through
     override vars (--*-override). Each theme var reads its override first and
     falls back to the built-in light/dark default when no theme is applied. */
  :global([data-theme='light']) {
    --bg-primary: var(--bg-primary-override, #ededf0);
    --bg-secondary: #f5f5f7;
    --text-primary: var(--text-primary-override, #1a1a1a);
    --text-secondary: var(--text-secondary-override, #4a4a4a);
    --text-tertiary: #6b6b6b;
    --border-color: var(--border-override, #e0e0e0);
    --card-bg: var(--card-bg-override, #ffffff);
    --card-shadow: rgba(0, 0, 0, 0.08);
    --hover-bg: #f0f0f2;
    --input-bg: var(--card-bg-override, #ffffff);
  }

  :global([data-theme='dark']) {
    --bg-primary: var(--bg-primary-override, #1a1a1a);
    --bg-secondary: #242424;
    --text-primary: var(--text-primary-override, #ffffff);
    --text-secondary: var(--text-secondary-override, #dcdcdc);
    --text-tertiary: #b5b5b5;
    --border-color: var(--border-override, #333333);
    --card-bg: var(--card-bg-override, #2a2a2a);
    --card-shadow: rgba(0, 0, 0, 0.3);
    --hover-bg: #333333;
    --input-bg: var(--card-bg-override, #2a2a2a);
  }

  .main {
    display: flex;
    flex-direction: column;
    height: 100%;
    background: var(--bg-primary);
    color: var(--text-primary);
    position: relative;
  }

  /* Appearance: accent color hooks. When the user picks a non-default accent,
     recolor the most prominent brand surfaces across the app. Uses --accent
     (set by lib/appearance.js) with the brand red as the fallback so nothing
     changes until a custom accent is chosen. */
  :global(.qa-btn.qa-primary) { background: var(--accent, #CC0000) !important; border-color: var(--accent, #CC0000) !important; }
  :global(.qa-btn.qa-primary .qa-badge) { color: var(--accent, #CC0000) !important; }
  :global(.revenue-amount),
  :global(.today-extra),
  :global(.goal-count-inline) { color: var(--accent, #CC0000) !important; }
  :global(.prospect-store-btn),
  :global(.addtape-store-btn) { background: var(--accent, #CC0000) !important; }

  /* Optional Appearance wallpaper: painted directly on .main as a layered
     background so it sits subtly behind content. Done WITHOUT a positioned
     pseudo-element or child re-stacking, so .content's CSS zoom (used by the
     Text-size slider) is never affected.
     The linear-gradient overlay fades the wallpaper into the themed bg color
     so text stays readable; only active when a wallpaper is chosen. */
  /* Veil color = theme bg; veil ALPHA is driven by the Appearance "Wallpaper
     strength" slider via --wallpaper-veil-alpha (0 = no dimming, wallpaper
     shows at full strength). Falls back to a readable default per surface type
     when the user hasn't set a strength. */
  /* Veil color = theme bg; veil ALPHA is driven by the Appearance "Wallpaper
     strength" slider via a ROOT-level --wallpaper-veil-alpha (0 = no dimming).
     When the slider is untouched, that var is unset and we fall back to a
     per-surface default (--wallpaper-veil-default) so presets/custom read well. */
  :global([data-wallpaper]:not([data-wallpaper='none'])) .main {
    --wallpaper-veil-rgb: 255, 255, 255;
    --wallpaper-veil-default: 0.86;
    background-image:
      linear-gradient(
        rgba(var(--wallpaper-veil-rgb), var(--wallpaper-veil-alpha, var(--wallpaper-veil-default))),
        rgba(var(--wallpaper-veil-rgb), var(--wallpaper-veil-alpha, var(--wallpaper-veil-default)))
      ),
      var(--app-wallpaper);
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
  }
  :global([data-theme='dark'][data-wallpaper]:not([data-wallpaper='none'])) .main {
    --wallpaper-veil-rgb: 26, 26, 26;
  }
  /* Lighter default veil for solid color / uploaded image so they read true
     (only used when the strength slider is untouched). */
  :global([data-wallpaper='custom-color']) .main { --wallpaper-veil-default: 0.35; }
  :global([data-wallpaper='custom-image']) .main { --wallpaper-veil-default: 0.55; }

  /* Custom card color / opacity: root override that beats the per-theme
     .main-scoped --card-bg declarations (same pattern as --border-override). */
  :global([data-custom-card='1']) .main { --card-bg: var(--card-bg-override); }

  /* Custom text color: same override pattern for primary + derived secondary. */
  :global([data-custom-text='1']) .main {
    --text-primary: var(--text-primary-override);
    --text-secondary: var(--text-secondary-override);
  }

  /* Black status bar area (above header) on iOS */
  :global(html) {
    background: #000000;
  }
  :global(body) {
    background: var(--bg-primary, #f5f5f5);
  }

  /* Header */
  .header {
    background: var(--header-bg, linear-gradient(135deg, #1a1a1a 0%, #000000 100%));
    color: var(--header-fg, white);
    padding: 0;
    margin: 0;
    margin-left: calc(-1 * env(safe-area-inset-left));
    margin-right: calc(-1 * env(safe-area-inset-right));
    padding-top: calc(16px + env(safe-area-inset-top));
    padding-left: calc(20px + env(safe-area-inset-left));
    padding-right: calc(20px + env(safe-area-inset-right));
    padding-bottom: 16px;
    display: flex;
    flex-direction: column;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
  }

  .header-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0;
    gap: 8px;
    overflow: visible;
    flex-wrap: wrap; /* let actions drop to a 2nd line rather than clip at big fonts */
  }

  .header-logo-wrapper {
    display: flex;
    align-items: center;
    gap: 12px;
    flex: 1 1 auto;
    min-width: 0; /* allow title to truncate instead of forcing overflow */
  }

  .header-text { min-width: 0; }
  .portal-title, .portal-subtitle {
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    max-width: 100%;
  }

  .logo-backdrop {
    width: 56px;
    height: 56px;
    border-radius: 14px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    overflow: hidden;
  }

  .header-logo-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  .header-text {
    margin: 0;
  }

  .portal-title {
    margin: 0;
    font-size: 24px;
    font-weight: 800;
    letter-spacing: -0.5px;
    line-height: 1;
  }

  .portal-subtitle {
    margin: 2px 0 0;
    font-size: 11px;
    font-weight: 500;
    opacity: 0.85;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .header-bottom {
    padding: 0;
    text-align: left;
  }

  .user-greeting {
    margin: 0;
    font-size: 13px;
    opacity: 0.9;
  }

  .user-greeting strong {
    font-weight: 700;
  }

  .header-actions {
    display: flex;
    align-items: center;
    gap: 6px;
    flex-shrink: 1;
    flex-wrap: wrap;
    justify-content: flex-end;
    min-width: 0;
    overflow: visible;
  }

  .header-icon-btn {
    background: var(--header-chip, rgba(255, 255, 255, 0.15));
    border: none;
    color: var(--header-fg, white);
    cursor: pointer;
    position: relative;
    width: 36px;
    height: 36px;
    border-radius: 10px;
    transition: all 0.2s;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0;
    flex-shrink: 0;
  }

  .header-icon-btn:hover {
    background: var(--header-chip-hover, rgba(255, 255, 255, 0.25));
    transform: translateY(-1px);
  }

  .font-size-label { font-size: 14px; font-weight: 800; color: var(--header-fg, white); font-family: inherit; letter-spacing: -0.5px; }

  .font-size-wrap { position: relative; display: inline-flex; }
  .font-slider-backdrop { position: fixed; inset: 0; z-index: 400; background: transparent; }
  .font-slider-pop {
    position: fixed; top: 64px; left: 50%; transform: translateX(-50%); z-index: 401;
    width: 165px;
    background: var(--card-bg, #fff); color: var(--text-primary, #1a1a1a);
    border: 1px solid var(--border-color, #e2e2e2); border-radius: 14px;
    box-shadow: 0 10px 34px rgba(0,0,0,0.28); padding: 14px 14px 12px;
  }
  .font-slider-head { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 10px; }
  .font-slider-head span:first-child { font-size: 14px; font-weight: 800; }
  .font-slider-pct { font-size: 13px; font-weight: 800; color: #cc0000; }
  .font-slider-row { display: flex; align-items: center; gap: 10px; }
  .font-slider-a { color: var(--text-secondary, #888); font-weight: 800; line-height: 1; }
  .font-slider-a.small { font-size: 13px; }
  .font-slider-a.big { font-size: 22px; }
  .font-slider {
    flex: 1; min-width: 0; -webkit-appearance: none; appearance: none;
    height: 6px; border-radius: 999px; background: linear-gradient(90deg, #cc0000, #ff6a00);
    outline: none;
  }
  .font-slider::-webkit-slider-thumb {
    -webkit-appearance: none; appearance: none; width: 24px; height: 24px;
    border-radius: 50%; background: #fff; border: 3px solid #cc0000; cursor: pointer;
    box-shadow: 0 1px 4px rgba(0,0,0,0.3);
  }
  .font-slider::-moz-range-thumb {
    width: 24px; height: 24px; border-radius: 50%; background: #fff;
    border: 3px solid #cc0000; cursor: pointer;
  }
  .font-slider-actions { display: flex; gap: 8px; margin-top: 12px; }
  .font-slider-reset, .font-slider-done {
    flex: 1; padding: 9px; border-radius: 9px; font-size: 13px; font-weight: 700; cursor: pointer; border: none;
  }
  .font-slider-reset { background: var(--bg-secondary, #f0f0f0); color: var(--text-secondary, #555); border: 1px solid var(--border-color, #e2e2e2); }
  .font-slider-done { background: #cc0000; color: #fff; }

  .header-icon-btn.logout-text {
    width: auto;
    padding: 0 14px;
    font-size: 13px;
    font-weight: 600;
    color: white;
    font-family: inherit;
  }

  .cart-badge {
    position: absolute;
    top: -4px;
    right: -6px;
    background: white;
    color: #CC0000;
    font-size: 11px;
    font-weight: 700;
    min-width: 18px;
    height: 18px;
    border-radius: 9px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  /* Tab Bar — fixed bottom */
  .tab-bar {
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    z-index: 1000;
    background: var(--tabbar-bg, linear-gradient(135deg, #CC0000 0%, #990000 100%));
    border-top: 1px solid var(--tabbar-border, rgba(255,255,255,0.18));
    box-shadow: 0 -2px 10px rgba(0, 0, 0, 0.15);
    display: flex;
    align-items: flex-start;
    padding-bottom: env(safe-area-inset-bottom, 0px);
  }
  :global([data-theme='dark']) .tab-bar {
    box-shadow: 0 -2px 10px rgba(0, 0, 0, 0.3);
  }

  /* While the walkthrough is open, lift the tab bar ABOVE the overlay backdrop
     (z 9999) so the highlighted button is visible and glowing over the dim. */
  .tab-bar.wt-lift {
    z-index: 10000;
  }
  .tab-bar.wt-lift .tab-bar-item:not(.wt-glow) {
    opacity: 0.4;
    transition: opacity 0.3s ease;
  }
  .tab-bar-item.wt-glow {
    color: var(--tabbar-fg, #ffffff);
    opacity: 1;
    border-radius: 14px;
    background: rgba(255, 255, 255, 0.16);
    box-shadow: 0 0 0 2px rgba(255, 255, 255, 0.55), 0 0 18px 4px var(--accent, #ffd24a);
    animation: wt-glow-pulse 1.4s ease-in-out infinite;
  }
  .tab-bar-item.wt-glow .tab-bar-icon {
    transform: scale(1.12);
    transition: transform 0.25s ease;
  }
  @keyframes wt-glow-pulse {
    0%, 100% { box-shadow: 0 0 0 2px rgba(255,255,255,0.45), 0 0 14px 3px rgba(255, 210, 74, 0.6); }
    50%      { box-shadow: 0 0 0 2px rgba(255,255,255,0.75), 0 0 26px 8px rgba(255, 210, 74, 0.95); }
  }

  .tab-bar-item {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    gap: 2px;
    background: none;
    border: none;
    color: var(--tabbar-fg-dim, rgba(255, 255, 255, 0.6));
    cursor: pointer;
    position: relative;
    padding: 10px 2px 10px;
    transition: color 0.2s;
    -webkit-tap-highlight-color: transparent;
  }

  .tab-bar-item:hover {
    color: var(--tabbar-fg, rgba(255, 255, 255, 0.85));
  }

  .tab-bar-item.active {
    color: var(--tabbar-fg, #ffffff);
  }

  .tab-bar-indicator {
    position: absolute;
    top: 4px;
    left: 50%;
    transform: translateX(-50%);
    width: 30px;
    height: 3px;
    border-radius: 3px;
    background: transparent;
    transition: background 0.2s;
  }

  .tab-bar-item.active .tab-bar-indicator {
    background: var(--tabbar-fg, #ffffff);
  }

  .tab-bar-icon {
    width: 26px;
    height: 26px;
    stroke: currentColor;
    flex-shrink: 0;
  }



  .tab-bar-label {
    font-size: 10px;
    font-weight: 600;
    letter-spacing: 0.2px;
    line-height: 1;
  }

  /* Content */
  .content {
    flex: 1;
    overflow-y: auto;
    overflow-x: hidden;
    -webkit-overflow-scrolling: touch;
    padding: 20px 20px calc(140px + env(safe-area-inset-bottom, 0px));
    max-width: 1400px;
    margin: 0 auto;
    width: 100%;
    box-sizing: border-box;
  }
  .content :global(> *:last-child) {
    padding-bottom: 140px !important;
  }

  /* Dashboard */
  /* Motivational Quote */
  /* Hero Greeting */
  .hero-greeting { margin-bottom: 12px; }
  .greeting-text { font-size: 22px; font-weight: 700; margin: 0 0 4px; color: var(--text-primary); }
  .cycle-pill { font-size: 12px; color: var(--text-secondary); margin: 0; padding: 4px 10px; background: var(--card-bg, #f5f5f5); border-radius: 20px; display: inline-block; border: 1px solid var(--border-color, #e0e0e0); }
  .closing-pill { margin-top: 6px; color: #b45309; background: rgba(245, 158, 11, 0.12); border-color: rgba(245, 158, 11, 0.4); font-weight: 600; }

  /* Quick Actions Top Row */
  .quick-actions-top { display: grid; grid-template-columns: repeat(auto-fit, minmax(72px, 1fr)); gap: 8px; margin-bottom: 16px; }
  .qa-btn {
    display: flex; flex-direction: column; align-items: center; gap: 4px;
    padding: 12px 6px; border-radius: 12px; border: 1px solid var(--border-color, #e0e0e0);
    background: var(--card-bg, #fff); cursor: pointer; transition: all 0.2s;
    color: var(--text-primary);
  }
  .qa-btn:active { transform: scale(0.96); }
  .qa-btn.qa-primary { background: #CC0000; color: white; border-color: #CC0000; }
  .qa-btn.qa-primary .qa-label { color: white; }
  .qa-icon { font-size: 22px; }
  .qa-label { font-size: 11px; font-weight: 600; text-align: center; line-height: 1.2; color: var(--text-secondary); }
  .qa-badge { background: #CC0000; color: white; font-size: 10px; padding: 1px 5px; border-radius: 8px; margin-left: 2px; }
  .qa-btn.qa-primary .qa-badge { background: white; color: #CC0000; }
  .qa-btn.qa-driving { background: #1a1a2e; color: #fff; border-color: #333; }
  .qa-btn.qa-driving .qa-label { color: #ccc; }

  /* Today at a Glance */
  /* Call-In Leads homepage card */
  .callin-home-card {
    background: linear-gradient(135deg, #0a7d2c 0%, #0c9434 100%);
    border: none; border-radius: 12px; padding: 14px 16px;
    display: flex; align-items: center; gap: 12px; width: 100%;
    cursor: pointer; transition: all 0.2s; margin-bottom: 16px;
    box-sizing: border-box; font-family: inherit; color: #fff;
    box-shadow: 0 2px 10px rgba(10, 125, 44, 0.25);
  }
  .callin-home-card:active { transform: scale(0.98); }
  .callin-home-icon { font-size: 26px; flex-shrink: 0; }
  .callin-home-info { display: flex; flex-direction: column; gap: 3px; min-width: 0; flex: 1; text-align: left; }
  .callin-home-title { font-size: 15px; font-weight: 800; display: flex; align-items: center; gap: 8px; }
  .callin-home-count {
    background: #fff; color: #0a7d2c; font-size: 13px; font-weight: 800;
    border-radius: 999px; padding: 1px 9px; line-height: 1.5;
  }
  .callin-home-sub { font-size: 12px; opacity: 0.92; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .callin-home-arrow { font-size: 20px; font-weight: 700; flex-shrink: 0; opacity: 0.9; }

  .today-card-full {
    background: var(--card-bg, #fff); border-radius: 12px; padding: 12px 14px;
    border: 1px solid var(--border-color, #e0e0e0); display: flex; align-items: center; gap: 10px;
    cursor: pointer; transition: all 0.2s; color: var(--text-primary); width: 100%;
    margin-bottom: 16px; box-sizing: border-box; font-family: inherit;
  }
  .today-card-full:active { transform: scale(0.98); }
  .today-icon { font-size: 20px; flex-shrink: 0; }
  .today-info { display: flex; flex-direction: column; gap: 2px; min-width: 0; flex: 1; }
  .today-title { font-size: 13px; font-weight: 600; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .today-meta { font-size: 11px; color: var(--text-secondary); }
  .today-extra { font-size: 11px; font-weight: 700; color: #CC0000; flex-shrink: 0; }

  /* Goal section improvements */
  .goal-header-row { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
  .goal-title { margin: 0; font-size: 16px; }
  .goal-count-inline { font-size: 18px; font-weight: 700; color: #CC0000; }

  .quote-card {
    background: linear-gradient(135deg, #CC0000, #8B0000);
    color: white;
    padding: 16px 20px;
    border-radius: 12px;
    margin-bottom: 16px;
    text-align: center;
  }
  .quote-text { font-size: 15px; font-style: italic; line-height: 1.4; margin: 0 0 6px; }
  .quote-author { font-size: 12px; opacity: 0.85; margin: 0; }
  .quote-hint { font-size: 10px; opacity: 0.5; margin: 4px 0 0; }
  .quote-copied-toast { font-size: 15px; margin: 0; padding: 4px 0; }
  .quote-card { cursor: pointer; -webkit-user-select: none; user-select: none; -webkit-touch-callout: none; }

  /* Revenue Hero */
  .revenue-hero {
    background: var(--bg-secondary, #1a1a2e);
    border: 2px solid #CC0000;
    border-radius: 12px;
    padding: 20px;
    text-align: center;
    margin-bottom: 16px;
  }
  .revenue-amount { font-size: 36px; font-weight: 800; color: #CC0000; }
  .revenue-label { font-size: 13px; color: var(--text-secondary, #999); margin-top: 2px; }
  .week-revenue { font-size: 14px; color: var(--text-secondary, #999); margin-top: 6px; }
  .week-revenue strong { color: var(--text-primary, #333); }
  .week-breakdown { margin-bottom: 16px; }
  .week-row { display: flex; justify-content: space-between; align-items: center; padding: 10px 12px; border-radius: 8px; margin-bottom: 4px; background: var(--bg-secondary, #f9f9f9); }
  .week-row.current-week { background: #FFF3E0; border: 1px solid #E65100; }
  .week-label { display: flex; align-items: center; gap: 6px; font-size: 13px; color: var(--text-primary); }
  .current-badge { font-size: 10px; padding: 2px 6px; background: #E65100; color: white; border-radius: 4px; font-weight: 700; }
  .week-stats { display: flex; gap: 12px; align-items: center; }
  .week-deals { font-size: 12px; color: var(--text-secondary, #888); }
  .week-amount { font-size: 15px; font-weight: 800; color: #2E7D32; }
  .growth-badge { display: inline-block; margin-top: 8px; padding: 4px 12px; border-radius: 20px; font-size: 12px; font-weight: 600; }
  .growth-badge.positive { background: #e8f5e9; color: #2e7d32; }
  .growth-badge.negative { background: #ffe0e0; color: #c33; }
  .leaderboard-badge { margin-top: 6px; font-size: 13px; color: var(--text-secondary, #aaa); }

  /* Daily Goal */
  .goal-section { margin-bottom: 16px; }
  .goal-section h3 { margin: 0 0 8px; font-size: 17px; font-weight: 700; color: var(--text-primary); }
  .goal-card {
    background: var(--card-bg, #ffffff);
    border-radius: 12px;
    padding: 16px;
    border: 1px solid #e8e8e8;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
  }
  :global([data-theme='dark']) .goal-card {
    background: #1e1e1e;
    border-color: #333;
  }
  .goal-progress { margin-bottom: 8px; }
  .goal-bar { height: 12px; background: #333; border-radius: 6px; overflow: hidden; }
  .goal-fill { height: 100%; background: linear-gradient(90deg, #CC0000, #ff4444); border-radius: 6px; transition: width 0.3s; }

  /* ─── OUTREACH THERMOMETER ────────────────────────────────────────── */
  .outreach-card {
    background: linear-gradient(160deg, #ffffff 0%, #fff6f6 100%);
    border: 1px solid rgba(204, 0, 0, 0.12);
    border-radius: 18px;
    padding: 18px 18px 14px;
    box-shadow: 0 8px 24px rgba(204, 0, 0, 0.08);
    position: relative;
    overflow: hidden;
  }
  .outreach-card::before {
    content: '';
    position: absolute; inset: 0 0 auto 0; height: 4px;
    background: linear-gradient(90deg, #ff512f, #ff9966, #ffd200);
  }
  .outreach-card.goal-hit {
    border-color: rgba(34, 197, 94, 0.4);
    box-shadow: 0 10px 30px rgba(34, 197, 94, 0.18);
    background: linear-gradient(160deg, #ffffff 0%, #f1fff4 100%);
  }
  .outreach-card.goal-hit::before { background: linear-gradient(90deg, #16a34a, #22c55e, #86efac); }

  .outreach-head { display: flex; align-items: flex-start; justify-content: space-between; gap: 10px; }
  .outreach-title-wrap { display: flex; flex-direction: column; }
  .outreach-title { font-size: 16px; font-weight: 800; color: var(--text-primary, #1a1a2e); letter-spacing: -0.2px; }
  .outreach-sub { font-size: 12px; font-weight: 600; color: #ef5a3c; margin-top: 2px; }
  .outreach-card.goal-hit .outreach-sub { color: #16a34a; }
  .outreach-bigcount { display: flex; align-items: baseline; gap: 3px; }
  .outreach-num { font-size: 32px; font-weight: 900; line-height: 1; color: var(--text-primary, #1a1a2e);
    background: linear-gradient(90deg, #ff512f, #ff9966); -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent; }
  .outreach-card.goal-hit .outreach-num { background: linear-gradient(90deg, #16a34a, #22c55e); -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent; }
  .outreach-den { font-size: 15px; font-weight: 700; color: var(--text-secondary, #94a3b8); }

  .outreach-body { display: flex; align-items: stretch; gap: 16px; margin-top: 14px; }

  /* Thermometer */
  .thermo { display: flex; flex-direction: column; align-items: center; width: 54px; flex: 0 0 auto; }
  .thermo-track {
    position: relative; width: 20px; flex: 1 1 auto; min-height: 120px;
    background: #ffe3dc; border-radius: 12px;
    box-shadow: inset 0 2px 4px rgba(0,0,0,0.12);
    overflow: hidden; display: flex; align-items: flex-end;
  }
  .thermo-fill {
    width: 100%;
    background: linear-gradient(180deg, #ffd200 0%, #ff9966 45%, #ff512f 100%);
    border-radius: 12px 12px 0 0;
    transition: height 0.6s cubic-bezier(.22,1,.36,1);
    box-shadow: 0 0 10px rgba(255, 81, 47, 0.5);
  }
  .outreach-card.goal-hit .thermo-fill { background: linear-gradient(180deg, #86efac 0%, #22c55e 55%, #16a34a 100%); box-shadow: 0 0 12px rgba(34,197,94,0.55); }
  .thermo-tick { position: absolute; left: 0; right: 0; height: 1px; background: rgba(0,0,0,0.12); }
  .thermo-bulb {
    width: 40px; height: 40px; border-radius: 50%; margin-top: -8px;
    background: linear-gradient(135deg, #ff512f, #ff9966);
    display: flex; align-items: center; justify-content: center;
    box-shadow: 0 4px 10px rgba(255, 81, 47, 0.45), inset 0 2px 3px rgba(255,255,255,0.4);
  }
  .thermo-bulb.full { background: linear-gradient(135deg, #16a34a, #22c55e); box-shadow: 0 4px 12px rgba(34,197,94,0.5), inset 0 2px 3px rgba(255,255,255,0.4); }
  .thermo-bulb-pct { font-size: 11px; font-weight: 800; color: #fff; }

  /* Buckets */
  .outreach-buckets { flex: 1 1 auto; display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .obk { display: flex; }
  .obk-main {
    position: relative; width: 100%; border: none; border-radius: 14px; cursor: pointer;
    padding: 10px 8px 8px; display: flex; flex-direction: column; align-items: center; gap: 2px;
    color: #fff; font-family: inherit; transition: transform 0.12s ease, box-shadow 0.12s ease;
    box-shadow: 0 4px 10px rgba(0,0,0,0.12);
  }
  .obk-main:active { transform: scale(0.95); }
  /* Match the call/text/email/walk-in button HUES on the prospect cards, all
     at bold saturation: call green #2e7d32, text blue #1565C0,
     email purple #6A1B9A, walk-in orange #E65100. */
  .obk-calls   { background: linear-gradient(135deg, #2e7d32, #1b5e20); }
  .obk-texts   { background: linear-gradient(135deg, #1565C0, #0D47A1); }
  .obk-emails  { background: linear-gradient(135deg, #6A1B9A, #4A148C); }
  .obk-walkins { background: linear-gradient(135deg, #E65100, #BF360C); }
  .obk-icon { font-size: 18px; line-height: 1; }
  .obk-count { font-size: 22px; font-weight: 900; line-height: 1.05; }
  .obk-label { font-size: 11px; font-weight: 700; opacity: 0.95; }

  .outreach-foot { display: flex; align-items: center; justify-content: space-between; margin-top: 12px; gap: 8px; }
  .outreach-hint { font-size: 10.5px; color: var(--text-secondary, #94a3b8); }
  .outreach-reset {
    background: transparent; border: 1px solid rgba(0,0,0,0.12); color: var(--text-secondary, #64748b);
    border-radius: 8px; padding: 4px 10px; font-size: 12px; font-weight: 600; cursor: pointer; font-family: inherit;
  }
  .outreach-reset:active { transform: scale(0.96); }

  :global([data-theme='dark']) .outreach-card { background: linear-gradient(160deg, #1f1f2e 0%, #2a1f22 100%); border-color: rgba(255,120,90,0.2); }
  :global([data-theme='dark']) .outreach-card.goal-hit { background: linear-gradient(160deg, #1f1f2e 0%, #1c2a20 100%); }
  :global([data-theme='dark']) .thermo-track { background: #3a2a28; }
  :global([data-theme='dark']) .outreach-reset { border-color: rgba(255,255,255,0.18); }

  @media (max-width: 400px) {
    .outreach-buckets { gap: 8px; }
    .obk-count { font-size: 20px; }
    .thermo-track { min-height: 104px; }
  }

  .goal-count { text-align: center; font-size: 24px; font-weight: 700; color: var(--text-primary); margin-top: 8px; }
  .goal-label { text-align: center; font-size: 13px; color: var(--text-secondary, #999); margin: 4px 0 12px; }
  .goal-actions { display: flex; gap: 8px; align-items: center; }
  .goal-btn.increment {
    flex: 1;
    padding: 12px;
    background: #CC0000;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
  }
  .goal-btn.increment:active { transform: scale(0.97); }
  .goal-target-set { display: flex; align-items: center; gap: 6px; }
  .goal-target-set label { font-size: 13px; color: var(--text-secondary, #999); }
  .goal-target-set input { width: 50px; padding: 8px; border: 1px solid var(--border-color, #333); border-radius: 6px; font-size: 14px; text-align: center; background: var(--bg-primary, #111); color: var(--text-primary); }
  .goal-achieved { text-align: center; margin-top: 10px; font-size: 14px; color: #2e7d32; font-weight: 600; }
  .goal-halfway { text-align: center; margin-top: 10px; font-size: 13px; color: #ff9800; }

  /* Appointments */
  .appointments-section { margin-bottom: 16px; }
  .appointments-section h3 { margin: 0 0 12px; font-size: 16px; color: var(--text-primary); }
  .appointment-list { display: flex; flex-direction: column; gap: 12px; }
  .appointment-item {
    display: flex;
    align-items: flex-start;
    gap: 14px;
    background: var(--card-bg);
    border-radius: 12px;
    padding: 16px;
    border: 2px solid var(--border-color);
    transition: border-color 0.2s;
    position: relative;
  }
  .appointment-item:hover { border-color: #CC0000; background: rgba(204, 0, 0, 0.02); }
  .appointment-item.swipeable { touch-action: pan-y; user-select: none; transition: opacity 0.15s; }
  .appt-swipe-hint { position: absolute; right: 16px; top: 50%; transform: translateY(-50%); font-size: 11px; color: rgba(204, 0, 0, 0.5); white-space: nowrap; opacity: 0; transition: opacity 0.2s; }
  .appointment-item:hover .appt-swipe-hint { opacity: 1; }
  .appt-left { min-width: 85px; flex-shrink: 0; text-align: center; background: rgba(204,0,0,0.05); border-radius: 8px; padding: 8px 4px; }
  .appt-date { font-size: 14px; font-weight: 800; color: #CC0000; white-space: nowrap; }
  .appt-time { font-size: 13px; color: var(--text-tertiary); margin-top: 4px; font-weight: 600; }
  .appt-right { flex: 1; }
  .appt-title { font-size: 16px; font-weight: 700; color: var(--text-primary); margin-bottom: 6px; }
  .appt-location { font-size: 13px; color: var(--text-secondary); margin-bottom: 4px; }
  .appt-attendees { font-size: 13px; color: var(--text-tertiary); margin-bottom: 6px; }
  .appt-badge { display: inline-block; font-size: 11px; font-weight: 700; padding: 3px 10px; border-radius: 6px; }
  .appt-badge.prospect { background: rgba(204,0,0,0.1); color: #CC0000; }
  .no-appointments { font-size: 13px; color: var(--text-secondary); text-align: center; padding: 12px; }
  .book-appt-btn { width: 100%; padding: 10px; margin-top: 12px; background: #CC0000; color: white; border: none; border-radius: 8px; font-size: 14px; font-weight: 600; cursor: pointer; }
  .book-appt-btn:hover { background: #aa0000; }
  .sync-bar { display: flex; align-items: center; gap: 8px; margin-top: 10px; justify-content: center; }
  .sync-refresh-btn { padding: 6px 14px; background: var(--bg-secondary, #f0f0f0); border: 1px solid var(--border-color, #ddd); border-radius: 6px; font-size: 13px; cursor: pointer; color: var(--text-primary); }
  .sync-refresh-btn:hover { background: var(--border-color, #ddd); }
  .sync-status { font-size: 12px; color: var(--text-secondary, #666); }
  .sync-btn { position: absolute; top: 6px; right: 6px; background: none; border: none; font-size: 16px; cursor: pointer; padding: 2px; opacity: 0.6; }
  .sync-btn:hover { opacity: 1; }
  .stat-card { position: relative; }
  .sync-note { font-size: 11px; color: var(--text-muted, #999); text-align: center; margin-top: 8px; }

  /* Cycle Countdown */
  .cycle-card .cycle-info { margin-top: 8px; }
  .cycle-card .cycle-line { margin: 0; font-size: 13px; color: var(--text-secondary); }
  .cycle-card .cycle-line strong { color: #CC0000; }
  .cycle-card .cycle-days-label { margin: 0 0 8px; font-size: 12px; color: var(--text-tertiary); }
  .cycle-columns { display: flex; gap: 0; margin-top: 8px; }
  .cycle-col { flex: 1; text-align: center; }
  .cycle-col-title { font-size: 11px; font-weight: 700; color: #CC0000; letter-spacing: 1px; margin: 0 0 6px; }
  .cycle-divider { width: 1px; background: #e0e0e0; margin: 0 8px; }

  .header-logout-btn {
    background: rgba(255,255,255,0.15);
    border: 1px solid rgba(255,255,255,0.3);
    color: rgba(255,255,255,0.8);
    padding: 6px 8px;
    border-radius: 8px;
    font-size: 10px;
    font-weight: 600;
    cursor: pointer;
    margin: 0;
    white-space: nowrap;
    flex-shrink: 0;
  }
  .header-logout-btn:hover { background: rgba(255,255,255,0.3); }

  /* Clickable cards */
  .clickable { cursor: pointer; transition: transform 0.15s, box-shadow 0.15s; }
  .clickable:active { transform: scale(0.97); }
  .revenue-hero.clickable { border: none; width: 100%; text-align: center; font-family: inherit; }

  /* Drill-down panels */
  .drill-down {
    background: var(--card-bg);
    border: 2px solid var(--border-color);
    border-radius: 12px;
    padding: 20px;
    margin-bottom: 20px;
    margin-top: 16px;
  }
  .drill-down h4 { margin: 0 0 16px; font-size: 17px; font-weight: 700; color: var(--text-primary); }
  .drill-down h5 { font-size: 14px; font-weight: 700; color: var(--text-secondary); }

  .prospect-breakdown-grid {
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 16px;
  }
  .breakdown-card {
    background: var(--bg-secondary, #f9f9f9); border-radius: 10px; padding: 14px 8px; text-align: center;
    border: 1px solid var(--border-color, #eee);
  }
  .breakdown-value { font-size: 28px; font-weight: 800; color: #CC0000; }
  .breakdown-label { font-size: 12px; color: var(--text-secondary); font-weight: 600; margin-top: 4px; }
  .breakdown-row {
    display: flex; justify-content: space-between; align-items: center;
    padding: 8px 0; border-bottom: 1px solid var(--border-color, #eee); font-size: 13px;
  }
  .breakdown-date { font-size: 11px; color: var(--text-tertiary, #999); }
  .drill-goto-btn {
    display: block; width: 100%; margin-top: 16px; padding: 14px;
    background: #CC0000; color: white; border: none; border-radius: 12px;
    font-size: 16px; font-weight: 700; cursor: pointer; text-align: center;
  }
  .drill-empty { font-size: 13px; color: var(--text-secondary, #999); text-align: center; padding: 8px; }
  .drill-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 8px 10px;
    background: var(--bg-primary, #111);
    border-radius: 8px;
    margin-bottom: 4px;
  }
  .drill-info { display: flex; flex-direction: column; }
  .drill-name { font-size: 14px; font-weight: 600; color: var(--text-primary); }
  .drill-meta { font-size: 12px; color: var(--text-secondary, #999); }
  .drill-amount { font-size: 14px; font-weight: 700; color: #2e7d32; white-space: nowrap; }

  /* Per-rep sales scoreboard (click a name to expand their deals) */
  .rep-scoreboard { display: flex; flex-direction: column; gap: 6px; }
  .rep-sb-item {
    border: 1px solid var(--border-color, #2a2a2a);
    border-radius: 10px;
    overflow: hidden;
    background: var(--bg-primary, #111);
  }
  .rep-sb-item.expanded { border-color: #CC0000; }
  .rep-sb-head {
    display: flex;
    align-items: center;
    gap: 10px;
    width: 100%;
    padding: 11px 12px;
    background: transparent;
    border: none;
    cursor: pointer;
    text-align: left;
    color: var(--text-primary);
  }
  .rep-sb-head:hover { background: var(--hover-bg, rgba(204,0,0,0.06)); }
  .rep-sb-rank {
    font-size: 12px; font-weight: 800; color: #CC0000;
    min-width: 26px;
  }
  .rep-sb-name { font-size: 14.5px; font-weight: 700; flex: 1; min-width: 0; }
  .rep-sb-stats { display: flex; flex-direction: column; align-items: flex-end; margin-right: 2px; }
  .rep-sb-rev { font-size: 14px; font-weight: 800; color: #2e7d32; }
  .rep-sb-sub { font-size: 11px; color: var(--text-secondary, #999); white-space: nowrap; }
  .rep-sb-caret { display: flex; align-items: center; color: var(--text-secondary, #888); }
  .rep-sb-deals {
    padding: 8px 10px 10px;
    border-top: 1px dashed var(--border-color, #333);
    display: flex; flex-direction: column; gap: 4px;
  }
  .rep-sb-deals-head {
    display: flex; justify-content: space-between; align-items: baseline;
    font-size: 11.5px; font-weight: 700; color: var(--text-secondary, #999);
    text-transform: uppercase; letter-spacing: 0.3px;
    margin: 2px 2px 6px;
  }
  .rep-sb-deals-total { color: #2e7d32; }
  .rep-sb-deal {
    display: flex; justify-content: space-between; align-items: center; gap: 8px;
    padding: 7px 9px; border-radius: 7px; background: var(--card-bg, #1a1a1a);
  }
  .rep-sb-deal-info { display: flex; flex-direction: column; min-width: 0; }
  .rep-sb-deal-name { font-size: 13.5px; font-weight: 600; color: var(--text-primary); display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
  .rep-sb-deal-meta { font-size: 11.5px; color: var(--text-secondary, #999); }
  .rep-sb-deal-amt { font-size: 13.5px; font-weight: 700; color: #2e7d32; white-space: nowrap; }
  .rep-sb-tag {
    font-size: 9.5px; font-weight: 800; text-transform: uppercase; letter-spacing: 0.3px;
    padding: 1px 6px; border-radius: 999px;
  }
  .rep-sb-tag.renew { background: rgba(21,101,192,0.15); color: #1565C0; }
  .rep-sb-tag.pif { background: rgba(46,125,50,0.15); color: #2e7d32; }

  /* Reset button */
  .goal-btn.reset {
    padding: 12px 14px;
    background: #555;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
  }
  .goal-btn.reset:active { background: #333; }

  .dashboard {
    max-width: 100%;
    margin: 0 auto;
    width: 100%;
    padding-bottom: 140px;
    display: flex;
    flex-direction: column;
  }
  /* Fixed top block (quote, greeting, search, quick actions, shortcuts, edit
     bar) always renders first; movable cards get explicit order values below. */
  .dashboard > :global(.dash-fixed) { order: 0; }
  .dashboard :global(.dash-card) { position: relative; }
  /* .dash-sec wraps the formerly-fixed blocks (search, quick actions, shortcuts,
     call-in, activity) so they join the same drag/reorder system. */
  .dash-sec { position: relative; }
  .dash-card.editing, .dash-sec.editing {
    outline: 2px dashed var(--accent, #cc0000);
    outline-offset: 3px; border-radius: 14px;
    animation: dash-wiggle 0.45s infinite alternate ease-in-out;
  }
  @keyframes dash-wiggle { from { transform: rotate(-0.5deg); } to { transform: rotate(0.5deg); } }
  .dash-move {
    position: absolute; top: 6px; right: 6px; z-index: 5;
    display: flex; gap: 4px;
  }
  .dash-move button {
    width: 30px; height: 30px; border-radius: 8px; border: none;
    background: var(--accent, #cc0000); color: #fff; font-size: 16px;
    font-weight: 900; cursor: pointer; line-height: 1;
    box-shadow: 0 2px 6px rgba(0,0,0,0.25);
  }
  .edit-home-bar {
    display: flex; align-items: center; justify-content: space-between;
    gap: 10px; margin: 4px 0 14px;
  }
  .edit-home-btn {
    border: 1px solid var(--border-color, #ddd); background: var(--card-bg, #fff);
    color: var(--accent, #cc0000); font-weight: 700; font-size: 13px;
    padding: 7px 14px; border-radius: 10px; cursor: pointer;
  }
  .edit-home-btn.active { background: var(--accent, #cc0000); color: #fff; border-color: transparent; }
  .edit-home-hint { font-size: 12px; color: var(--text-secondary, #888); }

  /* Delete/remove button in the per-card edit controls */
  .dash-move button.dash-del {
    background: #444;
  }
  /* A card the user removed in Edit Home: fully hidden from the dashboard */
  .dash-hidden-card { display: none !important; }

  /* Restore-hidden chips bar shown under Edit Home when cards are hidden */
  .dash-hidden-bar {
    display: flex; flex-wrap: wrap; align-items: center; gap: 8px;
    margin: -6px 0 14px; padding: 8px 10px;
    background: var(--card-bg, #fff); border: 1px dashed var(--border-color, #ddd);
    border-radius: 10px;
  }
  .dash-hidden-label { font-size: 12px; font-weight: 700; color: var(--text-secondary, #888); }
  .dash-hidden-chip {
    display: inline-flex; align-items: center; gap: 6px;
    border: 1px solid var(--border-color, #ddd); background: var(--bg-primary, #f5f5f5);
    color: var(--text-primary, #222); font-size: 12px; font-weight: 600;
    padding: 6px 10px; border-radius: 999px; cursor: pointer;
  }
  .dash-hidden-plus { color: var(--accent, #cc0000); font-weight: 800; }

  .dashboard h2 {
    margin: 0 0 8px;
    color: var(--text-primary);
    font-size: 22px;
    font-weight: 700;
  }

  .location-badge {
    margin: 0 0 24px;
    padding: 8px 12px;
    background: rgba(204, 0, 0, 0.1);
    color: #CC0000;
    border-radius: 6px;
    font-size: 13px;
    font-weight: 600;
    display: inline-block;
  }

  .dashboard-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
    margin-bottom: 32px;
    width: 100%;
  }

  @media (min-width: 768px) {
    .dashboard-grid {
      grid-template-columns: repeat(3, 1fr);
      gap: 2rem;
    }
  }

  @media (min-width: 1200px) {
    .dashboard-grid {
      grid-template-columns: repeat(4, 1fr);
      gap: 2rem;
    }
  }

  .stat-card {
    background: var(--card-bg, #ffffff);
    border-radius: 12px;
    border: 1px solid #e8e8e8;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
    padding: 1.5rem 1.25rem;
    text-align: center;
    min-height: 180px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    width: 100%;
    transition: transform 0.15s, box-shadow 0.2s;
  }
  :global([data-theme='dark']) .stat-card {
    background: #1e1e1e;
    border-color: #333;
  }

  .stat-card.clickable { cursor: pointer; }
  .stat-card.clickable:hover { transform: translateY(-2px); box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
  .stat-card.clickable:active { transform: scale(0.98); }

  .stat-icon {
    font-size: 36px;
    margin-bottom: 10px;
  }

  .stat-card h3 {
    margin: 0 0 10px;
    font-size: 13px;
    color: var(--text-secondary);
    text-transform: uppercase;
    letter-spacing: 0.5px;
    font-weight: 500;
  }

  .stat-value {
    margin: 0 0 6px;
    font-size: 32px;
    font-weight: 800;
    color: #CC0000;
    line-height: 1.1;
  }

  .stat-label {
    margin: 0;
    font-size: 13px;
    color: var(--text-tertiary);
    font-weight: 500;
  }

  .quick-actions {
    margin-top: 32px;
  }

  .quick-actions h3 {
    margin: 0 0 16px;
    color: var(--text-primary);
    font-size: 17px;
    font-weight: 700;
  }

  .action-buttons {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1.5rem;
    width: 100%;
  }

  @media (min-width: 768px) {
    .action-buttons {
      grid-template-columns: repeat(3, 1fr);
      gap: 2rem;
    }
  }

  @media (min-width: 1200px) {
    .action-buttons {
      grid-template-columns: repeat(4, 1fr);
      gap: 2rem;
    }
  }

  .action-btn {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    padding: 16px;
    background: var(--card-bg, #ffffff);
    border: 1px solid #e8e8e8;
    border-radius: 12px;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
    cursor: pointer;
    transition: all 0.2s;
    color: var(--text-primary);
    font-weight: 600;
    font-size: 13px;
  }
  :global([data-theme='dark']) .action-btn {
    background: #1e1e1e;
    border-color: #333;
  }

  .action-btn:hover {
    border-color: #CC0000;
    background: rgba(204, 0, 0, 0.05);
  }

  .action-icon {
    font-size: 24px;
  }

  @media (max-width: 768px) {
    .header-logo-section {
      padding: 32px 16px 16px;
    }

    .header-bottom {
      padding: 10px 16px 16px;
      flex-direction: column;
      align-items: flex-start;
    }

    .header-info h1 {
      font-size: 20px;
    }

    .content {
      padding: 16px;
    }

    .dashboard-grid {
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
    }

    .stat-card {
      min-height: 200px;
      padding: 1.75rem 1rem;
    }

    .stat-icon {
      font-size: 42px;
    }

    .stat-value {
      font-size: 36px;
    }

    .action-buttons {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  @media (max-width: 480px) {
    .header-logo-section {
      padding: 24px 12px 12px;
    }

    .header-logo-svg {
      max-width: 280px;
    }

    .header-bottom {
      padding: 8px 12px 12px;
    }

    .header-info h1 {
      font-size: 18px;
    }

    .tabs {
      padding: 0;
    }

    .tab {
      padding: 10px 12px;
      font-size: 12px;
    }

    .dashboard h2 {
      font-size: 22px;
    }

    .dashboard-grid, .action-buttons {
      grid-template-columns: 1fr;
    }
  }
  /* Analytics */
  .analytics-container { padding: 16px; padding-bottom: 140px; max-width: 100%; margin: 0 auto; width: 100%; }
  .period-selector { display: flex; gap: 8px; margin-bottom: 12px; }
  .zone-filter { display: flex; align-items: center; gap: 6px; margin-bottom: 16px; overflow-x: auto; white-space: nowrap; padding-bottom: 4px; }
  .zone-label { font-size: 12px; font-weight: 700; color: var(--text-secondary); text-transform: uppercase; flex-shrink: 0; }
  .zone-btn { padding: 5px 12px; border: 1px solid var(--border-color); border-radius: 16px; background: var(--card-bg); font-size: 12px; font-weight: 600; cursor: pointer; color: var(--text-secondary); transition: all 0.2s; flex-shrink: 0; }
  .zone-btn.active { background: #1a237e; color: white; border-color: #1a237e; }
  .zone-btn:hover:not(.active) { border-color: #1a237e; color: #1a237e; }
  .zone-active-label { font-size: 13px; color: #1a237e; font-weight: 600; margin-bottom: 16px; }
  .period-btn { padding: 8px 16px; border: 1px solid var(--border-color); border-radius: 20px; background: var(--card-bg); color: var(--text-secondary); font-size: 13px; font-weight: 600; cursor: pointer; transition: all 0.2s; }
  .period-btn.active { background: #CC0000; color: white; border-color: #CC0000; }
  .analytics-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 16px; }
  .analytics-card { background: var(--card-bg, #ffffff); border: 1px solid #e8e8e8; border-radius: 12px; padding: 16px; text-align: center; box-shadow: 0 1px 3px rgba(0,0,0,0.06); transition: box-shadow 0.2s; }
  .analytics-card:hover { box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
  :global([data-theme='dark']) .analytics-card { background: #1e1e1e; border-color: #333; }
  .analytics-year { font-size: 18px; font-weight: 700; color: var(--text-primary); margin-bottom: 8px; }
  .analytics-amount { font-size: 28px; font-weight: 800; color: #CC0000; margin-bottom: 4px; }
  .analytics-count { font-size: 12px; color: var(--text-secondary); margin-bottom: 8px; }
  .analytics-change { font-size: 14px; font-weight: 600; padding: 4px 8px; border-radius: 8px; display: inline-block; }
  .analytics-change.positive { background: #e8f5e9; color: #2e7d32; }
  .analytics-change.negative { background: #ffebee; color: #c62828; }
  
  /* App Usage / Activity */
  .activity-section h3 { font-size: 17px; font-weight: 700; margin-bottom: 8px; color: var(--text-primary); }
  .activity-section h4 { font-size: 15px; font-weight: 600; margin: 20px 0 10px; color: var(--text-primary); }
  .activity-note { font-size: 12px; color: var(--text-secondary); margin-bottom: 16px; }
  .activity-summary { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-bottom: 20px; }
  .activity-card { background: var(--card-bg, #ffffff); border: 1px solid #e8e8e8; border-radius: 12px; padding: 16px; text-align: center; box-shadow: 0 1px 3px rgba(0,0,0,0.06); }
  :global([data-theme='dark']) .activity-card { background: #1e1e1e; border-color: #333; }
  .activity-icon { font-size: 28px; margin-bottom: 6px; }
  .activity-stat { font-size: 28px; font-weight: 800; color: #CC0000; }
  .activity-label { font-size: 12px; color: var(--text-secondary); font-weight: 600; margin-top: 4px; }
  .activity-table-wrap { overflow-x: auto; }
  .activity-table { width: 100%; border-collapse: collapse; font-size: 13px; }
  .activity-table th { background: var(--bg-secondary, #f5f5f5); padding: 8px 10px; text-align: left; font-weight: 700; color: var(--text-secondary); border-bottom: 2px solid var(--border-color); }
  .activity-table td { padding: 8px 10px; border-bottom: 1px solid var(--border-color); color: var(--text-primary); }
  .activity-totals { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; font-size: 14px; color: var(--text-primary); }
  .activity-totals strong { color: var(--text-secondary); }
  .deals-summary { margin-bottom: 12px; }
  .deals-total { text-align: center; padding: 14px; background: #E8F5E9; border-radius: 10px; border: 1px solid #2E7D32; }
  .deals-total-value { font-size: 24px; font-weight: 800; color: #2E7D32; display: block; }
  .deals-total-label { font-size: 12px; color: #2E7D32; font-weight: 600; }
  .deal-detail-row { background: var(--bg-secondary, #f9f9f9) !important; }
  .profit { color: #2E7D32; font-weight: 700; }
  .firebase-setup-prompt { background: var(--card-bg); border: 2px dashed var(--border-color); border-radius: 12px; padding: 20px; text-align: center; margin: 16px 0; }
  .firebase-setup-prompt h4 { margin: 0 0 8px; color: var(--text-primary); }
  .firebase-setup-prompt p { font-size: 13px; color: var(--text-secondary); margin: 0 0 12px; }
  .month-table, .rep-table { background: var(--card-bg); border: 1px solid var(--border-color); border-radius: 12px; overflow: hidden; }
  .month-table table, .rep-table table { width: 100%; border-collapse: collapse; }
  .month-table th, .rep-table th { background: var(--bg-secondary); padding: 12px; text-align: left; font-weight: 700; font-size: 12px; color: var(--text-secondary); text-transform: uppercase; border-bottom: 1px solid var(--border-color); }
  .month-table td, .rep-table td { padding: 12px; border-bottom: 1px solid var(--border-color); color: var(--text-primary); }
  .month-table tr:last-child td, .rep-table tr:last-child td { border-bottom: none; }
  .month-table tr:hover, .rep-table tr:hover { background: var(--bg-secondary); }

  /* Stores view toggle */
  .stores-view-toggle {
    display: flex;
    gap: 8px;
    margin-bottom: 12px;
  }
  .view-toggle-btn {
    padding: 8px 20px;
    border: 1px solid var(--border-color, #ddd);
    border-radius: 20px;
    background: var(--card-bg, #fff);
    color: var(--text-secondary, #666);
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
  }
  .view-toggle-btn.active {
    background: #CC0000;
    color: white;
    border-color: #CC0000;
  }
  .view-toggle-btn:hover:not(.active) {
    border-color: #CC0000;
    color: #CC0000;
  }
  .prospect-back-btn {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    margin-bottom: 12px;
    padding: 8px 16px;
    border: 1px solid var(--border-color, #ddd);
    border-radius: 20px;
    background: var(--card-bg, #fff);
    color: var(--text-primary, #333);
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
  }
  .prospect-back-btn:hover {
    border-color: #CC0000;
    color: #CC0000;
  }

  /* Summer Sales Contest */
  .summer-sales-hero {
    background: linear-gradient(135deg, #ff6b35, #f7c948);
    border-radius: 20px;
    padding: 20px;
    margin: 16px 0;
    color: #fff;
    text-align: left;
    width: 100%;
    border: none;
    font-family: inherit;
    cursor: pointer;
  }
  :global([data-theme='dark']) .summer-sales-hero {
    background: linear-gradient(135deg, #c44d1a, #b8941f);
  }
  .summer-sales-header {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 16px;
  }
  .summer-sales-header h3 {
    margin: 0;
    font-size: 20px;
    font-weight: 800;
    flex: 1;
  }
  .summer-sales-icon { font-size: 28px; }
  .summer-sales-dates {
    font-size: 12px;
    opacity: 0.8;
    background: rgba(255,255,255,0.2);
    padding: 4px 10px;
    border-radius: 12px;
  }
  .summer-sales-leaderboard {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  .summer-sales-row {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 6px 10px;
    border-radius: 10px;
    background: rgba(255,255,255,0.1);
  }
  .summer-sales-row.gold { background: rgba(255,255,255,0.25); font-weight: 700; }
  .summer-sales-row.silver { background: rgba(255,255,255,0.18); }
  .summer-sales-row.bronze { background: rgba(255,255,255,0.13); }
  .summer-rank { font-size: 18px; min-width: 30px; text-align: center; }
  .summer-rep { flex: 1; font-size: 15px; }
  .summer-points { font-weight: 700; font-size: 16px; }
  .summer-empty { text-align: center; opacity: 0.7; font-style: italic; }

  .summer-detail .summer-rules {
    font-size: 12px;
    color: var(--text-secondary);
    margin: -8px 0 16px;
    font-style: italic;
  }
  .summer-rep-section {
    margin-bottom: 12px;
    border: 1px solid var(--border-color, #eee);
    border-radius: 12px;
    overflow: hidden;
  }
  .summer-rep-header {
    display: flex;
    justify-content: space-between;
    padding: 12px 16px;
    cursor: pointer;
    background: var(--bg-secondary, #f5f5f5);
    border: none;
    width: 100%;
    font-family: inherit;
    font-size: inherit;
    color: var(--text-primary);
  }
  .summer-rep-header:hover { opacity: 0.8; }
  .summer-rep-deals { padding: 8px 16px; }
  .summer-deal-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 6px 0;
    border-bottom: 1px solid var(--border-color, #eee);
  }
  .summer-deal-row:last-child { border-bottom: none; }
  .summer-deal-name { font-size: 14px; font-weight: 500; }
  .summer-deal-meta { font-size: 12px; color: var(--text-secondary); display: block; }
  .summer-deal-pts { font-weight: 700; font-size: 14px; }
  .summer-deal-pts.zero { color: #999; }
  .summer-deal-pts.half { color: #e67e22; }

  .company-lead-tagger {
    margin-top: 20px;
    padding-top: 16px;
    border-top: 2px solid var(--border-color, #eee);
  }
  .company-lead-tagger h4 { margin: 0 0 4px; }
  .tagger-hint { font-size: 12px; color: var(--text-secondary); margin-bottom: 12px; }
  .company-lead-toggle {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 6px 0;
    font-size: 14px;
    cursor: pointer;
  }
  .company-lead-toggle input { width: 18px; height: 18px; }
</style>
