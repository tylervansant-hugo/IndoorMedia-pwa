<script>
  import { onMount, onDestroy, tick } from 'svelte';
  import { user, currentUser, sharedNearbyStores, sharedSelectedStore, sharedUserLocation } from '../lib/stores.js';
  import { logActivity } from '../lib/activity.js';
  import { isFirebaseReady, whenFirebaseReady, claimStore, releaseStore, getZoneClaims, claimLead, releaseLead, getAllLeadClaims, saveLeadData, getLeadData, getAllLeadData, hashLeadId, saveRepProspects, getRepProspects, callInLeadKey, assignCallInLead, getAllCallInAssignments, appendLeadActivity, getAllLeadActivity, uploadEmailAttachment } from '../lib/firebase.js';
  import HotLeadsSubmit from './HotLeadsSubmit.svelte';
  import PendingLeads from './PendingLeads.svelte';
  import MeetingPrep from './MeetingPrep.svelte';
  import StoreSearchInput from '../lib/StoreSearchInput.svelte';
  import ContractForm from './ContractForm.svelte';
  import Icon from './Icon.svelte';
  import L from 'leaflet';
  import 'leaflet/dist/leaflet.css';
  
  let allStores = [];
  let nearbyStores = [];
  let prospects = [];
  let meetingPrepProspect = null; // when set, MeetingPrep overlay runs prefilled

  function runMeetingPrep(prospect) {
    meetingPrepProspect = {
      name: prospect.name || '',
      address: prospect.address || '',
      phone: prospect.phone || '',
      category: prospect.category || prospect.subcategory || '',
      website: prospect.website || '',
      types: prospect.types || [],
      store: selectedStore || null
    };
  }
  let savedProspects = [];

  // ── Manual "create a new business as a lead" ─────────────────────────────
  let showNewLead = false;
  let newLead = {
    name: '', mainCategory: '', category: '', contactName: '', phone: '', email: '',
    address: '', city: '', state: '', zip: '', website: '', notes: '',
    store: '', // optional: associate with a store number
    googleUrl: ''
  };
  let newLeadFetching = false;
  let newLeadFetchMsg = '';
  // Subcategory options for the currently-chosen main category in the new-lead form.
  $: newLeadSubcats = (newLead.mainCategory && CATEGORIES[newLead.mainCategory])
    ? CATEGORIES[newLead.mainCategory].filter(s => s !== 'All')
    : [];
  // When the main category changes, clear a subcategory that no longer fits.
  function onNewLeadCategoryChange() {
    if (newLead.category && !newLeadSubcats.includes(newLead.category)) newLead.category = '';
    newLead = newLead;
  }
  function resetNewLead() {
    newLead = { name: '', mainCategory: '', category: '', contactName: '', phone: '', email: '',
      address: '', city: '', state: '', zip: '', website: '', notes: '', store: '', googleUrl: '' };
    newLeadFetchMsg = '';
  }
  function openNewLead() { resetNewLead(); showNewLead = true; }

  // Parse a Google Maps URL for the business name (+ address hint) so we can
  // seed the lead and run a Places lookup. Works with full /maps/place/... URLs
  // (name + coords are right in the path). Short goo.gl links can't be expanded
  // client-side (CORS), so we fall back to whatever text is in the URL.
  function parseGoogleMapsUrl(url) {
    const out = { name: '', addressHint: '', lat: null, lng: null };
    try {
      const decoded = decodeURIComponent(url.trim());
      // /maps/place/<Name>/@lat,lng...  OR  /maps/place/<Name>/data=...
      const placeM = decoded.match(/\/maps\/place\/([^/@]+)/);
      if (placeM) out.name = placeM[1].replace(/\+/g, ' ').trim();
      const atM = decoded.match(/@(-?\d+\.\d+),(-?\d+\.\d+)/);
      if (atM) { out.lat = parseFloat(atM[1]); out.lng = parseFloat(atM[2]); }
      // ?q=Name+Address  or  &query=Name
      const qM = decoded.match(/[?&](?:q|query|destination)=([^&]+)/);
      if (!out.name && qM) out.name = qM[1].replace(/\+/g, ' ').trim();
    } catch {}
    return out;
  }

  async function fillFromGoogle() {
    const url = (newLead.googleUrl || '').trim();
    if (!url) { newLeadFetchMsg = 'Paste a Google Maps link first.'; return; }
    newLeadFetching = true;
    newLeadFetchMsg = 'Looking up…';
    try {
      const parsed = parseGoogleMapsUrl(url);
      // Build the best text query we can from the URL.
      const textQuery = parsed.name || url;
      const body = { textQuery, maxResultCount: 1 };
      if (parsed.lat != null && parsed.lng != null) {
        body.locationBias = { circle: { center: { latitude: parsed.lat, longitude: parsed.lng }, radius: 500 } };
      }
      const res = await fetch('https://places.googleapis.com/v1/places:searchText', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-Goog-Api-Key': PLACES_KEY_PS,
          'X-Goog-FieldMask': 'places.displayName,places.formattedAddress,places.nationalPhoneNumber,places.internationalPhoneNumber,places.websiteUri,places.primaryTypeDisplayName,places.addressComponents'
        },
        body: JSON.stringify(body)
      });
      const data = await res.json();
      const p = data.places?.[0];
      if (!p) {
        newLeadFetchMsg = parsed.name
          ? `Couldn't match "${parsed.name}" — filled the name; add the rest manually.`
          : "Couldn't read that link. Try the full Google Maps place URL.";
        if (parsed.name && !newLead.name) newLead.name = parsed.name;
        newLead = newLead;
        return;
      }
      // Fill fields (don't clobber anything the rep already typed).
      const set = (k, v) => { if (v && !String(newLead[k]).trim()) newLead[k] = v; };
      set('name', p.displayName?.text || parsed.name || '');
      set('phone', p.nationalPhoneNumber || p.internationalPhoneNumber || '');
      set('website', p.websiteUri || '');
      // Try to map Google's type (e.g. "Pizza restaurant") into our taxonomy.
      const gType = (p.primaryTypeDisplayName?.text || '').toLowerCase();
      if (gType && !newLead.category) {
        let matchedMain = '', matchedSub = '';
        for (const [mc, subs] of Object.entries(CATEGORIES)) {
          for (const sub of subs) {
            if (sub === 'All') continue;
            if (gType.includes(sub.toLowerCase()) || sub.toLowerCase().includes(gType.split(' ')[0])) {
              matchedMain = mc; matchedSub = sub; break;
            }
          }
          if (matchedSub) break;
        }
        if (matchedSub) { newLead.mainCategory = matchedMain; newLead.category = matchedSub; }
        else if (!newLead.category) newLead.category = p.primaryTypeDisplayName?.text || '';
      }
      // Address components -> street / city / state / zip
      const comps = p.addressComponents || [];
      const get = (type) => comps.find(c => (c.types || []).includes(type));
      const streetNo = get('street_number')?.shortText || '';
      const route = get('route')?.shortText || '';
      const street = [streetNo, route].filter(Boolean).join(' ');
      set('address', street || (p.formattedAddress ? p.formattedAddress.split(',')[0] : ''));
      set('city', get('locality')?.longText || get('postal_town')?.longText || '');
      set('state', get('administrative_area_level_1')?.shortText || '');
      set('zip', get('postal_code')?.longText || '');
      newLead = newLead;
      newLeadFetchMsg = `✅ Filled from Google: ${p.displayName?.text || parsed.name}`;
    } catch (e) {
      newLeadFetchMsg = 'Lookup failed. Check the link or fill in manually.';
    } finally {
      newLeadFetching = false;
    }
  }
  function saveNewLead() {
    const name = (newLead.name || '').trim();
    if (!name) { alert('Please enter a business name.'); return; }
    // Optionally resolve an associated store to stamp the lead with.
    const st = newLead.store
      ? (allStores || []).find(s => (s.StoreName || '').toLowerCase() === newLead.store.trim().toLowerCase())
      : (selectedStore || null);
    const addrFull = [newLead.address, [newLead.city, newLead.state].filter(Boolean).join(', '), newLead.zip]
      .filter(Boolean).join(' ').trim();
    const id = `manual-${Date.now()}-${name.replace(/\s+/g, '_').slice(0, 24)}`;
    const storeStamp = st ? {
      _savedStoreName: st.StoreName || '',
      _savedStoreCity: st.City || '',
      _savedStoreChain: st.GroceryChain || '',
      _savedStoreLat: st.latitude || st.Latitude || null,
      _savedStoreLng: st.longitude || st.Longitude || null
    } : {};
    const subcat = (newLead.category || '').trim();
    const mainCat = (newLead.mainCategory || '').trim();
    const lead = {
      id,
      name,
      // Subcategory is the specific classification (e.g. "Pizza"); category
      // mirrors it for list display. mainCategory keeps the top-level group.
      category: subcat || mainCat || 'Uncategorized',
      subcategory: subcat || '',
      mainCategory: mainCat || '',
      contactName: (newLead.contactName || '').trim(),
      phone: (newLead.phone || '').trim(),
      email: (newLead.email || '').trim(),
      website: (newLead.website || '').trim(),
      address: addrFull,
      city: (newLead.city || '').trim(),
      state: (newLead.state || '').trim(),
      zip: (newLead.zip || '').trim(),
      rating: 0,
      reviews: 0,
      status: 'new',
      notes: (newLead.notes || '').trim(),
      source: 'manual',
      savedAt: new Date().toISOString(),
      _manual: true,
      _showNotes: false, _showEmail: false, _showScript: false,
      ...storeStamp
    };
    savedProspects = [lead, ...savedProspects];
    persistProspects();
    showNewLead = false;
    resetNewLead();
    view = 'saved';
    alert(`✅ New lead created: ${name}`);
  }

  let contractProspect = null;  // prospect currently open in the New Contract form
  let contractStore = null;     // store the customer was looked up at (defaults on the contract)
  function openContractForProspect(prospect) {
    contractProspect = {
      business_name: prospect.business || prospect.name || prospect.business_name || '',
      contact_name: prospect.contactName || prospect.contact_name || prospect.contact || '',
      email: prospect.email || prospect.contact_email || '',
      phone: prospect.phone || prospect.contactPhone || prospect.contact_phone || '',
      address: prospect.address || prospect.fullAddress || '',
      city: prospect.city || '',
      state: prospect.state || '',
      zip: prospect.zip || prospect.postalCode || '',
    };
    // Default the contract's store to whatever store the prospect was found at.
    contractStore = prospect._store || prospect.store || selectedStore || null;
  }
  let savedSearch = '';
  let savedStatusFilter = 'all';
  let expandedSaved = null;
  let teamProspects = []; // All reps' prospects from prospect_data.json
  let teamRepFilter = 'all';
  let teamStatusFilter = 'all';
  let teamSearch = '';
  let expandedTeam = null;
  let allContracts = []; // For attribution matching
  let phoneClicks = []; // Track call history
  let hotLeads = [];
  let callInLeads = []; // Inbound 'New Call In Lead' emails — always shown, NOT cycle-filtered
  let allCallInLeads = []; // full inbound pool before assignment filtering (manager assigns from here)
  let callInAssignments = {}; // leadKey -> { repId, repName } assignment map from Firebase
  let repRoster = []; // [{ id, name }] reps available to assign call-in leads to
  let view = 'main'; // main, nearby-stores, categories, subcategories, results, saved, hot-leads, call-in, pending, submit-lead, ad-intel

  // ── Local Ad Intelligence (see who's advertising locally) ──
  let adIntelLocation = ''; // city, state or ZIP the rep is scouting
  let adIntelBrand = '';    // optional: a specific business name to look up

  // Platforms to scout. Each builds a deep link seeded by location (+ optional brand).
  const AD_INTEL_PLATFORMS = [
    {
      id: 'meta',
      icon: '📘',
      name: 'Meta Ad Library',
      desc: 'Live Facebook & Instagram ads running now',
      tint: '#1877f2',
      build: ({ loc, brand }) => {
        const q = (brand || loc || '').trim();
        // Meta Ad Library: all active ads, all media, US, keyword search
        const params = new URLSearchParams({
          active_status: 'active',
          ad_type: 'all',
          country: 'US',
          media_type: 'all',
          search_type: 'keyword_unordered'
        });
        if (q) params.set('q', q);
        return 'https://www.facebook.com/ads/library/?' + params.toString();
      }
    },
    {
      id: 'groupon',
      icon: '🏷',
      name: 'Groupon',
      desc: 'Local deals = businesses paying to acquire customers',
      tint: '#53a318',
      build: ({ loc, brand }) => {
        const q = (brand || loc || '').trim();
        return 'https://www.groupon.com/browse/search?query=' + encodeURIComponent(q);
      }
    },
    {
      id: 'doordash',
      icon: '🛵',
      name: 'DoorDash',
      desc: 'Restaurants spending on delivery promos',
      tint: '#ff3008',
      build: ({ loc, brand }) => {
        const q = (brand || loc || '').trim();
        return 'https://www.doordash.com/search/store/' + encodeURIComponent(q) + '/';
      }
    },
    {
      id: 'yelp',
      icon: '⭐',
      name: 'Yelp Ads',
      desc: 'Sponsored listings reveal active advertisers',
      tint: '#d32323',
      build: ({ loc, brand }) => {
        const params = new URLSearchParams();
        params.set('find_desc', (brand || '').trim());
        params.set('find_loc', (loc || '').trim());
        return 'https://www.yelp.com/search?' + params.toString();
      }
    },
    {
      id: 'google',
      icon: '🔎',
      name: 'Google Local Ads',
      desc: 'Search ads + sponsored map pins',
      tint: '#4285f4',
      build: ({ loc, brand }) => {
        const q = [brand, loc].filter(Boolean).join(' ').trim() || 'local businesses';
        return 'https://www.google.com/search?q=' + encodeURIComponent(q + ' near me');
      }
    },
    {
      id: 'nextdoor',
      icon: '🏡',
      name: 'Nextdoor',
      desc: 'Neighborhood business sponsors & recs',
      tint: '#8ed500',
      build: ({ loc, brand }) => {
        const q = (brand || loc || '').trim();
        return 'https://nextdoor.com/search/?query=' + encodeURIComponent(q);
      }
    },
    {
      id: 'valpak',
      icon: '✉',
      name: 'Valpak',
      desc: 'Direct-mail coupon advertisers (our rivals)',
      tint: '#005baa',
      build: ({ loc }) => {
        const zip = (String(loc).match(/\b\d{5}\b/) || [''])[0];
        return zip
          ? 'https://www.valpak.com/coupons/local/' + zip
          : 'https://www.valpak.com/coupons';
      }
    },
    {
      id: 'moneymailer',
      icon: '💌',
      name: 'Money Mailer',
      desc: 'More mailed-coupon competitors',
      tint: '#e4002b',
      build: () => 'https://www.moneymailer.com/find-local-coupons/'
    },
    {
      id: 'magazines',
      icon: '📰',
      name: 'Local Magazines & Papers',
      desc: 'Who’s buying print ad space nearby',
      tint: '#6d4c41',
      build: ({ loc }) => {
        const q = ((loc || 'local') + ' community magazine advertisers').trim();
        return 'https://www.google.com/search?q=' + encodeURIComponent(q);
      }
    },
    {
      id: 'instagram',
      icon: '📸',
      name: 'Instagram Local',
      desc: 'Businesses with active social presence',
      tint: '#c13584',
      build: ({ loc, brand }) => {
        const tag = (brand || loc || '').replace(/[^a-z0-9]/gi, '').toLowerCase();
        return tag
          ? 'https://www.instagram.com/explore/tags/' + tag + '/'
          : 'https://www.instagram.com/explore/';
      }
    }
  ];

  function seedAdIntelLocation() {
    if (adIntelLocation) return;
    // Prefer a saved prospect's city/state, else any store context
    const sp = (savedProspects || []).find(p => p.city);
    if (sp && sp.city) {
      adIntelLocation = [sp.city, sp.state].filter(Boolean).join(', ');
    }
  }

  function openAdIntel(platform) {
    const url = platform.build({ loc: adIntelLocation.trim(), brand: adIntelBrand.trim() });
    window.open(url, '_blank', 'noopener');
  }

  // Remember which view to return to when leaving Local Ad Intel
  let adIntelReturnView = 'main';

  // Open Local Ad Intel for a specific store (seeded from that store's city/state)
  function openAdIntelForStore(store) {
    adIntelReturnView = view; // so Back returns to wherever we came from (e.g. categories)
    if (store) {
      selectedStore = store;
      try { sharedSelectedStore.set(store); } catch {}
    }
    const s = store || selectedStore;
    // Seed the scouting area from the store's city/state (fall back to ZIP)
    const loc = [s?.City, s?.State].filter(Boolean).join(', ').trim();
    if (loc) adIntelLocation = loc;
    else if (s?.Zip || s?.zip) adIntelLocation = String(s.Zip || s.zip);
    adIntelBrand = ''; // scouting the AREA around this store, not one business
    view = 'ad-intel';
    try {
      logActivity('store_view', {
        rep: $user?.name || 'Unknown',
        store: s?.StoreName || '',
        openTarget: 'ad-intel',
      });
    } catch {}
  }

  // ── Store Claims (Dibs) ──
  let storeClaims = {};
  let claimLoading = {};

  // ── Lead Claims (Dibs on Prospects) ──
  let leadClaims = {}; // keyed by hash
  let leadDataCache = {}; // keyed by hash — persistent lead data from Firebase
  let leadActivityCache = {}; // keyed by hash — per-prospect contact activity log
  let activityLogProspect = null; // prospect whose full activity log modal is open

  async function loadStoreClaims() {
    // Show cached dibs instantly (survives offline / cold start)
    try {
      const cache = JSON.parse(localStorage.getItem('impro_store_claims') || '{}');
      const now = new Date();
      const fresh = {};
      Object.values(cache).forEach(c => {
        if (c && c.expiresAt && new Date(c.expiresAt) > now) fresh[c.storeName] = c;
      });
      if (Object.keys(fresh).length) storeClaims = fresh;
    } catch {}

    if (!(await whenFirebaseReady())) return;
    const claims = await getZoneClaims('');
    const map = {};
    claims.forEach(c => { map[c.storeName] = c; });
    // Firestore is source of truth — replace and refresh the local cache
    storeClaims = map;
    try { localStorage.setItem('impro_store_claims', JSON.stringify(map)); } catch {}
  }

  async function loadLeadClaims() {
    if (!(await whenFirebaseReady())) return;
    const claims = await getAllLeadClaims();
    const map = {};
    claims.forEach(c => {
      const id = hashLeadId(c.prospectName, c.prospectAddress);
      map[id] = c;
    });
    leadClaims = map;
  }

  async function loadAllLeadData() {
    if (!(await whenFirebaseReady())) return;
    const all = await getAllLeadData();
    const map = {};
    all.forEach(d => {
      const id = hashLeadId(d.prospectName, d.prospectAddress);
      map[id] = d;
    });
    leadDataCache = map;
    loadAllLeadActivity();
  }

  async function loadAllLeadActivity() {
    if (!(await whenFirebaseReady())) return;
    try {
      const all = await getAllLeadActivity();
      const map = {};
      all.forEach(d => {
        const id = hashLeadId(d.prospectName, d.prospectAddress);
        map[id] = d;
      });
      leadActivityCache = map;
    } catch {}
  }

  // Human-friendly action label + clean line-icon name for an activity entry.
  const ACTIVITY_META = {
    call:   { iconName: 'phone',    label: 'Called' },
    text:   { iconName: 'message',  label: 'Texted' },
    email:  { iconName: 'mail',     label: 'Emailed' },
    'walk-in': { iconName: 'walk',  label: 'Walk-In' },
    note:   { iconName: 'edit',     label: 'Note' },
    status: { iconName: 'tag',      label: 'Status' },
  };
  function activityMeta(action) {
    return ACTIVITY_META[action] || { iconName: 'circle', label: (action || 'Contact') };
  }

  // Relative time like "2h ago", "3d ago", falling back to a date.
  function timeAgo(iso) {
    if (!iso) return '';
    const then = new Date(iso).getTime();
    if (isNaN(then)) return '';
    const diff = Date.now() - then;
    const min = Math.floor(diff / 60000);
    if (min < 1) return 'just now';
    if (min < 60) return min + 'm ago';
    const hr = Math.floor(min / 60);
    if (hr < 24) return hr + 'h ago';
    const d = Math.floor(hr / 24);
    if (d < 7) return d + 'd ago';
    return new Date(iso).toLocaleDateString();
  }

  // Most-recent activity entry for a prospect (or null).
  function getLastActivity(prospect) {
    const doc = leadActivityCache[getLeadHash(prospect)];
    if (doc && Array.isArray(doc.entries) && doc.entries.length) {
      return doc.entries[doc.entries.length - 1];
    }
    // Fall back to a lead-claim's lastAction if no activity log yet.
    const claim = leadClaims[getLeadHash(prospect)];
    if (claim && claim.lastAction) {
      return { action: claim.lastAction, rep: claim.repName || '', at: claim.lastActionAt || claim.claimedAt };
    }
    return null;
  }

  function getActivityEntries(prospect) {
    const doc = leadActivityCache[getLeadHash(prospect)];
    return (doc && Array.isArray(doc.entries)) ? [...doc.entries].reverse() : [];
  }

  function openActivityLog(prospect) {
    activityLogProspect = prospect;
  }
  function closeActivityLog() {
    activityLogProspect = null;
  }

  function getLeadHash(prospect) {
    return hashLeadId(prospect.name, prospect.address);
  }

  // ── Call-In Lead assignment plumbing ──────────────────────────────
  async function loadCallInAssignments() {
    if (!(await whenFirebaseReady())) return;
    try { callInAssignments = await getAllCallInAssignments(); } catch { callInAssignments = {}; }
  }

  // Reps see only leads assigned to them; Tyler + Rick see all (with an assign control).
  function applyCallInVisibility() {
    if (isPrivilegedViewer()) {
      callInLeads = allCallInLeads;
      return;
    }
    const myId = String($user?.id || $user?.rep_id || '');
    const myName = repDisplayName().toLowerCase();
    callInLeads = allCallInLeads.filter(l => {
      const a = callInAssignments[callInLeadKey(l)];
      if (!a || !a.repId) return false; // unassigned → hidden from reps
      return String(a.repId) === myId || (a.repName || '').toLowerCase() === myName;
    });
  }

  // Build the rep roster (id + display name) for the assign dropdown from
  // rep_registry.json, falling back to reps seen in contracts / team data.
  async function buildRepRoster() {
    const roster = new Map();
    try {
      const res = await fetch(import.meta.env.BASE_URL + 'data/rep_registry.json?t=' + Date.now());
      const reg = await res.json();
      const entries = Array.isArray(reg)
        ? reg.map(v => ({ _key: v.id || v.rep_id, ...v }))
        : Object.entries(reg).map(([k, v]) => ({ ...v, _key: k }));
      for (const r of entries) {
        const name = r.name || r.display_name || r.full_name || '';
        const id = r._key || r.id || r.rep_id || name;
        // Skip placeholder / blank entries
        if (!name || String(id) === '999999999') continue;
        roster.set(String(id), { id: String(id), name });
      }
    } catch {}
    repRoster = [...roster.values()].sort((a, b) => a.name.localeCompare(b.name));
  }

  async function handleAssignCallIn(lead, repId) {
    const key = callInLeadKey(lead);
    const rep = repRoster.find(r => String(r.id) === String(repId));
    const repName = rep ? rep.name : '';
    await whenFirebaseReady();
    const ok = await assignCallInLead(key, repId || '', repName, repDisplayName());
    if (ok) {
      if (repId) callInAssignments[key] = { leadKey: key, repId: String(repId), repName, assignedBy: repDisplayName(), assignedAt: new Date().toISOString() };
      else delete callInAssignments[key];
      callInAssignments = callInAssignments;
      applyCallInVisibility();
    }
  }

  function callInAssignedName(lead) {
    const a = callInAssignments[callInLeadKey(lead)];
    return a && a.repId ? (a.repName || 'Assigned') : '';
  }

  // ── Role / Privacy helpers ────────────────────────────────────────
  // Only the rep who logged the notes, Tyler, and Rick Leibowitz may see the
  // private lead details (owner/decision-maker name, contact phone, contact
  // email, and notes). Everyone else sees only a BOOKED/CLOSED status badge.
  function repDisplayName() {
    const u = $user;
    return (u?.name || u?.display_name || '').trim();
  }
  // Tyler + Rick are full-visibility managers.
  function isPrivilegedViewer() {
    const n = repDisplayName().toLowerCase();
    return n.includes('tyler') || n.includes('rick') || ($user?.role === 'manager');
  }
  // Can the current user see the private notes/contact for this lead-data doc?
  function canSeePrivate(ld) {
    if (isPrivilegedViewer()) return true;
    if (!ld) return true; // nothing logged yet — the current rep may start logging
    const owner = (ld.updatedBy || '').trim().toLowerCase();
    if (!owner || owner === 'auto-scrub') return true; // system-scraped, not a rep's private notes
    return owner === repDisplayName().toLowerCase();
  }
  // Derive a BOOKED / CLOSED status shown to reps who can't see private notes.
  // Sources: an explicit saved status, or the last lead-claim action.
  function getSharedStatus(prospect) {
    const ld = leadDataCache[getLeadHash(prospect)] || {};
    const claim = getLeadClaim(prospect) || {};
    const raw = ((ld.status || claim.lastAction || prospect.status || '') + '').toLowerCase();
    if (/(clos|sold|sale|won|signed|contract)/.test(raw)) return 'CLOSED';
    if (/(book|appt|appointment|meeting|scheduled)/.test(raw)) return 'BOOKED';
    return '';
  }

  function getLeadClaim(prospect) {
    return leadClaims[getLeadHash(prospect)] || null;
  }

  // Call flow: start dialing (tel: hands off to the dialer and returns to the
  // app/PWA), then open the on-call panel (scripts + objections + notes) and
  // make sure notes auto-save. Keeps the rep in-app while the phone dials.
  function startCall(prospect) {
    const callable = getCallablePhones(prospect);
    const num = (callable[0] && callable[0].number) || prospect.phone;
    // Log + claim just like the old Call button did.
    try { trackPhoneClick(prospect); } catch {}
    try { handleLeadAction(prospect, 'call'); } catch {}
    // Open the on-call workspace: scripts + objections + notes, collapse others.
    prospect._onCall = true;
    prospect._showScript = true;
    prospect._showObjections = true;
    prospect._showNotes = true;
    prospect._showText = false;
    prospect._showEmail = false;
    if (!prospect._selectedScript) prospect._selectedScript = 'tvs-appt';
    prospects = prospects;
    // Dial. tel: launches the dialer; the PWA stays open behind it so notes
    // keep auto-saving. Guard against no-number.
    if (num) {
      try { window.location.href = `tel:${num}`; } catch {}
    }
    // Scroll the on-call panel into view next tick.
    setTimeout(() => {
      try { document.getElementById('oncall-' + getLeadHash(prospect))?.scrollIntoView({ behavior: 'smooth', block: 'start' }); } catch {}
    }, 120);
  }

  // Determine if a prospect is open right now. Prefer Google's live openNow
  // flag; otherwise parse today's hours string (e.g. "Thursday: 9:00 AM – 6:30 PM").
  // Returns true / false / null (unknown).
  function isOpenNow(prospect) {
    if (prospect && typeof prospect.openNow === 'boolean') return prospect.openNow;
    try {
      if (!prospect || !prospect.hours || !prospect.hours.length) return null;
      const now = new Date();
      const today = now.toLocaleDateString('en-US', { weekday: 'long' });
      const line = prospect.hours.find(h => h.startsWith(today));
      if (!line) return null;
      const rest = line.split(':').slice(1).join(':').trim();
      if (/closed/i.test(rest)) return false;
      if (/open 24 hours/i.test(rest)) return true;
      // Grab the first time range "9:00 AM – 6:30 PM" (handles – — - separators).
      const m = rest.match(/(\d{1,2}(?::\d{2})?\s*[AaPp][Mm])\s*[\u2013\u2014-]\s*(\d{1,2}(?::\d{2})?\s*[AaPp][Mm])/);
      if (!m) return null;
      const toMin = (s) => {
        const t = s.trim().match(/(\d{1,2})(?::(\d{2}))?\s*([AaPp])[Mm]/);
        if (!t) return null;
        let hr = parseInt(t[1], 10) % 12;
        if (/p/i.test(t[3])) hr += 12;
        return hr * 60 + (t[2] ? parseInt(t[2], 10) : 0);
      };
      const open = toMin(m[1]);
      let close = toMin(m[2]);
      if (open == null || close == null) return null;
      const cur = now.getHours() * 60 + now.getMinutes();
      if (close <= open) close += 24 * 60; // overnight (e.g. closes after midnight)
      const curAdj = cur < open ? cur + 24 * 60 : cur;
      return curAdj >= open && curAdj < close;
    } catch { return null; }
  }

  async function handleLeadAction(prospect, action) {
    const u = $user;
    if (!u) return;
    const repName = u.name || u.display_name || 'Unknown';
    const repId = u.id || u.rep_id || 'unknown';
    await whenFirebaseReady();
    const ok = await claimLead(repName, repId, prospect.name, prospect.address, action);
    if (ok) {
      const id = getLeadHash(prospect);
      const now = new Date();
      leadClaims[id] = {
        repName, repId,
        prospectName: prospect.name,
        prospectAddress: prospect.address,
        claimedAt: now.toISOString(),
        expiresAt: new Date(now.getTime() + 30 * 24 * 60 * 60 * 1000).toISOString(),
        lastAction: action,
        lastActionAt: now.toISOString(),
      };
      leadClaims = leadClaims;
    }
    // Record a per-prospect activity-log entry (who / what / when).
    recordProspectActivity(prospect, action, repName, repId);
    // Feed the Home "Last Activity" log too. Calls are already logged via
    // trackPhoneClick (with phone), so only log text/email here to avoid dupes.
    try {
      if (action === 'text') {
        logActivity('text', {
          rep: repName,
          business: prospect.name || '',
          phone: prospect.phone || '',
          address: prospect.address || '',
        });
      } else if (action === 'email') {
        logActivity('email', {
          rep: repName,
          business: prospect.name || '',
          email: prospect.email || resolveProspectEmail(prospect) || '',
          address: prospect.address || '',
        });
      }
    } catch {}
  }

  // Append a contact event to the prospect's activity log (local cache +
  // Firebase) so the card can show "who did it and when" and the full log.
  async function recordProspectActivity(prospect, action, repName, repId, detail = '') {
    const id = getLeadHash(prospect);
    const entry = {
      action,
      rep: repName || repDisplayName() || 'Unknown',
      repId: repId != null ? String(repId) : String($user?.id || $user?.rep_id || ''),
      detail: detail || '',
      at: new Date().toISOString(),
    };
    // Update local cache immediately for instant UI feedback.
    const existing = leadActivityCache[id] || { prospectName: prospect.name, prospectAddress: prospect.address, entries: [] };
    const entries = [...(existing.entries || []), entry];
    if (entries.length > 50) entries.splice(0, entries.length - 50);
    leadActivityCache[id] = { ...existing, prospectName: prospect.name, prospectAddress: prospect.address, entries, lastAction: action, lastRep: entry.rep, lastAt: entry.at };
    leadActivityCache = leadActivityCache;
    try {
      if (await whenFirebaseReady(4000)) await appendLeadActivity(prospect.name, prospect.address, entry);
    } catch {}
  }

  async function handleLeadRelease(prospect) {
    const ok = await releaseLead(prospect.name, prospect.address);
    if (ok) {
      delete leadClaims[getLeadHash(prospect)];
      leadClaims = leadClaims;
    }
  }

  function canReleaseLeadClaim(claim) {
    const u = $user;
    if (!u) return false;
    const name = (u.name || '').toLowerCase();
    const isManager = name.includes('tyler') || name.includes('rick') || (u.role === 'manager');
    if (isManager) return true;
    return claim.repId === (u.id || u.rep_id || '');
  }

  let _pendingSave = {};

  async function handleSaveLeadData(prospect, field, value) {
    const id = getLeadHash(prospect);
    if (!_pendingSave[id]) _pendingSave[id] = {};
    
    // Track the latest value for each field
    _pendingSave[id][field] = value;
    _pendingSave[id]._prospect = prospect;
    
    // Debounce: save after 800ms of no typing
    if (_pendingSave[id]._timer) clearTimeout(_pendingSave[id]._timer);
    _pendingSave[id]._timer = setTimeout(() => flushLeadSave(id), 800);
  }

  async function flushLeadSave(id) {
    const pending = _pendingSave[id];
    if (!pending || !pending._prospect) return;
    
    const prospect = pending._prospect;
    const u = $user;
    const existing = leadDataCache[id] || {};
    
    const data = {
      ownerName: pending.ownerName !== undefined ? pending.ownerName : (existing.ownerName || ''),
      contactPhone: pending.contactPhone !== undefined ? pending.contactPhone : (existing.contactPhone || ''),
      contactEmail: pending.contactEmail !== undefined ? pending.contactEmail : (existing.contactEmail || ''),
      notes: pending.notes !== undefined ? pending.notes : (existing.notes || ''),
      updatedBy: u?.name || u?.display_name || 'Unknown',
    };
    
    // Update local cache immediately
    leadDataCache[id] = { ...existing, ...data, updatedAt: new Date().toISOString(), prospectName: prospect.name, prospectAddress: prospect.address };
    leadDataCache = leadDataCache;
    
    // Save to Firebase
    await saveLeadData(prospect.name, prospect.address, data);
    
    // Clear pending
    delete _pendingSave[id];
  }

  function getNextSatEnd() {
    const now = new Date();
    const day = now.getDay();
    const daysUntilSat = (6 - day) % 7 || 7;
    const sat = new Date(now);
    sat.setDate(now.getDate() + (day === 6 ? 0 : daysUntilSat));
    sat.setHours(23, 59, 59, 999);
    return sat;
  }

  async function handleStoreClaim(store) {
    const u = $user;
    if (!u) return;
    claimLoading[store.StoreName] = true; claimLoading = claimLoading;
    await whenFirebaseReady();
    const ok = await claimStore(
      u.name || u.display_name || 'Unknown',
      u.id || u.rep_id || 'unknown',
      store.StoreName,
      store.ZoneName || u.zone || ''
    );
    if (ok) {
      // Cache locally too so the dibs survives an offline refresh
      try {
        const cache = JSON.parse(localStorage.getItem('impro_store_claims') || '{}');
        cache[store.StoreName] = {
          repName: u.name || u.display_name || 'Unknown',
          repId: u.id || u.rep_id || 'unknown',
          storeName: store.StoreName,
          zone: store.ZoneName || '',
          expiresAt: getNextSatEnd().toISOString(),
        };
        localStorage.setItem('impro_store_claims', JSON.stringify(cache));
      } catch {}
    }
    if (ok) {
      storeClaims[store.StoreName] = {
        repName: u.name || u.display_name || 'Unknown',
        repId: u.id || u.rep_id || 'unknown',
        storeName: store.StoreName,
        zone: store.ZoneName || '',
        expiresAt: getNextSatEnd().toISOString(),
      };
      storeClaims = storeClaims;
    }
    claimLoading[store.StoreName] = false; claimLoading = claimLoading;
  }

  async function handleStoreRelease(storeName) {
    claimLoading[storeName] = true; claimLoading = claimLoading;
    await whenFirebaseReady();
    const ok = await releaseStore(storeName);
    if (ok) {
      delete storeClaims[storeName];
      storeClaims = storeClaims;
      try {
        const cache = JSON.parse(localStorage.getItem('impro_store_claims') || '{}');
        delete cache[storeName];
        localStorage.setItem('impro_store_claims', JSON.stringify(cache));
      } catch {}
    }
    claimLoading[storeName] = false; claimLoading = claimLoading;
  }

  function canReleaseClaim(claim) {
    const u = $user;
    if (!u) return false;
    const isManager = (u.name || '').toLowerCase().includes('tyler') || (u.role === 'manager');
    if (isManager) return true;
    return claim.repId === (u.id || u.rep_id || '');
  }

  function shortName(name) {
    if (!name) return '?';
    const parts = name.split(' ');
    return parts.length > 1 ? `${parts[0]} ${parts[1][0]}.` : parts[0];
  }
  let _edgeSwipeActive = false;
  let _edgeSwipeStartX = 0;
  let _edgeSwipeX = 0;
  let selectedCycle = 'all'; // all, A, B, C
  let selectedStore = null;
  let loadingCustomers = false;
  let customerLoadMessage = '';
  let showCredentialsModal = false;
  let roogleEmail = '';
  let rooglePassword = '';
  let pendingStoreId = null;
  let loadedCustomers = null;
  let videoLibrary = null;

  // Load video library on mount
  function handleStoreSelectFromMap(e) {
    const payload = e.detail;
    // If a full store object was passed, select it directly (skip lookup/intermediate screens)
    if (payload && typeof payload === 'object' && payload.StoreName) {
      selectStore(payload);
      return;
    }
    const storeName = payload;
    // Try immediately, then retry if allStores hasn't loaded yet
    function trySelect() {
      const store = nearbyStores.find(s => s.StoreName === storeName) || allStores.find(s => s.StoreName === storeName);
      if (store) {
        selectStore(store);
        return true;
      }
      return false;
    }
    if (!trySelect()) {
      // Retry after stores finish loading (up to 3 seconds)
      let attempts = 0;
      const retry = setInterval(() => {
        attempts++;
        if (trySelect() || attempts >= 15) clearInterval(retry);
      }, 200);
    }
  }
  
  function handleEdgeSwipeBack() {
    if (view !== 'main') goBack();
  }

  // Jump straight to the Call-In Leads view (fired from the homepage)
  function handleShowCallIn() {
    view = 'call-in';
  }

  // Open a specific prospecting view on request (from the relocated Saved /
  // Import Contacts / Call-In buttons that now live on the Store Network page).
  function handleOpenProspectView(e) {
    const v = e?.detail?.view;
    if (!v) return;
    if (v === 'contacts') { contactsView = 'intro'; contactsError = ''; view = 'contacts'; }
    else { view = v; }
  }

  // Second tap on the Stores tab (while already on it) -> reset to main screen.
  function handleResetTabView(e) {
    if (e?.detail?.tab === 'stores') view = 'main';
  }

  // Report back-able state to Main's hardware/gesture BACK handler. Each BACK
  // pops one level via goBack(); this re-reports after every change so the
  // multi-level chain (results->subcategories->categories->...->main) unwinds
  // one press at a time instead of closing the app.
  function _reportNavDepth() {
    const depth = view !== 'main' ? 1 : 0;
    if (typeof document !== 'undefined') {
      document.dispatchEvent(new CustomEvent('nav-depth-change', { detail: { tab: 'stores', depth } }));
    }
  }
  $: (view, _reportNavDepth());

  // The old 'main' tile menu (Find Prospects grid) was removed per request.
  // Any time a view backs out / resets to 'main', send the user to the Store
  // Network page instead of rendering that menu. Main.svelte listens for this
  // and flips storesView back to 'rates'. This keeps every Saved/Import/Call-In
  // sub-view reachable while the unwanted landing grid never appears.
  $: if (view === 'main' && typeof document !== 'undefined') {
    document.dispatchEvent(new CustomEvent('return-to-store-network'));
  }

  // Friendly date formatter for lead cards (e.g. "Jun 29, 2026")
  function fmtLeadDate(s) {
    if (!s) return '';
    const d = new Date(s);
    if (isNaN(d)) return '';
    return d.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' });
  }

  // Map a Hot Lead / Call-In Lead record into the full prospect-card shape so
  // it renders with the exact same look, data, and action buttons as prospects.
  function leadToProspect(lead) {
    const phone = (lead.phone || '').toString();
    const email = lead._email || lead.email || '';
    return {
      id: `lead-${lead.crm_id || lead.place_id || lead.business_name}-${lead.store_id || ''}`,
      name: lead.business_name || 'Business',
      address: lead.address || `${lead.store_city || ''}${lead.store_state ? ', ' + lead.store_state : ''}`,
      category: lead.subcategory || lead.category || 'Lead',
      phone,
      email,
      website: lead.website || '',
      rating: lead.rating || 0,
      reviews: lead.reviews || 0,
      distance: lead.distance_mi != null ? lead.distance_mi : null,
      score: lead.category === 'Call-In Lead' ? 90 : (lead.score || 75),
      lat: lead.lat || null,
      lng: lead.lon || null,
      hours: null,
      _sourceLead: lead,
      _callInDate: lead.call_in_date || null,
      _leadComments: lead.lead_comments || '',
      _contactName: lead.contact_name || '',
      _showNotes: false, _showEmail: false, _showScript: false, _showText: false,
    };
  }

  // Open a lead as a full prospect card (same view used for search results).
  function openLeadAsProspect(lead) {
    // Point selectedStore at the lead's targeted store so Book Appt / context work
    const st = allStores.find(s => s.StoreName === lead.store_id);
    if (st) selectedStore = st;
    selectedCategory = lead.subcategory || lead.category || '';
    selectedSubcategory = lead.subcategory || '';
    const p = leadToProspect(lead);
    prospects = [p];
    // Pre-fill the saved contact name into lead data so emails greet them
    if (p._contactName) {
      try {
        const h = getLeadHash(p);
        leadDataCache[h] = { ...(leadDataCache[h] || {}), ownerName: p._contactName,
          contactPhone: p.phone || '', contactEmail: p.email || '' };
        leadDataCache = leadDataCache;
      } catch {}
    }
    leadReturnView = view; // remember where we came from
    view = 'results';
  }

  let leadReturnView = 'hot-leads';

  // Open a SAVED lead as its full prospect card inside the store it was saved
  // under — one tap on a saved-lead row jumps straight back to the rich card
  // (same view as search results), instead of the old inline mini-card.
  function openSavedProspectCard(prospect) {
    if (!prospect) return;
    // Re-point selectedStore at the store this lead was saved under so the
    // header, Book Appointment title, and all store-context actions work.
    const stName = prospect._savedStoreName || '';
    let st = stName ? (allStores || []).find(s => s.StoreName === stName) : null;
    if (!st && (prospect._savedStoreChain || prospect._savedStoreCity)) {
      st = (allStores || []).find(s =>
        (s.GroceryChain || '').toLowerCase() === (prospect._savedStoreChain || '').toLowerCase() &&
        (s.City || '').toLowerCase() === (prospect._savedStoreCity || '').toLowerCase());
    }
    if (st) selectedStore = st;
    selectedCategory = prospect.category || '💾 Saved Lead';
    selectedSubcategory = prospect.category || 'Saved';
    // A saved prospect is already in prospect-card shape; just backfill the
    // numeric fields the results card renders so nothing throws, and flag it
    // as a single-lead card so Back returns to the Saved list.
    const p = {
      ...prospect,
      score: typeof prospect.score === 'number' ? prospect.score : 75,
      rating: typeof prospect.rating === 'number' ? prospect.rating : 0,
      reviews: typeof prospect.reviews === 'number' ? prospect.reviews : 0,
      _sourceLead: prospect._sourceLead || { business_name: prospect.name, store_id: stName, _fromSaved: true },
      _showNotes: false, _showEmail: false, _showScript: false, _showText: false,
    };
    prospects = [p];
    leadReturnView = 'saved'; // Back from the card returns to the Saved list
    view = 'results';
    try { window.scrollTo({ top: 0, behavior: 'auto' }); } catch {}
  }

  // ── Saved Leads for the currently-selected store ──────────────────
  // Surfaces previously-saved prospects that relate to the store the rep
  // just searched. Matches by: (1) explicit store stamp saved at save-time,
  // else (2) proximity to the store's coordinates (within ~3 mi), else
  // (3) same city name as a fallback for older records with no coords.
  function savedLeadMatchesStore(p, store) {
    if (!store) return false;
    const sName = store.StoreName || '';
    // 1) Explicit stamp from when it was saved
    if (p._savedStoreName && sName && p._savedStoreName === sName) return true;
    // 2) Proximity match using coordinates
    const sLat = store.latitude || store.Latitude || null;
    const sLng = store.longitude || store.Longitude || null;
    const pLat = p.lat || p._savedStoreLat || null;
    const pLng = p.lng || p._savedStoreLng || null;
    if (sLat && sLng && pLat && pLng && !isBadCoords(sLat, sLng) && !isBadCoords(pLat, pLng)) {
      if (calculateDistance(sLat, sLng, pLat, pLng) <= 3) return true;
    }
    // 3) City-name fallback for older records
    const sCity = (store.City || '').toLowerCase().trim();
    const pCity = (p._savedStoreCity || '').toLowerCase().trim();
    if (sCity && pCity && sCity === pCity) return true;
    return false;
  }

  $: savedLeadsForStore = selectedStore
    ? savedProspects.filter(p => savedLeadMatchesStore(p, selectedStore))
    : [];

  // Jump to the Saved Leads list pre-filtered to the current store
  function showSavedForStore() {
    savedSearch = '';
    savedStatusFilter = 'all';
    savedStoreFilter = selectedStore ? (selectedStore.StoreName || '') : '';
    view = 'saved';
  }
  let savedStoreFilter = ''; // StoreName to scope the Saved view to a single store

  // Call-In Leads filters/search/sort (separate from Hot Leads)
  let callInSearch = '';
  let callInSort = 'recent'; // recent | oldest | distance | city | category | name
  let callInCategoryFilter = ''; // '' = all subcategories

  // Distinct subcategories present in the visible call-in leads (for the filter dropdown)
  $: callInCategories = [...new Set(callInLeads.map(l => l.subcategory).filter(Boolean))].sort();

  function callInDateMs(l) {
    const d = new Date(l.call_in_date || 0);
    return isNaN(d) ? 0 : d.getTime();
  }

  $: filteredCallInLeads = callInLeads
    .filter(l => {
      if (callInCategoryFilter && l.subcategory !== callInCategoryFilter) return false;
      if (!callInSearch) return true;
      const q = callInSearch.toLowerCase();
      return (l.business_name || '').toLowerCase().includes(q) ||
        (l.contact_name || '').toLowerCase().includes(q) ||
        (l.store_city || '').toLowerCase().includes(q) ||
        (l.subcategory || '').toLowerCase().includes(q) ||
        (l.lead_zip || '').includes(q);
    })
    .slice()
    .sort((a, b) => {
      switch (callInSort) {
        case 'oldest':
          return callInDateMs(a) - callInDateMs(b);
        case 'distance': {
          const da = a.distance_mi == null ? Infinity : a.distance_mi;
          const db = b.distance_mi == null ? Infinity : b.distance_mi;
          return da - db;
        }
        case 'city':
          return (a.store_city || '~').localeCompare(b.store_city || '~') ||
            callInDateMs(b) - callInDateMs(a);
        case 'category':
          return (a.subcategory || '~').localeCompare(b.subcategory || '~') ||
            callInDateMs(b) - callInDateMs(a);
        case 'name':
          return (a.business_name || '~').localeCompare(b.business_name || '~');
        case 'recent':
        default:
          return callInDateMs(b) - callInDateMs(a);
      }
    });

  function handleUniversalProspectSearch(e) {
    const d = e.detail || {};
    savedStoreFilter = '';
    savedSearch = d.term != null ? d.term : '';
    view = 'saved';
  }
  onMount(async () => {
    document.addEventListener('select-store-from-map', handleStoreSelectFromMap);
    document.addEventListener('edge-swipe-back', handleEdgeSwipeBack);
    document.addEventListener('show-callin-leads', handleShowCallIn);
    document.addEventListener('open-prospect-view', handleOpenProspectView);
    document.addEventListener('universal-prospect-search', handleUniversalProspectSearch);
    document.addEventListener('reset-tab-view', handleResetTabView);
    document.addEventListener('request-nav-depth', _reportNavDepth);
    loadStoreClaims();
    loadLeadClaims();
    loadAllLeadData();
    
    // If user location was already set from Rates tab, auto-trigger Near Me search
    const sharedLoc = $sharedUserLocation;
    if (sharedLoc && sharedLoc.lat && sharedLoc.lng && allStores.length === 0) {
      // Will auto-search once allStores loads (handled below after fetch)
    }
    try {
      const response = await fetch(import.meta.env.BASE_URL + 'data/video_library.json?t=' + Date.now());
      videoLibrary = await response.json();
    } catch (e) {
      console.warn('Could not load video library:', e);
    }
    // Load contracts for attribution
    try {
      const cRes = await fetch(import.meta.env.BASE_URL + 'data/contracts.json?t=' + Date.now());
      const cData = await cRes.json();
      allContracts = cData.contracts || cData || [];
    } catch { allContracts = []; }
    // Load phone click history
    try {
      phoneClicks = JSON.parse(localStorage.getItem('impro_phone_clicks') || '[]');
    } catch { phoneClicks = []; }

    // Load team prospect data for manager view
    try {
      const pdRes = await fetch(import.meta.env.BASE_URL + 'data/prospect_data.json?t=' + Date.now());
      const pdData = await pdRes.json();
      const reps = pdData.reps || {};
      teamProspects = [];
      for (const [repId, repData] of Object.entries(reps)) {
        const repName = repData.name || 'Unknown';
        const prospects = repData.saved_prospects || {};
        for (const [pid, p] of Object.entries(prospects)) {
          teamProspects.push({
            ...p,
            id: pid,
            rep_name: repName,
            rep_id: repId,
            notes: Array.isArray(p.notes) ? p.notes.join('\n') : (p.notes || ''),
          });
        }
      }
    } catch { teamProspects = []; }
  });
  
  onDestroy(() => {
    document.removeEventListener('select-store-from-map', handleStoreSelectFromMap);
    document.removeEventListener('edge-swipe-back', handleEdgeSwipeBack);
    document.removeEventListener('show-callin-leads', handleShowCallIn);
    document.removeEventListener('open-prospect-view', handleOpenProspectView);
    document.removeEventListener('reset-tab-view', handleResetTabView);
    document.removeEventListener('request-nav-depth', _reportNavDepth);

  });

  function getVideoForCategory() {
    if (!videoLibrary) return null;
    
    const categories = videoLibrary.categories || {};
    const subCat = (selectedSubcategory || '').toLowerCase();
    const mainCat = (selectedCategory || '').toLowerCase();
    const searchTerms = [subCat, mainCat].filter(Boolean);
    
    // Try matching subcategory then category against video library keywords
    for (const term of searchTerms) {
      for (const [catName, catData] of Object.entries(categories)) {
        const keywords = (catData.keywords || []).map(k => k.toLowerCase());
        const catNameLower = catName.toLowerCase();
        if (keywords.some(k => term.includes(k) || k.includes(term)) || catNameLower.includes(term) || term.includes(catNameLower)) {
          const videos = catData.videos || [];
          if (videos.length > 0) {
            return videos[Math.floor(Math.random() * videos.length)];
          }
        }
      }
    }
    
    // Fallback: try Food & Drink for restaurant-like categories
    if (mainCat.includes('restaurant') || subCat.includes('pizza') || subCat.includes('coffee') || subCat.includes('taco') || subCat.includes('food')) {
      const foodVideos = categories['Food & Drink']?.videos || [];
      if (foodVideos.length > 0) {
        return foodVideos[Math.floor(Math.random() * foodVideos.length)];
      }
    }
    
    return null;
  }

  let testimonialCache = null;
  // True when we have a testimonial tied to the currently-selected store
  // (matched on grocery chain + city). Gates the per-prospect Testimonials
  // button — we only show it when there's a same-store testimonial to use.
  let storeHasTestimonial = false;
  async function checkStoreTestimonial() {
    storeHasTestimonial = false;
    if (!selectedStore) return;
    if (!testimonialCache) {
      try {
        let r = await fetch(import.meta.env.BASE_URL + 'data/testimonials_slim.json?t=' + Date.now()).catch(() => null);
        if (!r?.ok) r = await fetch(import.meta.env.BASE_URL + 'data/testimonials_cache.json?t=' + Date.now());
        testimonialCache = await r.json();
      } catch { return; }
    }
    const list = Array.isArray(testimonialCache) ? testimonialCache : (testimonialCache.testimonials || []);
    const chain = (selectedStore.GroceryChain || '').toLowerCase().trim();
    const city = (selectedStore.City || '').toLowerCase().trim();
    if (!chain && !city) return;
    for (const t of list) {
      const text = ((t.b || t.business_name || t.business || '') + ' ' + (t.c || t.comments || t.comment || '') + ' ' + (t.searchable || '')).toLowerCase();
      // Require a chain+city match (both) to count as "this same store" —
      // keeps it specific rather than firing on a city name alone.
      if (chain && city && text.includes(chain) && text.includes(city)) { storeHasTestimonial = true; return; }
    }
  }

  async function getTestimonialsForCategory() {
    if (!testimonialCache) {
      try {
        // Try slim first, fall back to full
        let response = await fetch(import.meta.env.BASE_URL + 'data/testimonials_slim.json?t=' + Date.now()).catch(() => null);
        if (!response?.ok) response = await fetch(import.meta.env.BASE_URL + 'data/testimonials_cache.json?t=' + Date.now());
        testimonialCache = await response.json();
      } catch (e) {
        console.warn('Could not load testimonials:', e);
        return [];
      }
    }
    
    const subCat = (selectedSubcategory || '').toLowerCase();
    const mainCat = (selectedCategory || '').toLowerCase();
    const searchTerms = [subCat, mainCat].filter(Boolean);
    
    const results = [];
    const testimonials = Array.isArray(testimonialCache) ? testimonialCache : (testimonialCache.testimonials || []);
    
    // Normalize fields (slim format uses b/c/u, full uses business/comment/url)
    const normalize = (t) => ({
      business_name: t.b || t.business_name || t.business || '',
      comments: t.c || t.comments || t.comment || '',
      url: t.u || t.url || '',
      id: t.id || 0,
      searchable: t.searchable || ''
    });

    for (const t of testimonials) {
      const nt = normalize(t);
      const text = (nt.searchable || (nt.business_name + ' ' + nt.comments)).toLowerCase();
      if (searchTerms.some(term => text.includes(term))) {
        results.push(nt);
        if (results.length >= 5) break;
      }
    }
    
    // Add a nearby testimonial if we have a selected store
    if (selectedStore) {
      const city = (selectedStore.City || '').toLowerCase();
      const chain = (selectedStore.GroceryChain || '').toLowerCase();
      const resultIds = new Set(results.map(r => r.id));
      
      for (const t of testimonials) {
        const nt = normalize(t);
        if (resultIds.has(nt.id)) continue;
        const text = (nt.business_name + ' ' + nt.comments).toLowerCase();
        if (text.includes(city) || text.includes(chain)) {
          nt._isLocal = true;
          results.push(nt);
          break;
        }
      }
    }
    
    return results;
  }

  // Find the single best testimonial to reference in a TEXT template for this
  // prospect. Priority: (1) same/similar business NAME, (2) same subcategory,
  // (3) same main category. Returns a normalized {business_name, comments, url}
  // or null. Loads the testimonial cache if needed.
  async function matchTestimonialForProspect(prospect) {
    if (!testimonialCache) {
      try {
        let response = await fetch(import.meta.env.BASE_URL + 'data/testimonials_slim.json?t=' + Date.now()).catch(() => null);
        if (!response?.ok) response = await fetch(import.meta.env.BASE_URL + 'data/testimonials_cache.json?t=' + Date.now());
        testimonialCache = await response.json();
      } catch (e) { return null; }
    }
    const testimonials = Array.isArray(testimonialCache) ? testimonialCache : (testimonialCache.testimonials || []);
    const normalize = (t) => ({
      business_name: (t.b || t.business_name || t.business || '').replace(/&#x27;/g, "'").replace(/&amp;/g, '&'),
      comments: (t.c || t.comments || t.comment || '').replace(/&#x27;/g, "'").replace(/&amp;/g, '&'),
      url: t.u || t.url || '',
      searchable: t.searchable || '',
    });
    const stop = new Set(['the','and','inc','llc','corp','co','a','of','for','&']);
    const pName = (prospect.name || '').toLowerCase();
    const pWords = pName.replace(/[^a-z0-9 ]/g, ' ').split(/\s+/).filter(w => w.length > 2 && !stop.has(w));
    const subCat = (selectedSubcategory || '').toLowerCase();
    const mainCat = (selectedCategory || '').replace(/^[^\sa-z0-9]+\s*/i, '').toLowerCase();

    let byName = null, bySub = null, byMain = null;
    let nameMatches = 0, subMatches = 0, mainMatches = 0;
    for (const raw of testimonials) {
      const t = normalize(raw);
      if (!t.comments) continue;
      const biz = t.business_name.toLowerCase();
      const hay = (t.searchable || (t.business_name + ' ' + t.comments)).toLowerCase();
      // (1) business-name overlap (2+ meaningful shared words, or 1 if single-word name)
      if (pWords.length) {
        const bWords = biz.replace(/[^a-z0-9 ]/g, ' ').split(/\s+/).filter(w => w.length > 2 && !stop.has(w));
        const common = pWords.filter(w => bWords.includes(w));
        if (common.length >= 2 || (common.length === 1 && pWords.length === 1)) {
          nameMatches++;
          if (!byName) byName = t;
        }
      }
      if (subCat && hay.includes(subCat)) { subMatches++; if (!bySub) bySub = t; }
      if (mainCat && hay.includes(mainCat)) { mainMatches++; if (!byMain) byMain = t; }
    }
    const best = byName || bySub || byMain || null;
    if (!best) return null;
    // Which basis won, and how many similar advertisers we work with (for the
    // vague social-proof phrasing).
    let basis, count, label;
    if (byName) { basis = 'name'; count = nameMatches; label = best.business_name.split(/[-–,(]/)[0].trim(); }
    else if (bySub) { basis = 'sub'; count = subMatches; label = (selectedSubcategory || '').trim(); }
    else { basis = 'main'; count = mainMatches; label = mainCat; }
    return { ...best, _basis: basis, _count: count, _label: label };
  }

  // Full, searchable testimonial list (for the rep to pick a SPECIFIC one in
  // the prospect email — same style as the quote tool; never auto-picked).
  let allEmailTestimonials = [];
  let emailTestimonialsLoaded = false;
  function decodeEnt(str) {
    if (!str) return '';
    const el = document.createElement('textarea');
    el.innerHTML = String(str);
    return el.value.replace(/\s+/g, ' ').trim();
  }
  async function loadAllEmailTestimonials() {
    if (emailTestimonialsLoaded) return;
    try {
      let response = await fetch(import.meta.env.BASE_URL + 'data/testimonials_slim.json?t=' + Date.now()).catch(() => null);
      if (!response?.ok) response = await fetch(import.meta.env.BASE_URL + 'data/testimonials_cache.json?t=' + Date.now());
      const data = await response.json();
      const arr = Array.isArray(data) ? data : (data.testimonials || data.data || []);
      allEmailTestimonials = arr.map((t, i) => ({
        id: t.id != null ? t.id : i,
        business: decodeEnt(t.biz || t.b || t.business || t.business_name || ''),
        comment: decodeEnt(t.c || t.comment || t.comments || ''),
        url: t.u || t.url || '',
        phone: decodeEnt(t.phone || ''),
        addr: decodeEnt(t.addr || ''),
        grocery: decodeEnt(t.grocery || ''),
        custname: decodeEnt(t.custname || ''),
      })).filter(t => t.comment);
      emailTestimonialsLoaded = true;
    } catch (e) {
      console.warn('[Prospect email] testimonials load failed:', e);
    }
  }
  // Open/search/select handlers (state kept per-prospect so multiple cards work).
  function openEmailTestiPicker(prospect) {
    prospect._showTestiPicker = true;
    prospect._testiSearch = prospect._testiSearch || '';
    prospect._testiResults = prospect._testiResults || [];
    prospects = prospects;
    loadAllEmailTestimonials();
  }
  function filterEmailTestimonials(prospect) {
    const term = (prospect._testiSearch || '').trim().toLowerCase();
    if (!term) { prospect._testiResults = []; prospects = prospects; return; }
    prospect._testiResults = allEmailTestimonials.filter(t =>
      t.comment.toLowerCase().includes(term) ||
      t.business.toLowerCase().includes(term)
    ).slice(0, 25);
    prospects = prospects;
  }
  function selectEmailTestimonial(prospect, t) {
    prospect._emailTestimonial = true;
    prospect._emailTestimonialData = {
      business_name: t.business,
      comments: t.comment,
      url: t.url,
      phone: t.phone,
      addr: t.addr,
      grocery: t.grocery,
      custname: t.custname,
    };
    prospect._showTestiPicker = false;
    prospect._testiSearch = '';
    prospect._testiResults = [];
    prospects = prospects;
  }
  function clearEmailTestimonial(prospect) {
    prospect._emailTestimonial = false;
    prospect._emailTestimonialData = null;
    prospect._showTestiPicker = false;
    prospects = prospects;
  }

  // ── TEXT testimonial picker (same UX as email; appends the public PDF/page
  //    link to the Social Proof text). Separate per-prospect state so text and
  //    email pickers don't collide. ─────────────────────────────────────────
  function openTextTestiPicker(prospect) {
    prospect._showTextTestiPicker = true;
    prospect._textTestiSearch = prospect._textTestiSearch || '';
    prospect._textTestiResults = prospect._textTestiResults || [];
    prospects = prospects;
    loadAllEmailTestimonials();
    // Seed results with same name/category matches so the rep sees relevant
    // picks immediately without typing.
    if (!(prospect._textTestiSearch || '').trim()) seedTextTestiResults(prospect);
  }
  function seedTextTestiResults(prospect) {
    const stop = new Set(['the','and','inc','llc','corp','co','a','of','for','&']);
    const pName = (prospect.name || '').toLowerCase();
    const pWords = pName.replace(/[^a-z0-9 ]/g, ' ').split(/\s+/).filter(w => w.length > 2 && !stop.has(w));
    const subCat = (selectedSubcategory || '').toLowerCase();
    const mainCat = (selectedCategory || '').replace(/^[^\sa-z0-9]+\s*/i, '').toLowerCase();
    const rank = (t) => {
      const biz = (t.business || '').toLowerCase();
      const bWords = biz.replace(/[^a-z0-9 ]/g, ' ').split(/\s+/).filter(w => w.length > 2 && !stop.has(w));
      if (pWords.length && pWords.filter(w => bWords.includes(w)).length >= 1) return 3;
      const hay = (biz + ' ' + (t.comment || '')).toLowerCase();
      if (subCat && hay.includes(subCat)) return 2;
      if (mainCat && hay.includes(mainCat)) return 1;
      return 0;
    };
    prospect._textTestiResults = (allEmailTestimonials || [])
      .map(t => ({ t, r: rank(t) }))
      .filter(x => x.r > 0)
      .sort((a, b) => b.r - a.r)
      .slice(0, 25)
      .map(x => x.t);
    prospects = prospects;
  }
  function filterTextTestimonials(prospect) {
    const term = (prospect._textTestiSearch || '').trim().toLowerCase();
    if (!term) { seedTextTestiResults(prospect); return; }
    prospect._textTestiResults = (allEmailTestimonials || []).filter(t =>
      t.comment.toLowerCase().includes(term) ||
      t.business.toLowerCase().includes(term)
    ).slice(0, 25);
    prospects = prospects;
  }
  function selectTextTestimonial(prospect, t) {
    prospect._textTestimonialData = {
      business_name: t.business,
      comments: t.comment,
      url: t.url,
    };
    prospect._showTextTestiPicker = false;
    prospect._textTestiSearch = '';
    prospect._textTestiResults = [];
    prospects = prospects;
  }
  function clearTextTestimonial(prospect) {
    prospect._textTestimonialData = null;
    prospect._showTextTestiPicker = false;
    prospects = prospects;
  }

  let selectedCategory = null;
  let selectedSubcategory = null;
  let userLocation = null;
  let loading = false;
  let error = '';
  let searchInput = '';
  let customSearch = '';
  let storeSearchQuery = '';
  let filteredStoreResults = [];
  let repRegistry = {};
  let inviteRepEmail = '';
  let copiedAddress = '';
  let prospectSort = 'score'; // score, distance, rating, reviews
  
  // Hot Leads filters
  let hotLeadStoreFilter = 'all';
  let hotLeadZoneFilter = 'all';
  let hotLeadCategoryFilter = 'all';
  let hotLeadRepFilter = 'all';
  let hotLeadSearch = '';
  
  // Build store→rep map from registry
  $: storeToRep = (() => {
    const map = {};
    for (const [uid, info] of Object.entries(repRegistry)) {
      const name = info.display_name || '';
      for (const sid of (info.assigned_stores || [])) {
        map[sid] = name;
      }
    }
    return map;
  })();
  
  $: hotLeadStores = [...new Set(hotLeads.map(l => `${l.store_chain} ${l.store_city} (${l.store_id})`))].sort();
  $: hotLeadZones = [...new Set(hotLeads.map(l => (l.store_id || '').match(/\d+[A-Z]/)?.[0] || '').filter(Boolean))].sort();
  $: hotLeadCategories = [...new Set(hotLeads.map(l => l.category).filter(Boolean))].sort();
  $: hotLeadReps = [...new Set(hotLeads.map(l => storeToRep[l.store_id] || 'Unassigned').filter(Boolean))].sort();
  
  $: filteredHotLeads = hotLeads.filter(l => {
    if (hotLeadStoreFilter !== 'all' && !`${l.store_chain} ${l.store_city} (${l.store_id})`.includes(hotLeadStoreFilter)) return false;
    if (hotLeadZoneFilter !== 'all' && !(l.store_id || '').includes(hotLeadZoneFilter)) return false;
    if (hotLeadCategoryFilter !== 'all' && l.category !== hotLeadCategoryFilter) return false;
    if (hotLeadRepFilter !== 'all' && (storeToRep[l.store_id] || 'Unassigned') !== hotLeadRepFilter) return false;
    if (hotLeadSearch) {
      const q = hotLeadSearch.toLowerCase();
      return (l.business_name || '').toLowerCase().includes(q) ||
        (l.address || '').toLowerCase().includes(q) ||
        (l.store_city || '').toLowerCase().includes(q) ||
        (l.category || '').toLowerCase().includes(q);
    }
    return true;
  });

    const CATEGORIES = {
    '🚗 Automotive': ['Auto Parts', 'Auto Repair', 'Body Shop', 'Brakes/Mufflers', 'Car Dealer', 'Car Wash', 'Detailing', 'Glass Repair', 'Motorcycle/Powersports', 'Oil Change', 'RV/Trailer', 'Tires', 'Towing', 'Transmission', 'Window Tint'],
    '💄 Beauty & Wellness': ['Barber', 'Cryotherapy/Recovery', 'Float Spa', 'Gym', 'Hair Salon', 'IV Therapy', 'Lashes/Brows', 'Massage', 'Med Spa', 'Nails', 'Permanent Makeup', 'Pilates', 'Spa', 'Tanning', 'Tattoo/Piercing', 'Waxing', 'Weight Loss', 'Wellness Center', 'Yoga'],
    '👶 Care Centers': ['Adult Care', 'After School', 'Assisted Living', 'Daycare', 'Home Care', 'Memory Care', 'Preschool', 'Senior Living'],
    '🎡 Family Entertainment': ['Amusement/Theme Park', 'Aquarium/Zoo', 'Arcade/FEC', 'Axe Throwing/Bar Games', 'Bounce/Play Center', 'Bowling', 'Climbing Gym', 'Escape Room', 'Go-Karts/Fun Center', 'Golf Courses', 'Golf/Driving Range', 'Indoor Water Park Resort', 'Laser Tag', 'Mini Golf', 'Movie Theater', 'Museum/Kids Museum', 'Party/Event Venue', 'Skating Rink', 'Sports Complex', 'Trampoline Park', 'Water Park'],
    '🏥 Health/Medical': ['Chiropractor', 'Dentist', 'Dermatologist', 'Eye Care', 'Fertility/OBGYN', 'Hearing Aid', 'Mental Health', 'Orthodontist', 'Pediatrician', 'Pharmacy', 'Physical Therapy', 'Podiatrist', 'Primary Care', 'Urgent Care', 'Vet'],
    '🏠 Home Services': ['Appliance Repair', 'Cleaning', 'Concrete/Paving', 'Contractor', 'Electrician', 'Fencing', 'Flooring', 'Garage Door', 'Gutters', 'Handyman', 'HVAC', 'Junk Removal', 'Kitchen/Bath Remodel', 'Landscaping', 'Locksmith', 'Moving', 'Painting', 'Pest Control', 'Plumber', 'Pool/Spa Service', 'Pressure Washing', 'Roofing', 'Security/Alarm', 'Solar', 'Tree Service', 'Windows/Doors'],
    '👦 Kids & Tutoring': ['Camps', 'Cheer/Gymnastics', 'Dance', 'Learning Center', 'Martial Arts', 'Music', 'STEM/Coding', 'Sports', 'Swim Lessons', 'Tutoring', 'General'],
    '🐾 Pet Services': ['Boarding/Kennel', 'Dog Training', 'Doggy Daycare', 'Grooming', 'Mobile Grooming', 'Pet Sitting', 'Pet Store', 'Vet'],
    '👔 Professionals': ['Accountant', 'Bookkeeping', 'Estate Planning', 'Financial', 'Insurance', 'IT Services', 'Lawyer', 'Marketing/Web', 'Mortgage', 'Notary', 'Payroll/HR', 'Printing/Signs', 'Property Management', 'Real Estate', 'Staffing/Recruiting', 'Tax Prep', 'Title/Escrow'],
    '🍽 Restaurants': ['American/Diner', 'Bakery', 'Bar/Pub', 'BBQ', 'Bistro/Fine Dining', 'Boba/Tea', 'Breakfast/Brunch', 'Brewery/Taproom', 'Buffet', 'Burgers', 'Cajun/Creole', 'Catering', 'Chicken', 'Chinese', 'Cocktail Lounge', 'Coffee', 'Deli', 'Dessert/Bakery', 'Donut Shop', 'Fast Food', 'Filipino', 'Food Truck', 'Greek', 'Hawaiian/Poke', 'Hot Dog', 'Ice Cream/Dessert', 'Indian', 'Italian', 'Japanese', 'Juice/Smoothie', 'Korean', 'Mediterranean', 'Mexican', 'Middle Eastern', 'Pho/Noodles', 'Pizza', 'Ramen', 'Salad/Healthy', 'Sandwich Shop', 'Seafood', 'Southern/Soul', 'Steakhouse', 'Sushi', 'Taco Shop', 'Thai', 'Vegan/Vegetarian', 'Vietnamese', 'Winery', 'Wings', 'All'],
    '🛍 Retail': ['Antiques', 'Appliance Store', 'Bike Shop', 'Bookstore', 'Cell Phone', 'Clothing', 'Consignment', 'Craft/Hobby', 'Dispensary', 'Dry Cleaning', 'Florist', 'Furniture', 'Gift Shop', 'Grocery/Market', 'Hardware', 'Health/Supplements', 'Jewelry', 'Liquor', 'Mattress', 'Nutrition/Vitamins', 'Pawn Shop', 'Pet Store', 'Shoe Store', 'Smoke Shop', 'Sporting Goods', 'Thrift/Consignment', 'Toy Store', 'Vape Shop'],

  };

  // Emoji icon for each subcategory. Keyed on the plain subcategory string so
  // CATEGORY_KEYWORDS/search lookups stay intact; the icon is prefixed only at
  // render time. Any subcategory missing here falls back to its parent
  // category's emoji (see subcatIcon()).
  const SUBCAT_ICONS = {
    // Automotive
    'Auto Parts': '🔩', 'Auto Repair': '🔧', 'Body Shop': '🚗', 'Brakes/Mufflers': '🛑', 'Car Dealer': '🏷️', 'Car Wash': '🚿', 'Detailing': '✨', 'Glass Repair': '🪟', 'Motorcycle/Powersports': '🏍️', 'Oil Change': '🛢️', 'RV/Trailer': '🚐', 'Tires': '🛞', 'Towing': '🚛', 'Transmission': '⚙️', 'Window Tint': '🕶️',
    // Beauty & Wellness
    'Barber': '💈', 'Cryotherapy/Recovery': '🧊', 'Float Spa': '🛁', 'Gym': '🏋️', 'Hair Salon': '💇', 'IV Therapy': '💉', 'Lashes/Brows': '👁️', 'Massage': '💆', 'Med Spa': '💎', 'Nails': '💅', 'Permanent Makeup': '💄', 'Pilates': '🤸', 'Spa': '🧖', 'Tanning': '🌞', 'Tattoo/Piercing': '🎨', 'Waxing': '🕯️', 'Weight Loss': '⚖️', 'Wellness Center': '🌿', 'Yoga': '🧘',
    // Care Centers
    'Adult Care': '🧑‍🦽', 'After School': '🎒', 'Assisted Living': '🏘️', 'Daycare': '🧸', 'Home Care': '🏡', 'Memory Care': '🧠', 'Preschool': '🖍️', 'Senior Living': '👵',
    // Family Entertainment
    'Amusement/Theme Park': '🎢', 'Aquarium/Zoo': '🐠', 'Arcade/FEC': '🕹️', 'Axe Throwing/Bar Games': '🪓', 'Bounce/Play Center': '🤾', 'Bowling': '🎳', 'Climbing Gym': '🧗', 'Escape Room': '🔐', 'Go-Karts/Fun Center': '🏎️', 'Golf Courses': '⛳', 'Golf/Driving Range': '🏌️', 'Indoor Water Park Resort': '🏨', 'Laser Tag': '🔫', 'Mini Golf': '🏌️', 'Movie Theater': '🎬', 'Museum/Kids Museum': '🏛️', 'Party/Event Venue': '🎉', 'Skating Rink': '⛸️', 'Sports Complex': '🏟️', 'Trampoline Park': '🤸', 'Water Park': '🌊',
    // Health/Medical
    'Chiropractor': '🦴', 'Dentist': '🦷', 'Dermatologist': '🧴', 'Eye Care': '👓', 'Fertility/OBGYN': '🤰', 'Hearing Aid': '👂', 'Mental Health': '🧠', 'Orthodontist': '😬', 'Pediatrician': '🧒', 'Pharmacy': '💊', 'Physical Therapy': '🤕', 'Podiatrist': '🦶', 'Primary Care': '🩺', 'Urgent Care': '🚑', 'Vet': '🐾',
    // Home Services
    'Appliance Repair': '🔌', 'Cleaning': '🧹', 'Concrete/Paving': '🧱', 'Contractor': '👷', 'Electrician': '⚡', 'Fencing': '🪵', 'Flooring': '🪟', 'Garage Door': '🚪', 'Gutters': '🌧️', 'Handyman': '🔨', 'HVAC': '❄️', 'Junk Removal': '🗑️', 'Kitchen/Bath Remodel': '🛁', 'Landscaping': '🌳', 'Locksmith': '🔑', 'Moving': '📦', 'Painting': '🎨', 'Pest Control': '🐜', 'Plumber': '🚰', 'Pool/Spa Service': '🏊', 'Pressure Washing': '💦', 'Roofing': '🏠', 'Security/Alarm': '🚨', 'Solar': '☀️', 'Tree Service': '🌲', 'Windows/Doors': '🪟',
    // Kids & Tutoring
    'Camps': '🏕️', 'Cheer/Gymnastics': '🤸', 'Dance': '💃', 'Learning Center': '📚', 'Martial Arts': '🥋', 'Music': '🎵', 'STEM/Coding': '💻', 'Sports': '⚽', 'Swim Lessons': '🏊', 'Tutoring': '✏️', 'General': '🎓',
    // Pet Services
    'Boarding/Kennel': '🏠', 'Dog Training': '🦮', 'Doggy Daycare': '🐕', 'Grooming': '✂️', 'Mobile Grooming': '🚐', 'Pet Sitting': '🐈', 'Pet Store': '🦴',
    // Professionals
    'Accountant': '📊', 'Bookkeeping': '📒', 'Estate Planning': '📜', 'Financial': '💰', 'Insurance': '🛡️', 'IT Services': '💻', 'Lawyer': '⚖️', 'Marketing/Web': '📣', 'Mortgage': '🏦', 'Notary': '🖊️', 'Payroll/HR': '👥', 'Printing/Signs': '🖨️', 'Property Management': '🏢', 'Real Estate': '🏡', 'Staffing/Recruiting': '🤝', 'Tax Prep': '🧾', 'Title/Escrow': '📑',
    // Restaurants
    'American/Diner': '🍳', 'Bakery': '🥐', 'Bar/Pub': '🍺', 'BBQ': '🍖', 'Bistro/Fine Dining': '🍷', 'Boba/Tea': '🧋', 'Breakfast/Brunch': '🥞', 'Brewery/Taproom': '🍻', 'Buffet': '🍽️', 'Burgers': '🍔', 'Cajun/Creole': '🦞', 'Catering': '🎪', 'Chicken': '🍗', 'Chinese': '🥡', 'Cocktail Lounge': '🍸', 'Coffee': '☕', 'Deli': '🥪', 'Dessert/Bakery': '🧁', 'Donut Shop': '🍩', 'Fast Food': '🍟', 'Filipino': '🍲', 'Food Truck': '🚚', 'Greek': '🥙', 'Hawaiian/Poke': '🍍', 'Hot Dog': '🌭', 'Ice Cream/Dessert': '🍦', 'Indian': '🍛', 'Italian': '🍝', 'Japanese': '🍱', 'Juice/Smoothie': '🥤', 'Korean': '🍚', 'Mediterranean': '🫒', 'Mexican': '🌮', 'Middle Eastern': '🧆', 'Pho/Noodles': '🍜', 'Pizza': '🍕', 'Ramen': '🍥', 'Salad/Healthy': '🥗', 'Sandwich Shop': '🥪', 'Seafood': '🦐', 'Southern/Soul': '🍗', 'Steakhouse': '🥩', 'Sushi': '🍣', 'Taco Shop': '🌮', 'Thai': '🍲', 'Vegan/Vegetarian': '🥦', 'Vietnamese': '🍜', 'Winery': '🍇', 'Wings': '🍗', 'All': '🍴',
    // Retail
    'Antiques': '🕰️', 'Appliance Store': '🔌', 'Bike Shop': '🚲', 'Bookstore': '📖', 'Cell Phone': '📱', 'Clothing': '👗', 'Consignment': '👚', 'Craft/Hobby': '🧵', 'Dispensary': '🌿', 'Dry Cleaning': '👔', 'Florist': '💐', 'Furniture': '🛋️', 'Gift Shop': '🎁', 'Grocery/Market': '🛒', 'Hardware': '🔨', 'Health/Supplements': '💊', 'Jewelry': '💍', 'Liquor': '🍾', 'Mattress': '🛏️', 'Nutrition/Vitamins': '🥛', 'Pawn Shop': '💵', 'Shoe Store': '👟', 'Smoke Shop': '🚬', 'Sporting Goods': '🏈', 'Thrift/Consignment': '♻️', 'Toy Store': '🧸', 'Vape Shop': '💨',
  };

  // Resolve a subcategory's icon, falling back to the parent category's emoji
  // (first glyph of the CATEGORIES key) when no specific icon exists.
  function subcatIcon(sub, parentCat) {
    if (SUBCAT_ICONS[sub]) return SUBCAT_ICONS[sub];
    const m = (parentCat || '').match(/^(\p{Emoji}\uFE0F?(?:\u200D\p{Emoji})*)/u);
    return m ? m[1] : '📍';
  }

  const CATEGORY_KEYWORDS = {
    'Mexican': 'mexican restaurant',
    'Pizza': 'pizza restaurant',
    'Coffee': 'coffee cafe',
    'Sushi': 'sushi restaurant',
    'Fast Food': 'fast food restaurant',
    'Chinese': 'chinese restaurant',
    'Thai': 'thai restaurant',
    'Indian': 'indian restaurant',
    'BBQ': 'bbq restaurant',
    'Italian': 'italian restaurant',
    'Bakery': 'bakery',
    'Bar/Pub': 'bar pub',
    'Burgers': 'burger hamburger restaurant',
    'All': 'restaurant',
    'Oil Change': 'oil change',
    'Car Wash': 'car wash',
    'Auto Repair': 'auto repair',
    'Tires': 'tire shop',
    'Car Dealer': 'car dealer',
    'Body Shop': 'body shop',
    'Transmission': 'transmission repair',
    'Hair Salon': 'hair salon',
    'Barber': 'barber',
    'Nails': 'nail salon',
    'Spa': 'spa massage',
    'Gym': 'gym fitness',
    'Yoga': 'yoga studio',
    'Tanning': 'tanning salon',
    'Dentist': 'dentist',
    'Chiropractor': 'chiropractor',
    'Eye Care': 'optometrist eye care',
    'Vet': 'veterinarian',
    'Physical Therapy': 'physical therapy',
    'Urgent Care': 'urgent care',
    'Pharmacy': 'pharmacy',
    'Plumber': 'plumber',
    'Electrician': 'electrician',
    'HVAC': 'hvac',
    'Roofing': 'roofing',
    'Landscaping': 'landscaping',
    'Cleaning': 'cleaning service',
    'Contractor': 'contractor',
    'Pest Control': 'pest control',
    'Sandwich Shop': 'sandwich shop sub shop deli',
    'Breakfast/Brunch': 'breakfast brunch restaurant',
    'Seafood': 'seafood restaurant',
    'Mediterranean': 'mediterranean restaurant',
    'Korean': 'korean restaurant',
    'Vietnamese': 'vietnamese pho restaurant',
    'Wings': 'wings restaurant',
    'Ice Cream/Dessert': 'ice cream dessert shop',
    'Juice/Smoothie': 'juice smoothie bar',
    'Detailing': 'auto detailing',
    'Towing': 'towing service',
    'Glass Repair': 'auto glass repair',
    'Med Spa': 'med spa aesthetics',
    'Lashes/Brows': 'lash brow salon',
    'Tattoo/Piercing': 'tattoo piercing shop',
    'Massage': 'massage therapist',
    'Dermatologist': 'dermatologist skin care',
    'Pediatrician': 'pediatrician',
    'Mental Health': 'therapist counselor mental health',
    'Hearing Aid': 'hearing aid audiologist',
    'Painting': 'house painting painter',
    'Garage Door': 'garage door repair',
    'Fencing': 'fence company fencing',
    'Moving': 'moving company movers',
    'Thrift/Consignment': 'thrift store consignment',
    'Gift Shop': 'gift shop',
    'Smoke Shop': 'smoke shop vape',
    'Hardware': 'hardware store',
    'Tax Prep': 'tax preparation',
    'Notary': 'notary public',
    'Printing/Signs': 'print shop sign shop',
    'Grooming': 'pet grooming dog grooming',
    'Boarding/Kennel': 'pet boarding kennel',
    'Dog Training': 'dog training obedience',
    'Pet Sitting': 'pet sitting dog walking',
    'Catering': 'catering service',
    'Food Truck': 'food truck',
    'Brewery/Taproom': 'brewery taproom',
    'Winery': 'winery tasting room',
    'Donut Shop': 'donut shop',
    'Deli': 'deli delicatessen',
    'Dry Cleaning': 'dry cleaner laundry',
    'Trampoline Park': 'trampoline park indoor trampoline jump park',
    'Bowling': 'bowling alley bowling center',
    'Arcade/FEC': 'arcade family entertainment center game room barcade',
    'Mini Golf': 'mini golf miniature golf putt putt',
    'Laser Tag': 'laser tag laser arena',
    'Escape Room': 'escape room escape game',
    'Skating Rink': 'roller skating ice skating rink skate',
    'Bounce/Play Center': 'bounce house indoor playground play center kids play',
    'Movie Theater': 'movie theater cinema',
    'Golf/Driving Range': 'golf course driving range topgolf golf simulator',
    'Golf Courses': 'golf course country club',
    'Go-Karts/Fun Center': 'go kart go-kart fun center family fun park',
    'Axe Throwing/Bar Games': 'axe throwing pool hall billiards dart bar entertainment',
    'Water Park': 'water park aquatic center wave pool splash pad',
    'Indoor Water Park Resort': 'indoor water park resort great wolf lodge water park hotel',
    'Amusement/Theme Park': 'amusement park theme park fun park',
    'Aquarium/Zoo': 'aquarium zoo wildlife park',
    'Museum/Kids Museum': 'children museum kids museum science museum discovery center',
    'Sports Complex': 'sports complex batting cages indoor sports facility sportsplex',
    'Climbing Gym': 'rock climbing gym indoor climbing bouldering',
    'Party/Event Venue': 'party venue event venue kids birthday party place',
    // Restaurants / Food & Drink
    'American/Diner': 'american restaurant diner',
    'Bistro/Fine Dining': 'fine dining restaurant bistro upscale',
    'Boba/Tea': 'boba tea bubble tea shop',
    'Buffet': 'buffet restaurant all you can eat',
    'Cajun/Creole': 'cajun creole restaurant crawfish',
    'Chicken': 'fried chicken restaurant rotisserie chicken',
    'Cocktail Lounge': 'cocktail lounge bar',
    'Dessert/Bakery': 'dessert shop bakery cake',
    'Filipino': 'filipino restaurant',
    'Greek': 'greek restaurant',
    'Hawaiian/Poke': 'hawaiian poke bowl restaurant',
    'Hot Dog': 'hot dog restaurant',
    'Japanese': 'japanese restaurant',
    'Middle Eastern': 'middle eastern restaurant halal',
    'Pho/Noodles': 'pho noodle house restaurant',
    'Ramen': 'ramen restaurant',
    'Salad/Healthy': 'salad healthy restaurant bowls',
    'Southern/Soul': 'soul food southern restaurant',
    'Steakhouse': 'steakhouse steak restaurant',
    'Taco Shop': 'taco shop taqueria',
    'Vegan/Vegetarian': 'vegan vegetarian restaurant plant based',
    // Automotive
    'Auto Parts': 'auto parts store',
    'Brakes/Mufflers': 'brake repair muffler shop',
    'Motorcycle/Powersports': 'motorcycle powersports dealer',
    'RV/Trailer': 'rv trailer dealer repair',
    'Window Tint': 'window tint auto tinting',
    // Beauty & Wellness
    'Cryotherapy/Recovery': 'cryotherapy recovery wellness',
    'Float Spa': 'float spa sensory deprivation tank',
    'IV Therapy': 'iv therapy iv hydration drip',
    'Permanent Makeup': 'permanent makeup microblading',
    'Pilates': 'pilates studio',
    'Waxing': 'waxing salon hair removal',
    'Weight Loss': 'weight loss clinic',
    'Wellness Center': 'wellness center holistic health',
    // Care Centers
    'Home Care': 'home care in home caregiver senior',
    'Memory Care': 'memory care alzheimer dementia',
    'Preschool': 'preschool early learning',
    'Senior Living': 'senior living retirement community',
    // Health/Medical
    'Fertility/OBGYN': 'obgyn fertility clinic womens health',
    'Orthodontist': 'orthodontist braces invisalign',
    'Podiatrist': 'podiatrist foot doctor',
    'Primary Care': 'primary care family medicine doctor',
    // Home Services
    'Appliance Repair': 'appliance repair service',
    'Concrete/Paving': 'concrete paving driveway contractor',
    'Flooring': 'flooring carpet tile hardwood',
    'Gutters': 'gutter installation repair',
    'Handyman': 'handyman service',
    'Junk Removal': 'junk removal hauling',
    'Kitchen/Bath Remodel': 'kitchen bath remodel remodeling',
    'Locksmith': 'locksmith',
    'Pool/Spa Service': 'pool service pool cleaning spa',
    'Pressure Washing': 'pressure washing power washing',
    'Security/Alarm': 'home security alarm system',
    'Solar': 'solar installer solar panels',
    'Tree Service': 'tree service arborist tree removal',
    'Windows/Doors': 'window door replacement installation',
    // Kids & Tutoring
    'Cheer/Gymnastics': 'gymnastics cheer tumbling gym kids',
    'Learning Center': 'learning center tutoring kids education',
    'STEM/Coding': 'stem coding robotics classes kids',
    'Swim Lessons': 'swim lessons swim school',
    // Pet Services
    'Doggy Daycare': 'doggy daycare dog daycare',
    'Mobile Grooming': 'mobile pet grooming mobile dog grooming',
    // Professionals
    'Bookkeeping': 'bookkeeping bookkeeper',
    'Estate Planning': 'estate planning attorney',
    'IT Services': 'it services managed it computer repair business',
    'Marketing/Web': 'marketing agency web design',
    'Payroll/HR': 'payroll hr services',
    'Property Management': 'property management company',
    'Staffing/Recruiting': 'staffing agency recruiting',
    'Title/Escrow': 'title company escrow',
    // Retail
    'Antiques': 'antique store',
    'Appliance Store': 'appliance store',
    'Bike Shop': 'bike shop bicycle store',
    'Bookstore': 'bookstore books',
    'Consignment': 'consignment shop',
    'Craft/Hobby': 'craft store hobby store',
    'Grocery/Market': 'grocery store market',
    'Health/Supplements': 'health food supplements store',
    'Mattress': 'mattress store',
    'Nutrition/Vitamins': 'nutrition vitamins supplement store',
    'Pawn Shop': 'pawn shop',
    'Shoe Store': 'shoe store',
    'Sporting Goods': 'sporting goods store',
    'Toy Store': 'toy store',
    'Vape Shop': 'vape shop e cigarette'
  };

  onMount(async () => {
    try {
      const [storesRes, leadsRes, repRes] = await Promise.all([
        fetch(import.meta.env.BASE_URL + 'data/stores.json?t=' + Date.now()),
        fetch(import.meta.env.BASE_URL + 'data/hot_leads.json?t=' + Date.now()),
        fetch(import.meta.env.BASE_URL + 'data/rep_registry.json?t=' + Date.now()).catch(() => ({ json: () => ({}) }))
      ]);
      allStores = await storesRes.json();
      repRegistry = await repRes.json().catch(() => ({}));
      
      // If user location was shared from Rates tab, auto-populate nearby stores
      const sharedLoc2 = $sharedUserLocation;
      if (sharedLoc2 && sharedLoc2.lat && sharedLoc2.lng && nearbyStores.length === 0 && view === 'main') {
        userLocation = sharedLoc2;
        const withDistances = allStores
          .map(store => ({
            ...store,
            distance: calculateDistance(sharedLoc2.lat, sharedLoc2.lng, store.latitude, store.longitude)
          }))
          .filter(s => s.distance <= 25)
          .sort((a, b) => a.distance - b.distance)
          .slice(0, 10);
        if (withDistances.length > 0) {
          nearbyStores = withDistances;
          view = 'nearby-stores';
        }
      }
      
      // Load hot leads - scoped to stores rep has sold at, filtered by current cycle
      let allLeadsData = await leadsRes.json();
      
      // Load contracts to find which stores this rep has sold at
      let repStoreIds = new Set();
      try {
        const contractsRes = await fetch(import.meta.env.BASE_URL + 'data/contracts.json?t=' + Date.now());
        const contractsData = await contractsRes.json();
        const contracts = contractsData.contracts || [];
        const rn = ($user?.name || '').toLowerCase();
        const isManager = rn.includes('tyler') || rn.includes('rick') || $user?.role === 'manager';
        
        if (isManager) {
          // Managers see all leads
          repStoreIds = null; // null = no filter
        } else {
          // Find stores where this rep has sold
          for (const c of contracts) {
            const rep = (c.sales_rep || '').toLowerCase();
            if (rep.includes(rn.split(' ')[0])) {
              const chain = (c.store_name || '').trim();
              const num = (c.store_number || '').trim();
              const zone = (c.zone || '').trim();
              if (chain && num) {
                // Match to stores.json format: find StoreName that contains the store number
                const matched = allStores.find(s => 
                  s.StoreName && s.StoreName.includes(num) && 
                  s.GroceryChain && s.GroceryChain.toLowerCase().includes(chain.toLowerCase().split(' ')[0])
                );
                if (matched) repStoreIds.add(matched.StoreName);
              }
            }
          }
        }
      } catch (err) {
        console.error('Error loading contracts for rep stores:', err);
        repStoreIds = null; // fallback: show all
      }
      
      // Determine current selling cycle
      // Cycle schedule: B selling until Apr 11, then C selling from Apr 11
      // Install dates (7th): A=Jan/Apr/Jul/Oct, B=Feb/May/Aug/Nov, C=Mar/Jun/Sep/Dec
      // Selling: A install → C sell, B install → A sell, C install → B sell
      const now = new Date();
      const month = now.getMonth(); // 0-indexed
      const day = now.getDate();
      const cycleMap = ['A','B','C'];
      // Current install cycle based on month
      const installIdx = month % 3; // 0=A, 1=B, 2=C
      const installCycle = cycleMap[installIdx];
      // Before the 11th = previous selling cycle, after 11th = current selling cycle
      // Selling cycle: A install→C sell, B install→A sell, C install→B sell
      const sellMap = { 'A': 'C', 'B': 'A', 'C': 'B' };
      let currentSellingCycle;
      if (day < 11) {
        // Still on previous cycle's selling
        const prevMonth = (month + 11) % 12;
        const prevInstall = cycleMap[prevMonth % 3];
        currentSellingCycle = sellMap[prevInstall];
      } else {
        currentSellingCycle = sellMap[installCycle];
      }
      
      // Filter stores by current cycle
      const cycleStores = new Set(
        allStores.filter(s => s.Cycle === currentSellingCycle).map(s => s.StoreName)
      );
      
      // Hot Leads exclude Call-In Leads (those get their own always-on section)
      const hotLeadPool = allLeadsData.filter(l => l.category !== 'Call-In Lead');
      // Filter hot leads: rep's stores + current cycle
      if (repStoreIds === null) {
        // Manager: show all leads for current cycle stores
        hotLeads = hotLeadPool.filter(l => !l.store_id || cycleStores.has(l.store_id));
      } else if (repStoreIds.size > 0) {
        // Rep: show leads for their stores that are in current cycle
        const repCycleStores = new Set([...repStoreIds].filter(id => cycleStores.has(id)));
        hotLeads = hotLeadPool.filter(l => !l.store_id || repCycleStores.has(l.store_id));
      } else {
        hotLeads = []; // No stores found for this rep
      }
      
      console.log(`Hot Leads: ${hotLeads.length} leads, Selling Cycle: ${currentSellingCycle}, Rep stores: ${repStoreIds === null ? 'all (manager)' : repStoreIds.size}`);

      // Call-In Leads: inbound, time-sensitive — ALWAYS shown regardless of cycle.
      // ASSIGNMENT MODEL: a call-in lead is hidden from a rep until Tyler/Rick
      // assigns it to them. Tyler + Rick always see every call-in lead.
      allCallInLeads = allLeadsData
        .filter(l => l.category === 'Call-In Lead')
        .sort((a, b) => (b.generated_at || '').localeCompare(a.generated_at || ''));
      await loadCallInAssignments();
      applyCallInVisibility();
      buildRepRoster();
      console.log(`Call-In Leads (visible): ${callInLeads.length} of ${allCallInLeads.length}`);
      
      loadSavedProspects();
    } catch (err) {
      error = 'Failed to load data';
      console.error(err);
    }
  });

  // Detect stores with dummy/state-center coordinates
  // States outside OR/WA/CA got a single geocode point per state
  function isBadCoords(lat, lng) {
    if (!lat || !lng) return true;
    // Check if many stores share this exact coord (dummy data)
    const matching = allStores.filter(s => 
      Math.abs((s.latitude || 0) - lat) < 0.01 && 
      Math.abs((s.longitude || 0) - lng) < 0.01
    );
    return matching.length > 10; // More than 10 stores at same spot = dummy coords
  }

  // Svelte action: renders a mini Leaflet map showing prospect + selected store + nearby stores
  function initMiniMap(node, params) {
    const { prospect, store } = params;
    const pLat = prospect.lat;
    const pLng = prospect.lng;
    const sLat = store?.latitude || store?.Latitude;
    const sLng = store?.longitude || store?.Longitude;

    const map = L.map(node, {
      center: [pLat, pLng],
      zoom: 13,
      zoomControl: true,
      attributionControl: false,
      dragging: true,
      scrollWheelZoom: false,
    });

    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 19,
    }).addTo(map);

    // Prospect marker (red)
    L.circleMarker([pLat, pLng], {
      radius: 10, fillColor: '#CC0000', color: '#fff', weight: 2, fillOpacity: 0.9,
    }).addTo(map).bindPopup(`<strong>${prospect.name}</strong><br><span style="font-size:12px;">${prospect.address || ''}</span>`).openPopup();

    const bounds = [[pLat, pLng]];

    // Selected store marker (blue) + distance line
    if (sLat && sLng) {
      L.circleMarker([sLat, sLng], {
        radius: 12, fillColor: '#1a73e8', color: '#fff', weight: 3, fillOpacity: 0.9,
      }).addTo(map).bindPopup(`<strong>🏪 ${store.GroceryChain || ''}</strong><br><span style="font-size:12px;">${store.StoreName || ''}<br>${store.Address || ''}, ${store.City || ''}</span><br><span style="font-size:11px;color:#666;">Cycle ${store.Cycle || '?'} · ${store['Case Count'] || '?'} cases</span>`);

      // Dashed line between store and prospect
      L.polyline([[sLat, sLng], [pLat, pLng]], {
        color: '#CC0000', weight: 2, dashArray: '8, 6', opacity: 0.7,
      }).addTo(map);

      // Distance label at midpoint
      const midLat = (pLat + sLat) / 2;
      const midLng = (pLng + sLng) / 2;
      const dist = calculateDistance(pLat, pLng, sLat, sLng);
      L.marker([midLat, midLng], {
        icon: L.divIcon({
          className: 'distance-label',
          html: `<div style="background:#fff;border:1px solid #ccc;border-radius:8px;padding:2px 8px;font-size:12px;font-weight:700;color:#CC0000;white-space:nowrap;box-shadow:0 1px 3px rgba(0,0,0,0.2);">${dist.toFixed(1)} mi</div>`,
          iconSize: [60, 24],
          iconAnchor: [30, 12],
        }),
      }).addTo(map);

      bounds.push([sLat, sLng]);
    }

    // Nearby stores (green, smaller) — within 10mi of the prospect
    const selectedName = store?.StoreName || '';
    const nearby = allStores.filter(s => {
      if (s.StoreName === selectedName) return false;
      const lat = s.latitude || s.Latitude;
      const lng = s.longitude || s.Longitude;
      if (!lat || !lng) return false;
      const d = calculateDistance(pLat, pLng, lat, lng);
      return d <= 10;
    }).sort((a, b) => {
      const dA = calculateDistance(pLat, pLng, a.latitude || a.Latitude, a.longitude || a.Longitude);
      const dB = calculateDistance(pLat, pLng, b.latitude || b.Latitude, b.longitude || b.Longitude);
      return dA - dB;
    }).slice(0, 15);

    nearby.forEach(s => {
      const lat = s.latitude || s.Latitude;
      const lng = s.longitude || s.Longitude;
      const d = calculateDistance(pLat, pLng, lat, lng);
      L.circleMarker([lat, lng], {
        radius: 7, fillColor: '#2e7d32', color: '#fff', weight: 1.5, fillOpacity: 0.75,
      }).addTo(map).bindPopup(`<strong>🏪 ${s.GroceryChain || ''}</strong><br><span style="font-size:12px;">${s.StoreName || ''}<br>${s.Address || ''}, ${s.City || ''}</span><br><span style="font-size:11px;color:#666;">Cycle ${s.Cycle || '?'} · ${s['Case Count'] || '?'} cases · ${d.toFixed(1)} mi</span>`);
      bounds.push([lat, lng]);
    });

    // Fit all markers in view
    if (bounds.length > 1) {
      map.fitBounds(bounds, { padding: [40, 40], maxZoom: 14 });
    }

    return {
      destroy() {
        map.remove();
      }
    };
  }

  function calculateDistance(lat1, lon1, lat2, lon2) {
    const R = 3959; // Earth radius in miles
    const dLat = (lat2 - lat1) * Math.PI / 180;
    const dLon = (lon2 - lon1) * Math.PI / 180;
    const a = Math.sin(dLat/2) * Math.sin(dLat/2) +
             Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
             Math.sin(dLon/2) * Math.sin(dLon/2);
    const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
    return R * c;
  }

  function startNearMeSearch() {
    error = '';
    loading = true;

    if (!navigator.geolocation) {
      error = 'Geolocation not supported';
      loading = false;
      return;
    }

    navigator.geolocation.getCurrentPosition(
      (pos) => {
        userLocation = { lat: pos.coords.latitude, lng: pos.coords.longitude };
        
        // Save last GPS location for this rep (used by territory map beacons)
        try {
          const repName = $user?.contract_name || $user?.display_name || $user?.name || 'Unknown';
          const repLocations = JSON.parse(localStorage.getItem('repLastLocations') || '{}');
          repLocations[repName] = { lat: pos.coords.latitude, lng: pos.coords.longitude, timestamp: new Date().toISOString() };
          localStorage.setItem('repLastLocations', JSON.stringify(repLocations));
        } catch (e) { /* ignore */ }
        
        // Find 10 nearest stores
        const withDistances = allStores
          .map(store => ({
            ...store,
            distance: calculateDistance(userLocation.lat, userLocation.lng, store.latitude, store.longitude)
          }))
          .filter(s => s.distance <= 25) // Within 25 miles
          .sort((a, b) => a.distance - b.distance)
          .slice(0, 10);

        if (withDistances.length > 0) {
          nearbyStores = withDistances;
          view = 'nearby-stores';
          // Share with other tabs (Rates, Map)
          sharedNearbyStores.set(withDistances);
          sharedUserLocation.set(userLocation);
        } else {
          error = 'No stores found within 25 miles';
        }
        loading = false;
      },
      (err) => {
        error = 'Enable location services to use Near Me';
        loading = false;
      }
    );
  }

  const PLACES_KEY_PS = 'AIzaSyBoslNJj8aO6wkQOfkH9e4qTVJZ-G9nOuA';

  async function lookupStorePhone(store) {
    if (!store || store._phone || store._phoneLoading) return;
    store._phoneLoading = true;
    selectedStore = selectedStore; // trigger reactivity
    try {
      const query = `${store.GroceryChain} ${store.Address} ${store.City} ${store.State}`;
      const res = await fetch('https://places.googleapis.com/v1/places:searchText', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json', 'X-Goog-Api-Key': PLACES_KEY_PS,
          'X-Goog-FieldMask': 'places.nationalPhoneNumber,places.internationalPhoneNumber' },
        body: JSON.stringify({ textQuery: query, maxResultCount: 1 })
      });
      const data = await res.json();
      store._phone = data.places?.[0]?.nationalPhoneNumber || data.places?.[0]?.internationalPhoneNumber || '';
    } catch { store._phone = ''; }
    store._phoneLoading = false;
    selectedStore = selectedStore; // trigger reactivity
  }

  function selectStore(store) {
    selectedStore = store;
    sharedSelectedStore.set(store);
    lookupStorePhone(store);
    checkStoreTestimonial();
    view = 'categories';
    // Looking at a store (opening Prospect Store) counts as a search per manager spec.
    try {
      logActivity('store_view', {
        rep: $user?.name || 'Unknown',
        store: store?.StoreName || '',
        openTarget: 'prospect-store',
      });
    } catch {}
  }

  function selectCategory(cat) {
    selectedCategory = cat;
    view = 'subcategories';
  }

  function promptForCredentials() {
    if (!selectedStore) return;
    
    // Get user from store
    const currentUser = localStorage.getItem('impro_user');
    if (!currentUser) {
      alert('Please log in first');
      return;
    }
    
    const user = JSON.parse(currentUser);
    pendingStoreId = selectedStore.StoreName;
    
    // Get credentials from session (set during login)
    const sessionCreds = sessionStorage.getItem('indoormedia_credentials');
    if (!sessionCreds) {
      alert('Session expired. Please log in again.');
      return;
    }
    
    const creds = JSON.parse(sessionCreds);
    roogleEmail = creds.email;
    rooglePassword = creds.password;
    submitCredentialsAndLoad();
  }

  async function submitCredentialsAndLoad() {
    if (!roogleEmail || !rooglePassword) {
      customerLoadMessage = '❌ Email and password required';
      return;
    }

    loadingCustomers = true;
    customerLoadMessage = 'Loading customers from Roogle...';
    showCredentialsModal = false;
    
    // Save credentials to localStorage for future use
    localStorage.setItem('roogleCredentials', JSON.stringify({
      email: roogleEmail,
      password: rooglePassword
    }));
    
    try {
      let data = null;
      
      // Try local server first (if running)
      try {
        const localResponse = await Promise.race([
          fetch('http://localhost:3001/api/roogle-scraper', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ 
              storeId: pendingStoreId,
              email: roogleEmail,
              password: rooglePassword
            })
          }),
          new Promise((_, reject) => setTimeout(() => reject(new Error('timeout')), 5000))
        ]);
        
        if (localResponse.ok) {
          data = await localResponse.json();
          console.log('✅ Using local Roogle server data');
        }
      } catch (localError) {
        // Local server not available or timed out, use Vercel demo API
        console.log('Local server not available, using demo data');
      }
      
      // If local server failed, use Vercel demo API
      if (!data) {
        const vercelResponse = await fetch(import.meta.env.BASE_URL + 'api/roogle-scraper', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ 
            storeId: pendingStoreId,
            email: roogleEmail,
            password: rooglePassword
          })
        });
        
        if (!vercelResponse.ok) {
          // Silently use demo data even on error
          console.log('Demo data (no live API)');
          data = {
            success: true,
            storeId: pendingStoreId,
            current: [{ businessName: "Demo Data", status: "Active", price: "Demo", category: "Demo" }],
            past: [],
            all: [{ businessName: "Demo Data", status: "Active", price: "Demo", category: "Demo" }]
          };
        } else {
          data = await vercelResponse.json();
        }
      }
      
      if (!data.success && !data.current) {
        throw new Error(data.error || 'Failed to load customers');
      }
      
      // Add current customers to savedProspects (Clients tab)
      data.current?.forEach(customer => {
        if (!savedProspects.find(p => p.name === customer.businessName)) {
          savedProspects.push({
            id: `${pendingStoreId}-${customer.businessName}`,
            name: customer.businessName,
            category: customer.category || 'Active Contract',
            status: 'active',
            notes: `${customer.contractType} - ${customer.price}`,
            savedAt: new Date().toISOString()
          });
        }
      });
      
      // Add all customers to prospects (Prospects tab)
      data.all?.forEach(customer => {
        if (!prospects.find(p => p.name === customer.businessName)) {
          prospects.push({
            id: `${pendingStoreId}-${customer.businessName}`,
            name: customer.businessName,
            address: selectedStore.City + ', ' + selectedStore.State,
            category: customer.category || customer.status,
            phone: '',
            email: '',
            website: '',
            rating: 0,
            reviews: 0,
            _showNotes: false,
            _showEmail: false,
            _showScript: false
          });
        }
      });
      
      savedProspects = [...savedProspects];
      prospects = [...prospects];
      persistProspects();
      
      // Store loaded customers for display
      loadedCustomers = {
        current: data.current || [],
        past: data.past || []
      };
      
      customerLoadMessage = `✅ Loaded ${data.current?.length || 0} active + ${data.past?.length || 0} past customers`;
      
      // Clear credentials after use
      roogleEmail = '';
      rooglePassword = '';
      pendingStoreId = null;
      
      setTimeout(() => {
        customerLoadMessage = '';
      }, 3000);
      
    } catch (err) {
      console.error('Roogle load failed:', err);
      customerLoadMessage = `❌ Error: ${err.message}`;
    } finally {
      loadingCustomers = false;
    }
  }

  function closeCredentialsModal() {
    showCredentialsModal = false;
    roogleEmail = '';
    rooglePassword = '';
    pendingStoreId = null;
  }

  // Force a fresh Google search for the currently-shown results, bypassing
  // (and updating) the cache. Wired to the "Refresh from Google" button.
  async function refreshProspectSearch() {
    const keyword = lastSearchKeyword || CATEGORY_KEYWORDS[selectedSubcategory] || selectedSubcategory;
    if (!selectedStore || !keyword) return;
    loading = true;
    error = '';
    try {
      const results = await searchGooglePlaces(selectedStore.latitude, selectedStore.longitude, keyword, { force: true });
      prospects = results;
    } catch (err) {
      console.error('Refresh search failed:', err);
      error = 'Refresh failed. Try again.';
    } finally {
      loading = false;
    }
  }

  async function searchCustom() {
    if (!customSearch.trim()) return;
    loading = true;
    error = '';
    selectedSubcategory = customSearch.trim();

    try {
      const results = await searchGooglePlaces(selectedStore.latitude, selectedStore.longitude, customSearch.trim());
      prospects = results;
      trackSearch(selectedCategory, customSearch.trim(), selectedStore?.StoreName);
      view = 'results';
    } catch (err) {
      console.error('Custom search failed:', err);
      error = 'Search failed. Try a different keyword.';
    } finally {
      loading = false;
    }
  }

  // Top-performing categories from 10K+ testimonials (ranked by advertiser success)
  const NEW_BIZ_QUERIES = [
    'new restaurant', 'new mexican restaurant', 'new pizza',
    'new car wash', 'new oil change', 'new auto repair',
    'new hair salon', 'new barber', 'new nail salon',
    'new coffee shop', 'new bakery', 'new sushi',
    'new spa', 'new massage', 'new vet veterinarian',
    'new gym fitness', 'new dentist',
  ];

  async function searchNewBusinesses() {
    selectedCategory = '🆕 New Businesses';
    selectedSubcategory = 'New (Last Year)';
    loading = true;
    error = '';

    try {
      const lat = selectedStore?.latitude || selectedStore?.Latitude || 0;
      const lng = selectedStore?.longitude || selectedStore?.Longitude || 0;
      const storeCity = selectedStore?.City || '';
      const storeState = selectedStore?.State || '';
      const storeZip = selectedStore?.PostalCode || '';
      const hasRealCoords = selectedStore && !isBadCoords(lat, lng);

      const allResults = [];
      const seenNames = new Set();

      const searchBatch = async (queries) => {
        const promises = queries.map(async (q) => {
          let textQuery;
          if (hasRealCoords) {
            textQuery = q;
          } else if (storeZip) {
            textQuery = `${q} near ${storeCity}, ${storeState} ${storeZip}`;
          } else {
            textQuery = `${q} near ${storeCity}, ${storeState}`;
          }

          const requestBody = { textQuery, maxResultCount: 5 };
          if (hasRealCoords) {
            requestBody.locationBias = { circle: { center: { latitude: lat, longitude: lng }, radius: 16000.0 } };
          }

          try {
            const response = await fetch('https://places.googleapis.com/v1/places:searchText', {
              method: 'POST',
              headers: {
                'Content-Type': 'application/json',
                'X-Goog-Api-Key': PLACES_API_KEY,
                'X-Goog-FieldMask': 'places.displayName,places.formattedAddress,places.rating,places.userRatingCount,places.location,places.businessStatus,places.nationalPhoneNumber,places.websiteUri,places.googleMapsUri,places.regularOpeningHours'
              },
              body: JSON.stringify(requestBody)
            });
            const data = await response.json();
            return data.places || [];
          } catch { return []; }
        });
        return (await Promise.all(promises)).flat();
      };

      // Run in batches of 4
      for (let i = 0; i < NEW_BIZ_QUERIES.length; i += 4) {
        const batch = NEW_BIZ_QUERIES.slice(i, i + 4);
        const places = await searchBatch(batch);
        for (const place of places) {
          const name = place.displayName?.text || '';
          const reviews = place.userRatingCount || 0;
          if (name && !seenNames.has(name.toLowerCase()) && reviews <= 40) {
            seenNames.add(name.toLowerCase());
            const pLat = place.location?.latitude || 0;
            const pLng = place.location?.longitude || 0;
            const dist = calculateDistance(lat, lng, pLat, pLng);
            allResults.push({
              id: name,
              name,
              address: place.formattedAddress || 'Address unavailable',
              rating: place.rating || 0,
              reviews,
              distance: Math.round(dist * 10) / 10,
              score: reviews <= 10 ? 98 : reviews <= 20 ? 90 : reviews <= 30 ? 80 : 70,
              phone: place.nationalPhoneNumber || null,
              email: place.emailAddress || null,
              website: place.websiteUri || null,
              mapsUrl: place.googleMapsUri || null,
              status: place.businessStatus === 'OPERATIONAL' ? 'open' : 'check',
              hours: place.regularOpeningHours?.weekdayDescriptions || null,
              openNow: (place.regularOpeningHours?.openNow ?? null),
              lat: pLat, lng: pLng,
            });
          }
        }
      }

      // New businesses must be within 5 miles of the selected store
      prospects = allResults.filter(p => !p.distance || p.distance <= 5).sort((a, b) => a.reviews - b.reviews);
      trackSearch('🆕 New Businesses', 'New (Last Year)', selectedStore?.StoreName);
      view = 'results';
    } catch (err) {
      console.error('New business search failed:', err);
      error = 'Failed to find new businesses. Try again.';
    } finally {
      loading = false;
    }
  }

  // 🔥 HOTLIST — curated top businesses to go after for THIS store, ranked by
  // proximity + “ad-spend” signal (advertisers advertise): a business that
  // already invests in visibility (website, lots of reviews, strong rating,
  // multiple locations) is a warmer prospect. Excludes current clients.
  const HOTLIST_QUERIES = [
    'restaurant', 'mexican restaurant', 'pizza', 'sushi restaurant', 'bbq restaurant',
    'car wash', 'oil change', 'auto repair', 'tire shop',
    'dentist', 'orthodontist', 'chiropractor', 'urgent care',
    'hair salon', 'nail salon', 'barber shop', 'day spa',
    'coffee shop', 'bakery', 'ice cream', 'juice bar',
    'gym fitness', 'yoga studio', 'veterinarian', 'pet grooming',
    'jewelry store', 'furniture store', 'flooring', 'garage door',
  ];
  let hotlistLoading = false;

  // Normalize a name for client-dedup comparison.
  function normName(s) { return (s || '').toLowerCase().replace(/[^a-z0-9 ]/g, ' ').replace(/\s+/g, ' ').trim(); }
  function isExistingClient(name) {
    const n = normName(name);
    if (!n) return false;
    const stop = new Set(['the','and','inc','llc','corp','co']);
    const words = n.split(' ').filter(w => w.length > 2 && !stop.has(w));
    if (!words.length) return false;
    return (allContracts || []).some(c => {
      const cn = normName(c.business_name);
      if (!cn) return false;
      if (cn === n) return true;
      const cw = cn.split(' ').filter(w => w.length > 2 && !stop.has(w));
      const common = words.filter(w => cw.includes(w));
      return common.length >= 2 || (common.length === 1 && words.length === 1 && cw.length <= 2);
    });
  }

  // Ad-spend proxy score 0-100: reviews (invest in getting seen) + website
  // (marketing presence) + rating (quality) + being an established chain.
  function adSpendScore(p) {
    const reviews = p.reviews || 0;
    const rating = p.rating || 0;
    // Reviews: heavy weight — lots of reviews == they push for visibility.
    let s = Math.min(55, Math.log10(reviews + 1) * 26); // ~55 at 1000+ reviews
    if (p.website) s += 18;                              // has a website / online presence
    if (rating >= 4.5) s += 14; else if (rating >= 4.0) s += 9; else if (rating >= 3.5) s += 4;
    if (reviews >= 300) s += 8;                          // clearly spends to stay visible
    return Math.round(Math.min(100, s));
  }

  // Human-readable breakdown of WHAT the ad-spend signal is based on. Google
  // Places doesn't expose the actual ads a business runs, so we surface the
  // real visibility signals we DO have (reviews, rating, online presence) and
  // spell out the reasoning. Returns { level, score, signals[], note }.
  function adSpendSignals(p) {
    const reviews = p.reviews || 0;
    const rating = p.rating || 0;
    const score = p._adSpend != null ? p._adSpend : adSpendScore(p);
    const level = score >= 70 ? 'High' : score >= 45 ? 'Medium' : 'Low';
    const signals = [];
    // Reviews signal
    if (reviews >= 500) signals.push({ icon: '💬', text: `${reviews.toLocaleString()} Google reviews — heavily invests in visibility` });
    else if (reviews >= 150) signals.push({ icon: '💬', text: `${reviews} Google reviews — actively builds its presence` });
    else if (reviews >= 40) signals.push({ icon: '💬', text: `${reviews} Google reviews — moderate online footprint` });
    else if (reviews > 0) signals.push({ icon: '💬', text: `${reviews} Google reviews — small online footprint` });
    else signals.push({ icon: '💬', text: 'No Google reviews yet' });
    // Rating signal
    if (rating >= 4.5) signals.push({ icon: '⭐', text: `${rating.toFixed(1)}★ rating — reputation-focused` });
    else if (rating >= 4.0) signals.push({ icon: '⭐', text: `${rating.toFixed(1)}★ rating — solid reputation` });
    else if (rating > 0) signals.push({ icon: '⭐', text: `${rating.toFixed(1)}★ rating` });
    // Website / online presence
    if (p.website) signals.push({ icon: '🌐', text: 'Has a website — maintains an online presence' });
    else signals.push({ icon: '🚫', text: 'No website found' });
    const note = 'Inferred from public Google data (reviews, rating, web presence), not their actual ad buys. Advertisers advertise — these are the signals that they invest in getting seen.';
    return { level, score, signals, note };
  }

  async function buildHotlist() {
    if (!selectedStore) return;
    selectedCategory = '🔥 Hotlist';
    selectedSubcategory = 'Top Targets';
    hotlistLoading = true;
    loading = true;
    error = '';
    try {
      const lat = selectedStore?.latitude || selectedStore?.Latitude || 0;
      const lng = selectedStore?.longitude || selectedStore?.Longitude || 0;
      const storeCity = selectedStore?.City || '';
      const storeState = selectedStore?.State || '';
      const storeZip = selectedStore?.PostalCode || '';
      const hasRealCoords = selectedStore && !isBadCoords(lat, lng);
      const seen = new Set();
      const all = [];

      const searchBatch = async (queries) => {
        const promises = queries.map(async (q) => {
          let textQuery = hasRealCoords ? q
            : (storeZip ? `${q} near ${storeCity}, ${storeState} ${storeZip}` : `${q} near ${storeCity}, ${storeState}`);
          const requestBody = { textQuery, maxResultCount: 6 };
          if (hasRealCoords) requestBody.locationBias = { circle: { center: { latitude: lat, longitude: lng }, radius: 8000.0 } };
          try {
            const response = await fetch('https://places.googleapis.com/v1/places:searchText', {
              method: 'POST',
              headers: {
                'Content-Type': 'application/json',
                'X-Goog-Api-Key': PLACES_API_KEY,
                'X-Goog-FieldMask': 'places.displayName,places.formattedAddress,places.rating,places.userRatingCount,places.location,places.businessStatus,places.nationalPhoneNumber,places.websiteUri,places.googleMapsUri,places.primaryTypeDisplayName'
              },
              body: JSON.stringify(requestBody)
            });
            const data = await response.json();
            return (data.places || []).map(pl => ({ pl, q }));
          } catch { return []; }
        });
        return (await Promise.all(promises)).flat();
      };

      for (let i = 0; i < HOTLIST_QUERIES.length; i += 5) {
        const batch = HOTLIST_QUERIES.slice(i, i + 5);
        const places = await searchBatch(batch);
        for (const { pl, q } of places) {
          const name = pl.displayName?.text || '';
          if (!name || seen.has(name.toLowerCase())) continue;
          if (pl.businessStatus && pl.businessStatus !== 'OPERATIONAL') continue;
          if (isExistingClient(name)) continue; // already a client — skip
          seen.add(name.toLowerCase());
          const pLat = pl.location?.latitude || 0;
          const pLng = pl.location?.longitude || 0;
          const dist = hasRealCoords ? calculateDistance(lat, lng, pLat, pLng) : null;
          const p = {
            id: name,
            name,
            address: pl.formattedAddress || 'Address unavailable',
            rating: pl.rating || 0,
            reviews: pl.userRatingCount || 0,
            distance: dist != null ? Math.round(dist * 10) / 10 : null,
            phone: pl.nationalPhoneNumber || null,
            website: pl.websiteUri || null,
            mapsUrl: pl.googleMapsUri || null,
            category: '🔥 Hotlist',
            subcategory: pl.primaryTypeDisplayName?.text || q,
            status: 'open',
            lat: pLat, lng: pLng,
          };
          p._adSpend = adSpendScore(p);
          // Proximity score: 100 at store, ~0 by 5mi (only when we have coords).
          const prox = p.distance != null ? Math.max(0, 100 - (p.distance / 5) * 100) : 55;
          // Curated hotlist score: blend ad-spend signal + proximity.
          p.score = Math.round(p._adSpend * 0.6 + prox * 0.4);
          p._proximity = Math.round(prox);
          all.push(p);
        }
      }

      // Keep the strongest signals: must have a real footprint (reviews) and be
      // reasonably close when we know distance. Then take the curated top set.
      let list = all.filter(p => (p.reviews || 0) >= 15);
      if (hasRealCoords) list = list.filter(p => p.distance == null || p.distance <= 5);
      list.sort((a, b) => b.score - a.score);
      prospects = list.slice(0, 25);
      trackSearch('🔥 Hotlist', 'Top Targets', selectedStore?.StoreName);
      view = 'results';
    } catch (err) {
      console.error('Hotlist build failed:', err);
      error = 'Failed to build the hotlist. Try again.';
    } finally {
      hotlistLoading = false;
      loading = false;
    }
  }

  async function selectSubcategory(subcat) {
    selectedSubcategory = subcat;
    loading = true;
    error = '';

    try {
      // Use Google Places API to find real businesses
      const keyword = CATEGORY_KEYWORDS[subcat] || subcat.toLowerCase();
      const results = await searchGooglePlaces(selectedStore.latitude, selectedStore.longitude, keyword);
      prospects = results;
      trackSearch(selectedCategory, subcat, selectedStore?.StoreName);
      view = 'results';
    } catch (err) {
      console.error('Search failed:', err);
      error = 'Failed to find prospects. Try another category.';
    } finally {
      loading = false;
    }
  }

  const PLACES_API_KEY = 'AIzaSyBoslNJj8aO6wkQOfkH9e4qTVJZ-G9nOuA';

  // ---- Prospect result caching ----------------------------------------
  // Remember the businesses we find per store+keyword so repeat lookups
  // (e.g. "Mexican Restaurants" at the same store) don't hit the paid
  // Places API again. Cached in localStorage with a TTL.
  const PROSPECT_CACHE_KEY = 'impro_prospect_cache_v1';
  const PROSPECT_CACHE_TTL = 1000 * 60 * 60 * 24 * 14; // 14 days
  const PROSPECT_CACHE_MAX = 300; // cap stored queries to keep storage sane

  function prospectCacheKey(keyword) {
    const store = (selectedStore?.StoreName || selectedStore?.Address || 'nostore').toLowerCase();
    const k = String(keyword || '').toLowerCase().trim().replace(/\s+/g, ' ');
    return `${store}::${k}`;
  }
  function readProspectCache() {
    try { return JSON.parse(localStorage.getItem(PROSPECT_CACHE_KEY) || '{}') || {}; }
    catch { return {}; }
  }
  function writeProspectCache(obj) {
    try { localStorage.setItem(PROSPECT_CACHE_KEY, JSON.stringify(obj)); } catch {}
  }
  function getCachedProspects(keyword) {
    const cache = readProspectCache();
    const entry = cache[prospectCacheKey(keyword)];
    if (!entry || !Array.isArray(entry.results)) return null;
    if (Date.now() - (entry.savedAt || 0) > PROSPECT_CACHE_TTL) return null;
    // Return a deep-ish copy so per-prospect UI flags don't mutate the cache.
    try { return entry.results.map(r => ({ ...r })); } catch { return entry.results; }
  }
  function setCachedProspects(keyword, results) {
    if (!results || !results.length) return; // never cache empty/failed searches
    const cache = readProspectCache();
    cache[prospectCacheKey(keyword)] = { savedAt: Date.now(), results };
    // Evict oldest if we're over the cap.
    const keys = Object.keys(cache);
    if (keys.length > PROSPECT_CACHE_MAX) {
      keys.sort((a, b) => (cache[a].savedAt || 0) - (cache[b].savedAt || 0));
      for (const k of keys.slice(0, keys.length - PROSPECT_CACHE_MAX)) delete cache[k];
    }
    writeProspectCache(cache);
  }
  // Last-search metadata so the UI can show "from cache" + offer a refresh.
  let lastSearchFromCache = false;
  let lastSearchKeyword = '';

  // Public entry: serves cached results when present, else does a live API
  // search and caches it. Pass {force:true} to bypass the cache (refresh).
  async function searchGooglePlaces(lat, lng, keyword, opts = {}) {
    if (!opts.force) {
      const cached = getCachedProspects(keyword);
      if (cached && cached.length) {
        lastSearchFromCache = true;
        lastSearchKeyword = keyword;
        return cached;
      }
    }
    const live = await _searchGooglePlacesLive(lat, lng, keyword);
    lastSearchFromCache = false;
    lastSearchKeyword = keyword;
    if (live && live.length) setCachedProspects(keyword, live);
    return live;
  }

  async function _searchGooglePlacesLive(lat, lng, keyword) {
    try {
      // Build location-aware query
      const storeCity = selectedStore?.City || '';
      const storeState = selectedStore?.State || '';
      const storeAddr = selectedStore?.Address || '';
      const storeZip = selectedStore?.PostalCode || '';
      const hasRealCoords = selectedStore && !isBadCoords(lat, lng);
      
      // If store has bad/dummy coords, use address/city/zip for a precise text search
      let textQuery;
      if (hasRealCoords) {
        textQuery = keyword;
      } else if (storeZip) {
        textQuery = `${keyword} near ${storeCity}, ${storeState} ${storeZip}`;
      } else {
        textQuery = `${keyword} near ${storeCity}, ${storeState}`;
      }
      
      const requestBody = {
        textQuery: textQuery,
        maxResultCount: 10
      };

      // Only use locationBias if we have real coordinates
      if (hasRealCoords) {
        requestBody.locationBias = {
          circle: {
            center: { latitude: lat, longitude: lng },
            radius: 16000.0
          }
        };
      }

      const response = await fetch('https://places.googleapis.com/v1/places:searchText', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-Goog-Api-Key': PLACES_API_KEY,
          'X-Goog-FieldMask': 'places.displayName,places.formattedAddress,places.rating,places.userRatingCount,places.location,places.businessStatus,places.nationalPhoneNumber,places.websiteUri,places.googleMapsUri,places.regularOpeningHours'
        },
        body: JSON.stringify(requestBody)
      });

      if (!response.ok) {
        const errText = await response.text();
        console.error('Google API error:', response.status, errText);
        throw new Error('API error ' + response.status);
      }

      const data = await response.json();

      return (data.places || []).map((place) => {
        const pLat = place.location?.latitude || 0;
        const pLng = place.location?.longitude || 0;
        const dist = calculateDistance(lat, lng, pLat, pLng);
        const rating = place.rating || 0;
        const reviews = place.userRatingCount || 0;

        const distScore = Math.max(0, 40 - (dist * 8));
        const ratingScore = (rating / 5) * 30;
        const reviewScore = Math.min(30, (reviews / 100) * 30);
        const score = Math.round(distScore + ratingScore + reviewScore);

        return {
          id: place.displayName?.text || 'unknown',
          name: place.displayName?.text || 'Unnamed',
          address: place.formattedAddress || 'Address unavailable',
          rating,
          reviews,
          distance: Math.round(dist * 10) / 10,
          score: Math.min(100, score),
          phone: place.nationalPhoneNumber || null,
          email: place.emailAddress || null,
          website: place.websiteUri || null,
          mapsUrl: place.googleMapsUri || null,
          status: place.businessStatus === 'OPERATIONAL' ? 'open' : 'check',
          hours: place.regularOpeningHours?.weekdayDescriptions || null,
          openNow: (place.regularOpeningHours?.openNow ?? null),
          lat: pLat,
          lng: pLng,
          _adSpend: adSpendScore({ reviews, rating, website: place.websiteUri || null }),
        };
      }).filter(p => !p.distance || p.distance <= 3).sort((a, b) => b.score - a.score);
    } catch (err) {
      console.error('Google Places error:', err);
      error = 'Search failed. Please try again.';
      return [];
    }
  }

  // Email templates — uses {business}, {contact}, {rep}, {store} placeholders
  // {store} = full store reference like "the Safeway on Center Street in Salem"
  const emailTemplates = [
    { id: 'post-call-followup', icon: '🤝', name: 'Follow-Up (Post-Call)',
      subject: 'Great connecting, {contact} — info for your team + a customer to call',
      body: 'Hi {contact},\n\nThanks for the time today — I enjoyed the conversation. As promised, I\'ve put together the key points below for you to share with your team, along with a review from another business we work with. Please feel free to call them directly; they\'ll give you the straight story on the results we\'ve driven for them.\n\nBottom line: we work with thousands of local businesses and consistently drive real customers — and we\'ll do the same for {business}.\n\nHere\'s why it works:\n\n1. Unmatched exposure. We hand your message out in the neighborhood every single day — over 1.2 million times this year to customers who are already out and about. That\'s what brings them straight to {business}.\n\n2. Relentless repetition. We\'re the only medium that touches everyone in the area an average of 8–10 times a month. Repetition builds familiarity, familiarity builds trust, and trust is what brings customers through your door.\n\n3. The right decision-maker. We reach the person in the household most likely to choose where the family spends its money — exactly the audience you want in front of.\n\n4. Proven for 36 years. We already work with thousands of local businesses and drive customers for them every single day. We can share thousands of written and video reviews — and the most common one is that we deliver the best ROI they\'ve seen.\n\n5. First in line — the welcome wagon. The first place people go when they move to a new area is the supermarket. Handing them your message right then, exactly when they\'re choosing where to go, gives you the first shot at their business — backed by the implied endorsement of {store_short}, the store they already trust to feed their family.\n\n6. Small investment, big return.\n\nMost importantly, we drive customers. What more could you want from your marketing?\n\nNext step: we\'ll give you a call to walk through the details and get your team set up. If a particular time works best, just let me know and we\'ll make it happen.\n\n[Review from a fellow business owner:]\n"Paste review here"\n\nLooking forward to helping {business} grow,\n{rep}\nIndoorMedia' },
    { id: 'initial', icon: '🎯', name: 'Initial Appointment',
      subject: '{chain} shoppers could be walking into {business}',
      body: 'Hi {contact},\n\nI noticed {business} in the area and wanted to reach out. We work with local businesses to help drive foot traffic through register tape advertising at {store}.\n\nThousands of businesses like yours have seen measurable results, would you be open to a quick 10-minute chat this week?\n\nBest,\n{rep}\nIndoorMedia' },
    { id: 'community', icon: '🏘', name: 'Community Connection',
      subject: 'Connecting {business} to the community through {chain}',
      body: 'Hi {contact},\n\n{store_cap} is one of the biggest supporters of this community, and it\'s the busiest place in town, {customers} neighbors walk through those doors every single week. It\'s where the community gathers, and the store people already know and trust to take care of their families.\n\nWe partner with {store_short} on a program built to connect great local businesses like {business} directly to that community. Instead of shouting at strangers online, you show up right alongside the store your neighbors already rely on, with the implied endorsement that comes with it.\n\nIt\'s a simple way to become a familiar name to the people who live, shop, and spend right here. I\'d love to show you how we\'d connect {business} to the {chain} community, could you spare 10 minutes this week?\n\nBest,\n{rep}\nIndoorMedia' },
    { id: 'roi', icon: '📊', name: 'ROI / Value Focused',
      subject: '{customers} {chain} shoppers a week, within reach of {business}',
      body: 'Hi {contact},\n\n{store_cap} sees {customers} customers per week. That\'s {customers} potential customers seeing your ad every single week.\n\nBusinesses in your category have reported strong ROI, many seeing results within the first month. Our register tape ads put your name, offer, and location directly in shoppers\' hands at {store}.\n\nI\'d love to show you how the numbers work for {business}. Can we schedule a quick call?\n\nBest,\n{rep}\nIndoorMedia' },
    { id: 'followup', icon: '⏰', name: 'Follow-up (No Response)',
      subject: 'Still holding a {chain} spot for {business}',
      body: 'Hi {contact},\n\nI reached out a few days ago about a partnership opportunity for {business} at {store} and wanted to follow up.\n\nWith {customers} shoppers coming through each week, register tape advertising is one of the most effective ways to reach local customers. I think there\'s a great fit here.\n\nWould you have 10 minutes this week for a quick chat?\n\nBest,\n{rep}\nIndoorMedia' },
    { id: 'reengagement', icon: '🔄', name: 'Re-engagement',
      subject: 'New {chain} availability, perfect for {business}',
      body: 'Hi {contact},\n\nIt\'s been a while since we last connected about {business}. A lot has changed at IndoorMedia, new store locations, better pricing, and stronger results for businesses like yours.\n\nWe have availability at {store} right now and I think it could be a great fit.\n\nWould you be open to reconnecting for a quick 10-minute call?\n\nBest,\n{rep}\nIndoorMedia' },
    { id: 'limited', icon: '⚡', name: 'Limited Time Offer',
      subject: 'Only one {chain} spot left for {business}',
      body: 'Hi {contact},\n\nI wanted to give you a heads up, we have limited ad placement availability at {store}.\n\nWith {customers} shoppers per week, this is one of the highest-traffic locations in the area. Our partnership program is filling up fast, and I\'d hate for {business} to miss out.\n\nCan we schedule a quick call this week?\n\nBest,\n{rep}\nIndoorMedia' },
  ];

  // Program-specific email templates, one per product across Tape, Cart, and
  // Digital. Surfaced under a "By Program" picker so reps can lead with the
  // exact product they want to pitch. Subjects carry the {chain} name + an
  // open-worthy hook; bodies greet the saved contact by name.
  const programEmailTemplates = [
    // ── TAPE ──
    { id: 'prog-tape', icon: '🧾', name: 'Register Tape: In Every Hand', group: 'Tape',
      subject: 'Put {business} in every {chain} shopper\u2019s hand',
      body: 'Hi {contact},\n\nEvery customer who checks out at {store} walks away holding their receipt, and that\'s prime real estate for {business}. Our register tape ads print your name, offer, and location right on the back, reaching {customers} local shoppers every week.\n\nIt\'s repetition where people already are, at a fraction of the cost of a billboard. Could I show you how it works in 10 minutes?\n\nBest,\n{rep}\nIndoorMedia' },
    { id: 'prog-tape-coupon', icon: '🧾', name: 'Register Tape: Coupon in Hand', group: 'Tape',
      subject: 'A {business} coupon in {customers} hands a week at {chain}',
      body: 'Hi {contact},\n\nCoupons work best when they\'re already in someone\'s hand, not buried in a mailer they tossed. Every shopper at {store} walks out holding their receipt, and we print your offer right on the back. That\'s {customers} local customers a week with a reason to choose {business} today.\n\nRedemptions are easy to track, so you\'ll see exactly what it\'s doing. Got 10 minutes for me to run the numbers for you?\n\nBest,\n{rep}\nIndoorMedia' },
    { id: 'prog-tape-cost', icon: '🧾', name: 'Register Tape: Cheaper Than a Billboard', group: 'Tape',
      subject: 'Reach {customers} {chain} shoppers for pennies each',
      body: 'Hi {contact},\n\nA billboard costs a fortune and people blow past it at 60 mph. Register tape puts {business} directly in the hands of {customers} shoppers a week at {store}, for a fraction of the price, with your name, offer, and address right where they\'ll actually read it.\n\nIt\'s the lowest cost-per-impression local advertising I know of. Want me to break down what it\'d run for you?\n\nBest,\n{rep}\nIndoorMedia' },
    // ── CART ──
    { id: 'prog-cart', icon: '🛒', name: 'Cartvertising: Own Every Cart', group: 'Cart',
      subject: 'Your brand on every cart at {chain}, {business}',
      body: 'Hi {contact},\n\nImagine {business} riding along on every shopping cart at {store} for six months straight. Cartvertising puts your ad in front of {customers} shoppers a week, eye-level, all day, every aisle.\n\nOne business per category, so once the spot is yours, your competition can\'t take it. Want me to check if it\'s still open?\n\nBest,\n{rep}\nIndoorMedia' },
    { id: 'prog-cart-exclusive', icon: '🛒', name: 'Cartvertising: Lock Out Competitors', group: 'Cart',
      subject: 'Claim the {chain} cart spot before your competitor does',
      body: 'Hi {contact},\n\nHere\'s the part most people like: Cartvertising is one business per category, per store. Once {business} takes the spot at {store}, your competition literally can\'t buy their way in front of those {customers} weekly shoppers, you own it.\n\nThose spots don\'t open often. Want me to check whether yours is still available?\n\nBest,\n{rep}\nIndoorMedia' },
    { id: 'prog-cart-repetition', icon: '🛒', name: 'Cartvertising: Seen All Trip Long', group: 'Cart',
      subject: '{customers} {chain} shoppers, staring at your ad for 30 minutes',
      body: 'Hi {contact},\n\nMost ads get a half-second glance. A cart ad rides with the shopper for their entire trip at {store}, 20, 30 minutes of your name in front of them, aisle after aisle. Multiply that by {customers} shoppers a week and {business} becomes the name they can\'t stop seeing.\n\nThat kind of repetition is what turns strangers into customers. Got 10 minutes so I can show you how it works?\n\nBest,\n{rep}\nIndoorMedia' },
    // ── DIGITAL ──
    { id: 'prog-digitalboost', icon: '🚀', name: 'DigitalBoost (Geofencing)', group: 'Digital',
      subject: 'Reach phones near {chain} for {business}',
      body: 'Hi {contact},\n\nWhat if {business} could send an ad straight to the phone of every shopper near {store}? DigitalBoost draws a digital fence around high-traffic spots and delivers your ad to people inside it, then follows them with it.\n\nIt pairs perfectly with our in-store advertising: they see you at the store, then see you again on their phone. Got 10 minutes to see how it targets your area?\n\nBest,\n{rep}\nIndoorMedia' },
    { id: 'prog-findlocal', icon: '📍', name: 'FindLocal (Local SEO)', group: 'Digital',
      subject: 'Make sure {business} actually gets found online',
      body: 'Hi {contact},\n\nWhen someone near {chain} searches for what {business} offers, do they find you, or a competitor? FindLocal gets your business listed accurately across 50+ directories, maps, and search engines, so you show up where it counts.\n\nIt\'s the foundation that makes every other ad work harder. Worth a quick 10-minute look?\n\nBest,\n{rep}\nIndoorMedia' },
    { id: 'prog-reviewboost', icon: '⭐', name: 'ReviewBoost (Reviews)', group: 'Digital',
      subject: 'Turn happy {business} customers into 5-star reviews',
      body: 'Hi {contact},\n\nReviews are the new word of mouth, and most happy customers just need a nudge. ReviewBoost automatically asks them by email and text right after their visit, sending the happy ones to leave a public review and quietly catching the unhappy ones first.\n\nMore stars means more {chain} shoppers choosing {business} over the competition. Can I show you how it runs on autopilot?\n\nBest,\n{rep}\nIndoorMedia' },
    { id: 'prog-loyaltyboost', icon: '💎', name: 'LoyaltyBoost (Loyalty)', group: 'Digital',
      subject: 'Keep {business} customers coming back all year',
      body: 'Hi {contact},\n\nWinning a customer is hard; keeping them should be easy. LoyaltyBoost gives {business} a year-round rewards program that brings customers back again and again, with automated offers that drive repeat visits.\n\nCombine it with reaching new shoppers at {store}, and you\'re filling the top of the funnel and the bottom. Got 10 minutes this week?\n\nBest,\n{rep}\nIndoorMedia' },
  ];

  // Category-specific email templates. Keyed by a matcher run against the
  // selected category + subcategory (lowercased). The first matching group's
  // templates are surfaced ABOVE the generic ones with a category badge.
  const categoryEmailTemplates = [
    {
      match: ['real estate', 'realtor', 'realty', 'mortgage', 'broker'],
      label: 'Realtor',
      templates: [
        { id: 'realtor-listings', icon: '🏡', name: 'Realtor: Own Your Market',
          subject: 'Be the agent {business}\'s neighbors think of first',
          body: 'Hi {contact},\n\nIn real estate, the agent who stays top-of-mind wins the listing. {store_cap} puts your name, photo, and number directly into the hands of {customers} local homeowners every week, the exact people deciding to buy or sell.\n\nWhile other agents pay for clicks that disappear, your register tape ad rides home in every shopper\'s bag. It\'s how you become the name people call before they ever Google one.\n\nCould I show you how a few of our agents are turning this into listings? 10 minutes this week?\n\nBest,\n{rep}\nIndoorMedia' },
        { id: 'realtor-farm', icon: '📍', name: 'Realtor: Farm a Neighborhood',
          subject: 'Own the {store_short} neighborhood, {business}',
          body: 'Hi {contact},\n\nThe best way to dominate a farm area is repetition where people already are, and everyone shops. {store_cap} reaches {customers} households a week, right in your target neighborhood.\n\nOne agent per category, so your competition can\'t take the spot once it\'s yours. Want me to check if your area is still open?\n\nBest,\n{rep}\nIndoorMedia' },
      ],
    },
    {
      match: ['dentist', 'dental', 'orthodont'],
      label: 'Dental',
      templates: [
        { id: 'dental-newpatients', icon: '🦷', name: 'Dental: New Patients',
          subject: 'Fill your chairs with local patients, {business}',
          body: 'Hi {contact},\n\nNew patients are the lifeblood of a practice, and they\'re all shopping at {store_short}. Our register tape ads put {business} (with your new-patient or whitening offer) into the hands of {customers} local families every week.\n\nDental practices in the area are seeing steady new-patient flow from this. Could we grab 10 minutes so I can show you the numbers?\n\nBest,\n{rep}\nIndoorMedia' },
      ],
    },
    {
      match: ['auto repair', 'oil change', 'tires', 'body shop', 'transmission', 'car wash', 'detailing', 'automotive'],
      label: 'Automotive',
      templates: [
        { id: 'auto-trust', icon: '🚗', name: 'Auto: Be the Trusted Shop',
          subject: 'Be the shop {business}\'s neighbors trust',
          body: 'Hi {contact},\n\nWhen someone\'s check-engine light comes on, they go with the name they recognize. {store_cap} puts {business} in front of {customers} local drivers every week, with your coupon right in their hand.\n\nShops in the area are filling bays with this. Worth a quick 10-minute look?\n\nBest,\n{rep}\nIndoorMedia' },
        { id: 'auto-followup', icon: '🚗', name: 'Auto: Follow-Up (Post-Call)',
          subject: 'Great connecting, {contact} — info for your team + a shop to call',
          body: 'Hi {contact},\n\nThanks for the time today — I enjoyed the conversation. As promised, I\'ve put together the key points below for you to share with your team, along with a review from another shop owner. Please feel free to call them directly; they\'ll give you the straight story on the results we\'ve driven for their shop.\n\nBottom line: we work with thousands of auto shops and consistently drive real car count — and we\'ll do the same for {business}.\n\nHere\'s why it works:\n\n1. Unmatched exposure. We hand your message out in the neighborhood every single day — over 1.2 million times this year to customers who are already out and about. That\'s what brings them straight in to schedule their next repair.\n\n2. Relentless repetition. We\'re the only medium that touches everyone in the area an average of 8–10 times a month. Repetition builds familiarity, familiarity builds trust, and trust is what gets them through your bay doors.\n\n3. The right decision-maker. 70% of the cars brought into the shop are brought in by women — and that\'s exactly the audience we put your message in front of.\n\n4. Proven for 36 years. We already work with thousands of auto-based businesses and drive customers for them every single day. We can share thousands of written and video reviews of auto shop results — and the most common one is that we deliver the best ROI they\'ve seen.\n\n5. First in line — the welcome wagon. The first place people go when they move to a new area is the supermarket. Handing them your message right then, exactly when they need a new shop, gives you the first shot at their business — backed by the implied endorsement of {store_short}, the store they already trust to feed their family.\n\n6. Small investment, big return.\n\nMost importantly, we drive customers. What more could you want from your marketing?\n\nNext step: we\'ll give you a call to walk through the details and get your team set up. If a particular time works best, just let me know and we\'ll make it happen.\n\n[Review from a fellow shop owner:]\n"Paste review here"\n\nLooking forward to packing your bays,\n{rep}\nIndoorMedia' },
      ],
    },
    {
      match: ['hair salon', 'barber', 'nails', 'spa', 'gym', 'yoga', 'med spa', 'lash', 'massage', 'beauty', 'wellness', 'tanning'],
      label: 'Beauty & Wellness',
      templates: [
        { id: 'beauty-book', icon: '💅', name: 'Beauty: Fill the Books',
          subject: 'Keep {business} booked solid',
          body: 'Hi {contact},\n\nNew clients keep a salon thriving, and they\'re all walking through {store_short}. Our register tape ads put {business} and a first-visit offer into {customers} local hands every week.\n\nSalons and spas nearby are filling slow days this way. Could I show you how it works in 10 minutes?\n\nBest,\n{rep}\nIndoorMedia' },
      ],
    },
    {
      match: ['restaurant', 'pizza', 'mexican', 'coffee', 'cafe', 'bakery', 'sushi', 'bbq', 'deli', 'food', 'bar', 'pub', 'brewery', 'taco', 'wings'],
      label: 'Restaurant',
      templates: [
        { id: 'rest-tables', icon: '🍽', name: 'Restaurant: Fill Tables',
          subject: 'Fill more tables at {business}',
          body: 'Hi {contact},\n\nHungry people are deciding where to eat the second they leave {store_short}. Our register tape ads put {business}, and a tempting offer, right in the hands of {customers} local shoppers every week.\n\nNo 30% delivery fees, no fleeting social posts, just your name in front of customers on their way home. Restaurants nearby are filling slow shifts with this.\n\nGot 10 minutes this week?\n\nBest,\n{rep}\nIndoorMedia' },
      ],
    },
    {
      match: ['plumber', 'electrician', 'hvac', 'roofing', 'landscaping', 'cleaning', 'contractor', 'pest', 'painting', 'garage door', 'fencing', 'moving', 'home services'],
      label: 'Home Services',
      templates: [
        { id: 'home-firstcall', icon: '🔧', name: 'Home Services: Be the First Call',
          subject: 'Be the first call when something breaks, {business}',
          body: 'Hi {contact},\n\nHome-service jobs go to whoever\'s name is on the fridge. {store_cap} puts {business} into the hands of {customers} local homeowners every week, so when the pipe bursts or the AC quits, they call you first.\n\nContractors in the area are booking jobs off this. Worth a 10-minute look?\n\nBest,\n{rep}\nIndoorMedia' },
      ],
    },
  ];

  // Returns category-specific templates that match the current category/subcat
  function getCategoryTemplates() {
    const hay = `${selectedCategory || ''} ${selectedSubcategory || ''}`.toLowerCase();
    for (const group of categoryEmailTemplates) {
      if (group.match.some(m => hay.includes(m))) {
        return group.templates.map(t => ({ ...t, _categoryLabel: group.label }));
      }
    }
    return [];
  }

  // Program templates tagged with their group label so they render with a badge.
  function getProgramTemplates() {
    return programEmailTemplates.map(t => ({ ...t, _programLabel: t.group }));
  }

  // ── Smart Multi-Pronged template ──────────────────────────────────
  // A category-aware, business-researched email that sells the in-person +
  // digital one-two punch and the outsized results it drives, written to sound
  // like Tyler, not a template. Body is generated per-prospect at render time.

  // Per-category framing: {noun}=who they serve, {win}=the outcome they want,
  // {moment}=the buying moment we intercept.
  const CATEGORY_ANGLE = [
    { m: ['real estate','realtor','realty','mortgage','broker'], noun: 'homeowners', win: 'listings and closings', moment: 'the moment someone starts thinking about buying or selling' },
    { m: ['dentist','dental','orthodont'], noun: 'families', win: 'new patients in the chair', moment: 'when a family is picking a dentist' },
    { m: ['auto repair','oil change','tires','body shop','transmission','car wash','detailing','automotive'], noun: 'drivers', win: 'booked bays', moment: 'the second a check-engine light comes on' },
    { m: ['hair salon','barber','nails','spa','gym','yoga','med spa','lash','massage','beauty','wellness','tanning'], noun: 'locals', win: 'a booked-solid calendar', moment: 'when someone finally books that appointment they keep putting off' },
    { m: ['restaurant','pizza','mexican','coffee','cafe','bakery','sushi','bbq','deli','food','bar','pub','brewery','taco','wings'], noun: 'hungry shoppers', win: 'full tables and bigger tickets', moment: 'the second they leave the store deciding where to eat' },
    { m: ['plumber','electrician','hvac','roofing','landscaping','cleaning','contractor','pest','painting','garage door','fencing','moving','home services'], noun: 'homeowners', win: 'a full job calendar', moment: 'the day something breaks and they need someone fast' },
  ];
  function getCategoryAngle() {
    const hay = `${selectedCategory || ''} ${selectedSubcategory || ''}`.toLowerCase();
    for (const a of CATEGORY_ANGLE) if (a.m.some(x => hay.includes(x))) return a;
    return { noun: 'local customers', win: 'more customers through the door', moment: 'the moment they’re deciding who to go with' };
  }

  // Turn scraped research into one natural, specific sentence about the business.
  function researchLine(prospect) {
    const r = prospect && prospect._research;
    if (!r || r.empty) return '';
    const name = prospect.name;
    const flags = r.flags || [];
    if (r.services && r.services.length) {
      const svc = r.services.slice(0, 2).join(' and ');
      if (r.yearsCount) return `I did a little homework before reaching out. ${r.yearsCount} years doing ${svc} is no accident, and it tells me ${name} already does the hard part right.`;
      if (flags.includes('family-owned') || flags.includes('locally-owned')) return `I did a little homework first. A ${flags.includes('family-owned') ? 'family-owned' : 'locally-owned'} shop known for ${svc} is exactly the kind of business this works best for.`;
      return `I did a little homework before reaching out, and the ${svc} side of what you do at ${name} really stood out.`;
    }
    if (r.yearsCount) return `I did a little homework first. ${r.yearsCount} years in business tells me ${name} is doing something right, and I think we can put a lot more eyes on it.`;
    if (flags.includes('award-winning')) return `I did a little homework first. An award-winning reputation like ${name}’s deserves to be in front of a lot more people.`;
    if (r.tagline) return `I did a little homework before reaching out, and “${r.tagline}” is a great line. It’s exactly the kind of story that lands when the right people see it.`;
    return '';
  }

  // Build the full multi-pronged body for a specific prospect (Tyler's voice).
  function buildMultiProngedBody(prospect) {
    const a = getCategoryAngle();
    const research = researchLine(prospect);
    const openerResearch = research ? research + '\n\n' : '';
    return (
`Hi {contact},

${openerResearch}Here’s the thing most advertising gets wrong: it picks a lane. You’re either in front of people out in the community, or you’re chasing them online, rarely both. So the message never really sticks.

We do both, on purpose. Picture ${a.noun} near {store_short}: first they see ${prospect.name} in their hands at the checkout, with your name, your offer, ${getStoreCustomers()} of them every week. Then, that same day, they see you again on their phone as they scroll, because we’ve drawn a digital fence around the neighborhoods that actually matter to you.

Same customer. Two touchpoints. ${a.moment.charAt(0).toUpperCase() + a.moment.slice(1)}, and there you are, twice. That’s when a name goes from “never heard of them” to “oh yeah, those guys,” and that shift is where the real money is.

The businesses running both together aren’t seeing little bumps. They’re seeing the kind of ${a.win} that changes how a month looks. In-person builds the trust; digital keeps you top of mind until they’re ready, and they always get ready.

I’d love 10 minutes to map out exactly what this looks like for ${prospect.name}. No pitch marathon, just the plan. What does later this week look like for you?

Best,
{rep}
IndoorMedia`
    );
  }

  // The special dynamic template descriptor. body is a function(prospect).
  function getMultiProngedTemplate() {
    return {
      id: 'multi-pronged',
      icon: '🚀',
      name: 'Multi-Pronged (In-Person + Digital)',
      _featured: true,
      _dynamic: true,
      subject: 'Two ways {business} shows up for {chain} shoppers, same day',
      body: (p) => buildMultiProngedBody(p),
    };
  }

  // Combined list: featured Multi-Pronged first, then category-specific,
  // then program templates (Tape / Cart / Digital), then the generic five.
  function getEmailTemplatesFor() {
    return [getMultiProngedTemplate(), ...getCategoryTemplates(), ...getProgramTemplates(), ...emailTemplates];
  }

  // ── Categorized template picker ───────────────────────────────────
  // Organizes the flat template list into a "top" band (bundled Multi-Pronged
  // + category-specific, always shown) plus collapsible groups by program:
  // Register Tape, Cartvertising, Digital, and General/Approach.
  // Clicking a group header expands it to reveal all templates in that group.
  function getGroupedTemplatesFor() {
    const all = getEmailTemplatesFor();

    // Top band: bundled/multi-pronged + category-specific (e.g. Automotive).
    const top = all.filter(t => t._featured || t._categoryLabel);

    // Collapsible groups. Match by program label first, then by id for the
    // generic "approach" templates that carry no badge.
    const byProgram = (label) => all.filter(t => t._programLabel === label);
    const generic = all.filter(t => !t._featured && !t._categoryLabel && !t._programLabel);

    const groups = [
      { key: 'tape',    icon: '🧾', label: 'Register Tape',        badge: 'Tape',    templates: byProgram('Tape') },
      { key: 'cart',    icon: '🛒', label: 'Cartvertising',        badge: 'Cart',    templates: byProgram('Cart') },
      { key: 'digital', icon: '📱', label: 'Digital Marketing',    badge: 'Digital', templates: byProgram('Digital') },
      { key: 'general', icon: '✉', label: 'General / By Approach', badge: '',        templates: generic },
    ].filter(g => g.templates.length > 0);

    return { top, groups };
  }

  // Which template groups are currently expanded (per-prospect via _openTplGroups).
  function toggleTplGroup(prospect, key) {
    const open = { ...(prospect._openTplGroups || {}) };
    open[key] = !open[key];
    prospect._openTplGroups = open;
    prospects = prospects;
  }

  // Build a natural store reference like "the Safeway on Center Street in Salem"
  function getStoreRef() {
    if (!selectedStore) return 'a nearby grocery store';
    const chain = selectedStore.GroceryChain || 'the store';
    const street = (selectedStore.Address || '').split(',')[0].trim();
    const city = selectedStore.City || '';
    if (street && city) return `the ${chain} on ${street} in ${city}`;
    if (city) return `the ${chain} in ${city}`;
    return `the ${chain}`;
  }

  function getStoreShort() {
    if (!selectedStore) return 'a nearby store';
    const chain = selectedStore.GroceryChain || 'the store';
    const city = selectedStore.City || '';
    return city ? `${chain} in ${city}` : chain;
  }

  // Weekly customer impressions: cases × 50 × 137 × 2 / 90 = daily, × 7 = weekly
  function getStoreCustomers() {
    const cases = selectedStore?.['Case Count'] || 0;
    if (!cases) return '10,000+';
    const weekly = cases * 50 * 137 * 2 / 90 * 7;
    const rounded = Math.round(weekly / 1000) * 1000;
    return rounded.toLocaleString() + '+';
  }

  // Just the grocery chain name, e.g. "Safeway" — used in subject lines
  function getStoreChain() {
    if (!selectedStore) return 'your local grocery store';
    return selectedStore.GroceryChain || 'your local grocery store';
  }

  // Read the saved contact / decision-maker name for a prospect (from lead data).
  function getSavedContactName(prospect) {
    if (!prospect) return '';
    try {
      const ld = leadDataCache[getLeadHash(prospect)];
      const name = (ld && ld.ownerName ? String(ld.ownerName) : '').trim();
      if (!name) return '';
      // Greet by first name only for warmth ("Hi John,") unless it's a title/full co. name
      const first = name.split(/\s+/)[0];
      return first;
    } catch { return ''; }
  }

  // Replace all template placeholders including {store} and {customers} variants.
  // Pass the full prospect so we can read the saved contact name and address them.
  function fillTemplate(text, prospect) {
    // Dynamic templates supply a function body(prospect); resolve it first.
    if (typeof text === 'function') text = text(prospect);
    const rep = $user?.name || $user?.first_name || 'Your Rep';
    const prospectName = (prospect && typeof prospect === 'object') ? prospect.name : prospect;
    const contact = (prospect && typeof prospect === 'object') ? getSavedContactName(prospect) : '';
    // "Hi John," when we know them, otherwise a clean "Hi there,"
    const greetName = contact || 'there';
    return text
      .replace(/\{business\}/g, prospectName)
      .replace(/\{contact\}/g, greetName)
      .replace(/\{rep\}/g, rep)
      .replace(/\{chain\}/g, getStoreChain())
      .replace(/\{store_cap\}/g, getStoreRef().replace(/^the /, 'The '))
      .replace(/\{store_short\}/g, getStoreShort())
      .replace(/\{store\}/g, getStoreRef())
      .replace(/\{customers\}/g, getStoreCustomers());
  }

  // ── Email scrubbing ──────────────────────────────────────────────
  // Google Places almost never returns an email, so we (1) try the saved
  // Notes email, then (2) scrape the prospect's website for a public address.
  // Scrape goes through a CORS-friendly read proxy since GitHub Pages is static.

  const GENERIC_EMAIL_PREFIXES = ['info', 'contact', 'hello', 'office', 'admin', 'sales', 'frontdesk', 'reception', 'support', 'team', 'service', 'booking', 'appointments', 'mail'];

  function getSavedEmail(prospect) {
    try {
      const ld = leadDataCache[getLeadHash(prospect)];
      if (ld && ld.contactEmail && ld.contactEmail.includes('@')) return ld.contactEmail.trim();
    } catch {}
    // Also sniff a saved free-text note for an email pattern
    try {
      const ld = leadDataCache[getLeadHash(prospect)];
      const note = (ld?.notes || getProspectNote(prospect.id || prospect.name) || '');
      const m = note.match(/[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/);
      if (m) return m[0];
    } catch {}
    return '';
  }

  // Resolve best-known email WITHOUT network: explicit field > saved/notes
  function resolveProspectEmail(prospect) {
    if (prospect.email && prospect.email.includes('@')) return prospect.email;
    const saved = getSavedEmail(prospect);
    if (saved) return saved;
    return '';
  }

  function rankEmail(email, prospect) {
    const e = email.toLowerCase();
    // Penalize file-ish / image-ish false positives
    if (/\.(png|jpg|jpeg|gif|webp|svg|css|js)$/i.test(e)) return -100;
    if (/(example|sentry|wixpress|godaddy|\.wpengine|@2x|\.wixpress|placeholder|yourdomain|domain\.com|email\.com|sample|test@|noreply|no-reply|donotreply|do-not-reply)/.test(e)) return -50;
    const prefix = e.split('@')[0];
    const domain = (e.split('@')[1] || '');
    let score = 0;
    if (GENERIC_EMAIL_PREFIXES.some(p => prefix === p)) score += 5;       // info@, contact@ etc are ideal cold targets
    else if (GENERIC_EMAIL_PREFIXES.some(p => prefix.startsWith(p))) score += 3;
    if (/(owner|manager|gm|frontoffice|principal|director|president|ceo)/.test(prefix)) score += 6;
    // Prefer an email whose domain matches the prospect's own website (avoids grabbing a
    // web-designer / vendor / social-widget address embedded in the page).
    if (prospect && prospect.website) {
      try {
        const host = new URL(prospect.website.startsWith('http') ? prospect.website : 'https://' + prospect.website).hostname.replace(/^www\./, '');
        const root = host.split('.').slice(-2).join('.');
        if (domain === host || domain.endsWith('.' + root) || domain === root) score += 8;
      } catch {}
    }
    // Free-mail providers are still useful for small businesses, but rank below own-domain
    if (/(gmail|yahoo|hotmail|outlook|aol|icloud|comcast|live|msn)\./.test(domain)) score += 2;
    if (e.endsWith('.com')) score += 1;
    return score;
  }

  // Decode common email obfuscations so "info [at] shop [dot] com", HTML-entity, and
  // simple JS-concatenated addresses are recoverable.
  function deobfuscateEmails(rawHtml) {
    let html = rawHtml;
    // HTML entity decode (numeric + named) via a detached element
    try {
      const ta = document.createElement('textarea');
      // decode in chunks to avoid pathological huge strings
      ta.innerHTML = html.replace(/&#(\d+);/g, (_, n) => '&#' + n + ';');
      html = html + '\n' + ta.value;
    } catch {}
    // Normalize [at]/(at)/ AT  and [dot]/(dot)/ DOT  spacing tricks
    let normalized = html
      .replace(/\s*[\[(<{]\s*(?:at|@)\s*[\])>}]\s*/gi, '@')
      .replace(/\s+(?:at)\s+/gi, '@')
      .replace(/\s*[\[(<{]\s*(?:dot|\.)\s*[\])>}]\s*/gi, '.')
      .replace(/\s+(?:dot)\s+/gi, '.');
    return html + '\n' + normalized;
  }

  function harvestEmails(html, found) {
    const decoded = deobfuscateEmails(html);
    // mailto: links first (highest confidence)
    for (const m of decoded.matchAll(/mailto:([^"'?>\s]+@[^"'?>\s]+)/gi)) {
      found.add(m[1].toLowerCase().replace(/[.,;:]+$/, ''));
    }
    // bare email patterns in the page text
    for (const m of decoded.matchAll(/[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/g)) {
      found.add(m[0].toLowerCase().replace(/[.,;:]+$/, ''));
    }
  }

  // Strip tags to readable text for name scanning.
  function htmlToText(html) {
    return html
      .replace(/<script[\s\S]*?<\/script>/gi, ' ')
      .replace(/<style[\s\S]*?<\/style>/gi, ' ')
      .replace(/<[^>]+>/g, ' ')
      .replace(/&nbsp;/gi, ' ')
      .replace(/&amp;/gi, '&')
      .replace(/\s+/g, ' ')
      .trim();
  }

  const NAME = '[A-Z][a-z]+(?:\\.?)?(?:\\s+[A-Z]\\.?)?\\s+[A-Z][a-z]+(?:-[A-Z][a-z]+)?';
  const NON_NAME_WORDS = /^(The|Our|Your|About|Contact|Home|Welcome|Services|Team|Staff|Menu|Hours|Location|Reviews|Gallery|Book|Call|Email|Privacy|Terms|Copyright|All|New|Best|Free|Read|View|Learn|More|Get|Meet|We|Us|My|This)$/;

  // Look for an owner / proprietor / decision-maker name on the page.
  function harvestOwnerNames(html, names) {
    const text = htmlToText(html);
    const patterns = [
      // "Owner: John Smith"  /  "Owner - John Smith"  /  "Owner, John Smith"
      new RegExp('(?:owner|proprietor|founder|co-?founder|president|principal|managing partner|general manager|gm|ceo)\\s*[:\\-,\\u2013]?\\s+(' + NAME + ')', 'gi'),
      // "John Smith, Owner"  /  "John Smith - Owner"  /  "John Smith, Founder & CEO"
      new RegExp('(' + NAME + ')\\s*[,\\-\\u2013]\\s*(?:the\\s+)?(?:owner|proprietor|founder|co-?founder|president|principal|managing partner|general manager|gm|ceo)', 'gi'),
      // "Meet John Smith" / "Owned by John Smith" / "Founded by John Smith"
      new RegExp('(?:meet|owned by|founded by|established by|run by|led by)\\s+(' + NAME + ')', 'gi'),
      // "Dr. John Smith" (common for dental/medical prospects)
      new RegExp('(Dr\\.?\\s+' + NAME + ')', 'g'),
    ];
    for (let i = 0; i < patterns.length; i++) {
      for (const m of text.matchAll(patterns[i])) {
        let nm = (m[1] || '').trim().replace(/\s+/g, ' ');
        if (!nm) continue;
        const first = nm.split(/\s+/)[0].replace(/\.$/, '');
        if (NON_NAME_WORDS.test(first)) continue;
        // weight: title-adjacent patterns (0,1) are strongest; "meet/owned by" (2) next; Dr. (3)
        const weight = i === 0 || i === 1 ? 5 : i === 2 ? 3 : 2;
        names.set(nm, Math.max(names.get(nm) || 0, weight));
      }
    }
  }

  // Normalize a phone string to just its digits (drop +1 country code).
  function phoneDigits(s) {
    let d = (s || '').replace(/[^0-9]/g, '');
    if (d.length === 11 && d.startsWith('1')) d = d.slice(1);
    return d;
  }
  function formatPhone(d) {
    if (d.length === 10) return `(${d.slice(0,3)}) ${d.slice(3,6)}-${d.slice(6)}`;
    return d;
  }

  // Look for phone numbers on the page (tel: links + text patterns), excluding
  // the business's already-listed number. Returns normalized 10-digit strings.
  function harvestPhones(html, phones, listedDigits) {
    const decoded = deobfuscateEmails(html); // reuse entity-decode pass
    const add = (raw, weight) => {
      const d = phoneDigits(raw);
      if (d.length !== 10) return;                 // US 10-digit only
      if (/^(0|1)/.test(d)) return;                // invalid area code start
      if (/^(\d)\1{9}$/.test(d)) return;           // 0000000000 etc
      if (listedDigits && d === listedDigits) return; // skip the business listing #
      phones.set(d, Math.max(phones.get(d) || 0, weight));
    };
    // tel: links are highest confidence
    for (const m of decoded.matchAll(/tel:\+?([0-9().\-\s]{7,20})/gi)) add(m[1], 5);
    // labeled numbers: "Cell: 555-...", "Mobile", "Direct", "Owner", "Text"
    for (const m of decoded.matchAll(/(cell|mobile|direct|owner|text|fax|call|phone|tel|reach)[^0-9]{0,15}(\+?1?[\s.\-]?\(?\d{3}\)?[\s.\-]?\d{3}[\s.\-]?\d{4})/gi)) {
      const isFax = /fax/i.test(m[1]);
      add(m[2], isFax ? 2 : 4);
    }
    // bare US phone patterns in the text
    for (const m of decoded.matchAll(/\(?\d{3}\)?[\s.\-]\d{3}[\s.\-]\d{4}/g)) add(m[0], 3);
  }

  // Fetch a URL through whichever CORS read-proxy responds first; falls back across proxies.
  async function fetchViaProxy(target, timeoutMs = 8000) {
    const proxies = [
      (u) => 'https://api.allorigins.win/raw?url=' + encodeURIComponent(u),
      (u) => 'https://corsproxy.io/?url=' + encodeURIComponent(u),
      (u) => 'https://thingproxy.freeboard.io/fetch/' + u,
      (u) => 'https://r.jina.ai/' + (u.startsWith('http') ? u : 'https://' + u),
    ];
    for (const build of proxies) {
      try {
        const res = await Promise.race([
          fetch(build(target)),
          new Promise((_, rej) => setTimeout(() => rej(new Error('timeout')), timeoutMs)),
        ]);
        if (res.ok) {
          const text = await res.text();
          if (text && text.length > 50) return text;
        }
      } catch { /* next proxy */ }
    }
    return '';
  }

  // ── Business research (for the smart multi-pronged email) ────────────
  // Pulls real, specific signals off the prospect's own website so the email
  // can reference what THIS business actually does — not generic filler.
  // Stashes { services:[], specialty, years, tagline } on prospect._research.
  const RESEARCH_STOP = /^(and|the|for|with|your|our|you|all|new|our|get|book|call|now|home|about|contact|menu|hours|more|read|view|learn|free|best|shop|team|staff|us|we|to|of|in|on|at|a|an|is|are|we're|welcome)$/i;

  function harvestBusinessResearch(html, acc) {
    const text = htmlToText(html);
    const low = text.toLowerCase();

    // Services / offerings: look for common list phrasing.
    const svcPatterns = [
      /(?:we (?:offer|provide|specialize in|do)|our services include|services[:\-]|specializing in|specialties[:\-])\s+([^.!?]{6,140})/gi,
    ];
    for (const re of svcPatterns) {
      for (const m of low.matchAll(re)) {
        const chunk = (m[1] || '').replace(/&amp;/g, '&');
        chunk.split(/,|\band\b|\/|\u2022|\|/).forEach(s => {
          const t = s.trim().replace(/[^a-z0-9 &'-]/gi, '').trim();
          const words = t.split(/\s+/).filter(Boolean);
          if (t.length >= 4 && t.length <= 34 && words.length <= 4 && !RESEARCH_STOP.test(words[0])) {
            acc.services.set(t, (acc.services.get(t) || 0) + 1);
          }
        });
      }
    }

    // "Since 1998" / "est. 2004" / "family-owned since" / "X years"
    const yr = low.match(/(?:since|established|est\.?|serving[^.]*since)\s*(19\d\d|20[0-2]\d)/);
    if (yr && !acc.years) acc.years = yr[1];
    const yrs = low.match(/(\d{1,3})\+?\s*years/);
    if (yrs && !acc.yearsCount) acc.yearsCount = yrs[1];

    // Trust signals worth name-dropping.
    if (/family[\s-]owned/.test(low)) acc.flags.add('family-owned');
    if (/locally[\s-]owned|local(?:ly)?\s+owned/.test(low)) acc.flags.add('locally-owned');
    if (/award[\s-]winning|voted best|best of/.test(low)) acc.flags.add('award-winning');
    if (/licensed (?:and|&) insured|licensed[\s,]+insured/.test(low)) acc.flags.add('licensed & insured');
    if (/free (?:estimate|consultation|quote)/.test(low)) acc.flags.add('free estimates');

    // Meta description often has a crisp one-liner about the business.
    const meta = html.match(/<meta[^>]+name=["']description["'][^>]+content=["']([^"']{20,180})["']/i);
    if (meta && !acc.tagline) acc.tagline = meta[1].replace(/&amp;/g, '&').replace(/\s+/g, ' ').trim();
  }

  // Crawl a few pages of the prospect's site and return a compact research object.
  async function researchProspect(prospect, opts = {}) {
    if (!prospect.website) { prospect._research = { empty: true }; return prospect._research; }
    let base;
    try { base = new URL(prospect.website.startsWith('http') ? prospect.website : 'https://' + prospect.website).origin; }
    catch { base = prospect.website.replace(/\/$/, ''); }
    const acc = { services: new Map(), years: '', yearsCount: '', flags: new Set(), tagline: '' };
    const paths = ['', '/about', '/about-us', '/services', '/what-we-do'];
    let count = 0;
    for (const p of paths) {
      if (count >= (opts.deep ? 5 : 4)) break;
      count++;
      try { const html = await fetchViaProxy(base + p, 7000); if (html) harvestBusinessResearch(html, acc); }
      catch { /* keep going */ }
    }
    const services = [...acc.services.entries()].sort((a, b) => b[1] - a[1]).map(([s]) => s).slice(0, 3);
    prospect._research = {
      services,
      years: acc.years || '',
      yearsCount: acc.yearsCount || '',
      flags: [...acc.flags],
      tagline: acc.tagline || '',
      empty: services.length === 0 && !acc.years && !acc.yearsCount && acc.flags.size === 0 && !acc.tagline,
    };
    return prospect._research;
  }

  // Deep-comb the prospect's website for a contact email: crawls the homepage +
  // common contact pages, follows contact/about links found on the homepage,
  // de-obfuscates addresses, tries multiple proxies, and ranks by own-domain match.
  async function scrapeWebsiteEmail(prospect, opts = {}) {
    if (!prospect.website) return '';
    let base;
    try {
      base = new URL(prospect.website.startsWith('http') ? prospect.website : 'https://' + prospect.website).origin;
    } catch {
      base = prospect.website.replace(/\/$/, '');
    }
    const commonPaths = [
      '', '/contact', '/contact-us', '/contactus', '/contact.html', '/about', '/about-us',
      '/get-in-touch', '/reach-us', '/connect', '/support', '/team', '/staff', '/our-team',
      '/location', '/locations', '/hours', '/book', '/appointments', '/schedule', '/quote',
    ];
    const visited = new Set();
    const found = new Set();
    const names = new Map();
    const phones = new Map();
    const listedDigits = phoneDigits(prospect.phone || prospect.formatted_phone_number || '');
    const queue = commonPaths.map(p => base + p);

    // 1) Grab the homepage first so we can discover real contact-page links.
    try {
      const home = await fetchViaProxy(base, 8000);
      if (home) {
        harvestEmails(home, found);
        harvestOwnerNames(home, names);
        harvestPhones(home, phones, listedDigits);
        // discover internal links whose text/href hints at contact/about/team pages
        for (const m of home.matchAll(/href=["']([^"'#]+)["'][^>]*>([^<]{0,60})/gi)) {
          const href = m[1];
          const label = (m[2] || '').toLowerCase();
          if (/(contact|about|team|staff|reach|connect|get.?in.?touch|location|book|appoint)/i.test(href + ' ' + label)) {
            try {
              const abs = new URL(href, base).href;
              if (abs.startsWith(base) && !queue.includes(abs)) queue.push(abs);
            } catch {}
          }
        }
      }
    } catch {}

    // 2) Crawl the queue (cap total pages to stay fast/polite).
    const MAX_PAGES = opts.deep ? 14 : 8;
    let count = 0;
    for (const target of queue) {
      if (count >= MAX_PAGES) break;
      const key = target.replace(/\/$/, '');
      if (visited.has(key)) continue;
      visited.add(key);
      count++;
      try {
        const html = await fetchViaProxy(target, 7000);
        if (html) { harvestEmails(html, found); harvestOwnerNames(html, names); harvestPhones(html, phones, listedDigits); }
      } catch { /* keep going */ }
      // Early exit only once we already have a strong own-domain hit AND an owner name
      const best = [...found].map(e => rankEmail(e, prospect)).sort((a, b) => b - a)[0] || 0;
      if (best >= 8 && names.size && !opts.deep) break;
    }

    const ranked = [...found]
      .filter(e => rankEmail(e, prospect) > -10)
      .sort((a, b) => rankEmail(b, prospect) - rankEmail(a, prospect));
    // stash the full ranked list so the UI can offer alternates
    prospect._emailCandidates = ranked.slice(0, 8);

    // Rank owner-name candidates and stash them for the UI / auto-fill.
    const rankedNames = [...names.entries()]
      .sort((a, b) => b[1] - a[1])
      .map(([n]) => n);
    prospect._ownerCandidates = rankedNames.slice(0, 5);
    prospect._scrapedOwner = rankedNames[0] || '';

    // Rank phone candidates (excluding the listed business number) for the UI.
    const rankedPhones = [...phones.entries()]
      .sort((a, b) => b[1] - a[1])
      .map(([d]) => formatPhone(d));
    prospect._phoneCandidates = rankedPhones.slice(0, 5);
    prospect._scrapedPhone = rankedPhones[0] || '';
    return ranked[0] || '';
  }

  // Called when the email panel opens: fill prospect.email from saved/notes,
  // and kick off a website scrape if we still don't have one.
  async function ensureProspectEmail(prospect, opts = {}) {
    const known = resolveProspectEmail(prospect);
    if (known && !prospect.email) { prospect.email = known; prospects = prospects; }
    // On a normal open, don't re-scrape if we already have an address. A forced
    // deep comb (opts.deep / opts.force) always runs, even to find alternates.
    if (prospect.email && prospect.email.includes('@') && !opts.force && !opts.deep) return;
    if (!prospect.website) return;
    if (prospect._emailScrapeTried && !opts.force && !opts.deep) return;
    prospect._emailScrapeTried = true;
    prospect._emailScrapeFailed = false;
    prospect._emailScraping = true;
    prospect._emailDeep = !!opts.deep;
    prospects = prospects;
    const scraped = await scrapeWebsiteEmail(prospect, opts);
    prospect._emailScraping = false;
    prospect._emailDeep = false;
    if (scraped) {
      // Deep comb should not silently overwrite a manually-chosen address.
      if (!prospect.email || !prospect._emailManual) {
        prospect.email = scraped;
        prospect._emailScraped = true;
        persistScrapedEmail(prospect, scraped);
      }
    } else if (!prospect.email) {
      prospect._emailScrapeFailed = true;
    }
    // Auto-fill owner name if we found one and there isn't a saved/manual name yet.
    if (prospect._scrapedOwner) {
      const savedName = (leadDataCache[getLeadHash(prospect)]?.ownerName || '').trim();
      if (!savedName && !prospect._ownerManual) {
        prospect._ownerScraped = true;
        persistScrapedOwner(prospect, prospect._scrapedOwner);
      }
    }
    // Auto-fill a scraped direct/cell phone if there isn't a saved/manual one yet.
    if (prospect._scrapedPhone) {
      const savedPhone = (leadDataCache[getLeadHash(prospect)]?.contactPhone || '').trim();
      if (!savedPhone && !prospect._phoneManual) {
        prospect._phoneScraped = true;
        persistScrapedPhone(prospect, prospect._scrapedPhone);
      }
    }
    prospects = prospects;
  }

  // User picks an alternate candidate from the deep-comb results.
  function chooseProspectEmail(prospect, email) {
    prospect.email = email;
    prospect._emailManual = true;
    prospect._emailScraped = true;
    prospects = prospects;
    persistScrapedEmail(prospect, email);
  }

  // User picks (or confirms) an owner-name candidate from the deep comb.
  function chooseProspectOwner(prospect, name) {
    prospect._ownerManual = true;
    prospect._ownerScraped = true;
    prospects = prospects;
    persistScrapedOwner(prospect, name);
  }

  // User picks (or confirms) a phone candidate from the deep comb.
  function chooseProspectPhone(prospect, phone) {
    prospect._phoneManual = true;
    prospect._phoneScraped = true;
    prospects = prospects;
    persistScrapedPhone(prospect, phone);
  }

  // Build the list of callable numbers for a prospect: the saved Notes contact
  // phone (with the saved owner/contact name) first, then the listed Google
  // number, then any website-scraped candidates - all de-duped by digits.
  // Used by the Call / Text buttons so a rep-entered number becomes selectable.
  function getCallablePhones(prospect) {
    const ld = leadDataCache[getLeadHash(prospect)] || {};
    const out = [];
    const seen = new Set();
    const push = (raw, label, saved = false) => {
      const d = phoneDigits(raw);
      if (d.length !== 10 || seen.has(d)) return;
      seen.add(d);
      out.push({ number: formatPhone(d), raw: d, label, saved });
    };
    // Saved Notes contact phone comes first (rep-entered = most trusted)
    if (ld.contactPhone) {
      const who = (ld.ownerName || '').trim();
      push(ld.contactPhone, who ? `${who} (from Notes)` : 'Contact (from Notes)', true);
    }
    // The business's listed number
    if (prospect.phone) push(prospect.phone, 'Listed number');
    // Website-scraped extras
    (prospect._phoneCandidates || []).forEach(ph => push(ph, 'Found on website'));
    return out;
  }

  // Auto-save a scraped email into the prospect's Notes (lead data) so it
  // syncs across devices. Never overwrites a manually-entered Notes email.
  async function persistScrapedEmail(prospect, email) {
    const id = getLeadHash(prospect);
    const existing = leadDataCache[id] || {};
    if (existing.contactEmail && existing.contactEmail.includes('@')) return; // keep manual entry
    const u = $user;
    const data = {
      ownerName: existing.ownerName || '',
      contactPhone: existing.contactPhone || '',
      contactEmail: email,
      notes: existing.notes || '',
      updatedBy: u?.name || u?.display_name || 'auto-scrub',
      emailSource: 'website',
    };
    leadDataCache[id] = { ...existing, ...data, updatedAt: new Date().toISOString(), prospectName: prospect.name, prospectAddress: prospect.address };
    leadDataCache = leadDataCache;
    try {
      if (await whenFirebaseReady(4000)) await saveLeadData(prospect.name, prospect.address, data);
    } catch {}
  }

  // Auto-save a scraped/selected owner name into the prospect's Notes (lead data)
  // so it syncs across devices and greets emails by name. Never clobbers a manual entry.
  async function persistScrapedOwner(prospect, name) {
    const id = getLeadHash(prospect);
    const existing = leadDataCache[id] || {};
    if (existing.ownerName && existing.ownerName.trim() && !prospect._ownerManual) return; // keep existing
    const u = $user;
    const data = {
      ownerName: name,
      contactPhone: existing.contactPhone || '',
      contactEmail: existing.contactEmail || (prospect.email && prospect.email.includes('@') ? prospect.email : ''),
      notes: existing.notes || '',
      updatedBy: u?.name || u?.display_name || 'auto-scrub',
      ownerSource: prospect._ownerManual ? 'website-confirmed' : 'website',
    };
    leadDataCache[id] = { ...existing, ...data, updatedAt: new Date().toISOString(), prospectName: prospect.name, prospectAddress: prospect.address };
    leadDataCache = leadDataCache;
    try {
      if (await whenFirebaseReady(4000)) await saveLeadData(prospect.name, prospect.address, data);
    } catch {}
  }

  // Auto-save a scraped/selected contact phone into the prospect's Notes (lead data).
  // Never clobbers a manual entry.
  async function persistScrapedPhone(prospect, phone) {
    const id = getLeadHash(prospect);
    const existing = leadDataCache[id] || {};
    if (existing.contactPhone && existing.contactPhone.trim() && !prospect._phoneManual) return;
    const u = $user;
    const data = {
      ownerName: existing.ownerName || '',
      contactPhone: phone,
      contactEmail: existing.contactEmail || (prospect.email && prospect.email.includes('@') ? prospect.email : ''),
      notes: existing.notes || '',
      updatedBy: u?.name || u?.display_name || 'auto-scrub',
      phoneSource: prospect._phoneManual ? 'website-confirmed' : 'website',
    };
    leadDataCache[id] = { ...existing, ...data, updatedAt: new Date().toISOString(), prospectName: prospect.name, prospectAddress: prospect.address };
    leadDataCache = leadDataCache;
    try {
      if (await whenFirebaseReady(4000)) await saveLeadData(prospect.name, prospect.address, data);
    } catch {}
  }

  // ── Shareable marketing graphics (mirrors Present.svelte) ─────────
  const SHARE_GRAPHICS = [
    { id: 'household-name', file: 'marketing/household-name.jpg', title: 'Become a Household Name' },
    { id: 'grow-your-business', file: 'marketing/grow-your-business.jpg', title: 'Grow Your Business' },
    { id: 'neighbors-customers', file: 'marketing/neighbors-customers.jpg', title: 'Turn Neighbors Into Customers' },
    { id: 'reach-local-families', file: 'marketing/reach-local-families.jpg', title: 'Reach Local Families Daily' },
    { id: 'billboard-vs-cart-cost', file: 'marketing/billboard-vs-cart-cost.jpg', title: 'Billboard vs Grocery Cart' },
    { id: 'easy-choice', file: 'marketing/easy-choice.jpg', title: 'Be the Easy Choice' },
    { id: 'fill-slow-hours', file: 'marketing/fill-slow-hours.jpg', title: 'Fill Your Slow Hours' },
    { id: 'drive-traffic-not-fees', file: 'marketing/drive-traffic-not-fees.jpg', title: 'Drive Traffic, Not 30% Fees' },
    { id: 'win-your-neighborhood', file: 'marketing/win-your-neighborhood.jpg', title: 'Win Your Neighborhood' },
    { id: 'every-customers-hand', file: 'marketing/every-customers-hand.jpg', title: "In Every Customer's Hand" },
    { id: 'register-tape-testimonial', file: 'marketing/register-tape-testimonial.jpg', title: 'Register Tape Testimonial' },
  ];
  function graphicUrl(g) {
    const origin = (typeof window !== 'undefined') ? window.location.origin : '';
    return origin + (import.meta.env.BASE_URL || '/') + g.file;
  }

  // ── Email video / image attachment (Google Drive link or phone gallery) ──
  // mailto: cannot carry real binary attachments, so we embed a clickable
  // link. Drive links are used as-is (normalized to a viewable URL); gallery
  // files are uploaded to Firebase Storage and the download URL is embedded.
  // When the device supports the Web Share API with files, the "Share" button
  // can also hand the real file to the native mail app.

  // Normalize a landing-page URL entered by the rep. These are the same
  // websites used when generating a counter-sign QR code: a full http(s)
  // link. We accept a bare domain and prepend https:// for convenience,
  // and return '' for blanks / the literal "none".
  function normalizeLandingUrl(url) {
    if (!url) return '';
    let u = String(url).trim();
    if (!u || u.toLowerCase() === 'none') return '';
    if (!/^https?:\/\//i.test(u)) u = 'https://' + u;
    return u;
  }

  function clearEmailLanding(prospect) {
    prospect._emailLandingUrl = '';
    prospects = prospects;
  }

  // Build the rep's IndoorMedia advertise-with landing page URL from their name.
  // Pattern (confirmed live): https://www.indoormedia.com/tape-sales/advertise-with-<first>-<last>/
  // Slug = lowercase, accents stripped, apostrophes/periods removed, any run of
  // non-alphanumerics -> single hyphen (so "Tyler Van Sant" -> tyler-van-sant).
  function repLandingUrl() {
    const name = ($user?.name || $user?.display_name || '').trim();
    if (!name) return '';
    const slug = name
      .normalize('NFD').replace(/[\u0300-\u036f]/g, '')
      .toLowerCase()
      .replace(/['’.]/g, '')
      .replace(/[^a-z0-9]+/g, '-')
      .replace(/^-+|-+$/g, '');
    if (!slug) return '';
    return `https://www.indoormedia.com/tape-sales/advertise-with-${slug}/`;
  }

  function useRepLanding(prospect) {
    const url = repLandingUrl();
    if (url) { prospect._emailLandingUrl = url; prospects = prospects; }
  }

  // Normalize a Google Drive share URL to a clean, openable link.
  function normalizeDriveLink(url) {
    if (!url) return '';
    const u = url.trim();
    // Pull the file id from common Drive URL shapes.
    const m = u.match(/\/file\/d\/([a-zA-Z0-9_-]+)/) || u.match(/[?&]id=([a-zA-Z0-9_-]+)/);
    if (m) return `https://drive.google.com/file/d/${m[1]}/view?usp=sharing`;
    return u;
  }

  function setEmailDriveLink(prospect, url) {
    const link = normalizeDriveLink(url);
    const isFolder = /\/drive\/folders\//i.test(link);
    prospect._emailAttachUrl = link;
    prospect._emailAttachName = isFolder ? 'Folder (Google Drive)' : 'Video (Google Drive)';
    prospect._emailAttachType = 'drive';
    prospect._emailAttachFile = null;
    prospects = prospects;
  }

  function clearEmailAttachment(prospect) {
    prospect._emailAttachUrl = '';
    prospect._emailAttachName = '';
    prospect._emailAttachType = '';
    prospect._emailAttachFile = null;
    prospect._emailAttachUploading = false;
    prospect._emailAttachProgress = 0;
    prospect._emailDriveInput = '';
    prospects = prospects;
  }

  // Handle a file chosen from the phone gallery / camera.
  async function handleEmailFilePick(prospect, ev) {
    const file = ev.target.files && ev.target.files[0];
    if (!file) return;
    prospect._emailAttachFile = file;
    prospect._emailAttachName = file.name || (file.type.startsWith('video') ? 'Video' : 'Image');
    prospect._emailAttachType = file.type.startsWith('video') ? 'video' : 'image';
    prospect._emailAttachUrl = '';
    prospect._emailAttachUploading = true;
    prospect._emailAttachProgress = 0;
    prospects = prospects;
    if (!(await whenFirebaseReady(4000))) {
      prospect._emailAttachUploading = false;
      prospect._emailAttachError = 'Cloud upload unavailable — you can still Share the file directly.';
      prospects = prospects;
      return;
    }
    const url = await uploadEmailAttachment(file, (p) => {
      prospect._emailAttachProgress = Math.round(p * 100);
      prospects = prospects;
    });
    prospect._emailAttachUploading = false;
    if (url) {
      prospect._emailAttachUrl = url;
      prospect._emailAttachError = '';
    } else {
      prospect._emailAttachError = 'Upload failed — you can still Share the file directly to your mail app.';
    }
    prospects = prospects;
  }

  // True when this device can attach the real file to a native share/mail sheet.
  function canShareFile(prospect) {
    try {
      return !!(prospect._emailAttachFile && navigator.canShare && navigator.canShare({ files: [prospect._emailAttachFile] }));
    } catch { return false; }
  }

  // Share the email (with the real file attached) via the native share sheet.
  async function shareEmailWithFile(tpl, prospect) {
    try {
      const subject = fillTemplate(tpl.subject, prospect);
      const text = composeEmailBody(tpl, prospect);
      const data = { title: subject, text };
      const files = [];
      // Real gallery/camera file already in hand.
      if (prospect._emailAttachFile) files.push(prospect._emailAttachFile);
      // Fetch the selected marketing graphic as a real file so it attaches
      // to the native mail/share sheet (image embedded as an attachment).
      if (prospect._emailGraphic) {
        const g = SHARE_GRAPHICS.find(x => x.id === prospect._emailGraphic);
        if (g) {
          const f = await urlToFile(graphicUrl(g), fileNameFor(g.title, g.file));
          if (f) files.push(f);
        }
      }
      if (files.length && navigator.canShare && navigator.canShare({ files })) {
        data.files = files;
      }
      await navigator.share(data);
      handleLeadAction(prospect, 'email');
    } catch (e) { /* user cancelled or unsupported */ }
  }

  // Fetch a same-origin asset URL and wrap it as a File for the Share API.
  async function urlToFile(url, filename) {
    try {
      const res = await fetch(url);
      if (!res.ok) return null;
      const blob = await res.blob();
      return new File([blob], filename, { type: blob.type || 'image/jpeg' });
    } catch { return null; }
  }
  function fileNameFor(title, srcPath) {
    const ext = (srcPath.match(/\.(jpe?g|png|webp|gif)$/i) || [,'jpg'])[1].toLowerCase();
    const base = String(title || 'graphic').toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-+|-+$/g, '') || 'graphic';
    return `${base}.${ext}`;
  }
  // True when this device can share files AND the rep has picked something to attach.
  function canShareGraphic(prospect) {
    try {
      if (!(navigator.canShare && navigator.share)) return false;
      const hasPick = !!prospect._emailGraphic || !!prospect._emailAttachFile;
      return hasPick && navigator.canShare({ files: [new File([''], 'x.jpg', { type: 'image/jpeg' })] });
    } catch { return false; }
  }

  // Build the email body with optional graphic + testimonial appended.
  function composeEmailBody(tpl, prospect) {
    const rawBody = tpl._dynamic && typeof tpl.body === 'function' ? tpl.body(prospect) : tpl.body;
    let body = fillTemplate(rawBody, prospect);
    const extras = [];
    // Landing page link — this is the REP'S IndoorMedia advertise-with page
    // (where prospects learn what the rep can do for their business), NOT the
    // prospect's own website.
    const landing = normalizeLandingUrl(prospect._emailLandingUrl);
    if (landing) {
      extras.push(`👉 See what we can do for your business:\n${landing}`);
    }
    if (prospect._emailAttachUrl) {
      const isVideo = prospect._emailAttachType === 'drive' || prospect._emailAttachType === 'video';
      const label = isVideo ? '🎥 Watch a quick video' : '🖼 See the details';
      extras.push(`${label}:\n${prospect._emailAttachUrl}`);
    }
    if (prospect._emailGraphic) {
      const g = SHARE_GRAPHICS.find(x => x.id === prospect._emailGraphic);
      if (g) extras.push(`Here's a quick look at how it works:\n${graphicUrl(g)}`);
    }
    if (prospect._emailTestimonial && prospect._emailTestimonialData) {
      const t = prospect._emailTestimonialData;
      const biz = (t.business_name || 'A local business').replace(/&#x27;/g, "'").replace(/&amp;/g, '&');
      const quote = (t.comments || 'Great results with IndoorMedia!').replace(/&#x27;/g, "'").replace(/&amp;/g, '&');
      let block = `What other businesses are saying:\n"${quote}"\n— ${biz}`;
      // Include the business contact info shown on the source testimonial page.
      const contactBits = [];
      if (t.grocery) contactBits.push('Advertising at ' + t.grocery);
      if (t.addr) contactBits.push(t.addr);
      if (t.phone) contactBits.push(t.phone);
      if (contactBits.length) block += `\n(${contactBits.join('  |  ')})`;
      if (t.url) block += `\nSee their ad: ${t.url}`;
      extras.push(block);
    }
    if (extras.length) {
      // Insert extras before the sign-off (last two lines: rep + IndoorMedia)
      const lines = body.split('\n');
      const signoffIdx = lines.lastIndexOf('Best,');
      const insertAt = signoffIdx > 0 ? signoffIdx : lines.length;
      const block = '\n' + extras.join('\n\n') + '\n';
      lines.splice(insertAt, 0, block);
      body = lines.join('\n');
    }
    return body;
  }

  // ── Rich HTML email body (image EMBEDDED inline via <img>) ──
  // The plaintext composeEmailBody() can only ever show a link to a graphic.
  // This builds an HTML version where the selected marketing graphic and any
  // attached image are placed inline as <img> tags. Copying this as text/html
  // to the clipboard means pasting into Gmail / Outlook shows the image
  // embedded in the email, not a bare URL.
  function escapeHtml(s) {
    return String(s == null ? '' : s)
      .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;').replace(/'/g, '&#39;');
  }
  function linkifyLine(line) {
    // Turn a bare URL on its own line into a clickable anchor.
    const t = line.trim();
    if (/^https?:\/\/\S+$/i.test(t)) {
      return `<a href="${escapeHtml(t)}">${escapeHtml(t)}</a>`;
    }
    return escapeHtml(line);
  }

  function composeEmailHtml(tpl, prospect) {
    const rawBody = tpl._dynamic && typeof tpl.body === 'function' ? tpl.body(prospect) : tpl.body;
    let body = fillTemplate(rawBody, prospect);

    // Build the HTML extras (embedded images instead of links).
    const extras = [];
    const landing = normalizeLandingUrl(prospect._emailLandingUrl);
    if (landing) {
      extras.push(`<p style="margin:14px 0;">👉 <a href="${escapeHtml(landing)}">See what we can do for your business</a></p>`);
    }
    if (prospect._emailAttachUrl) {
      const isVideo = prospect._emailAttachType === 'drive' || prospect._emailAttachType === 'video';
      if (isVideo) {
        extras.push(`<p style="margin:14px 0;">🎥 <a href="${escapeHtml(prospect._emailAttachUrl)}">Watch a quick video</a></p>`);
      } else {
        // Attached image → embed inline.
        extras.push(`<p style="margin:14px 0;"><img src="${escapeHtml(prospect._emailAttachUrl)}" alt="IndoorMedia" style="max-width:100%;height:auto;border-radius:8px;" /></p>`);
      }
    }
    if (prospect._emailGraphic) {
      const g = SHARE_GRAPHICS.find(x => x.id === prospect._emailGraphic);
      if (g) {
        extras.push(`<p style="margin:14px 0;">Here's a quick look at how it works:<br><img src="${escapeHtml(graphicUrl(g))}" alt="${escapeHtml(g.title)}" style="max-width:100%;height:auto;border-radius:8px;" /></p>`);
      }
    }
    if (prospect._emailTestimonial && prospect._emailTestimonialData) {
      const t = prospect._emailTestimonialData;
      const biz = (t.business_name || 'A local business').replace(/&#x27;/g, "'").replace(/&amp;/g, '&');
      const quote = (t.comments || 'Great results with IndoorMedia!').replace(/&#x27;/g, "'").replace(/&amp;/g, '&');
      let block = `<p style="margin:14px 0;">What other businesses are saying:<br><em>\u201c${escapeHtml(quote)}\u201d</em><br>\u2014 ${escapeHtml(biz)}`;
      const contactBits = [];
      if (t.grocery) contactBits.push('Advertising at ' + t.grocery);
      if (t.addr) contactBits.push(t.addr);
      if (t.phone) contactBits.push(t.phone);
      if (contactBits.length) block += `<br><span style="color:#555;">(${escapeHtml(contactBits.join('  |  '))})</span>`;
      if (t.url) block += `<br><a href="${escapeHtml(t.url)}">See their ad</a>`;
      block += `</p>`;
      extras.push(block);
    }

    // Convert the plaintext body into HTML paragraphs, inserting the extras
    // right before the sign-off line ("Best,").
    const lines = body.split('\n');
    const signoffIdx = lines.lastIndexOf('Best,');
    const insertAt = signoffIdx > 0 ? signoffIdx : lines.length;
    const beforeLines = lines.slice(0, insertAt);
    const afterLines = lines.slice(insertAt);
    const toHtmlBlock = (arr) => arr.map(l => l.trim() === '' ? '<br>' : linkifyLine(l)).join('<br>\n');
    const htmlParts = [];
    htmlParts.push(`<div style="font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:1.5;color:#222;">`);
    htmlParts.push(toHtmlBlock(beforeLines));
    if (extras.length) htmlParts.push(extras.join('\n'));
    if (afterLines.length) htmlParts.push('<br>\n' + toHtmlBlock(afterLines));
    htmlParts.push(`</div>`);
    return htmlParts.join('\n');
  }

  // Copy the email as BOTH rich HTML (image embedded) and plaintext fallback.
  // Falls back to plaintext-only copy if the browser lacks ClipboardItem.
  async function copyEmailRich(tpl, prospect) {
    const plain = composeEmailBody(tpl, prospect);
    const html = composeEmailHtml(tpl, prospect);
    try {
      if (typeof ClipboardItem !== 'undefined' && navigator.clipboard && navigator.clipboard.write) {
        const item = new ClipboardItem({
          'text/html': new Blob([html], { type: 'text/html' }),
          'text/plain': new Blob([plain], { type: 'text/plain' }),
        });
        await navigator.clipboard.write([item]);
      } else {
        await navigator.clipboard.writeText(plain);
      }
    } catch (e) {
      try { await navigator.clipboard.writeText(plain); } catch { /* ignore */ }
    }
    prospect._emailCopied = true; prospects = prospects;
    setTimeout(() => { prospect._emailCopied = false; prospects = prospects; }, 2000);
  }

  async function toggleEmailTestimonial(prospect, checked) {
    prospect._emailTestimonial = checked;
    prospects = prospects;
    if (checked && !prospect._emailTestimonialData) {
      const list = await getTestimonialsForCategory();
      prospect._emailTestimonialData = list && list.length ? list[0] : null;
      prospects = prospects;
    }
  }

  // Per-rep localStorage key so two reps sharing a device never see each
  // other's saved prospects. Cloud (Firestore) remains keyed by repId too.
  function _prospectsLSKey() {
    const rid = $user?.id;
    return rid ? `savedProspects__${rid}` : 'savedProspects';
  }

  function loadSavedProspects() {
    const key = _prospectsLSKey();
    let saved = localStorage.getItem(key);
    // One-time migration: if this rep has no scoped list yet but a legacy global
    // list exists AND it belonged to this rep, adopt it; otherwise ignore the
    // global list (it may be another rep's) and start clean from cloud.
    if (saved == null) {
      const legacyOwner = localStorage.getItem('savedProspects__owner');
      const legacy = localStorage.getItem('savedProspects');
      if (legacy != null && legacyOwner && String(legacyOwner) === String($user?.id)) {
        saved = legacy;
        localStorage.setItem(key, legacy);
      }
      // Drop the shared global key so it can't leak to the next rep on this device.
      try { localStorage.removeItem('savedProspects'); localStorage.removeItem('savedProspects__owner'); } catch {}
    }
    savedProspects = saved ? JSON.parse(saved) : [];
    // Backfill notes from prospectNotes if saved prospect has empty notes
    let updated = false;
    savedProspects.forEach(p => {
      if (!p.notes) {
        const note = getProspectNote(p.id || p.name);
        if (note) { p.notes = note; updated = true; }
      }
    });
    if (updated) localStorage.setItem(_prospectsLSKey(), JSON.stringify(savedProspects));
    // Stamp who owns this device's list (for safe legacy migration next login).
    try { if ($user?.id) localStorage.setItem('savedProspects__owner', String($user.id)); } catch {}
    // Pull cloud copy and merge so every device shows the full list
    syncProspectsFromCloud();
  }

  // Stable key for de-duping prospects across devices
  function prospectKey(p) {
    return p.id || p.placeId || (p.name && p.address ? `${p.name}|${p.address}` : p.name) || JSON.stringify(p);
  }

  // Build the best available Google reviews link for a prospect. Priority:
  //  1. place_id  -> deep-links straight to the Google reviews panel
  //  2. mapsUrl   -> the Google Maps listing (Reviews tab is right there)
  //  3. name+address search -> lands on the place's Google listing
  function reviewsUrl(p) {
    const pid = p.place_id || p.placeId;
    if (pid) return `https://search.google.com/local/reviews?placeid=${encodeURIComponent(pid)}`;
    if (p.mapsUrl) return p.mapsUrl;
    const q = [p.name, p.address].filter(Boolean).join(' ').trim();
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(q || p.name || '')}`;
  }
  function openReviews(p) {
    const url = reviewsUrl(p);
    if (typeof window !== 'undefined' && url) window.open(url, '_blank', 'noopener');
  }

  // Write the current saved list to both localStorage AND Firestore (per rep)
  function persistProspects() {
    localStorage.setItem(_prospectsLSKey(), JSON.stringify(savedProspects));
    const repId = $user?.id;
    if (repId) {
      // Fire-and-forget cloud write; localStorage already updated for instant UX
      whenFirebaseReady(4000).then((ready) => {
        if (ready) saveRepProspects(repId, savedProspects);
      });
    }
  }

  // Merge cloud-saved prospects into the local list (union by stable key).
  // Cloud is treated as source of truth for shared fields; newer wins by savedAt.
  async function syncProspectsFromCloud() {
    const repId = $user?.id;
    if (!repId) return;
    const ready = await whenFirebaseReady(6000);
    if (!ready) return;
    let cloud = [];
    try { cloud = await getRepProspects(repId); } catch { return; }
    if (!Array.isArray(cloud)) return;

    const byKey = new Map();
    // Seed with local first
    for (const p of savedProspects) byKey.set(prospectKey(p), p);
    // Merge cloud, preferring the more recently-updated record
    for (const c of cloud) {
      const k = prospectKey(c);
      const existing = byKey.get(k);
      if (!existing) {
        byKey.set(k, c);
      } else {
        const cT = Date.parse(c.savedAt || c.updatedAt || 0) || 0;
        const eT = Date.parse(existing.savedAt || existing.updatedAt || 0) || 0;
        byKey.set(k, cT >= eT ? { ...existing, ...c } : { ...c, ...existing });
      }
    }
    const merged = Array.from(byKey.values());
    // Only update if something actually changed (avoid loops)
    if (merged.length !== savedProspects.length || JSON.stringify(merged) !== JSON.stringify(savedProspects)) {
      savedProspects = merged;
      localStorage.setItem(_prospectsLSKey(), JSON.stringify(savedProspects));
      // Push the merged superset back up so all devices converge
      saveRepProspects(repId, savedProspects);
    }
  }

  function getProspectNote(id) {
    try {
      const notes = JSON.parse(localStorage.getItem('prospectNotes') || '{}');
      return notes[id] || '';
    } catch { return ''; }
  }

  // Pull the saved contact info a rep entered on the prospect card
  // (Owner/Decision Maker, Contact Phone, Contact Email, Notes) so it can
  // be embedded into calendar events and elsewhere. Falls back across the
  // Firebase lead cache, the prospect object, and local prospectNotes.
  function getProspectContactDetails(prospect) {
    if (!prospect) return { ownerName: '', contactPhone: '', contactEmail: '', notes: '' };
    let ld = {};
    try { ld = leadDataCache[getLeadHash(prospect)] || {}; } catch { ld = {}; }
    const ownerName = (ld.ownerName || prospect.contactName || prospect.contact_name || '').trim();
    const contactPhone = (ld.contactPhone || prospect.contactPhone || prospect.contact_phone || '').trim();
    const contactEmail = (ld.contactEmail || prospect.contactEmail || prospect.contact_email || '').trim();
    const notes = (ld.notes || getProspectNote(prospect.id || prospect.name) || '').trim();
    return { ownerName, contactPhone, contactEmail, notes };
  }

  // Extract a clean, human street NAME from a full street address: drop the
  // leading house number + leading compass direction, and strip the trailing
  // street-type suffix (St/Ave/Blvd/Hwy/etc) so "3805 SE Hawthorne Blvd" -> "Hawthorne".
  function streetNameFromAddress(addr) {
    if (!addr) return '';
    let s = String(addr).split(',')[0].trim();                 // before city/zip
    s = s.replace(/^\s*\d+\s*/, '');                            // drop house number
    s = s.replace(/^(N|S|E|W|NE|NW|SE|SW|North|South|East|West)\s+/i, ''); // drop leading direction
    s = s.replace(/\s+(Street|St|Avenue|Ave|Boulevard|Blvd|Road|Rd|Drive|Dr|Lane|Ln|Way|Highway|Hwy|Place|Pl|Court|Ct|Parkway|Pkwy|Circle|Cir|Terrace|Ter|Loop|Square|Sq)\.?\s*(N|S|E|W|NE|NW|SE|SW|North|South|East|West)?\.?$/i, '');
    return s.trim();
  }

  // Smart appointment title for meetings booked from a prospect card:
  //   "<Street|City> <Store Chain> Featuring <Business Name> to Their Shoppers"
  // Use the STREET name when the same chain has multiple stores in that city
  // (to disambiguate), otherwise use the CITY. Examples:
  //   "Centralia Safeway Featuring Quiznos to Their Shoppers"  (one Safeway in Centralia)
  //   "Hawthorne Fred Meyer Featuring Jiffy Lube to Their Shoppers"  (many Fred Meyers in Portland)
  function buildAppointmentTitle(prospect) {
    const store = selectedStore || {};
    const chain = (store.GroceryChain || store.StoreName || '').trim();
    const city = (store.City || '').trim();
    const business = (prospect?.name || '').trim();
    // Fallback to the old simple title if we lack store context.
    if (!chain || !business) return 'Visit: ' + business;
    // Count stores of the same chain in the same city.
    let sameCityCount = 0;
    try {
      sameCityCount = (allStores || []).filter(s =>
        (s.GroceryChain || '').toLowerCase() === chain.toLowerCase() &&
        (s.City || '').toLowerCase() === city.toLowerCase()
      ).length;
    } catch { sameCityCount = 0; }
    // >1 of this chain in the city -> disambiguate by street; else use city.
    let locale = city;
    if (sameCityCount > 1) {
      const street = streetNameFromAddress(store.Address);
      if (street) locale = street;
    }
    if (!locale) locale = city || chain;
    return `${locale} ${chain} Featuring ${business} to Their Shoppers`;
  }

  // Build the Google Calendar "Book Appointment" URL for a prospect, including
  // the rep-entered contact details so nothing gets lost on the calendar event.
  function buildAppointmentUrl(prospect) {
    const c = getProspectContactDetails(prospect);
    const lines = [
      'Prospect: ' + (prospect.name || ''),
      'Address: ' + (prospect.address || '')
    ];
    if (prospect.phone) lines.push('Business Phone: ' + prospect.phone);
    if (prospect.website) lines.push('Website: ' + prospect.website);
    if (c.ownerName) lines.push('Owner/Decision Maker: ' + c.ownerName);
    if (c.contactPhone) lines.push('Contact Phone: ' + c.contactPhone);
    if (c.contactEmail) lines.push('Contact Email: ' + c.contactEmail);
    lines.push('Store: ' + ((selectedStore?.GroceryChain || '') + ' ' + (selectedStore?.StoreName || '')).trim());
    lines.push('Rep: ' + ($user?.name || ''));
    let details = lines.join('\n');
    if (c.notes) details += '\n\n📝 Notes:\n' + c.notes;
    const add = 'tyler.vansant@indoormedia.com' + (inviteRepEmail ? ',' + inviteRepEmail : '');
    return 'https://calendar.google.com/calendar/render?action=TEMPLATE'
      + '&text=' + encodeURIComponent(buildAppointmentTitle(prospect))
      + '&details=' + encodeURIComponent(details)
      + '&location=' + encodeURIComponent(prospect.address || '')
      + '&add=' + encodeURIComponent(add);
  }

  function saveProspectNote(id, text) {
    try {
      const notes = JSON.parse(localStorage.getItem('prospectNotes') || '{}');
      notes[id] = text;
      localStorage.setItem('prospectNotes', JSON.stringify(notes));
    } catch {}
    // Also sync to savedProspects if this prospect is saved
    const idx = savedProspects.findIndex(p => (p.id || p.name) === id);
    if (idx >= 0) {
      savedProspects[idx].notes = text;
      persistProspects();
    }
  }

  function getTextTemplates(prospect) {
    const bizName = prospect.name || 'your business';
    const chain = selectedStore?.GroceryChain || 'the grocery store';
    const rawStreet = selectedStore?.Address?.split(',')[0]?.trim() || '';
    const street = rawStreet.replace(/^\d+\s+/, '');
    const city = selectedStore?.City || '';
    const storeName = street && city ? `${chain} on ${street} in ${city}` : chain;
    const repName = $user?.name || $user?.first_name || '[Your Name]';
    const subcat = selectedSubcategory || selectedCategory?.replace(/^[^\s]+\s/, '') || 'business';
    const templates = [
      { label: '🤝 Cold Intro', msg: `Hey! This is ${repName} with IndoorMedia. I work with ${storeName} — we're featuring one ${subcat.toLowerCase()} on their register tape to all their shoppers. Got 10 min this week to chat?` },
      { label: '📊 Value Drop', msg: `Hi it's ${repName} w/ IndoorMedia. We put local businesses on the register tape at ${storeName}. ${subcat}s in the area are seeing great results. Interested in hearing how it works?` },
      { label: '⏰ Follow-up', msg: `Hey just circling back — still interested in getting ${bizName} in front of all the shoppers at ${storeName}? Happy to swing by whenever works` },
      { label: '🔥 Last Spot', msg: `Hey! One ad spot left at ${storeName} this cycle — wanted to give ${bizName} first dibs before it fills. Want me to send details?` },
      { label: '🔄 Re-engage', msg: `Hey! We talked a while back about getting ${bizName} on the tape at ${storeName}. Lot of businesses have jumped on since then. Worth another look?` },
      { label: '📸 Post-Visit', msg: `Great meeting you! Here's what we talked about — featuring ${bizName} to thousands of shoppers at ${storeName}. Any questions just text me back 👍` }
    ];

    // ⭐ Social-proof template: VAGUELY references how many similar advertisers
    // we work with (by same business name/franchise or category) rather than
    // quoting one verbatim — e.g. “we work with several Menchie's and send them
    // hundreds of new customers.” Matched when the Text panel opens.
    const t = prospect._textTestimonial;
    let proofMsg;
    const several = (n) => (n >= 8 ? 'a lot of' : n >= 4 ? 'several' : n >= 2 ? 'a couple of' : 'another');
    const plural = (s) => /s$/i.test(s) ? s : (s + 's');
    if (t && t._label) {
      let who;
      if (t._basis === 'name') {
        // Same business / franchise name (e.g. “Menchie's”).
        who = t._count >= 2 ? `${several(t._count)} ${plural(t._label)} locations` : `${t._label}`;
      } else {
        // Same sub/main category (e.g. “pizza shops”).
        const cat = (t._label || subcat).toLowerCase();
        who = `${several(t._count)} ${plural(cat)}`;
      }
      proofMsg = `Hi, it's ${repName} w/ IndoorMedia. We run register-tape ads at ${storeName}. We already work with ${who} and send them hundreds of new customers — I think we could do the same for ${bizName}. Got 10 min to chat?`;
    } else if (prospect._textTestimonial === null) {
      // Loaded but no match found — generic category social-proof line.
      proofMsg = `Hi, it's ${repName} w/ IndoorMedia. We work with ${plural(subcat.toLowerCase())} advertising on the register tape at ${storeName} and send them tons of new customers — think ${bizName} could see the same. Worth a quick chat?`;
    } else {
      // Still loading the match.
      proofMsg = `Hi, it's ${repName} w/ IndoorMedia. We work with lots of local businesses at ${storeName} and drive them real foot traffic — got 10 min to chat about featuring ${bizName}?`;
    }
    // If the rep picked a testimonial to share, append its public PDF/page link.
    if (prospect._textTestimonialData && prospect._textTestimonialData.url) {
      const td = prospect._textTestimonialData;
      const bizLabel = td.business_name ? td.business_name.split(/[-–,(]/)[0].trim() : 'a happy advertiser';
      proofMsg += `\n\nHere's a real one from ${bizLabel}: ${td.url}`;
    }
    templates.splice(2, 0, { label: '⭐ Social Proof', msg: proofMsg });
    return templates;
  }

  function trackSearch(category, subcategory, storeName) {
    try {
      const searches = JSON.parse(localStorage.getItem('impro_searches') || '[]');
      searches.push({ category, subcategory, store: storeName, date: new Date().toISOString(), rep: $user?.name || 'Unknown' });
      localStorage.setItem('impro_searches', JSON.stringify(searches.slice(-500))); // keep last 500
      // Log to activity/analytics (local daily summary + Firebase cross-device rollup).
      // This is what makes the "Searches" column populate for managers.
      logActivity('search', {
        rep: $user?.name || 'Unknown',
        category, subcategory, store: storeName || '',
        // Deep-link back into the same category/subcategory under this store.
        openTarget: 'prospect-search', storeName: storeName || '',
      });
    } catch (e) { console.warn('Track search error:', e); }
  }

  function trackPhoneClick(prospect) {
    try {
      const clicks = JSON.parse(localStorage.getItem('impro_phone_clicks') || '[]');
      clicks.push({ business: prospect.name, phone: prospect.phone, address: prospect.address || '', date: new Date().toISOString(), rep: $user?.name || 'Unknown' });
      localStorage.setItem('impro_phone_clicks', JSON.stringify(clicks.slice(-500)));
      phoneClicks = clicks;
      logActivity('call', {
        business: prospect.name,
        rep: $user?.name || 'Unknown',
        phone: prospect.phone || '',
        address: prospect.address || '',
      });
    } catch (e) { console.warn('Track phone click error:', e); }
  }

  // Attribution: match prospect phone clicks → contracts
  function norm(s) { return (s || '').toLowerCase().replace(/[^a-z0-9 ]/g, ' ').replace(/\s+/g, ' ').trim(); }

  // ============================================================================
  // SMART CONTACTS — Import (vCard/CSV) + Export (“Save to Contacts” via vCard)
  // ----------------------------------------------------------------------------
  // A web PWA can't silently read/write the phone address book (no portable
  // browser API). The universal mechanism that works on BOTH iOS and Android is
  // the vCard (.vcf) file: exporting one hands it to the OS Contacts app;
  // importing one is the user's own exported address book. We parse that,
  // detect which entries look like BUSINESSES, and match them against the
  // customer/store database so Tyler instantly sees who's already a customer,
  // who's a known store-area prospect, and who's brand new.
  // ============================================================================
  let contactsView = 'intro';   // intro | review
  let contactsImporting = false;
  let contactsParsed = [];      // [{ name, org, phone, email, address, title, _biz, _match }]
  let contactsError = '';
  let contactsStats = { total: 0, businesses: 0, customers: 0, prospects: 0, nouveau: 0 };
  let contactsFilter = 'business'; // business | all
  let contactsImported = 0;

  // Words that strongly suggest a contact is a BUSINESS, not a person.
  const BIZ_HINTS = /\b(inc|llc|l\.l\.c|corp|co\.?|company|ltd|restaurants?|cafe|caf\u00e9|grill|bar|pub|pizza|pizzeria|tacos?|burritos?|sushi|bbq|bakery|donuts?|deli|market|grocery|store|shop|boutique|salons?|spa|barber|nails?|dental|dentist|clinic|medical|chiropract|auto|automotive|tires?|repair|mechanic|collision|body shop|detailing|car wash|realty|realtor|insurance|law|attorney|legal|cpa|accounting|tax|plumbing|plumber|hvac|heating|cooling|electric|roofing|landscap|lawn|cleaners?|cleaning|janitorial|construction|contractor|remodel|flooring|painting|fitness|gym|yoga|studio|academy|school|daycare|church|bank|credit union|pharmacy|florist|flowers|jewelry|jeweler|optical|vision|eye care|vet|veterinar|pets?|grooming|hotel|motel|inn|catering|brewery|winery|distillery|liquor|smoke|vape|dispensary|cannabis|tattoo|photography|print|signs?|apparel|clothing|furniture|mattress|hardware|nursery|gas|fuel|towing|transmission|muffler|windshield|glass|locksmith|moving|storage|laundry|dry clean|massage|wellness|therapy|urgent care|orthodont)\b/i;

  function looksLikeBusiness(name, org, title) {
    const hay = `${name || ''} ${org || ''} ${title || ''}`;
    if (org && org.trim()) return true;               // has an ORG field → business
    if (BIZ_HINTS.test(hay)) return true;             // keyword hit
    // Name with no spaces + ampersand ("Joe & Sons") or ALLCAPS brand-ish.
    if (/[&@]/.test(name || '')) return true;
    return false;
  }

  // Unescape vCard values (\n \, \; \\).
  function vcUnescape(v) {
    return (v || '').replace(/\\n/gi, ' ').replace(/\\,/g, ',').replace(/\\;/g, ';').replace(/\\\\/g, '\\').trim();
  }

  // Parse a vCard (.vcf) text blob into contact records. Handles multiple
  // VCARD blocks, folded lines, TYPE params, and quoted-printable lightly.
  function parseVCard(text) {
    const out = [];
    // Unfold: continuation lines start with a space/tab.
    const unfolded = text.replace(/\r\n/g, '\n').replace(/\n[ \t]/g, '');
    const blocks = unfolded.split(/BEGIN:VCARD/i).slice(1);
    for (const blk of blocks) {
      const lines = blk.split('\n');
      let rec = { name: '', org: '', phone: '', email: '', address: '', title: '', _phones: [], _emails: [] };
      for (let line of lines) {
        if (/^END:VCARD/i.test(line)) break;
        const ci = line.indexOf(':');
        if (ci < 0) continue;
        const rawKey = line.slice(0, ci);
        const val = line.slice(ci + 1);
        const key = rawKey.split(';')[0].toUpperCase().replace(/^ITEM\d+\./, '');
        if (key === 'FN') rec.name = vcUnescape(val);
        else if (key === 'N' && !rec.name) {
          const parts = val.split(';').map(vcUnescape);
          rec.name = [parts[1], parts[0]].filter(Boolean).join(' ').trim();
        } else if (key === 'ORG') rec.org = vcUnescape(val.split(';')[0]);
        else if (key === 'TITLE') rec.title = vcUnescape(val);
        else if (key === 'TEL') rec._phones.push(vcUnescape(val));
        else if (key === 'EMAIL') rec._emails.push(vcUnescape(val));
        else if (key === 'ADR') {
          const p = val.split(';').map(vcUnescape).filter(Boolean);
          rec.address = p.join(', ').replace(/^,\s*/, '');
        }
      }
      rec.phone = rec._phones[0] || '';
      rec.email = rec._emails[0] || '';
      if (rec.name || rec.org || rec.phone) out.push(rec);
    }
    return out;
  }

  // Parse a CSV address-book export (Google/Outlook style). Best-effort header
  // sniffing for name/company/phone/email/address columns.
  function parseContactsCSV(text) {
    const rows = csvToRows(text);
    if (rows.length < 2) return [];
    const header = rows[0].map(h => h.toLowerCase().trim());
    const find = (...keys) => header.findIndex(h => keys.some(k => h.includes(k)));
    const iName = find('name', 'full name', 'display name');
    const iFirst = find('first name', 'given');
    const iLast = find('last name', 'family', 'surname');
    const iOrg = find('organization', 'company', 'org');
    const iPhone = header.findIndex(h => h.includes('phone') || h.includes('mobile') || h.includes('tel'));
    const iEmail = header.findIndex(h => h.includes('e-mail') || h.includes('email'));
    const iAddr = header.findIndex(h => h.includes('address') || h.includes('street'));
    const out = [];
    for (let r = 1; r < rows.length; r++) {
      const row = rows[r];
      if (!row || !row.length) continue;
      let name = iName >= 0 ? (row[iName] || '').trim() : '';
      if (!name && (iFirst >= 0 || iLast >= 0)) name = [row[iFirst], row[iLast]].filter(Boolean).join(' ').trim();
      const org = iOrg >= 0 ? (row[iOrg] || '').trim() : '';
      const phone = iPhone >= 0 ? (row[iPhone] || '').trim() : '';
      const email = iEmail >= 0 ? (row[iEmail] || '').trim() : '';
      const address = iAddr >= 0 ? (row[iAddr] || '').trim() : '';
      if (name || org || phone) out.push({ name, org, phone, email, address, title: '' });
    }
    return out;
  }

  // Minimal CSV tokenizer (handles quoted fields + embedded commas/quotes).
  function csvToRows(text) {
    const rows = [];
    let row = [], field = '', inQ = false;
    const s = text.replace(/\r\n/g, '\n');
    for (let i = 0; i < s.length; i++) {
      const c = s[i];
      if (inQ) {
        if (c === '"') { if (s[i + 1] === '"') { field += '"'; i++; } else inQ = false; }
        else field += c;
      } else {
        if (c === '"') inQ = true;
        else if (c === ',') { row.push(field); field = ''; }
        else if (c === '\n') { row.push(field); rows.push(row); row = []; field = ''; }
        else field += c;
      }
    }
    if (field.length || row.length) { row.push(field); rows.push(row); }
    return rows;
  }

  // Match a parsed business contact against the customer DB (contracts) and the
  // store/prospect DB. Returns { type, label, record } — type in
  // customer | prospect | new.
  function matchContactToDb(rec) {
    const bizName = norm(rec.org || rec.name);
    const digits = (rec.phone || '').replace(/\D/g, '');
    const last7 = digits.length >= 7 ? digits.slice(-7) : '';
    const stop = new Set(['the','and','inc','llc','corp','co','company','ltd','auto','car','wash','restaurant','cafe','shop','store','bar','grill','pizza','salon','spa','dental','repair','service','services','center','new','old']);
    const words = bizName.split(' ').filter(w => w.length > 2 && !stop.has(w));

    // 1) Existing CUSTOMER (contracts): exact phone → exact name → fuzzy.
    let cust = null;
    if (last7) cust = allContracts.find(c => { const d = (c.contact_phone || '').replace(/\D/g, ''); return d.length >= 7 && d.slice(-7) === last7; });
    if (!cust && bizName) cust = allContracts.find(c => norm(c.business_name) === bizName);
    if (!cust && words.length) {
      cust = allContracts.find(c => {
        const cw = norm(c.business_name).split(' ').filter(w => w.length > 2 && !stop.has(w));
        if (!cw.length) return false;
        const common = words.filter(w => cw.includes(w));
        return common.length >= 2 && common.length / Math.max(words.length, cw.length) >= 0.6;
      });
    }
    if (cust) return { type: 'customer', label: `Customer of ${cust.sales_rep || 'IndoorMedia'}`, record: cust };

    // 2) Already a SAVED prospect of this rep.
    if (bizName) {
      const sp = savedProspects.find(p => norm(p.name) === bizName);
      if (sp) return { type: 'prospect', label: 'Already in your saved leads', record: sp };
    }
    return { type: 'new', label: 'New — not in database yet', record: null };
  }

  async function handleContactsFile(e) {
    contactsError = '';
    const file = e.target.files && e.target.files[0];
    if (!file) return;
    contactsImporting = true;
    contactsImported = 0;
    try {
      const text = await file.text();
      let parsed = [];
      if (/BEGIN:VCARD/i.test(text)) parsed = parseVCard(text);
      else if (/[,;].*[,;]/.test(text.split('\n')[0] || '')) parsed = parseContactsCSV(text);
      else { contactsError = 'Unrecognized file. Export your contacts as a .vcf (vCard) or .csv file and try again.'; contactsImporting = false; return; }

      // Flag businesses + match against DB.
      parsed.forEach(r => {
        r._biz = looksLikeBusiness(r.name, r.org, r.title);
        r._match = r._biz ? matchContactToDb(r) : { type: 'person', label: 'Looks like a person', record: null };
        r._selected = r._biz && r._match.type !== 'customer'; // default-select importable prospects
      });
      // Business contacts first, then by match type.
      const rank = { new: 0, prospect: 1, customer: 2, person: 3 };
      parsed.sort((a, b) => (b._biz - a._biz) || (rank[a._match.type] - rank[b._match.type]) || (a.name || a.org || '').localeCompare(b.name || b.org || ''));
      contactsParsed = parsed;
      const biz = parsed.filter(r => r._biz);
      contactsStats = {
        total: parsed.length,
        businesses: biz.length,
        customers: biz.filter(r => r._match.type === 'customer').length,
        prospects: biz.filter(r => r._match.type === 'prospect').length,
        nouveau: biz.filter(r => r._match.type === 'new').length,
      };
      contactsFilter = 'business';
      contactsView = 'review';
    } catch (err) {
      console.warn('[contacts import] failed:', err);
      contactsError = 'Could not read that file. Make sure it\u2019s a .vcf or .csv export.';
    } finally {
      contactsImporting = false;
      e.target.value = '';
    }
  }

  // Import the selected new-business contacts as saved prospects.
  function importSelectedContacts() {
    const picks = contactsParsed.filter(r => r._biz && r._selected && r._match.type === 'new');
    let added = 0;
    for (const r of picks) {
      const name = (r.org || r.name || '').trim();
      if (!name) continue;
      if (savedProspects.some(p => norm(p.name) === norm(name))) continue;
      savedProspects = [...savedProspects, {
        name,
        address: r.address || '',
        category: '', mainCategory: '',
        contactName: r.org ? r.name : '',
        phone: r.phone || '',
        email: r.email || '',
        rating: 0, reviews: 0,
        score: 60,
        savedAt: new Date().toISOString(),
        status: 'new',
        notes: 'Imported from contacts' + (r.email ? ` · ${r.email}` : ''),
        _imported: true,
      }];
      added++;
    }
    persistProspects();
    contactsImported = added;
  }

  // ---- EXPORT: build a vCard for a prospect and hand it to the OS ----
  function vcEscape(v) { return (v || '').toString().replace(/\\/g, '\\\\').replace(/\n/g, '\\n').replace(/,/g, '\\,').replace(/;/g, '\\;'); }

  function prospectVCard(prospect) {
    const biz = prospect.name || 'Business';
    const owner = (leadDataCache[getLeadHash(prospect)]?.ownerName) || prospect.contactName || prospect._scrapedOwner || '';
    const phone = prospect.phone || (leadDataCache[getLeadHash(prospect)]?.contactPhone) || prospect._scrapedPhone || '';
    const email = prospect.email || resolveProspectEmail(prospect) || (leadDataCache[getLeadHash(prospect)]?.contactEmail) || '';
    const addr = prospect.address || '';
    const fn = owner || biz; // display name: owner if known, else the business
    const lines = [
      'BEGIN:VCARD', 'VERSION:3.0',
      `FN:${vcEscape(fn)}`,
      `N:${vcEscape(fn)};;;;`,
      `ORG:${vcEscape(biz)}`,
    ];
    if (phone) lines.push(`TEL;TYPE=WORK,VOICE:${vcEscape(phone)}`);
    if (email) lines.push(`EMAIL;TYPE=WORK:${vcEscape(email)}`);
    if (addr) lines.push(`ADR;TYPE=WORK:;;${vcEscape(addr)};;;;`);
    if (prospect.website) lines.push(`URL:${vcEscape(prospect.website)}`);
    lines.push(`NOTE:${vcEscape('IndoorMedia prospect' + (prospect.category ? ' · ' + prospect.category : ''))}`);
    lines.push('END:VCARD');
    return lines.join('\r\n');
  }

  function saveProspectToContacts(prospect) {
    try {
      const vcf = prospectVCard(prospect);
      const blob = new Blob([vcf], { type: 'text/vcard;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      const safe = (prospect.name || 'contact').replace(/[^a-z0-9]+/gi, '-').replace(/^-+|-+$/g, '').toLowerCase() || 'contact';
      a.download = `${safe}.vcf`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(() => URL.revokeObjectURL(url), 4000);
      prospect._savedToContacts = true;
      prospects = prospects;
    } catch (err) {
      console.warn('[save to contacts] failed:', err);
    }
  }

  function getAttribution(prospect) {
    if (!allContracts.length) return null;
    const pName = norm(prospect.name);
    const pPhone = (prospect.phone || '').replace(/\D/g, '');
    
    // Generic words to ignore in fuzzy matching
    const stopWords = new Set(['the','and','inc','llc','corp','auto','car','wash','restaurant','cafe','shop','store','bar','grill','pizza','salon','spa','dental','repair','service','services','center','east','west','north','south','new','old','big','little','great']);
    
    const pWords = pName.split(' ').filter(w => w.length > 2 && !stopWords.has(w));
    const pZip = ((prospect.address || '').match(/\b(\d{5})\b/) || [])[1] || '';

    // Priority-ordered matching so the CORRECT record always wins over a
    // coincidental fuzzy hit. Many customers share generic names (e.g. several
    // "X Mexican Food" restaurants), so a single .find() that mixes exact +
    // fuzzy rules can return the wrong (earlier) record. We do three passes
    // across ALL contracts: exact phone → exact name → corroborated fuzzy.

    // Pass 1: exact phone (7+ digits). Strongest signal.
    let match = null;
    if (pPhone.length >= 7) {
      match = allContracts.find(c => {
        const cPhone = (c.contact_phone || '').replace(/\D/g, '');
        return cPhone.length >= 7 && pPhone.slice(-7) === cPhone.slice(-7);
      }) || null;
    }

    // Pass 2: exact normalized business-name match.
    if (!match) {
      match = allContracts.find(c => norm(c.business_name) === pName) || null;
    }

    // Pass 3: substantial name overlap — 2+ meaningful words AND ≥60% overlap.
    // To avoid generic-name false positives ("mexican food", "taco"), when the
    // prospect address has a ZIP, prefer a fuzzy candidate whose address shares
    // that ZIP; only fall back to the first fuzzy candidate if none corroborate.
    if (!match && pWords.length) {
      const fuzzy = allContracts.filter(c => {
        const cWords = norm(c.business_name).split(' ').filter(w => w.length > 2 && !stopWords.has(w));
        if (!cWords.length) return false;
        const common = pWords.filter(w => cWords.includes(w));
        return common.length >= 2 && (common.length / Math.max(pWords.length, cWords.length)) >= 0.6;
      });
      if (fuzzy.length) {
        match = (pZip && fuzzy.find(c => (c.address || '').includes(pZip))) || fuzzy[0];
      }
    }

    if (!match) return null;
    
    // Check if there's a phone click for this prospect
    const callMade = phoneClicks.find(c => {
      const cBiz = norm(c.business);
      const cWords = cBiz.split(' ').filter(w => w.length > 2 && !stopWords.has(w));
      const common = pWords.filter(w => cWords.some(cw => cw === w));
      return common.length >= 2 || pName === cBiz;
    });
    
    return { contract: match, callMade };
  }

  function saveProspect(prospect) {
    if (!savedProspects.find(p => p.id === prospect.id)) {
      // Carry over notes from prospectNotes if they exist
      const existingNote = getProspectNote(prospect.id || prospect.name);
      // Stamp the store this lead was searched/saved under so it can be
      // surfaced back on that store's page later (Saved Leads button).
      const storeStamp = selectedStore ? {
        _savedStoreName: selectedStore.StoreName || '',
        _savedStoreCity: selectedStore.City || '',
        _savedStoreChain: selectedStore.GroceryChain || '',
        _savedStoreLat: selectedStore.latitude || selectedStore.Latitude || null,
        _savedStoreLng: selectedStore.longitude || selectedStore.Longitude || null
      } : {};
      savedProspects = [...savedProspects, { ...prospect, ...storeStamp, savedAt: new Date().toISOString(), status: 'new', notes: existingNote || '' }];
      persistProspects();
      alert(`✅ Saved: ${prospect.name}`);
    }
  }

  function deleteProspect(id) {
    savedProspects = savedProspects.filter(p => p.id !== id);
    persistProspects();
  }

  function updateProspectNotes(id, notes) {
    const idx = savedProspects.findIndex(p => p.id === id);
    if (idx >= 0) {
      savedProspects[idx].notes = notes;
      persistProspects();
    }
    // Also sync to prospectNotes store
    try {
      const allNotes = JSON.parse(localStorage.getItem('prospectNotes') || '{}');
      allNotes[id] = notes;
      localStorage.setItem('prospectNotes', JSON.stringify(allNotes));
    } catch {}
  }

  function onProspectStoreResults(e) {
    filteredStoreResults = e.detail || [];
  }

  function selectStoreFromBrowse(store) {
    selectedStore = store;
    lookupStorePhone(store);
    checkStoreTestimonial();
    storeSearchQuery = '';
    filteredStoreResults = [];
    view = 'categories';
    try {
      logActivity('store_view', {
        rep: $user?.name || 'Unknown',
        store: store?.StoreName || '',
        openTarget: 'prospect-store',
      });
    } catch {}
  }

  function goBack() {
    if (view === 'results') {
      // If we opened a lead as a full card, return to its lead list
      if (prospects.length === 1 && prospects[0]?._sourceLead) {
        prospects = [];
        view = leadReturnView || 'hot-leads';
        return;
      }
      view = 'subcategories';
      selectedSubcategory = null;
    } else if (view === 'subcategories') {
      view = 'categories';
      selectedCategory = null;
    } else if (view === 'categories') {
      if (nearbyStores.length > 0) {
        view = 'nearby-stores';
      } else {
        view = 'browse-stores';
      }
      selectedStore = null;
    } else if (view === 'nearby-stores') {
      view = 'main';
      userLocation = null;
      nearbyStores = [];
    } else if (view === 'browse-stores') {
      view = 'main';
      storeSearchQuery = '';
      filteredStoreResults = [];
    } else if (view === 'saved') {
      view = 'main';
    } else if (view === 'contacts') {
      if (contactsView === 'review') { contactsView = 'intro'; contactsParsed = []; }
      else view = 'main';
    } else if (view === 'ad-intel') {
      view = adIntelReturnView || 'main';
    } else if (view !== 'main') {
      // Any other leaf view (call-in, hot-leads, pending, submit-lead, team)
      // backs out to main, which Main.svelte flips to the Store Network.
      view = 'main';
    }
  }

  // ── OBJECTIONS & REBUTTALS (from Appointment Setting Packet) ──────────────
  // Quick comebacks for reps while live on a call. Tap an objection to expand.
  // The "phrase that pays" closes nearly every rebuttal: "My product works! And it's so low cost!"
  const OBJECTIONS = [
    {
      id: 'budget',
      q: '\"I just spent all my advertising budget.\"',
      tags: ['budget', 'money', 'spent', 'afford', 'expensive', 'cost'],
      rebuttals: [
        "Boy am I glad you said that. It's amazing how many of our customers felt the same way until they found out how well it's working for their business neighbors. Again \u2014 my product works, and it's so low cost!",
        "First off, congratulations on having a budget \u2014 most business people I deal with don't. A budget is a guideline; once you see the responses my other clients get and how inexpensive it is, I'm sure you can find a way to make room. My product works, and it's so low cost!"
      ]
    },
    {
      id: 'tried-before',
      q: '\"I tried it before and it doesn\u2019t work.\"',
      tags: ['tried', 'before', "doesn't work", 'failed', 'didnt work', 'past'],
      rebuttals: [
        "(If you know they've been on before) There are only two reasons our product wouldn't work: either the layout/offer was lacking, or the store didn't install the paper. I'm an expert at design and offers and I'll get it working for you. My product works, and it's so low cost!",
        "The register tape product has changed so much over the last few years \u2014 it's become a much more accepted, mainstream media. Our sales are up 500% in the last four years and renewal rates are through the roof. My product works, and it's so low cost!",
        "Most owners who say \u2018it doesn't work' never actually tried OUR product \u2014 they did a coupon with a different company that failed and lumped us in with it. This isn't 1 of 70 coupons in a mailer or hung on a door. I have the one place every potential customer has to go. 85% of the store's shoppers use coupons or a club card, and 2,000\u20135,000 times a day I put your coupon into a coupon-user's hands. My product works, and it's so low cost!"
      ]
    },
    {
      id: 'never-look',
      q: '\"I shop there and never look at them / people don\u2019t look at those coupons.\"',
      tags: ['never look', "don't look", 'coupons', 'ignore', 'nobody looks'],
      rebuttals: [
        "I can appreciate that \u2014 most business owners are too busy to clip coupons. The fact is 85%+ of the shoppers there use coupons or their club card to save on groceries. All I do, 2,000\u20135,000 times a day, is put your coupon into a coupon-user's hands. My product works, and it's so low cost!",
        "You sound like someone who keeps up with the news \u2014 you've seen the stories about coupon usage at all-time highs. All I do is put your coupon into a coupon-user's hands. My product works, and it's so low cost!",
        "Between the clients that have been on and renewing, there are hundreds of coupons being redeemed every week. The shoppers know they're there. My product works, and it's so low cost!",
        "Let me ask you \u2014 how many people go to the grocery store to find a dentist? (Probably none.) Yet Dr. Watson across from the store just renewed and wrote me a letter saying it's the best patient-referral program he's ever used. Imagine what I can do for you. And it's so low cost!",
        "85% of shoppers use coupons or their club card now, and ours are done in such high-impact color you can't help but notice them. My product works, and it's so low cost!"
      ]
    },
    {
      id: 'all-business',
      q: '\"I have all the business I can handle.\"',
      tags: ['all the business', 'busy', 'too busy', 'handle', 'full', 'slammed'],
      rebuttals: [
        "I'm sure if I brought my clothes to you in the next couple hours you wouldn't turn me away! We're not like other media that gives a quick, chaotic burst that overwhelms you for a week and dies \u2014 we drive a steady, growing response. My product works, and it's so low cost!",
        "The time to keep things going is when they're good. Buy your media while business is strong, and it's not a burden to come up with money when things get slow. My product works, and it's so low cost!"
      ]
    },
    {
      id: 'no-coupons',
      q: '\"I don\u2019t do coupons.\"',
      tags: ["don't do coupons", 'no coupons', 'discount', 'no discount'],
      rebuttals: [
        "You'd be amazed what running an ad with value to your target consumer will do. Many of my restaurants tell me the average ticket of a table using our coupon is actually HIGHER than tables without one. My product works, and it's so low cost!",
        "There are many ways to design this so it does exactly what you need. I even have letters from advertisers who don't run a coupon, bragging about how many customers mentioned they saw their ad on the tape. My product works, and it's so low cost!",
        "Many of our clients don't discount at all \u2014 they just get their name in front of ~2,000 families a day. They don't need you while they're shopping or putting groceries away \u2014 but when they DO need your type of business, they go to the name they've seen most often: the one handed to them 2\u20133 times every week. My product works, and it's so low cost!"
      ]
    },
    {
      id: 'thrown-away',
      q: '\"Those coupons just get thrown away.\"',
      tags: ['thrown away', 'trash', 'garbage', 'throw away', 'waste'],
      rebuttals: [
        "I'd be lying if I said everyone looked at them. But even if just one in a hundred used them, you'd get back 8,000 coupons over the year. My product works, and it's so low cost!"
      ]
    },
    {
      id: 'wrong-time',
      q: '\"It\u2019s the wrong time of year.\"',
      tags: ['wrong time', 'time of year', 'season', 'slow season', 'later'],
      rebuttals: [
        "We have seasonal businesses running with us all over the country \u2014 you can make the ad more or less aggressive each quarter based on when you need traffic. It's never the wrong time to keep your name in the hands of thousands of shoppers a week who live within 3 miles. My product works, and it's so low cost!",
        "The adage in marketing is 'advertise when you're busy and promote when you're slow.' Notice when Coke, Pepsi, and McDonald's spend most of their budget? When they're busiest. And it's so low cost!"
      ]
    },
    {
      id: 'across-street',
      q: '\"I\u2019m right across from the store / everyone knows I\u2019m here.\"',
      tags: ['across the street', 'next to', 'everyone knows', 'close to store', 'right there'],
      rebuttals: [
        "There are 5 other businesses like yours within a mile. All I do, 2,000\u20135,000 times a day, is give everyone headed to your competitor a reason to come try you instead. My product works, and it's so low cost!",
        "That store runs 18,000 transactions a week. If we polled the first 100 shoppers leaving whether they'd ever been to your business, the answer would be an overwhelming no. I won't get them all, but definitely more than you're getting now. My product works, and it's so low cost!",
        "I have letters from customers all over the country who thought the same thing \u2014 then wrote to tell us how many people didn't realize they were right across from the store until they got the coupon. I'm confident we can surprise you too. My product works, and it's so low cost!"
      ]
    },
    {
      id: 'years-in-business',
      q: '\"I\u2019ve been in business for years \u2014 I don\u2019t need to advertise.\"',
      tags: ['years', 'established', "don't need to advertise", 'word of mouth', 'regulars'],
      rebuttals: [
        "The average area has a 15\u201325% turnover from move-ins and move-outs \u2014 and those move-outs include the loyal customers you've had for years. When new people move into the neighborhood, the first place they go is the grocery store. Yours is the first message they get. My product works, and it's so low cost!"
      ]
    },
    {
      id: 'professional',
      q: '\"I\u2019m a professional \u2014 that\u2019s not the right image for me.\"',
      tags: ['professional', 'image', 'doctor', 'dentist', 'lawyer', 'not for me'],
      rebuttals: [
        "I understand \u2014 and the supermarket is one of the most trusted places in town. People buy their family's food there, which is exactly why Fortune 500 companies like Procter & Gamble and Colgate market in the supermarket. Doesn't it make sense to have people receive your message in that high-trust environment? And it's so low cost!",
        "We service over 9,000 grocery stores in North America, and a significant portion of our revenue comes from professionals just like you. Your patient base is the same group as my pizza place's \u2014 residents within a 4-mile radius \u2014 and I have the one place they all have to go. My product works, and it's so low cost!",
        "I'm glad you said that \u2014 it's not just pizza shops and salons using our ads. I have a stack of letters from caterers, optometrists, craft stores, day cares, even well diggers, all saying the same thing: 'It brings me money and business.' Some were skeptical at first, but it really works. And it's so low cost!"
      ]
    },
    {
      id: 'wrong-store',
      q: '\"My customers don\u2019t shop at that store.\"',
      tags: ["don't shop there", 'wrong store', 'different store', 'my customers'],
      rebuttals: [
        "That just tells me how important I am to you \u2014 I have the least expensive way to pull a customer who lives within 3 miles that you're NOT getting now. My product works, and it's so low cost!",
        "I'm sure if you hung a sign saying 'no shoppers from that store allowed,' your business would drop off dramatically. I have a fantastic way of getting you into the hands and minds of those shoppers. My product works, and it's so low cost!"
      ]
    },
    {
      id: 'if-other-store',
      q: '\"If it were the [other store] I\u2019d do it.\"',
      tags: ['other store', 'different chain', 'if it were', 'competitor store'],
      rebuttals: [
        "If you watched three different supermarket parking lots on a Saturday morning, you'd see the same cars going to each \u2014 one for meat, one for produce, another for the sale flyer. That's why they're called shoppers: people shop the ads and go where the items they need are on sale. My product works, and it's so low cost!"
      ]
    },
    {
      id: 'think-it-over',
      q: '\"I don\u2019t make decisions the same day / I need to think it over.\"',
      tags: ['think it over', 'think about it', 'same day', "don't decide", 'sleep on it', 'get back to you', 'need time', 'decision', 'not today'],
      rebuttals: [
        "I completely respect that \u2014 a big decision deserves time. But let's right-size this one: we're talking about roughly $10 to $20 a day. That's not a bet-the-business decision, it's a cup-of-coffee-and-a-sandwich decision. The only thing 'thinking it over' costs you is another week of those shoppers walking into your competitor instead of you. My product works, and it's so low cost!",
        "Fair enough \u2014 and I'd never want you to rush something that mattered. Here's the thing: this is about $10\u2013$20 a day. Did you decide yesterday what you were going to have for lunch today? Probably not \u2014 because it's a small, everyday call you make when it's in front of you. This is the same size decision, except instead of feeding you once, it feeds you new customers 2,000\u20135,000 times a day. And it's so low cost!",
        "I love that your manager uses the lunch line \u2014 because here's where it actually lands: you don't pre-plan lunch because the stakes are low and you trust yourself to make a good small call. This IS that call. At $10\u2013$20 a day, the risk isn't in saying yes today \u2014 the risk is spending a week 'thinking' while the program that could've paid for itself in a handful of new customers sits on the shelf. Let's start it; you can always adjust the offer next cycle. My product works, and it's so low cost!",
        "What is it you'd want to think about \u2014 the price, whether it works, or who else is doing it? Because if it's the money, it breaks down to about the cost of a daily coffee run. If it's whether it works, I've got a stack of letters from owners right near you. And if it's who else, your competitors are exactly who I'd rather have you beat to the shelf. Let's not let a $15-a-day decision cost you a whole cycle. And it's so low cost!"
      ]
    }
  ];
  const PHRASE_THAT_PAYS = "My product works! And it's so low cost!";
</script>

<div class="prospects-container">
  {#if error}
    <div class="error-box">{error}</div>
  {/if}

  {#if loading}
    <div class="loading"><Icon name="clock" size={15} /> Searching...</div>
  {/if}

  <!-- Tab strip removed per request; navigation lives in the main menu grid + Back buttons -->

  <!-- Main Menu (Find Prospects tile grid) removed per request. The Prospect
       tab now lands on the Store Network page; this component only renders its
       sub-views (Saved / Import Contacts / Call-In Leads / Browse / results /
       etc.). When view==='main' a reactive guard above flips back to Store
       Network, so nothing renders here. -->
  {#if view === 'main'}
    <!-- intentionally empty: redirected to Store Network -->
  {/if}

  <!-- Browse All Stores -->
  {#if view === 'browse-stores'}
    <button class="back-btn" on:click={goBack}>← Back</button>
    <h2><Icon name="home" size={18} /> Browse Stores</h2>
    <p class="subtitle">Search any store to find prospects nearby</p>

    <div class="search-box">
      <StoreSearchInput
        stores={allStores}
        placeholder="Search by city, chain, store #, state, street, or zip..."
        maxResults={20}
        showGeo={true}
        on:select={e => selectStoreFromBrowse(e.detail)}
        on:results={onProspectStoreResults}
      />
    </div>

    {#if filteredStoreResults.length > 0}
      <div class="store-list">
        {#each filteredStoreResults as store (store.StoreName)}
          <button class="store-item" on:click={() => selectStoreFromBrowse(store)}>
            <div class="store-info">
              <h4>{store.GroceryChain}</h4>
              <p class="address">{store.City}, {store.State}</p>
              <p class="store-addr-detail">{store.Address}</p>
            </div>
            <div class="store-right">
              <div class="store-num">{store.StoreName}</div>
              <div class="store-cycle">Cycle {store.Cycle || '?'}</div>
              {#if store['Case Count']}<div class="store-cases"><Icon name="package" size={13} /> {store['Case Count']} cases</div>{/if}
              {#if store._dist !== undefined}<div class="store-distance"><Icon name="map-pin" size={13} /> {store._dist.toFixed(1)} mi</div>{/if}
            </div>
          </button>
        {/each}
      </div>
    {:else if storeSearchQuery.trim()}
      <p class="empty-msg">No stores found for "{storeSearchQuery}"</p>
    {:else}
      <p class="empty-msg">Type to search 7,835+ stores or use address/GPS</p>
    {/if}
  {/if}

  <!-- Nearby Stores List -->
  {#if view === 'nearby-stores'}
    <button class="back-btn" on:click={goBack}>← Back</button>
    <h2><Icon name="map-pin" size={18} /> Nearby Stores</h2>
    <p class="subtitle">Select a store to find prospects nearby</p>

    <div class="cycle-filter">
      <button class="cycle-btn" class:active={selectedCycle === 'all'} on:click={() => selectedCycle = 'all'}>All</button>
      <button class="cycle-btn" class:active={selectedCycle === 'A'} on:click={() => selectedCycle = 'A'}>Cycle A</button>
      <button class="cycle-btn" class:active={selectedCycle === 'B'} on:click={() => selectedCycle = 'B'}>Cycle B</button>
      <button class="cycle-btn" class:active={selectedCycle === 'C'} on:click={() => selectedCycle = 'C'}>Cycle C</button>
    </div>

    <div class="store-list">
      {#each nearbyStores.filter(s => selectedCycle === 'all' || s.Cycle === selectedCycle) as store (store.StoreName)}
        {@const claim = storeClaims[store.StoreName]}
        <div class="store-item-wrap" class:store-claimed={!!claim}>
          <button class="store-item" on:click={() => selectStore(store)}>
            <div class="store-info">
              <h4>{store.GroceryChain}</h4>
              {#if store.Address}
                <p class="street-address"><Icon name="map-pin" size={13} /> {store.Address.split(',')[0]}</p>
              {/if}
              <p class="address">{store.City}, {store.State}</p>
              <p class="distance">{store.distance.toFixed(1)} miles away</p>
              {#if store['Case Count']}
                <p class="case-count"><Icon name="package" size={13} /> {store['Case Count']} cases on shelf</p>
              {/if}
            </div>
            <div class="store-right">
              <div class="store-num">{store.StoreName}</div>
              <div class="store-cycle">Cycle {store.Cycle || '?'}</div>
            </div>
          </button>
          {#if claim}
            <div class="dibs-badge">
              <span><Icon name="lock" size={13} /> {shortName(claim.repName)} — dibs through Sat</span>
              {#if canReleaseClaim(claim)}
                <button class="dibs-release" on:click|stopPropagation={() => handleStoreRelease(store.StoreName)} disabled={claimLoading[store.StoreName]}>✕</button>
              {/if}
            </div>
          {:else}
            <button class="dibs-claim-btn" on:click|stopPropagation={() => handleStoreClaim(store)} disabled={claimLoading[store.StoreName]}>
              {#if claimLoading[store.StoreName]}<Icon name="clock" size={13} />{:else}<Icon name="target" size={13} /> Claim{/if}
            </button>
          {/if}
        </div>
      {/each}
    </div>
  {/if}

  <!-- Category Selection -->
  {#if view === 'categories'}
    <button class="back-btn" on:click={goBack}>← Back</button>
    <h3><Icon name="map-pin" size={16} /> {selectedStore.GroceryChain} - {selectedStore.City}, {selectedStore.State}</h3>
    {#if selectedStore._phone}
      <p class="store-phone-display"><a href="tel:{selectedStore._phone}"><Icon name="phone" size={13} /> {selectedStore._phone}</a></p>
    {:else if selectedStore._phoneLoading}
      <p class="store-phone-display" style="color:#999;"><Icon name="phone" size={13} /> Looking up store phone...</p>
    {/if}
    <p class="subtitle">Search by name or choose a category</p>



    <div class="custom-search-bar">
      <input 
        type="text" 
        bind:value={customSearch} 
        placeholder="Search business name or keyword..."
        on:keydown={(e) => e.key === 'Enter' && searchCustom()}
      />
      <button class="search-go-btn" on:click={searchCustom} disabled={!customSearch.trim() || loading}>
        {#if loading}...{:else}<Icon name="search" size={15} />{/if}
      </button>
    </div>

    {#if loadedCustomers}
      <div class="loaded-customers-section">
        <h3><Icon name="bar-chart" size={16} /> Current/Past Customers</h3>
        
        {#if loadedCustomers.current.length > 0}
          <div class="customers-subsection">
            <h4 style="color: #2e7d32;"><Icon name="circle" size={11} color="#2e7d32" /> Current Customers ({loadedCustomers.current.length})</h4>
            {#each loadedCustomers.current as customer}
              <div class="customer-card current">
                <div class="customer-name">{customer.businessName}</div>
                <div class="customer-meta">
                  <span><Icon name="calendar" size={12} /> Started: {new Date(customer.startDate).toLocaleDateString()}</span>
                  {#if customer.endDate}
                    <span><Icon name="calendar" size={12} /> Ended: {new Date(customer.endDate).toLocaleDateString()}</span>
                  {:else}
                    <span style="color: #2e7d32; font-weight: 600;">• Active</span>
                  {/if}
                </div>
                <div class="customer-details">
                  <span>{customer.category}</span> • <span>{customer.contractType}</span>
                </div>
                {#if customer.totalSpent}
                  <div class="customer-revenue"><Icon name="dollar" size={13} /> Total Revenue: ${customer.totalSpent.toLocaleString()}</div>
                {/if}
              </div>
            {/each}
          </div>
        {/if}
        
        {#if loadedCustomers.past.length > 0}
          <div class="customers-subsection">
            <h4 style="color: #c33;"><Icon name="circle" size={11} color="#c33" /> Past Customers ({loadedCustomers.past.length})</h4>
            {#each loadedCustomers.past as customer}
              <div class="customer-card past">
                <div class="customer-name">{customer.businessName}</div>
                <div class="customer-meta">
                  <span><Icon name="calendar" size={12} /> {new Date(customer.startDate).toLocaleDateString()} → {new Date(customer.endDate).toLocaleDateString()}</span>
                </div>
                <div class="customer-details">
                  <span>{customer.category}</span> • <span>{customer.contractType}</span>
                </div>
                {#if customer.totalSpent}
                  <div class="customer-revenue"><Icon name="dollar" size={13} /> Total Revenue: ${customer.totalSpent.toLocaleString()}</div>
                {/if}
              </div>
            {/each}
          </div>
        {/if}
      </div>
    {/if}

    <p class="or-divider">— or pick a category —</p>

    {#if savedLeadsForStore.length > 0}
      <button class="saved-leads-banner" on:click={showSavedForStore}>
        <Icon name="save" size={14} /> Saved Leads ({savedLeadsForStore.length})
        <span class="saved-leads-hint">Leads you’ve saved for this store</span>
      </button>
    {/if}

    <button class="hotlist-banner" on:click={buildHotlist} disabled={hotlistLoading}>
      {#if hotlistLoading}<Icon name="clock" size={14} /> Building your hotlist…{:else}<Icon name="fire" size={14} color="#e2561d" /> Hotlist — Top Targets{/if}
      <span class="hotlist-hint">Curated best businesses to go after, ranked by proximity + ad spend (advertisers advertise)</span>
    </button>

    <button class="new-biz-banner" on:click={searchNewBusinesses}>
      <Icon name="plus" size={14} /> New Businesses
      <span class="new-biz-hint">Opened in the last year near this store</span>
    </button>

    <button class="ad-intel-banner" on:click={() => openAdIntelForStore(selectedStore)}>
      <Icon name="megaphone" size={14} /> Local Ad Intel
      <span class="ad-intel-hint">See who’s advertising near this store — Meta, Groupon, DoorDash &amp; more</span>
    </button>

    <div class="category-grid">
      {#each Object.keys(CATEGORIES) as cat}
        <button class="category-btn" on:click={() => selectCategory(cat)}>
          {cat}
        </button>
      {/each}
    </div>
  {/if}

  <!-- Subcategory Selection -->
  {#if view === 'subcategories'}
    <button class="back-btn" on:click={goBack}>← {selectedCategory}</button>
    <h3>Choose a type</h3>

    <div class="subcat-grid">
      {#each CATEGORIES[selectedCategory] as subcat}
        <button class="subcat-btn" on:click={() => selectSubcategory(subcat)}>
          <span class="subcat-ico">{subcatIcon(subcat, selectedCategory)}</span> {subcat}
        </button>
      {/each}
    </div>
  {/if}

  <!-- Prospect Results -->
  {#if view === 'results'}
    <button class="back-btn" on:click={goBack}>← Back</button>
    <h3>{selectedCategory} → {selectedSubcategory}</h3>
    <p class="subtitle">Nearby {selectedCategory} near {selectedStore.GroceryChain}</p>

    {#if lastSearchFromCache}
      <div class="cache-note">
        <Icon name="save" size={13} /> Showing saved results (no API charge).
        <button class="cache-refresh-btn" on:click={refreshProspectSearch}><Icon name="refresh" size={13} /> Refresh from Google</button>
      </div>
    {/if}

    <div class="prospect-toolbar">
      <div class="sort-bar">
        <span class="sort-label">Sort:</span>
        <button class="sort-btn" class:active={prospectSort === 'score'} on:click={() => prospectSort = 'score'}><Icon name="target" size={13} /> Score</button>
        <button class="sort-btn" class:active={prospectSort === 'distance'} on:click={() => prospectSort = 'distance'}><Icon name="map-pin" size={13} /> Distance</button>
        <button class="sort-btn" class:active={prospectSort === 'rating'} on:click={() => prospectSort = 'rating'}><Icon name="star" size={13} color="#e0a400" /> Rating</button>
        <button class="sort-btn" class:active={prospectSort === 'reviews'} on:click={() => prospectSort = 'reviews'}><Icon name="message" size={13} /> Reviews</button>
      </div>
    </div>

    {#if true}
    <div class="prospect-list">
      {#each [...prospects].sort((a, b) => {
        if (prospectSort === 'distance') return (a.distance || 999) - (b.distance || 999);
        if (prospectSort === 'rating') return (b.rating || 0) - (a.rating || 0);
        if (prospectSort === 'reviews') return (b.reviews || 0) - (a.reviews || 0);
        return (b.score || 0) - (a.score || 0);
      }) as prospect, i (prospect.id + '-' + i)}
        {@const callable = getCallablePhones(prospect)}
        {@const primaryNum = (callable[0] && callable[0].number) || prospect.phone}
        <div class="prospect-card">
          <div class="prospect-header">
            <span class="score-emoji"><Icon name={prospect.score >= 80 ? 'fire' : prospect.score >= 70 ? 'star' : 'eye'} size={20} color={prospect.score >= 80 ? '#e2561d' : prospect.score >= 70 ? '#e0a400' : '#666'} /></span>
            <h4>{prospect.name}</h4>
            <span class="score-badge" class:score-hot={prospect.score >= 80} class:score-warm={prospect.score >= 70 && prospect.score < 80} class:score-cool={prospect.score < 70} title="Prospect score">{prospect.score}%</span>
          </div>
          <p class="prospect-address">
            <a class="prospect-address-link" href="https://maps.apple.com/?daddr={encodeURIComponent(prospect.address)}" target="_blank" rel="noreferrer" title="Tap to navigate"><Icon name="map-pin" size={14} /> {prospect.address}</a>
            <button type="button" class="addr-copy-btn" on:click|stopPropagation={() => { navigator.clipboard.writeText(prospect.address); copiedAddress = prospect.address; setTimeout(() => copiedAddress = '', 2000); }} title="Copy address">{#if copiedAddress === prospect.address}<Icon name="check" size={13} color="#0a7d2c" />{:else}<Icon name="copy" size={13} />{/if}</button>
          </p>
          <!-- All info pills (rating, distance, ad spend, website) on one line beneath the address -->
          <div class="prospect-meta prospect-meta-line">
            <button type="button" class="meta-pill meta-rating meta-rating-link" on:click|stopPropagation={() => openReviews(prospect)} title="See Google reviews" aria-label="Open Google reviews for {prospect.name}"><Icon name="star" size={13} color="#e0a400" /> {prospect.rating.toFixed(1)} <small>({prospect.reviews})</small> <span class="meta-rating-ext">↗</span></button>
            {#if prospect.distance != null}
              <button type="button" class="meta-pill meta-dist meta-dist-link" on:click|stopPropagation={() => { if (prospect.lat && prospect.lng) { prospect._showMapPopup = !prospect._showMapPopup; prospects = prospects; } }} title="Tap to see distance to nearby stores"><Icon name="map-pin" size={13} /> {prospect.distance} mi{#if prospect.lat && prospect.lng} <span class="meta-dist-caret">{prospect._showMapPopup ? '▲' : '▼'}</span>{/if}</button>
            {/if}
            {#if prospect._adSpend != null}
              <button class="meta-pill meta-spend hl-tappable" on:click|stopPropagation={() => { prospect._showAdSignals = !prospect._showAdSignals; prospects = prospects; }} title="Tap to see the advertising signals behind this"><Icon name="dollar" size={13} /> Ad spend: {prospect._adSpend >= 70 ? 'High' : prospect._adSpend >= 45 ? 'Medium' : 'Low'} <span class="hl-caret">{prospect._showAdSignals ? '▲' : '▼'}</span></button>
            {/if}
            {#if prospect.website}<a class="meta-pill meta-web" href={prospect.website} target="_blank" rel="noreferrer" on:click|stopPropagation><Icon name="globe" size={13} /> Website</a>{/if}
          </div>
          {#if prospect._showAdSignals && prospect._adSpend != null}
            {@const sig = adSpendSignals(prospect)}
            <div class="ad-signals">
              <p class="ad-signals-head"><Icon name="megaphone" size={14} /> Advertising signals — <strong>{sig.level}</strong></p>
              <ul class="ad-signals-list">
                {#each sig.signals as s}<li><span class="as-ico">{s.icon}</span> {s.text}</li>{/each}
              </ul>
              {#if prospect.mapsUrl}<a class="ad-signals-link" href={prospect.mapsUrl} target="_blank" rel="noreferrer" on:click|stopPropagation><Icon name="map" size={13} /> View on Google →</a>{/if}
              <p class="ad-signals-note">{sig.note}</p>
            </div>
          {/if}
          {#if prospect._showMapPopup && prospect.lat && prospect.lng}
            <div class="minimap-popup">
              <div class="minimap-popup-head">
                <span><Icon name="map" size={14} /> Distance to nearby stores</span>
                <button type="button" class="minimap-popup-close" on:click|stopPropagation={() => { prospect._showMapPopup = false; prospects = prospects; }} aria-label="Close map">✕</button>
              </div>
              <div class="prospect-minimap minimap-popup-map" use:initMiniMap={{ prospect, store: selectedStore }}></div>
            </div>
          {/if}
          {#if prospect.phone}
            <p class="prospect-phone"><Icon name="phone" size={14} /> <a href="tel:{prospect.phone}" style="color:inherit;text-decoration:none;">{prospect.phone}</a></p>
          {/if}
          {#if prospect.email}
            <p class="prospect-email"><Icon name="mail" size={14} /> <a href="mailto:{prospect.email}" style="color:inherit;text-decoration:none;">{prospect.email}</a></p>
          {/if}
          {#if prospect.hours && prospect.hours.length > 0}
            {@const today = new Date().toLocaleDateString('en-US', { weekday: 'long' })}
            {@const todayHours = prospect.hours.find(h => h.startsWith(today))}
            {@const openState = isOpenNow(prospect)}
            <p class="prospect-hours" on:click|stopPropagation={() => { prospect._showAllHours = !prospect._showAllHours; prospects = prospects; }}>
              {#if openState === true}<span class="open-now open-now-yes"><Icon name="circle" size={10} color="#1aa34a" /> Open Now</span>{:else if openState === false}<span class="open-now open-now-no"><Icon name="circle" size={10} color="#d12b2b" /> Closed</span>{/if}
              <span class="hours-text"><Icon name="clock" size={13} /> {todayHours || prospect.hours[0]}</span>
            </p>
            {#if prospect._showAllHours}
              <div class="hours-detail">
                {#each prospect.hours as h}
                  <p class="hours-line" class:today-line={h.startsWith(today)}>{h}</p>
                {/each}
              </div>
            {/if}
          {/if}
          <!-- Lead Claim Badge -->
          {#if getLeadClaim(prospect)}
            {@const lc = getLeadClaim(prospect)}
            <div class="lead-claim-badge">
              <Icon name="lock" size={13} /> {shortName(lc.repName)} — dibs through {new Date(lc.expiresAt).toLocaleDateString('en-US', { month: 'short', day: 'numeric' })}
              {#if canReleaseLeadClaim(lc)}
                <button class="release-lead-btn" on:click|stopPropagation={() => handleLeadRelease(prospect)}><Icon name="x" size={12} /></button>
              {/if}
            </div>
          {/if}

          <div class="prospect-actions">
            <!-- Row 1: Primary contact actions (big focal point) -->
            <div class="action-row contact-row-primary">
              {#if primaryNum}
                <button class="action-btn btn-green big-contact-btn" on:click={() => startCall(prospect)}>
                  <span class="bcb-icon"><Icon name="phone" size={26} color="#fff" /></span>
                  <span class="bcb-label">Call</span>
                </button>
                <button class="action-btn btn-blue big-contact-btn" on:click={() => { prospect._showText = !prospect._showText; prospect._showEmail = false; prospect._showScript = false; prospect._showNotes = false; prospects = prospects; if (prospect._showText && prospect._textTestimonial === undefined) { prospect._textTestimonial = null; matchTestimonialForProspect(prospect).then(t => { prospect._textTestimonial = t; prospects = prospects; }); } handleLeadAction(prospect, 'text'); }}>
                  <span class="bcb-icon"><Icon name="message" size={26} color="#fff" /></span>
                  <span class="bcb-label">Text</span>
                </button>
              {/if}
              <button class="action-btn btn-purple big-contact-btn" on:click={() => { prospect._showEmail = !prospect._showEmail; prospect._showText = false; prospect._showScript = false; prospect._showNotes = false; prospects = prospects; if (prospect._showEmail) { ensureProspectEmail(prospect); if (!prospect._research && !prospect._researching) { prospect._researching = true; researchProspect(prospect).finally(() => { prospect._researching = false; prospects = prospects; }); } handleLeadAction(prospect, 'email'); } }}>
                <span class="bcb-icon"><Icon name="mail" size={26} color="#fff" /></span>
                <span class="bcb-label">Email</span>
              </button>
              <button class="action-btn btn-orange big-contact-btn" on:click={() => { handleLeadAction(prospect, 'walk-in'); }}>
                <span class="bcb-icon"><Icon name="walk" size={26} color="#fff" /></span>
                <span class="bcb-label">Walk-In</span>
              </button>
            </div>

            <!-- Communication log (called/emailed/texted/walked-in by) sits
                 directly beneath the Call/Text/Email/Walk-In buttons. -->
            {#if getLastActivity(prospect)}
              {@const la = getLastActivity(prospect)}
              {@const lm = activityMeta(la.action)}
              <button class="last-activity" on:click|stopPropagation={() => openActivityLog(prospect)} title="View full activity log">
                <span class="la-icon"><Icon name={lm.iconName} size={14} /></span>
                <span class="la-text">{lm.label}{#if la.rep} by {shortName(la.rep)}{/if} · {timeAgo(la.at)}</span>
                <span class="la-more">Log ›</span>
              </button>
            {:else}
              <button class="last-activity la-empty" on:click|stopPropagation={() => openActivityLog(prospect)} title="View activity log">
                <span class="la-icon"><Icon name="clock" size={14} /></span>
                <span class="la-text">No contact logged yet</span>
                <span class="la-more">Log ›</span>
              </button>
            {/if}

            <!-- Multiple numbers: let the rep pick which one to call/text (incl. Notes contact) -->
            {#if callable.length > 1}
              <div class="phone-picker">
                <span class="phone-picker-label"><Icon name="phone" size={13} /> Numbers on file:</span>
                {#each callable as ph}
                  <span class="phone-opt" class:saved={ph.saved}>
                    <span class="phone-opt-meta">{ph.number}<small>{ph.label}</small></span>
                    <a href="tel:{ph.number}" class="phone-opt-btn" on:click={() => { trackPhoneClick(prospect); handleLeadAction(prospect, 'call'); }}><Icon name="phone" size={14} /></a>
                    <a href="sms:{ph.number}" class="phone-opt-btn" on:click={() => handleLeadAction(prospect, 'text')}><Icon name="message" size={14} /></a>
                  </span>
                {/each}
              </div>
            {/if}

          <!-- Call/Text/Email flow popups render directly beneath the contact
               buttons (and comm log) and ABOVE Book Appointment. -->
          {#if prospect._showText}
            <div class="text-templates-section">
              <h4 class="text-templates-title"><Icon name="message" size={15} /> Text Templates</h4>
              <p class="text-templates-hint">Tap to copy, then paste into your text. Or tap "Send" to open SMS.</p>

              <!-- Optional: attach a specific testimonial link to the Social Proof text -->
              <div class="text-testi-block">
                {#if prospect._textTestimonialData}
                  <div class="email-testi-selected">
                    <div class="ets-head">
                      <span><Icon name="star" size={13} color="#e0a400" /> Testimonial link added to Social Proof</span>
                      <button class="ets-change" on:click={() => openTextTestiPicker(prospect)}>Change</button>
                      <button class="ets-remove" on:click={() => clearTextTestimonial(prospect)}>Remove</button>
                    </div>
                    <div class="ets-biz">{prospect._textTestimonialData.business_name || 'IndoorMedia Advertiser'}</div>
                    <div class="ets-comment">“{prospect._textTestimonialData.comments}”</div>
                  </div>
                {:else if prospect._showTextTestiPicker}
                  <div class="email-testi-picker">
                    <div class="etp-head">
                      <strong><Icon name="star" size={14} color="#e0a400" /> Pick a testimonial to link</strong>
                      <button class="etp-close" on:click={() => { prospect._showTextTestiPicker = false; prospects = prospects; }}>✕</button>
                    </div>
                    <input type="text" class="etp-search" placeholder="Search by keyword, business, or comment…"
                      bind:value={prospect._textTestiSearch} on:input={() => filterTextTestimonials(prospect)} />
                    {#if !emailTestimonialsLoaded}
                      <p class="etp-hint">Loading testimonials…</p>
                    {:else if prospect._textTestiResults && prospect._textTestiResults.length}
                      <div class="etp-results">
                        {#each prospect._textTestiResults as t (t.id)}
                          <button class="etp-result" on:click={() => selectTextTestimonial(prospect, t)}>
                            <span class="etp-result-biz">{t.business || 'IndoorMedia Advertiser'}</span>
                            <span class="etp-result-comment">“{t.comment}”</span>
                          </button>
                        {/each}
                      </div>
                    {:else if (prospect._textTestiSearch || '').trim()}
                      <p class="etp-hint">No testimonials match “{prospect._textTestiSearch}”</p>
                    {:else}
                      <p class="etp-hint">Showing matches for this business/category — or type to search.</p>
                    {/if}
                  </div>
                {:else}
                  <button class="email-testi-add" on:click={() => openTextTestiPicker(prospect)}><Icon name="link" size={13} /> Add a testimonial link</button>
                {/if}
              </div>

              {#each getTextTemplates(prospect) as template}
                <div class="text-template-card">
                  <div class="text-template-label">{template.label}</div>
                  <div class="text-template-msg">{template.msg}</div>
                  <div class="text-template-actions">
                    <button class="text-copy-btn" on:click|stopPropagation={() => { navigator.clipboard.writeText(template.msg); prospect._copiedText = template.label; prospects = prospects; setTimeout(() => { prospect._copiedText = ''; prospects = prospects; }, 2000); }}>
                      {#if prospect._copiedText === template.label}<Icon name="check" size={13} color="#2e7d32" /> Copied!{:else}<Icon name="copy" size={13} /> Copy{/if}
                    </button>
                    {#if getCallablePhones(prospect).length}
                      {@const smsNum = getCallablePhones(prospect)[0].number}
                      <a href="sms:{smsNum}?body={encodeURIComponent(template.msg)}" class="text-send-btn"><Icon name="smartphone" size={13} /> Send</a>
                    {/if}
                  </div>
                </div>
              {/each}
            </div>
          {/if}
          {#if prospect._showEmail}
            {@const tplList = getEmailTemplatesFor()}
            {@const tplGroups = getGroupedTemplatesFor()}
            <div class="email-section">
              <!-- Email-address status / scrub -->
              <div class="email-to-row">
                {#if prospect._emailScraping}
                  <span class="email-to-status scraping"><Icon name="search" size={13} /> {prospect._emailDeep ? 'Deep-combing' : 'Scanning'} {prospect.name}'s website for an email…</span>
                {:else if prospect.email && prospect.email.includes('@')}
                  <span class="email-to-status found"><Icon name="mail" size={13} /> To: <strong>{prospect.email}</strong>{#if prospect._emailScraped} <em>(found on website — saved to Notes)</em>{/if}</span>
                {:else}
                  <span class="email-to-status missing"><Icon name="alert" size={13} /> No email on file{#if prospect._emailScrapeFailed} (couldn't find one on their site){/if} — add one in 📝 Notes, or send to yourself to forward.</span>
                {/if}
                {#if prospect.website && !prospect._emailScraping}
                  {#if !(prospect.email && prospect.email.includes('@'))}
                    <button class="email-scrub-btn" on:click={() => { prospect._emailScrapeTried = false; prospect._emailScrapeFailed = false; ensureProspectEmail(prospect); }}><Icon name="search" size={13} /> Find Email</button>
                  {/if}
                  <button class="email-scrub-btn deep" on:click={() => ensureProspectEmail(prospect, { deep: true, force: true })}>🕵 Deep comb</button>
                {/if}
              </div>
              {#if prospect._emailCandidates && prospect._emailCandidates.length > 1 && !prospect._emailScraping}
                <div class="email-alt-row">
                  <span class="email-alt-label">Other addresses found:</span>
                  {#each prospect._emailCandidates as cand}
                    {#if cand !== prospect.email}
                      <button class="email-alt-btn" on:click={() => chooseProspectEmail(prospect, cand)}>{cand}</button>
                    {/if}
                  {/each}
                </div>
              {/if}
              {#if !prospect._emailScraping && (prospect._scrapedOwner || (leadDataCache[getLeadHash(prospect)]?.ownerName))}
                {@const savedOwner = leadDataCache[getLeadHash(prospect)]?.ownerName}
                <div class="owner-found-row">
                  <span class="owner-found-status"><Icon name="user" size={13} /> Owner: <strong>{savedOwner || prospect._scrapedOwner}</strong>{#if prospect._ownerScraped && !prospect._ownerManual} <em>(found on website — saved to Notes)</em>{/if}</span>
                </div>
                {#if prospect._ownerCandidates && prospect._ownerCandidates.length > 1}
                  <div class="email-alt-row">
                    <span class="email-alt-label">Other names found:</span>
                    {#each prospect._ownerCandidates as nm}
                      {#if nm !== (savedOwner || prospect._scrapedOwner)}
                        <button class="email-alt-btn" on:click={() => chooseProspectOwner(prospect, nm)}>{nm}</button>
                      {/if}
                    {/each}
                  </div>
                {/if}
              {/if}
              {#if !prospect._emailScraping && (prospect._scrapedPhone || (leadDataCache[getLeadHash(prospect)]?.contactPhone))}
                {@const savedPhone = leadDataCache[getLeadHash(prospect)]?.contactPhone}
                <div class="owner-found-row">
                  <span class="owner-found-status"><Icon name="phone" size={13} /> Direct/other #: <strong><a href="tel:{savedPhone || prospect._scrapedPhone}" style="color:inherit;">{savedPhone || prospect._scrapedPhone}</a></strong>{#if prospect._phoneScraped && !prospect._phoneManual} <em>(found on website — saved to Notes)</em>{/if}</span>
                </div>
                {#if prospect._phoneCandidates && prospect._phoneCandidates.length > 1}
                  <div class="email-alt-row">
                    <span class="email-alt-label">Other numbers found:</span>
                    {#each prospect._phoneCandidates as ph}
                      {#if ph !== (savedPhone || prospect._scrapedPhone)}
                        <button class="email-alt-btn" on:click={() => chooseProspectPhone(prospect, ph)}>{ph}</button>
                      {/if}
                    {/each}
                  </div>
                {/if}
              {/if}

              <h4 class="email-title">Choose a template:</h4>

              <!-- Top band: bundled Multi-Pronged + category-specific (always shown) -->
              {#each tplGroups.top as tpl}
                <button class="email-tpl-btn" class:featured-tpl={tpl._featured} class:cat-tpl={tpl._categoryLabel} class:active-tpl={prospect._selectedTpl === tpl.id} on:click={() => { prospect._selectedTpl = tpl.id; if (tpl._dynamic && !prospect._research && !prospect._researching) { prospect._researching = true; researchProspect(prospect).finally(() => { prospect._researching = false; prospects = prospects; }); } prospects = prospects; }}>
                  {tpl.icon} {tpl.name}{#if tpl._featured} <span class="featured-badge"><Icon name="star" size={11} color="#e0a400" /> Best</span>{/if}{#if tpl._categoryLabel} <span class="cat-badge">{tpl._categoryLabel}</span>{/if}
                </button>
              {/each}

              <!-- Collapsible groups by program -->
              {#each tplGroups.groups as grp}
                {@const isOpen = !!(prospect._openTplGroups && prospect._openTplGroups[grp.key])}
                <button class="tpl-group-header" class:open={isOpen} on:click={() => toggleTplGroup(prospect, grp.key)}>
                  <span class="tpl-group-title">{grp.icon} {grp.label}</span>
                  <span class="tpl-group-meta">{#if grp.badge}<span class="prog-badge">{grp.badge}</span>{/if}<span class="tpl-group-count">{grp.templates.length}</span><span class="tpl-group-chevron">{isOpen ? '▾' : '▸'}</span></span>
                </button>
                {#if isOpen}
                  <div class="tpl-group-body">
                    {#each grp.templates as tpl}
                      <button class="email-tpl-btn tpl-group-item" class:prog-tpl={tpl._programLabel} class:active-tpl={prospect._selectedTpl === tpl.id} on:click={() => { prospect._selectedTpl = tpl.id; if (tpl._dynamic && !prospect._research && !prospect._researching) { prospect._researching = true; researchProspect(prospect).finally(() => { prospect._researching = false; prospects = prospects; }); } prospects = prospects; }}>
                        {tpl.icon} {tpl.name}{#if tpl._programLabel} <span class="prog-badge">{tpl._programLabel}</span>{/if}
                      </button>
                    {/each}
                  </div>
                {/if}
              {/each}
              {#if prospect._selectedTpl}
                {@const tpl = tplList.find(t => t.id === prospect._selectedTpl) || tplList[0]}

                <!-- Add-ons: graphic + testimonial -->
                <div class="email-addons">
                  <!-- Searchable testimonial picker (rep selects a SPECIFIC one) -->
                  <div class="email-testi-block">
                    {#if prospect._emailTestimonial && prospect._emailTestimonialData}
                      <div class="email-testi-selected">
                        <div class="ets-head">
                          <span><Icon name="star" size={13} color="#e0a400" /> Testimonial attached</span>
                          <button class="ets-change" on:click={() => openEmailTestiPicker(prospect)}>Change</button>
                          <button class="ets-remove" on:click={() => clearEmailTestimonial(prospect)}>Remove</button>
                        </div>
                        <div class="ets-biz">{prospect._emailTestimonialData.business_name || 'IndoorMedia Advertiser'}</div>
                        <div class="ets-comment">“{prospect._emailTestimonialData.comments}”</div>
                      </div>
                    {:else if prospect._showTestiPicker}
                      <div class="email-testi-picker">
                        <div class="etp-head">
                          <strong><Icon name="star" size={14} color="#e0a400" /> Search a testimonial to include</strong>
                          <button class="etp-close" on:click={() => { prospect._showTestiPicker = false; prospects = prospects; }}>✕</button>
                        </div>
                        <input type="text" class="etp-search" placeholder="Search by keyword, business, or comment…"
                          bind:value={prospect._testiSearch} on:input={() => filterEmailTestimonials(prospect)} />
                        {#if !emailTestimonialsLoaded}
                          <p class="etp-hint">Loading testimonials…</p>
                        {:else if (prospect._testiSearch || '').trim() && (!prospect._testiResults || prospect._testiResults.length === 0)}
                          <p class="etp-hint">No testimonials match “{prospect._testiSearch}”</p>
                        {:else if !(prospect._testiSearch || '').trim()}
                          <p class="etp-hint">Type to find a specific testimonial to include in this email.</p>
                        {:else}
                          <div class="etp-results">
                            {#each prospect._testiResults as t (t.id)}
                              <button class="etp-result" on:click={() => selectEmailTestimonial(prospect, t)}>
                                <span class="etp-result-biz">{t.business || 'IndoorMedia Advertiser'}</span>
                                <span class="etp-result-comment">“{t.comment}”</span>
                              </button>
                            {/each}
                          </div>
                        {/if}
                      </div>
                    {:else}
                      <button class="email-testi-add" on:click={() => openEmailTestiPicker(prospect)}><Icon name="star" size={13} color="#e0a400" /> Add a testimonial</button>
                    {/if}
                  </div>
                  <div class="email-graphic-picker">
                    <span class="email-addon-label"><Icon name="image" size={13} /> Attach a graphic (embeds inline):</span>
                    <select bind:value={prospect._emailGraphic} on:change={() => prospects = prospects} class="email-graphic-select">
                      <option value={undefined}>None</option>
                      {#each SHARE_GRAPHICS as g}
                        <option value={g.id}>{g.title}</option>
                      {/each}
                    </select>
                  </div>
                  {#if prospect._emailGraphic}
                    {@const g = SHARE_GRAPHICS.find(x => x.id === prospect._emailGraphic)}
                    {#if g}<img class="email-graphic-thumb" src={graphicUrl(g)} alt={g.title} loading="lazy" />{/if}
                  {/if}

                  <!-- Landing page link = the REP'S IndoorMedia advertise-with page -->
                  <div class="email-landing">
                    <span class="email-addon-label"><Icon name="link" size={13} /> Link your IndoorMedia page:</span>
                    <div class="email-attach-row">
                      <input class="email-drive-input" type="url" inputmode="url"
                        placeholder="Paste your IndoorMedia landing page URL…"
                        bind:value={prospect._emailLandingUrl}
                        on:input={() => prospects = prospects} />
                      {#if prospect._emailLandingUrl}
                        <button class="email-attach-add" on:click={() => clearEmailLanding(prospect)}>Clear</button>
                      {/if}
                    </div>
                    {#if repLandingUrl()}
                      <button class="email-gallery-btn secondary" on:click={() => useRepLanding(prospect)}><Icon name="home" size={13} /> Use my IndoorMedia page</button>
                    {/if}
                    {#if normalizeLandingUrl(prospect._emailLandingUrl)}
                      <p class="email-attach-hint"><Icon name="check" size={12} color="#2e7d32" /> Landing page link will be added to the email: {normalizeLandingUrl(prospect._emailLandingUrl)}</p>
                    {:else}
                      <p class="email-attach-hint">Optional. Adds a tap-to-open link to <strong>your</strong> IndoorMedia advertise-with page (the same website you’d use for a counter-sign QR code) — it invites the prospect to “see what we can do for your business.”</p>
                    {/if}
                  </div>

                  <!-- Attach a video / image (Google Drive link or phone gallery) -->
                  <div class="email-attach">
                    <span class="email-addon-label"><Icon name="video" size={13} /> Attach a video or image:</span>
                    {#if !prospect._emailAttachUrl && !prospect._emailAttachFile}
                      <div class="email-attach-row">
                        <input class="email-drive-input" type="url" inputmode="url"
                          placeholder="Paste Google Drive link…"
                          bind:value={prospect._emailDriveInput}
                          on:keydown={(e) => { if (e.key === 'Enter' && prospect._emailDriveInput) setEmailDriveLink(prospect, prospect._emailDriveInput); }} />
                        <button class="email-attach-add" disabled={!prospect._emailDriveInput}
                          on:click={() => setEmailDriveLink(prospect, prospect._emailDriveInput)}>Add link</button>
                      </div>
                      <span class="email-drive-quick-label">Browse a testimonial library, then copy a video's share link and paste it above:</span>
                      <div class="email-drive-quick">
                        <button type="button" class="email-drive-quick-btn"
                          on:click={() => window.open('https://drive.google.com/drive/folders/1GHr0Ds5aJKY56dhSKYDYy8B3bdhMn6Mv', '_blank', 'noopener')}><Icon name="folder" size={13} /> Testimonials 1</button>
                        <button type="button" class="email-drive-quick-btn"
                          on:click={() => window.open('https://drive.google.com/drive/folders/16QAHNvkEcWp7VUWk-S2yWT3Pka73dFRP', '_blank', 'noopener')}><Icon name="folder" size={13} /> Testimonials 2</button>
                      </div>
                      <label class="email-gallery-btn">
                        <Icon name="image" size={14} /> Choose from gallery
                        <input type="file" accept="image/*,video/*"
                          on:change={(e) => handleEmailFilePick(prospect, e)} hidden />
                      </label>
                      <label class="email-gallery-btn secondary">
                        <Icon name="camera" size={14} /> Take photo / video
                        <input type="file" accept="image/*,video/*" capture="environment"
                          on:change={(e) => handleEmailFilePick(prospect, e)} hidden />
                      </label>
                      <p class="email-attach-hint">Drive links & uploaded files embed as a tap-to-watch link. On phones, use “Share” to attach the real file.</p>
                    {:else}
                      <div class="email-attach-chip">
                        <span class="eac-icon">{#if prospect._emailAttachType === 'image'}<Icon name="image" size={14} />{:else}<Icon name="video" size={14} />{/if}</span>
                        <span class="eac-name">{prospect._emailAttachName || 'Attachment'}</span>
                        {#if prospect._emailAttachUploading}
                          <span class="eac-status">Uploading {prospect._emailAttachProgress || 0}%…</span>
                        {:else if prospect._emailAttachUrl}
                          <span class="eac-status ok"><Icon name="check" size={12} color="#2e7d32" /> Linked</span>
                        {:else if prospect._emailAttachError}
                          <span class="eac-status warn">{prospect._emailAttachError}</span>
                        {/if}
                        <button class="eac-remove" on:click={() => clearEmailAttachment(prospect)}>✕</button>
                      </div>
                      {#if canShareFile(prospect)}
                        <button class="email-share-btn" on:click={() => shareEmailWithFile(tpl, prospect)}><Icon name="share" size={13} /> Share email with file attached</button>
                      {/if}
                    {/if}
                  </div>
                </div>

                <div class="email-preview-box">
                  {#if tpl._dynamic && prospect._researching}
                    <p class="email-research-hint"><Icon name="search" size={13} /> Researching {prospect.name}’s website to personalize this email… (you can send now; it’ll sharpen once done)</p>
                  {:else if tpl._dynamic && prospect._research && !prospect._research.empty}
                    <p class="email-research-hint done"><Icon name="check-circle" size={13} color="#2e7d32" /> Personalized using details from {prospect.name}’s website</p>
                  {/if}
                  <p class="email-subject">Subject: {fillTemplate(tpl.subject, prospect)}</p>
                  <p class="email-body-text">{composeEmailBody(tpl, prospect)}</p>
                  <button class="action-btn full-width email-btn" on:click={() => {
                    const subject = encodeURIComponent(fillTemplate(tpl.subject, prospect));
                    const rawBody = composeEmailBody(tpl, prospect);
                    const body = encodeURIComponent(rawBody.replace(/\n\n/g, '\r\n\r\n').replace(/(?<!\r)\n/g, '\r\n'));
                    window.open('mailto:' + (prospect.email || '') + '?subject=' + subject + '&body=' + body);
                  }}><Icon name="mail" size={14} /> Open in Email App</button>
                  <button class="action-btn full-width email-btn-secondary" on:click={() => copyEmailRich(tpl, prospect)}>{#if prospect._emailCopied}<Icon name="check" size={13} color="#2e7d32" /> Copied (image embedded)!{:else}<Icon name="copy" size={13} /> Copy Email{/if}</button>
                  {#if canShareGraphic(prospect)}
                    <button class="action-btn full-width email-btn-secondary" on:click={() => shareEmailWithFile(tpl, prospect)}><Icon name="share" size={13} /> Share with image attached</button>
                  {/if}
                  {#if prospect._emailGraphic || (prospect._emailAttachUrl && prospect._emailAttachType !== 'drive' && prospect._emailAttachType !== 'video')}
                    <p class="email-embed-hint"><Icon name="image" size={13} /> <strong>On desktop:</strong> use <strong>Copy Email</strong> → paste into Gmail/Outlook and the image embeds inline.{#if canShareGraphic(prospect)} <strong>On phone:</strong> tap <strong>Share with image attached</strong> to send it as a real attachment.{/if} (“Open in Email App” is plaintext-only, so it can only link.)</p>
                  {/if}
                </div>
              {/if}
            </div>
          {/if}

            <!-- Book Appointment sits below the contact flow popups. The rep-invite
                 dropdown stays hidden until Book Appointment is tapped; then pick
                 an invite (or none) and tap again to open the calendar. Run Meeting
                 Prep only appears AFTER Book Appointment has been pressed. -->
            {#if !prospect._showBookInvite}
              <button type="button" class="action-btn btn-book-appt" on:click={() => { prospect._showBookInvite = true; prospects = prospects; }}><Icon name="calendar" size={16} color="#fff" /> Book Appointment</button>
            {:else}
              <div class="invite-row">
                <select bind:value={inviteRepEmail} class="invite-select">
                  <option value="">No invite (just me)</option>
                  {#each Object.entries(repRegistry).filter(([k, v]) => v.email) as [id, rep]}
                    <option value={rep.email}>{rep.display_name || rep.contract_name}</option>
                  {/each}
                </select>
              </div>
              <button type="button" class="action-btn btn-book-appt" on:click={() => window.open(buildAppointmentUrl(prospect), '_blank')}><Icon name="calendar" size={16} color="#fff" /> Open Calendar{inviteRepEmail ? ' (+ rep)' : ' (just me)'}</button>
              <!-- Meeting Prep only shows after Book Appointment is pressed. -->
              <button class="action-btn btn-meeting-prep" on:click={() => runMeetingPrep(prospect)}><Icon name="target" size={16} color="#fff" /> Run Meeting Prep</button>
            {/if}

            <!-- Row 2: Research (Website lives up top in the meta chips now;
                 Save to Contacts moved into the Notes section) -->
            <div class="action-row">
              <button class="action-btn btn-gray" on:click={() => saveProspect(prospect)}><Icon name="save" size={15} /> Save</button>
              <button class="action-btn btn-gray" on:click={() => { prospect._showNotes = !prospect._showNotes; prospects = prospects; }}><Icon name="edit" size={15} /> Notes</button>
            </div>

            <!-- Row 3: Sales tools — Scripts & Objections stay hidden until the
                 rep presses Call (startCall sets _onCall). Testimonials, when
                 available for this store, remain accessible any time. -->
            {#if prospect._onCall || storeHasTestimonial}
            <div class="sales-tools-seg">
              <span class="seg-label">Sales Tools</span>
              <div class="seg-group">
                {#if prospect._onCall}
                  <button class="seg-btn" class:seg-active={prospect._showScript} on:click={() => { prospect._showScript = !prospect._showScript; prospect._showEmail = false; prospect._showNotes = false; prospect._showObjections = false; prospect._showTestimonials = false; prospects = prospects; }}><Icon name="clipboard" size={14} /> Scripts</button>
                  <button class="seg-btn" class:seg-active={prospect._showObjections} on:click={() => { prospect._showObjections = !prospect._showObjections; prospect._showScript = false; prospect._showEmail = false; prospect._showNotes = false; prospect._showTestimonials = false; prospects = prospects; }}><Icon name="shield" size={14} /> Objections</button>
                {/if}
                {#if storeHasTestimonial}
                  <button class="seg-btn" class:seg-active={prospect._showTestimonials} on:click={async () => { 
                    prospect._showTestimonials = !prospect._showTestimonials;
                    prospect._showScript = false; prospect._showObjections = false;
                    if (prospect._showTestimonials) {
                      prospect._testimonialData = await getTestimonialsForCategory();
                    }
                    prospects = prospects;
                  }}><Icon name="star" size={14} /> Testimonials</button>
                {/if}
              </div>
            </div>
            {/if}
          {#if prospect._showScript}
            <!-- CALL SCRIPTS FEATURE - LIVE AS OF MAR 30 2026 -->
            <div class="script-section">
              <h4 class="script-title"><Icon name="clipboard" size={15} /> Call Scripts</h4>
              <button class="script-select-btn" on:click={() => { prospect._selectedScript = 'tvs-appt'; prospects = prospects; }}>
                <Icon name="phone" size={14} /> TVS Appointment Setting
              </button>
              <button class="script-select-btn" on:click={() => { prospect._selectedScript = 'tvs-spanish'; prospects = prospects; }}>
                <Icon name="phone" size={14} /> Spanish Appointment Setting
              </button>
              {#if prospect._selectedScript === 'tvs-appt'}
                <div class="script-preview-box">
                  <p class="script-label">Opener</p>
                  <p class="script-text">Hey there, I was hoping you could point me in the right direction…</p>
                  <p class="script-text">My name is <strong>{$user?.name || $user?.first_name || '[Your Name]'}</strong> and I am working with the <strong>{selectedStore?.GroceryChain || '[Store]'}</strong> store down the road{#if selectedStore?.Address} on <strong>{selectedStore.Address.split(',')[0]}</strong>{/if}.</p>
                  <p class="script-text">Reason for the visit is we're kicking off a big promotion over at the store and will be featuring and recommending just a few local businesses to all their customers.</p>
                  <p class="script-text">We see huge success for other businesses like yours and some of your neighbors as well <em>(give examples if you have them)</em>.</p>
                  <p class="script-text"><em>Who should I talk to about doing the same for your business?</em></p>

                  <p class="script-label"><Icon name="check" size={13} color="#2e7d32" /> If it's the decision-maker</p>
                  <p class="script-text">Oh perfect — what I'd like to do is schedule a brief meeting to learn more about your business, share what we do for similar local businesses, and most importantly what we could do for you.</p>
                  <p class="script-text">I can be back in about 15 minutes or at ____. Which works best for you?</p>
                  <p class="script-text">Great! And I'm sure you're going to love it. If for some reason you don't, you have no problem just telling me no, right?</p>
                  <p class="script-text">But on the other hand, when you love it like I predict — <em>is there anyone else who needs to see my program in order to say yes?</em></p>

                  <p class="script-reminder"><Icon name="alert" size={13} /> <strong>Reminder:</strong> Schedule for a time that fits all parties (including any other decision-makers).</p>

                  <p class="script-label"><Icon name="info" size={13} /> Coaching Notes</p>
                  <ul class="script-notes">
                    <li>Pattern interrupt + social proof opens the door without a hard pitch.</li>
                    <li>"Be back in 15 minutes or at ____" is an assumptive close — keep it confident.</li>
                    <li>"You have no problem telling me no, right?" lowers resistance (tie-down).</li>
                    <li>The decision-maker question is the money line. Don't skip it — it prevents wasted closes where the buyer says "I need to check with my partner."</li>
                  </ul>

                  <button class="action-btn full-width" on:click={() => {
                    const rep = $user?.name || $user?.first_name || '[Your Name]';
                    const store = selectedStore?.GroceryChain || '[Store]';
                    const script = `TVS COLD WALK-IN / APPOINTMENT SETTING\n\n— OPENER —\nHey there, I was hoping you could point me in the right direction…\n\nMy name is ${rep} and I am working with the ${store} store down the road.\n\nReason for the visit is we're kicking off a big promotion over at the store and will be featuring and recommending just a few local businesses to all their customers.\n\nWe see huge success for other businesses like yours and some of your neighbors as well (give examples if you have them).\n\nWho should I talk to about doing the same for your business?\n\n— IF IT'S THE DECISION-MAKER —\nOh perfect — what I'd like to do is schedule a brief meeting to learn more about your business, share what we do for similar local businesses, and most importantly what we could do for you.\n\nI can be back in about 15 minutes or at ____. Which works best for you?\n\nGreat! And I'm sure you're going to love it. If for some reason you don't, you have no problem just telling me no, right?\n\nBut on the other hand, when you love it like I predict — is there anyone else who needs to see my program in order to say yes?\n\n⚠ REMINDER: Schedule for a time that fits all parties (including any other decision-makers).`;
                    navigator.clipboard.writeText(script);
                    alert('✅ Script copied!');
                  }}><Icon name="copy" size={13} /> Copy Script</button>
                </div>
              {/if}
              {#if prospect._selectedScript === 'tvs-spanish'}
                <div class="script-preview-box">
                  <p class="script-text">Hola, ¿podría orientarme un poco con algo?</p>
                  <p class="script-text">Me llamo <strong>{$user?.name || $user?.first_name || '[Su nombre]'}</strong> y le llamaba porque estoy trabajando con la cadena <strong>{selectedStore?.GroceryChain || '[Nombre de la cadena]'}</strong> —ubicada en <strong>{selectedStore?.Address?.split(',')[0] || '[Dirección]'}</strong>—; me ponía en contacto con usted porque estamos poniendo en marcha una gran promoción para apoyar a los negocios locales.</p>
                  <p class="script-text">Vamos a destacar y recomendar a un grupo selecto de excelentes negocios de la zona y, en este momento, busco recomendar a un único negocio del sector <strong>{selectedSubcategory || selectedCategory || '[Tipo de negocio]'}</strong> a todos sus clientes.</p>
                  <p class="script-text">Ya trabajamos con una gran cantidad de negocios de la categoría <strong>{selectedSubcategory || selectedCategory || '[Tipo de negocio]'}</strong>, logrando un enorme éxito a la hora de atraerles clientes; por ello, me preguntaba: <em>¿con quién debería hablar para hacer lo mismo por ustedes?</em></p>
                  <button class="action-btn full-width" on:click={() => {
                    const script = `Hola, ¿podría orientarme un poco con algo?\n\nMe llamo ${$user?.name || $user?.first_name || '[Su nombre]'} y le llamaba porque estoy trabajando con la cadena ${selectedStore?.GroceryChain || '[Nombre de la cadena]'} —ubicada en ${selectedStore?.Address?.split(',')[0] || '[Dirección]'}—; me ponía en contacto con usted porque estamos poniendo en marcha una gran promoción para apoyar a los negocios locales.\n\nVamos a destacar y recomendar a un grupo selecto de excelentes negocios de la zona y, en este momento, busco recomendar a un único negocio del sector ${selectedSubcategory || selectedCategory || '[Tipo de negocio]'} a todos sus clientes.\n\nYa trabajamos con una gran cantidad de negocios de la categoría ${selectedSubcategory || selectedCategory || '[Tipo de negocio]'}, logrando un enorme éxito a la hora de atraerles clientes; por ello, me preguntaba: ¿con quién debería hablar para hacer lo mismo por ustedes?`;
                    navigator.clipboard.writeText(script);
                    alert('✅ Script copied!');
                  }}><Icon name="copy" size={13} /> Copy Script</button>
                </div>
              {/if}
            </div>
          {/if}
          {#if prospect._showObjections}
            <!-- OBJECTIONS & REBUTTALS - quick comebacks for live calls -->
            <div class="objections-section">
              <h4 class="objections-title"><Icon name="shield" size={15} /> Objections &amp; Rebuttals</h4>
              <p class="objections-hint">Tap an objection to see the comeback. Close with the phrase that pays:</p>
              <p class="phrase-that-pays"><Icon name="dollar" size={13} /> “{PHRASE_THAT_PAYS}”</p>
              <input type="text" class="objections-search" placeholder="Search objections (e.g. budget, coupons, busy)…" bind:value={prospect._objSearch} on:click|stopPropagation />
              {#each OBJECTIONS.filter(o => { const q = (prospect._objSearch || '').toLowerCase().trim(); if (!q) return true; return o.q.toLowerCase().includes(q) || o.tags.some(t => t.includes(q)) || o.rebuttals.some(r => r.toLowerCase().includes(q)); }) as obj (obj.id)}
                <div class="objection-card" class:open={prospect._openObjection === obj.id}>
                  <button class="objection-q" on:click={() => { prospect._openObjection = prospect._openObjection === obj.id ? null : obj.id; prospects = prospects; }}>
                    <span class="objection-q-text">{obj.q}</span>
                    <span class="objection-arrow">{prospect._openObjection === obj.id ? '−' : '+'}</span>
                  </button>
                  {#if prospect._openObjection === obj.id}
                    <div class="objection-rebuttals">
                      {#each obj.rebuttals as reb, i}
                        <div class="rebuttal-row">
                          {#if obj.rebuttals.length > 1}<span class="rebuttal-num">{i + 1}</span>{/if}
                          <p class="rebuttal-text">{reb}</p>
                          <button class="rebuttal-copy" title="Copy" on:click|stopPropagation={() => { navigator.clipboard.writeText(reb); prospect._copiedReb = obj.id + '-' + i; prospects = prospects; setTimeout(() => { prospect._copiedReb = null; prospects = prospects; }, 1200); }}>{prospect._copiedReb === obj.id + '-' + i ? '✅' : '📋'}</button>
                        </div>
                      {/each}
                    </div>
                  {/if}
                </div>
              {/each}
              {#if OBJECTIONS.filter(o => { const q = (prospect._objSearch || '').toLowerCase().trim(); if (!q) return true; return o.q.toLowerCase().includes(q) || o.tags.some(t => t.includes(q)) || o.rebuttals.some(r => r.toLowerCase().includes(q)); }).length === 0}
                <p class="no-objections">No match. Try “budget”, “coupons”, “busy”, “tried before”…</p>
              {/if}
            </div>
          {/if}
          {#if prospect._showTestimonials}
            <div class="testimonials-section">
              <h4 class="testimonials-title"><Icon name="clipboard" size={15} /> Testimonials for {selectedSubcategory || selectedCategory || 'this category'}</h4>
              <a class="video-testimonials-link" href="https://youtube.com/playlist?list=PLjTXw9VlAiGP7cKVD_F1rPWERnmjeDCB1&si=oXd6wcbA6uUTCkSs" target="_blank" rel="noopener" on:click|stopPropagation>▶ Video Testimonials (YouTube playlist)</a>
              {#if prospect._testimonialData && prospect._testimonialData.length > 0}
                {#each prospect._testimonialData as testimonial}
                  <div class="testimonial-card" class:local-testimonial={testimonial._isLocal} class:clickable-testimonial={testimonial.url} on:click|stopPropagation={() => { if (testimonial.url) window.open(testimonial.url, '_blank'); }} role={testimonial.url ? 'link' : undefined}>
                    {#if testimonial._isLocal}
                      <p class="local-badge"><Icon name="map-pin" size={12} /> Nearby Business</p>
                    {/if}
                    <p class="testimonial-business"><strong>{(testimonial.business_name || 'Business').replace(/&#x27;/g, "'").replace(/&#x9;/g, '').replace(/&amp;/g, '&')}</strong></p>
                    <p class="testimonial-text">"{testimonial.comments || 'Great experience with IndoorMedia!'}"</p>
                    {#if testimonial.url}
                      <p class="testimonial-tap-hint">Tap to view on IndoorMedia ↗</p>
                    {/if}
                  </div>
                {/each}
              {:else}
                <p class="no-testimonials">No testimonials found for this category. Try a broader category.</p>
              {/if}
            </div>
          {/if}

          <!-- Notes render last so on-call order reads Scripts → Objections → Notes -->
          {#if prospect._showNotes}
            {@const ldHash = getLeadHash(prospect)}
            {@const ld = leadDataCache[ldHash] || {}}
            {#if canSeePrivate(ld)}
            <div class="notes-section" id="oncall-{ldHash}">
              {#if prospect._onCall}
                <div class="oncall-banner"><Icon name="phone" size={14} /> On call — scripts, objections &amp; notes are open below. Notes save automatically.</div>
              {/if}
              <label class="lead-field-label"><Icon name="user" size={13} /> Owner / Decision Maker</label>
              <input 
                type="text" 
                class="lead-field-input"
                placeholder="Owner or decision maker name..."
                value={ld.ownerName || ''}
                on:input={(e) => handleSaveLeadData(prospect, 'ownerName', e.target.value)}
                on:blur={(e) => handleSaveLeadData(prospect, 'ownerName', e.target.value)}
              />
              <label class="lead-field-label"><Icon name="smartphone" size={13} /> Contact Phone</label>
              <input 
                type="tel" 
                class="lead-field-input"
                placeholder="Contact phone number..."
                value={ld.contactPhone || ''}
                on:input={(e) => handleSaveLeadData(prospect, 'contactPhone', e.target.value)}
                on:blur={(e) => handleSaveLeadData(prospect, 'contactPhone', e.target.value)}
              />
              <label class="lead-field-label"><Icon name="mail" size={13} /> Contact Email</label>
              <input 
                type="email" 
                class="lead-field-input"
                placeholder="Contact email address..."
                autocomplete="email"
                value={ld.contactEmail || ''}
                on:input={(e) => handleSaveLeadData(prospect, 'contactEmail', e.target.value)}
                on:blur={(e) => handleSaveLeadData(prospect, 'contactEmail', e.target.value)}
              />
              <label class="lead-field-label"><Icon name="edit" size={13} /> Notes</label>
              <textarea 
                placeholder="Add notes about this prospect..." 
                rows="3"
                value={ld.notes || getProspectNote(prospect.id || prospect.name)}
                on:input={(e) => { saveProspectNote(prospect.id || prospect.name, e.target.value); handleSaveLeadData(prospect, 'notes', e.target.value); }}
                on:blur={(e) => handleSaveLeadData(prospect, 'notes', e.target.value)}
              ></textarea>
              {#if ld.updatedBy}
                <p class="note-saved">Updated by {ld.updatedBy} on {new Date(ld.updatedAt).toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' })}</p>
              {:else if getProspectNote(prospect.id || prospect.name)}
                <p class="note-saved">Saved locally</p>
              {/if}
              <button class="action-btn btn-teal notes-save-contact" on:click={() => saveProspectToContacts(prospect)}>{prospect._savedToContacts ? '✅ Added to Contacts' : '📇 Save to Contacts'}</button>
            </div>
            {:else}
            {@const sharedStatus = getSharedStatus(prospect)}
            <div class="notes-section notes-private">
              {#if sharedStatus}
                <span class="status-badge status-{sharedStatus.toLowerCase()}">{sharedStatus}</span>
              {/if}
              <p class="note-private-msg"><Icon name="lock" size={13} /> Contact details and notes for this prospect are private to {ld.updatedBy || 'the rep working it'}.</p>
            </div>
            {/if}
          {/if}

            <!-- Bottom: Add Products / Contract (Meeting Prep now sits up in the
                 flow right after Book Appointment). -->
            <button class="action-btn btn-add-product" on:click={() => openContractForProspect(prospect)}><Icon name="file-text" size={16} color="#fff" /> Add Products / Contract</button>
          </div>
        </div>
      {/each}
    </div>
    {/if}
  {/if}

  <!-- Team Prospects (Manager View) -->
  {#if view === 'team'}
    <button class="back-btn" on:click={() => view = 'main'}>← Back</button>
    <h2><Icon name="users" size={18} /> Team Prospects ({teamProspects.length})</h2>
    <p class="subtitle">All reps' saved prospects &amp; notes</p>

    {#if teamProspects.length === 0}
      <p class="subtitle">No team prospect data found.</p>
    {:else}
      <input type="text" class="filter-input" placeholder="Search all team prospects..." bind:value={teamSearch} style="margin-bottom:12px;" />
      <div class="filter-chips" style="margin-bottom:8px;">
        <select class="filter-select" bind:value={teamRepFilter} style="flex:1; padding:8px; border-radius:8px; border:1px solid var(--border-color, #ddd); font-size:14px; font-weight:600;">
          <option value="all">All Reps ({teamProspects.length})</option>
          {#each [...new Set(teamProspects.map(p => p.rep_name).filter(n => n && n !== 'Unknown' && n !== '?'))].sort() as rep}
            <option value={rep}>{rep} ({teamProspects.filter(p => p.rep_name === rep).length})</option>
          {/each}
        </select>
      </div>
      <div class="filter-chips" style="margin-bottom:12px;">
        <button class="chip" class:active={teamStatusFilter === 'all'} on:click={() => teamStatusFilter = 'all'}>All</button>
        <button class="chip" class:active={teamStatusFilter === 'new'} on:click={() => teamStatusFilter = 'new'}>New</button>
        <button class="chip" class:active={teamStatusFilter === 'interested'} on:click={() => teamStatusFilter = 'interested'}>🎯 Interested</button>
        <button class="chip" class:active={teamStatusFilter === 'follow-up'} on:click={() => teamStatusFilter = 'follow-up'}>⏳ Follow-up</button>
        <button class="chip" class:active={teamStatusFilter === 'contacted'} on:click={() => teamStatusFilter = 'contacted'}>📞 Contacted</button>
        <button class="chip" class:active={teamStatusFilter === 'proposal'} on:click={() => teamStatusFilter = 'proposal'}>📋 Proposal</button>
        <button class="chip" class:active={teamStatusFilter === 'closed'} on:click={() => teamStatusFilter = 'closed'}>🎉 Closed</button>
      </div>

      <div class="prospect-list">
        {#each teamProspects.filter(p => {
          if (teamRepFilter !== 'all' && p.rep_name !== teamRepFilter) return false;
          if (teamStatusFilter !== 'all' && p.status !== teamStatusFilter) return false;
          if (teamSearch) {
            const q = teamSearch.toLowerCase();
            return (p.name || '').toLowerCase().includes(q) || (p.address || '').toLowerCase().includes(q) || (p.notes || '').toLowerCase().includes(q) || (p.rep_name || '').toLowerCase().includes(q);
          }
          return true;
        }) as prospect (prospect.id)}
          <div class="prospect-card saved-card" class:expanded={expandedTeam === prospect.id}>
            <div class="saved-header" on:click={() => expandedTeam = expandedTeam === prospect.id ? null : prospect.id}>
              <div>
                <h4>{prospect.name || 'Unknown'}</h4>
                <p class="saved-addr">{prospect.address || ''}</p>
                {#if prospect.phone}
                  <p class="saved-meta"><Icon name="phone" size={12} /> {prospect.phone}</p>
                {/if}
                <p class="saved-meta" style="color: var(--accent-color, #CC0000); font-weight: 600;"><Icon name="user" size={12} /> {prospect.rep_name}</p>
              </div>
              <div class="saved-right">
                <span class="status-badge status-{prospect.status}">{prospect.status || 'new'}</span>
                <span class="expand-arrow">{expandedTeam === prospect.id ? '▲' : '▼'}</span>
              </div>
            </div>

            {#if expandedTeam === prospect.id}
              <div class="saved-actions">
                <div class="action-row">
                  {#if prospect.phone}
                    <a href="tel:{prospect.phone}" class="action-btn"><Icon name="phone" size={13} /> Call</a>
                    <a href="sms:{prospect.phone}" class="action-btn text-btn"><Icon name="message" size={13} /> Text</a>
                  {/if}
                  {#if prospect.email}
                    <a href="mailto:{prospect.email}" class="action-btn"><Icon name="mail" size={13} /> Email</a>
                  {/if}
                  <a href="https://maps.google.com/maps?q={encodeURIComponent((prospect.name || '') + ' ' + (prospect.address || ''))}" target="_blank" class="action-btn"><Icon name="map-pin" size={13} /> Maps</a>
                </div>

                <div class="saved-contact-info">
                  {#if prospect.phone}<p><Icon name="phone" size={13} /> <a href="tel:{prospect.phone}">{prospect.phone}</a></p>{/if}
                  {#if prospect.email}<p><Icon name="mail" size={13} /> <a href="mailto:{prospect.email}">{prospect.email}</a></p>{/if}
                  {#if prospect.contact_name}<p><Icon name="user" size={13} /> Contact: {prospect.contact_name}</p>{/if}
                  {#if prospect.rating}<p><Icon name="star" size={13} color="#e0a400" /> {prospect.rating} ({prospect.reviews || 0} reviews)</p>{/if}
                  {#if prospect.score}<p><Icon name="target" size={13} /> Score: {prospect.score}%</p>{/if}
                  <p><Icon name="calendar" size={13} /> Saved: {prospect.saved_date ? new Date(prospect.saved_date).toLocaleDateString() : 'N/A'}</p>
                  {#if prospect.last_contacted}<p><Icon name="phone" size={13} /> Last Contact: {new Date(prospect.last_contacted).toLocaleDateString()}</p>{/if}
                </div>

                {#if prospect.notes}
                  <div class="notes-section" style="margin-top:8px;">
                    <p class="tmpl-label"><Icon name="edit" size={13} /> Notes:</p>
                    <div style="background: var(--bg-secondary, #f5f5f5); padding: 10px; border-radius: 8px; font-size: 13px; white-space: pre-wrap;">{prospect.notes}</div>
                  </div>
                {/if}
              </div>
            {/if}
          </div>
        {/each}
      </div>
    {/if}
  {/if}

  <!-- Saved Prospects -->
  {#if view === 'saved'}
    <button class="back-btn" on:click={() => view = 'main'}>← Back</button>
    <div class="saved-head">
      <h2><Icon name="save" size={18} /> Saved Prospects ({savedProspects.length})</h2>
      <button class="new-lead-btn" on:click={openNewLead}><Icon name="plus" size={14} /> New Business</button>
    </div>

    {#if savedStoreFilter}
      <div class="saved-store-scope">
        <span><Icon name="home" size={13} /> Showing leads for <strong>{savedStoreFilter}</strong></span>
        <button class="saved-scope-clear" on:click={() => savedStoreFilter = ''}>✕ Show all</button>
      </div>
    {/if}

    {@const totalCalls = phoneClicks.length}
    {@const conversions = savedProspects.filter(p => getAttribution(p)).length}
    {#if totalCalls > 0 || conversions > 0}
      <div class="attribution-summary">
        <div class="attr-stat">
          <span class="attr-value">{totalCalls}</span>
          <span class="attr-label">Calls Made</span>
        </div>
        <div class="attr-stat">
          <span class="attr-value">{savedProspects.length}</span>
          <span class="attr-label">Saved</span>
        </div>
        <div class="attr-stat highlight">
          <span class="attr-value">{conversions}</span>
          <span class="attr-label">Converted <Icon name="check" size={12} color="#2e7d32" /></span>
        </div>
        {#if totalCalls > 0 && conversions > 0}
          <div class="attr-stat">
            <span class="attr-value">{Math.round(conversions / totalCalls * 100)}%</span>
            <span class="attr-label">Close Rate</span>
          </div>
        {/if}
      </div>
    {/if}

    {#if savedProspects.length === 0}
      <p class="subtitle">No saved prospects yet. Start searching!</p>
    {:else}
      <input type="text" class="filter-input" placeholder="Search saved prospects..." bind:value={savedSearch} style="margin-bottom:12px;" />
      <div class="filter-chips" style="margin-bottom:12px;">
        <button class="chip" class:active={savedStatusFilter === 'all'} on:click={() => savedStatusFilter = 'all'}>All ({savedProspects.length})</button>
        <button class="chip" class:active={savedStatusFilter === 'new'} on:click={() => savedStatusFilter = 'new'}>🆕 New</button>
        <button class="chip" class:active={savedStatusFilter === 'contacted'} on:click={() => savedStatusFilter = 'contacted'}>⏳ Contacted</button>
        <button class="chip" class:active={savedStatusFilter === 'proposal'} on:click={() => savedStatusFilter = 'proposal'}>📋 Proposal</button>
        <button class="chip" class:active={savedStatusFilter === 'closed'} on:click={() => savedStatusFilter = 'closed'}>🎉 Closed</button>
      </div>
      <div class="prospect-list">
        {#each savedProspects.filter(p => {
          if (savedStoreFilter) {
            const st = allStores.find(s => s.StoreName === savedStoreFilter);
            if (st && !savedLeadMatchesStore(p, st)) return false;
          }
          if (savedStatusFilter !== 'all' && p.status !== savedStatusFilter) return false;
          if (savedSearch) {
            const q = savedSearch.toLowerCase();
            return (p.name || '').toLowerCase().includes(q) || (p.address || '').toLowerCase().includes(q) || (p.notes || '').toLowerCase().includes(q);
          }
          return true;
        }) as prospect (prospect.id)}
          {@const attribution = getAttribution(prospect)}
          {@const callCount = phoneClicks.filter(c => norm(c.business).includes(norm(prospect.name).split(' ')[0]) && norm(prospect.name).split(' ').length > 0).length}
          <div class="prospect-card saved-card" class:expanded={expandedSaved === prospect.id} class:converted={attribution}>
            <!-- Attribution banner -->
            {#if attribution}
              <div class="attribution-banner">
                <Icon name="check-circle" size={14} color="#2e7d32" /> CONTRACT SIGNED — {attribution.contract.business_name} | ${(attribution.contract.total_amount || 0).toLocaleString()} | {attribution.contract.sales_rep}
                {#if attribution.callMade}
                  <span class="call-tracked"><Icon name="phone" size={12} /> Call tracked {new Date(attribution.callMade.date).toLocaleDateString()}</span>
                {/if}
              </div>
            {/if}
            <!-- One tap opens this lead's FULL prospect card inside its store. -->
            <div class="saved-header saved-header-link" on:click={() => openSavedProspectCard(prospect)} role="button" tabindex="0"
              on:keydown={(e) => { if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); openSavedProspectCard(prospect); } }}>
              <div>
                <h4>{prospect.name}</h4>
                <p class="saved-addr">{prospect.address || ''}</p>
                {#if prospect.phone}
                  <p class="saved-meta"><Icon name="phone" size={12} /> {prospect.phone} {#if callCount > 0}<span class="call-count">({callCount} call{callCount > 1 ? 's' : ''} made)</span>{/if}</p>
                {/if}
                {#if prospect._savedStoreChain || prospect._savedStoreCity}
                  <p class="saved-store-tag"><Icon name="home" size={12} /> {[prospect._savedStoreChain, prospect._savedStoreCity].filter(Boolean).join(' · ')}</p>
                {/if}
              </div>
              <div class="saved-right">
                <span class="status-badge status-{prospect.status}">{prospect.status}</span>
                <button class="saved-del-btn" title="Remove saved lead" on:click|stopPropagation={() => { if (confirm('Remove this saved lead?')) deleteProspect(prospect.id); }}><Icon name="trash" size={14} /></button>
                <span class="open-arrow">→</span>
              </div>
            </div>

          </div>
        {/each}
      </div>
    {/if}
  {/if}

  <!-- Hot Leads Section -->
  {#if view === 'hot-leads'}
    <div class="hot-leads-section">
      <button class="back-btn" on:click={() => view = 'main'}>← Back</button>
      <h2><Icon name="fire" size={18} color="#e2561d" /> Hot Leads ({filteredHotLeads.length})</h2>
      
      <div class="filter-bar">
        <input type="text" placeholder="Search business, address, city..." bind:value={hotLeadSearch} class="filter-input" />
      </div>
      <div class="filter-row">
        <select bind:value={hotLeadZoneFilter} class="filter-select">
          <option value="all">All Zones</option>
          {#each hotLeadZones as zone}
            <option value={zone}>{zone}</option>
          {/each}
        </select>
        <select bind:value={hotLeadRepFilter} class="filter-select">
          <option value="all">All Reps</option>
          {#each hotLeadReps as rep}
            <option value={rep}>{rep}</option>
          {/each}
        </select>
        <select bind:value={hotLeadStoreFilter} class="filter-select">
          <option value="all">All Stores</option>
          {#each hotLeadStores as store}
            <option value={store}>{store}</option>
          {/each}
        </select>
        <select bind:value={hotLeadCategoryFilter} class="filter-select">
          <option value="all">All Categories</option>
          {#each hotLeadCategories as cat}
            <option value={cat}>{cat}</option>
          {/each}
        </select>
      </div>

      {#if filteredHotLeads.length === 0}
        <div class="empty-state">
          <p>{hotLeads.length === 0 ? 'No Hot Leads assigned to you yet. Check back soon!' : 'No leads match your filters.'}</p>
        </div>
      {:else}
        <div class="hot-leads-grid">
          {#each filteredHotLeads as lead}
            <div class="hot-lead-card clickable-card" on:click={() => openLeadAsProspect(lead)}>
              <div class="lead-header">
                <h4>{lead.business_name}</h4>
                {#if lead.rating}
                  <span class="rating"><Icon name="star" size={12} color="#e0a400" />{lead.rating}</span>
                {/if}
              </div>
              <div class="lead-cat-row">
                <span class="lead-category">{lead.category}</span>
                {#if lead.generated_at}
                  <span class="lead-date"><Icon name="calendar" size={12} /> {fmtLeadDate(lead.generated_at)}</span>
                {/if}
              </div>
              {#if lead._hook}
                <div class="lead-hook">"{lead._hook}"</div>
              {/if}
              <div class="lead-contact">
                {#if lead.phone}
                  <a href="tel:{lead.phone}" class="phone" on:click|stopPropagation><Icon name="phone" size={13} /> {lead.phone}</a>
                {/if}
                {#if lead._email || lead.website}
                  <a href="mailto:{lead._email || ''}" class="email" on:click|stopPropagation><Icon name="mail" size={13} /> Email</a>
                {/if}
              </div>
              {#if lead.address}
                <div class="lead-address" style="cursor:pointer;" on:click|stopPropagation={() => { navigator.clipboard.writeText(lead.address); copiedAddress = lead.address; setTimeout(() => copiedAddress = '', 2000); }}><Icon name="map-pin" size={13} /> {copiedAddress === lead.address ? 'Copied!' : lead.address}</div>
              {/if}
              <div class="lead-store">{lead.store_chain} {lead.store_city} ({lead.store_id})</div>
              <button class="open-full-btn" on:click|stopPropagation={() => openLeadAsProspect(lead)}>Open full card →</button>
            </div>
          {/each}
        </div>
      {/if}
    </div>
  {/if}

  <!-- Call-In Leads (inbound, always shown, not cycle-filtered) -->
  {#if view === 'call-in'}
    <div class="hot-leads-section callin-section">
      <button class="back-btn" on:click={() => view = 'main'}>← Back</button>
      <h2><Icon name="phone" size={18} /> Call-In Leads ({filteredCallInLeads.length})</h2>
      <p class="callin-subtitle">Inbound leads — these people called us. Reach out fast!</p>

      <div class="filter-bar callin-filter-bar">
        <input type="text" placeholder="Search business, caller, city, zip..." bind:value={callInSearch} class="filter-input" />
        <div class="callin-sort-row">
          <label class="callin-sort-label">
            <span>Sort</span>
            <select bind:value={callInSort} class="callin-sort-select">
              <option value="recent">Newest first</option>
              <option value="oldest">Oldest first</option>
              <option value="distance">Closest to store</option>
              <option value="city">City (A–Z)</option>
              <option value="category">Category (A–Z)</option>
              <option value="name">Business name (A–Z)</option>
            </select>
          </label>
          <label class="callin-sort-label">
            <span>Category</span>
            <select bind:value={callInCategoryFilter} class="callin-sort-select">
              <option value="">All ({callInLeads.length})</option>
              {#each callInCategories as c}
                <option value={c}>{c}</option>
              {/each}
            </select>
          </label>
        </div>
      </div>

      {#if filteredCallInLeads.length === 0}
        <div class="empty-state">
          <p>{callInLeads.length === 0 ? 'No call-in leads yet. New ones import automatically each morning.' : 'No call-in leads match your search.'}</p>
        </div>
      {:else}
        <div class="hot-leads-grid">
          {#each filteredCallInLeads as lead}
            <div class="hot-lead-card callin-card clickable-card" on:click={() => openLeadAsProspect(lead)}>
              <div class="lead-header">
                <h4>{lead.business_name}</h4>
                {#if lead.rating}
                  <span class="rating"><Icon name="star" size={12} color="#e0a400" />{lead.rating}</span>
                {/if}
              </div>
              <div class="callin-badge-row">
                <span class="callin-badge"><Icon name="phone" size={12} /> CALLED IN</span>
                {#if lead.call_in_date}
                  <span class="callin-date"><Icon name="calendar" size={12} /> {fmtLeadDate(lead.call_in_date)}</span>
                {/if}
                <span class="lead-category callin-cat">{lead.subcategory || 'Lead'}</span>
                {#if callInAssignedName(lead)}
                  <span class="callin-assigned-badge"><Icon name="target" size={12} /> {callInAssignedName(lead)}</span>
                {:else if isPrivilegedViewer()}
                  <span class="callin-unassigned-badge"><Icon name="circle" size={10} color="#999" /> Unassigned</span>
                {/if}
              </div>
              {#if isPrivilegedViewer()}
                <div class="callin-assign-row" on:click|stopPropagation>
                  <label class="callin-assign-label">Assign to:</label>
                  <select
                    class="callin-assign-select"
                    value={(callInAssignments[callInLeadKey(lead)] || {}).repId || ''}
                    on:change={(e) => handleAssignCallIn(lead, e.target.value)}
                    on:click|stopPropagation
                  >
                    <option value="">— Unassigned —</option>
                    {#each repRoster as r}
                      <option value={r.id}>{r.name}</option>
                    {/each}
                  </select>
                </div>
              {/if}
              {#if lead.contact_name}
                <div class="callin-contact-name"><Icon name="user" size={13} /> {lead.contact_name}</div>
              {/if}
              {#if lead.lead_comments}
                <div class="lead-hook callin-comments">“{lead.lead_comments}”</div>
              {/if}
              <div class="lead-contact">
                {#if lead.phone}
                  <a href="tel:{lead.phone}" class="phone" on:click|stopPropagation><Icon name="phone" size={13} /> {lead.phone}</a>
                {/if}
                {#if lead._email}
                  <a href="mailto:{lead._email}" class="email" on:click|stopPropagation><Icon name="mail" size={13} /> {lead._email}</a>
                {/if}
              </div>
              {#if lead.address}
                <div class="lead-address" style="cursor:pointer;" on:click|stopPropagation={() => { navigator.clipboard.writeText(lead.address); copiedAddress = lead.address; setTimeout(() => copiedAddress = '', 2000); }}><Icon name="map-pin" size={13} /> {copiedAddress === lead.address ? 'Copied!' : lead.address}</div>
              {/if}
              <div class="callin-store">
                <Icon name="home" size={13} /> Target store: <strong>{lead.store_chain} {lead.store_city}</strong> ({lead.store_id}){#if lead.distance_mi != null} · {lead.distance_mi} mi{/if}
              </div>
              <div class="callin-meta">Zip {lead.lead_zip}{#if lead.website} · <a href={lead.website} target="_blank" rel="noopener" on:click|stopPropagation>website</a>{/if}{#if lead._research_note} · <em>{lead._research_note}</em>{/if}</div>
              <button class="open-full-btn callin-open" on:click|stopPropagation={() => openLeadAsProspect(lead)}>Open full card →</button>
            </div>
          {/each}
        </div>
      {/if}
    </div>
  {/if}

  <!-- Pending Leads (Manager only) -->
  {#if view === 'pending' && ($user?.role === 'manager' || $user?.name?.toLowerCase().includes('tyler'))}
    <div class="pending-section">
      <button class="back-btn" on:click={() => view = 'main'}>← Back</button>
      <PendingLeads />
    </div>
  {/if}

  <!-- Submit Lead -->
  {#if view === 'submit-lead'}
    <div class="submit-section">
      <button class="back-btn" on:click={() => view = 'main'}>← Back</button>
      <HotLeadsSubmit user={$user} onLeadSubmitted={() => view = 'main'} />
    </div>
  {/if}

  <!-- Smart Contacts: import phone contacts, detect businesses, match to DB -->
  {#if view === 'contacts'}
    <button class="back-btn" on:click={goBack}>← Back</button>
    <h2><Icon name="users" size={18} /> Import Contacts</h2>
    <p class="subtitle">Find the businesses hiding in your phone’s address book</p>

    {#if contactsView === 'intro'}
      <div class="ct-intro">
        <p class="ct-lead">Upload your contacts and I’ll comb through them — flag every <strong>business</strong>, then match each one against the customer &amp; store database so you instantly see who’s already a customer, who’s a known lead, and who’s brand new to go after.</p>

        <label class="ct-upload">
          <input type="file" accept=".vcf,.csv,text/vcard,text/csv" on:change={handleContactsFile} hidden />
          {#if contactsImporting}<Icon name="clock" size={14} /> Reading…{:else}<Icon name="folder" size={14} /> Choose contacts file (.vcf or .csv){/if}
        </label>
        {#if contactsError}<p class="ct-error"><Icon name="alert" size={13} /> {contactsError}</p>{/if}

        <div class="ct-how">
          <div class="ct-how-head"><Icon name="smartphone" size={14} /> How to export your contacts</div>
          <div class="ct-how-grid">
            <div class="ct-how-card">
              <strong>iPhone</strong>
              <ol><li>Open <em>Contacts</em></li><li>Tap <em>Lists</em> → long-press <em>All Contacts</em> → <em>Export</em></li><li>Or AirDrop/Share a group as a .vcf and open it here</li></ol>
            </div>
            <div class="ct-how-card">
              <strong>Android / Google</strong>
              <ol><li>Go to <a href="https://contacts.google.com/" target="_blank" rel="noreferrer">contacts.google.com</a></li><li><em>Export</em> → choose <em>vCard</em> or <em>Google CSV</em></li><li>Upload that file here</li></ol>
            </div>
          </div>
          <p class="ct-priv"><Icon name="lock" size={13} /> Everything is parsed <strong>on your device</strong> — nothing is uploaded to a server.</p>
        </div>
      </div>
    {/if}

    {#if contactsView === 'review'}
      <div class="ct-stats">
        <div class="ct-stat"><div class="ct-stat-num">{contactsStats.businesses}</div><div class="ct-stat-lbl">Businesses found</div></div>
        <div class="ct-stat ct-cust"><div class="ct-stat-num">{contactsStats.customers}</div><div class="ct-stat-lbl">Already customers</div></div>
        <div class="ct-stat ct-prosp"><div class="ct-stat-num">{contactsStats.prospects}</div><div class="ct-stat-lbl">Saved leads</div></div>
        <div class="ct-stat ct-new"><div class="ct-stat-num">{contactsStats.nouveau}</div><div class="ct-stat-lbl">New to pursue</div></div>
      </div>

      <div class="ct-toolbar">
        <div class="ct-filter">
          <button class:active={contactsFilter === 'business'} on:click={() => contactsFilter = 'business'}>Businesses ({contactsStats.businesses})</button>
          <button class:active={contactsFilter === 'all'} on:click={() => contactsFilter = 'all'}>All ({contactsStats.total})</button>
        </div>
        <button class="ct-import-btn" on:click={importSelectedContacts}>
          <Icon name="plus" size={14} /> Import {contactsParsed.filter(r => r._biz && r._selected && r._match.type === 'new').length} new leads
        </button>
      </div>

      {#if contactsImported > 0}
        <div class="ct-imported"><Icon name="check-circle" size={14} color="#2e7d32" /> Added {contactsImported} new {contactsImported === 1 ? 'lead' : 'leads'} to your Saved prospects.</div>
      {/if}

      <div class="ct-list">
        {#each contactsParsed.filter(r => contactsFilter === 'all' || r._biz) as r}
          <div class="ct-row" class:ct-row-new={r._match.type === 'new'} class:ct-row-cust={r._match.type === 'customer'}>
            {#if r._biz && r._match.type === 'new'}
              <input type="checkbox" class="ct-check" bind:checked={r._selected} />
            {:else}
              <span class="ct-check-spacer"></span>
            {/if}
            <div class="ct-info">
              <div class="ct-name">{r.org || r.name || '(no name)'}{#if r.org && r.name} · <span class="ct-person">{r.name}</span>{/if}</div>
              <div class="ct-sub">
                {#if r.phone}<Icon name="phone" size={12} /> {r.phone}{/if}
                {#if r.email} · <Icon name="mail" size={12} /> {r.email}{/if}
              </div>
            </div>
            <div class="ct-tag ct-tag-{r._match.type}">
              {#if r._match.type === 'customer'}<Icon name="check" size={12} color="#2e7d32" /> Customer
              {:else if r._match.type === 'prospect'}<Icon name="save" size={12} /> Saved
              {:else if r._match.type === 'new'}<Icon name="plus" size={12} /> New
              {:else}<Icon name="user" size={12} /> Person{/if}
            </div>
          </div>
        {/each}
      </div>
    {/if}
  {/if}

  <!-- Local Ad Intelligence: see who's advertising locally across platforms -->
  {#if view === 'ad-intel'}
    <button class="back-btn" on:click={() => view = adIntelReturnView || 'main'}>← Back</button>
    <h2><Icon name="megaphone" size={18} /> Local Ad Intel</h2>
    {#if selectedStore}
      <p class="subtitle">Scouting advertisers near <strong>{selectedStore.StoreName}</strong>{#if selectedStore.City} — {selectedStore.City}{selectedStore.State ? ', ' + selectedStore.State : ''}{/if}.</p>
    {:else}
      <p class="subtitle">See who’s already advertising locally — then go win them over.</p>
    {/if}

    <div class="ai-inputs">
      <label class="ai-label"><Icon name="map-pin" size={13} /> Area (city, state or ZIP)</label>
      <input class="ai-input" bind:value={adIntelLocation} placeholder="e.g. Gresham, OR or 97030" inputmode="text" />
      <label class="ai-label"><Icon name="home" size={13} /> Business name <span class="ai-opt">(optional — look up one advertiser)</span></label>
      <input class="ai-input" bind:value={adIntelBrand} placeholder="e.g. Joe’s Pizza" inputmode="text" />
    </div>

    <p class="ai-hint">Tap a platform to open its live listings in a new tab, seeded with what you entered above.</p>

    <div class="ai-grid">
      {#each AD_INTEL_PLATFORMS as p}
        <button class="ai-card" style={`--ai-tint:${p.tint}`} on:click={() => openAdIntel(p)}>
          <span class="ai-card-icon">{p.icon}</span>
          <span class="ai-card-body">
            <span class="ai-card-name">{p.name}</span>
            <span class="ai-card-desc">{p.desc}</span>
          </span>
          <span class="ai-card-go">↗</span>
        </button>
      {/each}
    </div>

    <p class="ai-foot"><Icon name="info" size={13} /> A business already running ads is a business that believes in advertising — the easiest kind to upsell onto IndoorMedia.</p>
  {/if}

  <!-- Meeting Prep overlay (launched from a prospect card) -->
  {#if meetingPrepProspect}
    <div class="meeting-prep-overlay" on:click|self={() => meetingPrepProspect = null}>
      <div class="meeting-prep-modal">
        <button class="mp-close" on:click={() => meetingPrepProspect = null}>✕ Close</button>
        <MeetingPrep prefill={meetingPrepProspect} onBack={() => meetingPrepProspect = null} />
      </div>
    </div>
  {/if}

  <!-- Full activity-log modal -->
  {#if activityLogProspect}
    {@const entries = getActivityEntries(activityLogProspect)}
    <div class="activity-log-overlay" on:click|self={closeActivityLog}>
      <div class="activity-log-modal">
        <button class="al-close" on:click={closeActivityLog}>✕</button>
        <h3 class="al-title"><Icon name="clipboard" size={16} /> Activity Log</h3>
        <p class="al-sub">{activityLogProspect.name}</p>
        {#if entries.length}
          <div class="al-list">
            {#each entries as e}
              {@const m = activityMeta(e.action)}
              <div class="al-item">
                <span class="al-item-icon">{m.icon}</span>
                <div class="al-item-body">
                  <div class="al-item-line">
                    <strong>{m.label}</strong>{#if e.rep} by {shortName(e.rep)}{/if}
                    {#if e.detail}<span class="al-detail"> — {e.detail}</span>{/if}
                  </div>
                  <div class="al-item-time">{new Date(e.at).toLocaleString('en-US', { month: 'short', day: 'numeric', hour: 'numeric', minute: '2-digit' })} · {timeAgo(e.at)}</div>
                </div>
              </div>
            {/each}
          </div>
        {:else}
          <p class="al-empty-msg">No contact activity logged yet. Tapping Call, Text, Email, or Walk-In will start the log.</p>
        {/if}
      </div>
    </div>
  {/if}

  <!-- New Contract / Add Product modal (seeded from a prospect card) -->
  {#if contractProspect}
    <ContractForm prospect={contractProspect} store={contractStore} on:close={() => { contractProspect = null; contractStore = null; }} />
  {/if}

  <!-- Create New Business (manual lead) modal -->
  {#if showNewLead}
    <div class="nl-overlay" on:click|self={() => showNewLead = false}>
      <div class="nl-modal">
        <div class="nl-head">
          <h3><Icon name="plus" size={16} /> New Business Lead</h3>
          <button class="nl-close" on:click={() => showNewLead = false} aria-label="Close">✕</button>
        </div>
        <div class="nl-body">
          <label class="nl-label"><Icon name="map-pin" size={13} /> Google Maps link (auto-fill)</label>
          <div class="nl-row">
            <div class="nl-col">
              <input class="nl-input" bind:value={newLead.googleUrl} inputmode="url" placeholder="Paste a Google Maps place link…" />
            </div>
            <button class="nl-fetch" on:click={fillFromGoogle} disabled={newLeadFetching}>{newLeadFetching ? '…' : 'Fill'}</button>
          </div>
          {#if newLeadFetchMsg}<p class="nl-fetch-msg">{newLeadFetchMsg}</p>{/if}
          <div class="nl-divider"></div>

          <label class="nl-label">Business Name *</label>
          <input class="nl-input" bind:value={newLead.name} placeholder="e.g. Joe's Pizza" />

          <div class="nl-row">
            <div class="nl-col">
              <label class="nl-label">Category</label>
              <select class="nl-input" bind:value={newLead.mainCategory} on:change={onNewLeadCategoryChange}>
                <option value="">Select category…</option>
                {#each Object.keys(CATEGORIES) as cat}
                  <option value={cat}>{cat}</option>
                {/each}
              </select>
            </div>
            <div class="nl-col">
              <label class="nl-label">Subcategory</label>
              {#if newLeadSubcats.length}
                <select class="nl-input" bind:value={newLead.category}>
                  <option value="">Select subcategory…</option>
                  {#each newLeadSubcats as sc}
                    <option value={sc}>{sc}</option>
                  {/each}
                </select>
              {:else}
                <input class="nl-input" bind:value={newLead.category} placeholder="e.g. Pizza, Salon" />
              {/if}
            </div>
          </div>

          <div class="nl-row">
            <div class="nl-col">
              <label class="nl-label">Contact Name</label>
              <input class="nl-input" bind:value={newLead.contactName} placeholder="Owner / manager" />
            </div>
            <div class="nl-col">
              <label class="nl-label">Phone</label>
              <input class="nl-input" bind:value={newLead.phone} inputmode="tel" placeholder="(555) 123-4567" />
            </div>
          </div>

          <label class="nl-label">Email</label>
          <input class="nl-input" bind:value={newLead.email} inputmode="email" placeholder="name@business.com" />

          <label class="nl-label">Address</label>
          <input class="nl-input" bind:value={newLead.address} placeholder="Street address" />
          <div class="nl-row">
            <div class="nl-col"><input class="nl-input" bind:value={newLead.city} placeholder="City" /></div>
            <div class="nl-col nl-narrow"><input class="nl-input" bind:value={newLead.state} placeholder="State" /></div>
            <div class="nl-col nl-narrow"><input class="nl-input" bind:value={newLead.zip} placeholder="ZIP" /></div>
          </div>

          <label class="nl-label">Website</label>
          <input class="nl-input" bind:value={newLead.website} placeholder="https://" />

          <label class="nl-label">Associate with store # (optional)</label>
          <input class="nl-input" bind:value={newLead.store} placeholder={selectedStore ? `Default: ${selectedStore.StoreName}` : 'e.g. SAF07Z-1123'} />

          <label class="nl-label">Notes</label>
          <textarea class="nl-input nl-textarea" bind:value={newLead.notes} rows="3" placeholder="Anything worth remembering…"></textarea>
        </div>
        <div class="nl-actions">
          <button class="nl-cancel" on:click={() => showNewLead = false}>Cancel</button>
          <button class="nl-save" on:click={saveNewLead}><Icon name="save" size={14} /> Save Lead</button>
        </div>
      </div>
    </div>
  {/if}
</div>

<style>
  /* ── Local Ad Intel ── */
  .ai-inputs { display: flex; flex-direction: column; gap: 6px; margin: 4px 0 10px; }
  .ai-label { font-size: 13px; font-weight: 700; color: var(--text-primary, #222); }
  .ai-opt { font-weight: 500; color: var(--text-secondary, #999); font-size: 12px; }
  .ai-input {
    width: 100%; box-sizing: border-box; padding: 11px 13px; font-size: 15px;
    border: 1.5px solid var(--border-color, #ddd); border-radius: 11px;
    background: var(--card-bg, #fff); color: var(--text-primary, #222);
  }
  .ai-input:focus { outline: none; border-color: #c81e1e; }
  .ai-hint { font-size: 12.5px; color: var(--text-secondary, #888); margin: 2px 0 12px; }
  .ai-grid { display: flex; flex-direction: column; gap: 10px; }
  .ai-card {
    display: flex; align-items: center; gap: 12px; width: 100%; box-sizing: border-box;
    padding: 13px 14px; border-radius: 13px; cursor: pointer; text-align: left;
    background: var(--card-bg, #fff);
    border: 1.5px solid var(--border-color, #e6e6e6);
    border-left: 5px solid var(--ai-tint, #c81e1e);
    transition: transform .08s ease, box-shadow .15s ease;
  }
  .ai-card:active { transform: scale(0.985); }
  .ai-card:hover { box-shadow: 0 3px 12px rgba(0,0,0,0.08); }
  .ai-card-icon { font-size: 26px; flex: 0 0 auto; width: 34px; text-align: center; }
  .ai-card-body { display: flex; flex-direction: column; min-width: 0; flex: 1 1 auto; gap: 2px; }
  .ai-card-name { font-size: 15px; font-weight: 700; color: var(--text-primary, #222); overflow-wrap: break-word; }
  .ai-card-desc { font-size: 12.5px; color: var(--text-secondary, #888); line-height: 1.3; overflow-wrap: break-word; }
  .ai-card-go { flex: 0 0 auto; font-size: 18px; font-weight: 800; color: var(--ai-tint, #c81e1e); opacity: 0.85; }
  .ai-foot {
    margin: 16px 0 4px; padding: 11px 13px; border-radius: 11px; font-size: 13px; line-height: 1.4;
    background: var(--highlight-bg, #fff8e1); color: var(--text-primary, #5a4a1c);
    border: 1px solid var(--border-color, #ffe0a3);
  }
  :global([data-theme='dark']) .ai-foot { background: #2e2a18; color: #e8dca0; border-color: #4a4320; }

  /* Create New Business (manual lead) */
  .saved-head { display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; }
  .new-lead-btn { background: #c81e1e; color: #fff; border: none; border-radius: 10px; padding: 8px 14px; font-weight: 700; font-size: 14px; cursor: pointer; white-space: nowrap; }
  .new-lead-btn:active { transform: scale(0.97); }
  .nl-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.5); display: flex; align-items: center; justify-content: center; z-index: 1000; padding: 16px; }
  .nl-modal { background: var(--card-bg, #fff); color: var(--text-primary, #111); width: 100%; max-width: 460px; border-radius: 16px; box-shadow: 0 12px 40px rgba(0,0,0,0.3); display: flex; flex-direction: column; max-height: 90vh; max-height: 90dvh; overflow: hidden; }
  .nl-head { display: flex; align-items: center; justify-content: space-between; padding: 14px 18px; border-bottom: 1px solid var(--border-color, #eee); flex: 0 0 auto; }
  .nl-head h3 { margin: 0; font-size: 17px; }
  .nl-close { background: none; border: none; font-size: 20px; cursor: pointer; color: var(--text-secondary, #888); line-height: 1; }
  .nl-body { padding: 14px 18px; overflow-y: auto; -webkit-overflow-scrolling: touch; flex: 1 1 auto; }
  .nl-label { display: block; font-size: 12px; font-weight: 600; color: var(--text-secondary, #666); margin: 10px 0 4px; }
  .nl-input { width: 100%; box-sizing: border-box; padding: 10px 12px; border: 1px solid var(--border-color, #ddd); border-radius: 10px; font-size: 15px; background: var(--input-bg, #fff); color: var(--text-primary, #111); }
  .nl-textarea { resize: vertical; font-family: inherit; }
  .nl-row { display: flex; gap: 8px; }
  .nl-col { flex: 1; }
  .nl-narrow { max-width: 90px; }
  .nl-fetch { flex: 0 0 auto; align-self: stretch; background: #1a73e8; color: #fff; border: none; border-radius: 10px; padding: 0 16px; font-weight: 700; font-size: 14px; cursor: pointer; }
  .nl-fetch:disabled { opacity: 0.6; }
  .nl-fetch-msg { font-size: 12px; color: var(--text-secondary, #666); margin: 6px 0 0; }
  .nl-divider { height: 1px; background: var(--border-color, #eee); margin: 14px 0 2px; }
  .nl-actions { display: flex; gap: 10px; padding: 12px 18px calc(12px + env(safe-area-inset-bottom, 0px)); border-top: 1px solid var(--border-color, #eee); background: var(--card-bg, #fff); flex: 0 0 auto; }
  .nl-cancel { flex: 1; background: var(--card-bg, #f2f2f2); color: var(--text-primary, #333); border: 1px solid var(--border-color, #ddd); border-radius: 10px; padding: 12px; font-weight: 600; cursor: pointer; }
  .nl-save { flex: 2; background: #c81e1e; color: #fff; border: none; border-radius: 10px; padding: 12px; font-weight: 700; cursor: pointer; }
  .nl-save:active, .nl-cancel:active { transform: scale(0.98); }

  /* Last-contact activity line under the action buttons */
  .last-activity {
    display: flex;
    align-items: center;
    gap: 8px;
    width: 100%;
    margin: 6px 0 2px;
    padding: 7px 10px;
    background: #f1f8f4;
    border: 1px solid #cde9d6;
    border-radius: 8px;
    font-size: 0.82rem;
    color: #256b43;
    cursor: pointer;
    text-align: left;
  }
  .last-activity:active { transform: scale(0.99); }
  .last-activity.la-empty { background: #f5f5f5; border-color: #e0e0e0; color: #888; }
  .la-icon { font-size: 0.95rem; }
  .la-text { flex: 1; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .la-more { font-weight: 700; opacity: 0.7; font-size: 0.78rem; }
  :global([data-theme='dark']) .last-activity { background: #1b3a2a; border-color: #2e6b47; color: #a5e3bd; }
  :global([data-theme='dark']) .last-activity.la-empty { background: #2a2a2a; border-color: #444; color: #999; }

  /* Full activity-log modal */
  .activity-log-overlay {
    position: fixed; inset: 0; z-index: 1000;
    background: rgba(0,0,0,0.5);
    display: flex; align-items: center; justify-content: center;
    padding: 16px;
  }
  .activity-log-modal {
    position: relative;
    background: #fff;
    border-radius: 14px;
    width: 100%; max-width: 440px;
    max-height: 80vh; overflow-y: auto;
    padding: 20px 18px 18px;
    box-shadow: 0 12px 40px rgba(0,0,0,0.3);
  }
  :global([data-theme='dark']) .activity-log-modal { background: #1e1e1e; color: #eee; }
  .al-close {
    position: absolute; top: 12px; right: 12px;
    background: none; border: none; font-size: 1.2rem; cursor: pointer; color: #999;
  }
  .al-title { margin: 0 0 2px; font-size: 1.1rem; }
  .al-sub { margin: 0 0 14px; color: #777; font-size: 0.9rem; }
  :global([data-theme='dark']) .al-sub { color: #aaa; }
  .al-list { display: flex; flex-direction: column; gap: 10px; }
  .al-item { display: flex; gap: 10px; padding: 8px 0; border-bottom: 1px solid #eee; }
  :global([data-theme='dark']) .al-item { border-color: #333; }
  .al-item-icon { font-size: 1.1rem; line-height: 1.4; }
  .al-item-body { flex: 1; }
  .al-item-line { font-size: 0.9rem; }
  .al-detail { color: #666; }
  :global([data-theme='dark']) .al-detail { color: #bbb; }
  .al-item-time { font-size: 0.78rem; color: #999; margin-top: 2px; }
  .al-empty-msg { color: #888; font-size: 0.9rem; text-align: center; padding: 20px 8px; }

  .meeting-prep-overlay {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.6);
    z-index: 2000;
    display: flex;
    align-items: flex-start;
    justify-content: center;
    padding: 12px;
    overflow-y: auto;
  }
  .meeting-prep-modal {
    background: #fff;
    border-radius: 14px;
    width: 100%;
    max-width: 640px;
    margin: 20px auto 40px;
    padding: 12px;
    box-shadow: 0 12px 40px rgba(0, 0, 0, 0.35);
    position: relative;
  }
  .mp-close {
    position: sticky;
    top: 0;
    margin-left: auto;
    display: block;
    background: #ef4444;
    color: #fff;
    border: none;
    border-radius: 8px;
    padding: 8px 14px;
    font-weight: 700;
    cursor: pointer;
    z-index: 5;
  }
  .btn-meeting-prep {
    background: #6366f1;
    color: #fff;
    border: none;
  }
  .video-testimonials-link {
    display: block;
    background: linear-gradient(135deg, #dc2626, #b91c1c);
    color: #fff;
    text-decoration: none;
    font-weight: 700;
    text-align: center;
    padding: 10px 12px;
    border-radius: 10px;
    margin: 4px 0 12px;
    font-size: 14px;
  }
  .prospect-tabs {
    display: flex;
    gap: 8px;
    margin: 0 0 20px 0;
    overflow-x: auto;
    padding-bottom: 8px;
    border-bottom: 2px solid var(--border-color);
  }

  .tab-btn {
    background: none;
    border: none;
    padding: 10px 14px;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    color: #999;
    border-bottom: 3px solid transparent;
    transition: all 0.2s;
    white-space: nowrap;
  }

  .tab-btn.active {
    color: #CC0000;
    border-bottom-color: #CC0000;
  }

  .tab-btn:hover {
    color: #333;
  }

  .toggle-btn {
    background: var(--input-bg, #f5f5f5);
    border: 2px solid var(--border-color, #ddd);
    border-radius: 8px;
    padding: 10px 14px;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    color: var(--text-secondary, #666);
    transition: all 0.2s;
    white-space: nowrap;
  }

  .toggle-btn:hover {
    background: var(--border-color, #e8e8e8);
  }

  .toggle-btn.active {
    background: #CC0000;
    color: white;
    border-color: #CC0000;
  }

  .filter-bar { margin-top: 12px; }
  .filter-input { width: 100%; padding: 10px 14px; border: 2px solid var(--border-color, #ddd); border-radius: 10px; font-size: 14px; background: var(--input-bg, white); color: var(--text-primary, #333); box-sizing: border-box; }
  .filter-row { display: flex; gap: 8px; margin-top: 8px; flex-wrap: wrap; }
  .filter-select { flex: 1; min-width: 120px; padding: 8px 10px; border: 2px solid var(--border-color, #ddd); border-radius: 8px; font-size: 13px; background: var(--input-bg, white); color: var(--text-primary, #333); }
  .lead-address { font-size: 12px; color: var(--text-tertiary, #999); margin-top: 4px; }

  .hot-leads-section, .pending-section, .submit-section {
    margin-top: 20px;
  }

  .roogle-load-btn {
    background: linear-gradient(135deg, #2e7d32 0%, #1b5e20 100%);
    color: white;
    border: none;
    border-radius: 8px;
    padding: 12px 16px;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    width: 100%;
    margin-bottom: 16px;
    transition: all 0.2s;
  }

  .roogle-load-btn:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px #2e7d324d;
  }

  .roogle-load-btn:disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }

  .customer-load-msg {
    background: #e8f5e9;
    border: 1px solid #81c784;
    border-radius: 6px;
    padding: 12px;
    margin-bottom: 16px;
    font-size: 13px;
    color: #2e7d32;
    font-weight: 600;
    text-align: center;
  }

  .credentials-modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(0, 0, 0, 0.5);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 1000;
  }

  .credentials-modal {
    background: white;
    border-radius: 16px;
    padding: 28px;
    max-width: 400px;
    width: 100%;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  }

  .credentials-modal h3 {
    color: #333;
    margin: 0 0 4px;
    font-size: 22px;
  }

  .modal-subtitle {
    color: #666;
    margin: 0 0 20px;
    font-size: 14px;
  }

  .credentials-modal .form-group {
    margin-bottom: 16px;
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .credentials-modal label {
    color: #333;
    font-size: 13px;
    font-weight: 600;
  }

  .credentials-modal input {
    border: 2px solid #ddd;
    border-radius: 8px;
    padding: 12px;
    font-size: 14px;
    font-family: inherit;
  }

  .credentials-modal input:focus {
    border-color: #CC0000;
    outline: none;
    box-shadow: 0 0 0 3px rgba(204, 0, 0, 0.1);
  }

  .modal-actions {
    display: flex;
    gap: 12px;
    margin-top: 24px;
  }

  .btn-load {
    flex: 1;
    background: #CC0000;
    color: white;
    border: none;
    border-radius: 8px;
    padding: 12px;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
  }

  .btn-load:hover {
    background: #990000;
  }

  .btn-cancel {
    flex: 1;
    background: #f0f0f0;
    color: #333;
    border: none;
    border-radius: 8px;
    padding: 12px;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
  }

  .btn-cancel:hover {
    background: #e0e0e0;
  }

  .modal-note {
    color: #999;
    font-size: 12px;
    margin-top: 12px;
    text-align: center;
  }

  .loaded-customers-section {
    background: #f9f9f9;
    border-radius: 12px;
    padding: 16px;
    margin-bottom: 24px;
    border: 2px solid #e0e0e0;
  }

  .loaded-customers-section h3 {
    color: #333;
    margin: 0 0 16px;
    font-size: 16px;
  }

  .customers-subsection {
    margin-bottom: 16px;
  }

  .customers-subsection h4 {
    margin: 0 0 12px;
    font-size: 14px;
  }

  .customer-card {
    background: white;
    border-left: 4px solid #e0e0e0;
    border-radius: 6px;
    padding: 12px;
    margin-bottom: 8px;
    font-size: 13px;
  }

  .customer-card.current {
    border-left-color: #2e7d32;
    background: #f0f8f4;
  }

  .customer-card.past {
    border-left-color: #c33;
    background: #fff5f5;
    opacity: 0.85;
  }

  .customer-name {
    font-weight: 600;
    color: #333;
    margin-bottom: 6px;
    font-size: 14px;
  }

  .customer-meta {
    color: #666;
    margin-bottom: 4px;
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    font-size: 12px;
  }

  .customer-details {
    color: #999;
    font-size: 11px;
  }

  .customer-revenue {
    color: #2e7d32;
    font-weight: 600;
    font-size: 13px;
    margin-top: 6px;
    padding-top: 6px;
    border-top: 1px solid rgba(46, 125, 50, 0.2);
  }

  .customer-card.past .customer-revenue {
    color: #666;
  }

  /* Text Templates */
  .text-templates-section {
    background: #f0f7ff;
    border-radius: 10px;
    padding: 14px;
    margin-top: 10px;
  }
  :global([data-theme='dark']) .text-templates-section { background: #1a2332; }
  .text-templates-title { font-size: 15px; font-weight: 700; margin: 0 0 4px; color: var(--text-primary); }
  .text-templates-hint { font-size: 12px; color: var(--text-secondary); margin: 0 0 12px; }
  .text-template-card {
    background: var(--card-bg, white);
    border-radius: 10px;
    padding: 12px;
    margin-bottom: 10px;
    border: 1px solid var(--border-color, #e0e0e0);
  }
  :global([data-theme='dark']) .text-template-card { background: #1e1e1e; border-color: #333; }
  .text-template-label { font-size: 13px; font-weight: 700; margin-bottom: 6px; color: var(--text-primary); }
  .text-template-msg { font-size: 14px; line-height: 1.5; color: var(--text-secondary); margin-bottom: 10px; white-space: pre-wrap; }
  .text-template-actions { display: flex; gap: 8px; }
  .text-copy-btn {
    flex: 1;
    padding: 8px 12px;
    border-radius: 8px;
    border: 1.5px solid #2563EB;
    background: white;
    color: #2563EB;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    text-align: center;
  }
  .text-copy-btn:active { background: #2563EB; color: white; }
  :global([data-theme='dark']) .text-copy-btn { background: #1e1e1e; border-color: #5b9aff; color: #5b9aff; }
  .text-send-btn {
    flex: 1;
    padding: 8px 12px;
    border-radius: 8px;
    border: none;
    background: #2563EB;
    color: white;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    text-align: center;
    text-decoration: none;
  }
  .text-send-btn:active { background: #1d4ed8; }

  .testimonials-section {
    background: #f9f9f9;
    border-radius: 10px;
    padding: 14px;
    margin-top: 10px;
    border: 1px solid #e0e0e0;
  }

  .testimonials-title {
    margin: 0 0 12px;
    font-size: 15px;
    color: #333;
  }

  .testimonial-card {
    background: var(--card-bg, #ffffff);
    border-radius: 12px;
    border: 1px solid #e8e8e8;
    border-left: 4px solid #CC0000;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
    padding: 16px;
    margin-bottom: 10px;
    transition: box-shadow 0.2s;
  }
  .testimonial-card:hover { box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
  .testimonial-card.clickable-testimonial { cursor: pointer; transition: transform 0.15s, box-shadow 0.15s; }
  .testimonial-card.clickable-testimonial:active { transform: scale(0.98); }
  .testimonial-tap-hint { font-size: 12px; color: #CC0000; font-weight: 500; margin-top: 8px; }
  :global([data-theme='dark']) .testimonial-tap-hint { color: #ff6666; }
  :global([data-theme='dark']) .testimonial-card { background: #1e1e1e; border-color: #333; border-left-color: #CC0000; }

  .testimonial-business {
    margin: 0 0 6px;
    font-size: 14px;
    color: #333;
  }

  .testimonial-text {
    margin: 0 0 6px;
    font-size: 13px;
    color: #555;
    font-style: italic;
    line-height: 1.4;
  }

  .testimonial-meta {
    margin: 0;
    font-size: 11px;
    color: #999;
  }
  .testimonial-link {
    display: inline-block;
    margin-top: 6px;
    font-size: 12px;
    color: #CC0000;
    text-decoration: none;
    font-weight: 600;
  }
  .testimonial-link:hover { text-decoration: underline; }
  .local-testimonial {
    border-left-color: #1565C0 !important;
    background: rgba(21, 101, 192, 0.03) !important;
  }
  .local-badge {
    margin: 0 0 4px;
    font-size: 11px;
    font-weight: 700;
    color: #1565C0;
  }
  /* testimonial-card dark mode handled above */

  .testimonial-btn {
    background: #CC0000 !important;
    color: white !important;
    border: none !important;
  }

  .no-testimonials {
    color: #999;
    font-size: 13px;
    text-align: center;
    padding: 12px;
  }

  .cycle-filter {
    display: flex;
    gap: 8px;
    margin-bottom: 16px;
  }

  .cycle-btn {
    flex: 1;
    padding: 10px;
    border: 2px solid #ddd;
    border-radius: 8px;
    background: white;
    font-size: 13px;
    font-weight: 600;
    color: #666;
    cursor: pointer;
    transition: all 0.2s;
  }

  .cycle-btn.active {
    background: #CC0000;
    color: white;
    border-color: #CC0000;
  }

  .cycle-btn:hover:not(.active) {
    border-color: #CC0000;
    color: #CC0000;
  }

  .hot-leads-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 12px;
    margin-top: 16px;
  }

  .hot-lead-card {
    background: var(--bg-primary, white);
    border: 2px solid var(--border-color, #e0e0e0);
    border-radius: 10px;
    padding: 14px;
    transition: all 0.2s;
    color: var(--text-primary, #222);
  }

  /* ── Call-In Leads styling ── */
  .tab-btn.tab-callin.active {
    background: #0a7d2c;
    border-color: #0a7d2c;
  }
  .callin-subtitle {
    margin: 2px 0 12px;
    font-size: 13px;
    color: var(--text-secondary, #666);
  }
  .callin-filter-bar {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .callin-sort-row {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
  }
  .callin-sort-label {
    display: flex;
    flex-direction: column;
    gap: 3px;
    flex: 1 1 140px;
    font-size: 11px;
    font-weight: 600;
    color: var(--text-secondary, #666);
    text-transform: uppercase;
    letter-spacing: 0.4px;
  }
  .callin-sort-select {
    padding: 8px 10px;
    border: 2px solid var(--border-color, #e0e0e0);
    border-radius: 8px;
    background: var(--bg-primary, white);
    color: var(--text-primary, #222);
    font-size: 14px;
    font-weight: 500;
  }
  .callin-sort-select:focus {
    outline: none;
    border-color: #0a7d2c;
  }
  .callin-card {
    border-left: 5px solid #0a7d2c;
  }
  .callin-card:hover {
    border-color: #0a7d2c;
    box-shadow: 0 2px 8px rgba(10, 125, 44, 0.15);
  }
  .callin-badge-row {
    display: flex;
    align-items: center;
    gap: 6px;
    margin-bottom: 8px;
    flex-wrap: wrap;
  }
  .callin-badge {
    display: inline-block;
    background: #0a7d2c;
    color: #fff;
    font-size: 10px;
    font-weight: 800;
    letter-spacing: 0.3px;
    padding: 2px 7px;
    border-radius: 4px;
  }
  .lead-category.callin-cat {
    margin-bottom: 0;
  }
  .callin-assigned-badge {
    font-size: 10px;
    font-weight: 800;
    color: #fff;
    background: #1565c0;
    padding: 2px 7px;
    border-radius: 4px;
  }
  .callin-unassigned-badge {
    font-size: 10px;
    font-weight: 700;
    color: #8a6d00;
    background: rgba(255, 193, 7, 0.18);
    padding: 2px 7px;
    border-radius: 4px;
  }
  .callin-assign-row {
    display: flex;
    align-items: center;
    gap: 6px;
    margin: 6px 0 4px;
  }
  .callin-assign-label {
    font-size: 11px;
    font-weight: 700;
    color: var(--text-secondary, #555);
  }
  .callin-assign-select {
    flex: 1;
    font-size: 12px;
    padding: 4px 6px;
    border: 1px solid var(--border-color, #ccc);
    border-radius: 6px;
    background: var(--bg-primary, #fff);
    color: var(--text-primary, #111);
  }
  .status-badge.status-booked {
    background: #1565c0;
    color: #fff;
  }
  .status-badge.status-closed {
    background: #0a7d2c;
    color: #fff;
  }
  .notes-private {
    padding: 10px;
    background: var(--bg-secondary, #f5f5f5);
    border-radius: 8px;
  }
  .note-private-msg {
    font-size: 12px;
    color: var(--text-secondary, #666);
    margin: 6px 0 0;
    font-style: italic;
  }
  .callin-date {
    font-size: 11px;
    font-weight: 700;
    color: #0a7d2c;
    background: rgba(10, 125, 44, 0.1);
    padding: 2px 7px;
    border-radius: 4px;
  }
  .lead-cat-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
    margin-bottom: 8px;
  }
  .lead-date {
    font-size: 11px;
    font-weight: 600;
    color: var(--text-secondary, #888);
    white-space: nowrap;
  }
  .clickable-card { cursor: pointer; }
  .open-full-btn {
    margin-top: 10px;
    width: 100%;
    padding: 8px 10px;
    border: none;
    border-radius: 8px;
    background: #CC0000;
    color: #fff;
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
    transition: background 0.15s;
  }
  .open-full-btn:hover { background: #a30000; }
  .open-full-btn.callin-open { background: #0a7d2c; }
  .open-full-btn.callin-open:hover { background: #086523; }
  .callin-contact-name {
    font-size: 13px;
    font-weight: 600;
    margin-bottom: 6px;
    color: var(--text-primary, #222);
  }
  .callin-comments {
    font-style: italic;
  }
  .callin-store {
    margin-top: 8px;
    font-size: 12px;
    color: var(--text-primary, #222);
    background: rgba(10, 125, 44, 0.08);
    padding: 6px 8px;
    border-radius: 6px;
  }
  .callin-meta {
    margin-top: 6px;
    font-size: 11px;
    color: var(--text-secondary, #777);
  }
  .callin-meta a { color: #0a7d2c; }

  .hot-lead-card:hover {
    border-color: #CC0000;
    box-shadow: 0 2px 8px rgba(204, 0, 0, 0.1);
  }

  .lead-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 6px;
  }

  .lead-header h4 {
    margin: 0;
    font-size: 14px;
    font-weight: 700;
    flex: 1;
    color: var(--text-primary, #222);
  }

  .rating {
    font-size: 12px;
    font-weight: 600;
  }

  .lead-category {
    display: inline-block;
    background: var(--bg-secondary, #f0f0f0);
    padding: 2px 6px;
    border-radius: 3px;
    font-size: 11px;
    color: var(--text-secondary, #666);
    margin-bottom: 8px;
  }

  .lead-hook {
    font-size: 12px;
    font-style: italic;
    color: var(--text-primary, #333);
    background: var(--bg-secondary, #fff5f5);
    padding: 8px;
    border-radius: 4px;
    margin-bottom: 8px;
    line-height: 1.4;
  }

  .lead-contact {
    display: flex;
    flex-direction: column;
    gap: 4px;
    margin-bottom: 8px;
    font-size: 12px;
  }

  .phone, .email {
    color: #CC0000;
    text-decoration: none;
    font-weight: 500;
  }

  .phone:hover, .email:hover {
    text-decoration: underline;
  }

  .lead-store {
    font-size: 11px;
    color: var(--text-muted, #999);
  }

  .empty-state {
    text-align: center;
    padding: 40px 20px;
    color: #999;
  }

  .back-btn {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: var(--bg-secondary, #f2f3f5);
    border: 1px solid var(--border-color, #e0e0e0);
    color: #CC0000;
    font-weight: 800;
    cursor: pointer;
    padding: 11px 18px;
    margin-bottom: 16px;
    font-size: 15px;
    border-radius: 10px;
    -webkit-tap-highlight-color: transparent;
    transition: background 0.15s, transform 0.08s;
  }
  .back-btn:hover { background: var(--hover-bg, #e9eaec); }
  .back-btn:active { transform: translateY(1px); }
  :global([data-theme='dark']) .back-btn { background: #2a2a2a; border-color: #3a3a3a; color: #ff6b6b; }
  .prospects-container {
    max-width: 1000px;
    margin: 0 auto;
    padding: 0;
    padding-bottom: 140px;
    color: var(--text-primary);
  }

  h2, h3 { margin: 0 0 0.75rem 0; color: var(--text-primary); font-weight: 700; }
  h2 { font-size: 22px; }
  h3 { font-size: 17px; }

  .attribution-summary { display: flex; gap: 10px; margin-bottom: 14px; }
  .attr-stat { flex: 1; text-align: center; padding: 10px 6px; background: var(--card-bg, white); border-radius: 10px; border: 1px solid var(--border-color, #e0e0e0); }
  .attr-stat.highlight { border-color: #2E7D32; background: #E8F5E9; }
  .attr-value { font-size: 20px; font-weight: 800; display: block; color: var(--text-primary); }
  .attr-label { font-size: 10px; color: var(--text-secondary, #888); text-transform: uppercase; font-weight: 600; }
  .attribution-banner { padding: 8px 12px; background: #E8F5E9; border: 1px solid #2E7D32; border-radius: 8px; margin-bottom: 8px; font-size: 12px; font-weight: 700; color: #2E7D32; }
  .call-tracked { display: block; font-size: 11px; font-weight: 600; color: #1565C0; margin-top: 2px; }
  .call-count { color: #1565C0; font-weight: 700; font-size: 11px; }
  .saved-card.converted { border-left: 4px solid #2E7D32; }
  .saved-card { cursor: default; }
  .saved-header { display: flex; justify-content: space-between; align-items: flex-start; cursor: pointer; }
  .saved-header h4 { margin: 0 0 2px; font-size: 15px; }
  .saved-addr { font-size: 12px; color: var(--text-secondary, #888); margin: 0; }
  .saved-meta { font-size: 12px; color: var(--text-secondary, #888); margin: 2px 0 0; }
  .saved-store-tag { font-size: 11px; color: #CC0000; font-weight: 600; margin: 3px 0 0; }
  .saved-right { display: flex; flex-direction: column; align-items: flex-end; gap: 4px; flex-shrink: 0; }
  .expand-arrow { font-size: 12px; color: var(--text-secondary, #888); }
  /* One-tap-to-open saved lead row */
  .saved-header-link { transition: background 0.15s ease; border-radius: 10px; margin: -4px; padding: 4px; }
  .saved-header-link:hover { background: rgba(204, 0, 0, 0.05); }
  .saved-header-link:active { background: rgba(204, 0, 0, 0.1); }
  .open-arrow { font-size: 20px; font-weight: 700; color: #CC0000; line-height: 1; }
  .saved-del-btn { background: transparent; border: none; cursor: pointer; font-size: 15px; padding: 2px 4px; opacity: 0.55; border-radius: 6px; }
  .saved-del-btn:hover { opacity: 1; background: rgba(0,0,0,0.06); }
  :global([data-theme='dark']) .saved-header-link:hover { background: rgba(255, 80, 80, 0.12); }
  .status-badge { font-size: 11px; padding: 3px 8px; border-radius: 12px; font-weight: 700; text-transform: capitalize; }
  .status-new { background: #E3F2FD; color: #1565C0; }
  .status-contacted { background: #FFF3E0; color: #E65100; }
  .status-proposal { background: #F3E5F5; color: #6A1B9A; }
  .status-closed { background: #E8F5E9; color: #2E7D32; }
  .saved-actions { margin-top: 12px; padding-top: 12px; border-top: 1px solid var(--border-color, #eee); }
  .saved-contact-info { margin: 10px 0; font-size: 13px; }
  .saved-contact-info p { margin: 4px 0; }
  .saved-contact-info a { color: #1565C0; text-decoration: none; }
  .saved-addr-copy { cursor: pointer; color: #1565C0; font-weight: 600; }
  .saved-email-templates { margin: 12px 0; padding-top: 10px; border-top: 1px solid var(--border-color, #eee); }
  .saved-schedule { margin: 10px 0; padding-top: 10px; border-top: 1px solid var(--border-color, #eee); }
  .saved-status-row { display: flex; gap: 8px; margin-top: 12px; padding-top: 10px; border-top: 1px solid var(--border-color, #eee); }
  .nearby-btn { display: block; padding: 10px; margin: 10px 0; background: var(--card-bg, white); border: 2px solid #CC0000; border-radius: 8px; text-align: center; text-decoration: none; color: #CC0000; font-size: 13px; font-weight: 700; }
  .filter-chips { display: flex; flex-wrap: wrap; gap: 6px; }
  .chip { padding: 6px 12px; border-radius: 20px; border: 1px solid var(--border-color, #ddd); background: var(--card-bg, white); font-size: 12px; font-weight: 600; cursor: pointer; color: var(--text-primary); }
  .chip.active { background: #CC0000; color: white; border-color: #CC0000; }
  .store-phone-display { margin: 4px 0 8px; font-size: 14px; }
  .store-phone-display a { color: #1565C0; text-decoration: none; font-weight: 600; }
  .subtitle { margin-bottom: 20px; color: var(--text-secondary); font-size: 14px; }

  .error-box {
    background: #fee;
    color: #c33;
    padding: 1rem;
    border-radius: 8px;
    margin-bottom: 1rem;
    border-left: 4px solid #cc0000;
  }

  .loading { text-align: center; padding: 2rem; color: var(--text-tertiary); }
  /* (unified .back-btn styling defined above) */

  .search-box { margin-bottom: 16px; }
  .search-box input {
    width: 100%;
    padding: 14px 16px;
    border: 2px solid var(--border-color);
    border-radius: 10px;
    font-size: 16px;
    font-family: inherit;
    background: var(--input-bg, white);
    color: var(--text-primary);
    box-sizing: border-box;
    transition: border-color 0.2s;
  }
  .search-box input:focus { outline: none; border-color: #CC0000; box-shadow: 0 0 0 3px rgba(204, 0, 0, 0.1); }
  .store-addr-detail { margin: 2px 0; font-size: 11px; color: var(--text-tertiary); }
  .empty-msg { text-align: center; color: var(--text-tertiary); font-size: 14px; padding: 30px 20px; }

  .button-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1.5rem;
    width: 100%;
  }

  @media (min-width: 768px) {
    .button-grid {
      grid-template-columns: repeat(3, 1fr);
      gap: 2rem;
    }
  }

  @media (min-width: 1200px) {
    .button-grid {
      grid-template-columns: repeat(4, 1fr);
      gap: 2rem;
    }
  }

  .main-btn {
    background: var(--card-bg);
    border: 2px solid var(--border-color);
    border-radius: 16px;
    padding: 2rem 1.5rem;
    cursor: pointer;
    transition: all 0.2s;
    text-align: center;
    color: var(--text-primary);
    min-height: 180px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    width: 100%;
  }

  .main-btn:hover {
    border-color: #cc0000;
    box-shadow: 0 4px 12px rgba(204, 0, 0, 0.1);
    transform: translateY(-2px);
  }

  .btn-icon { font-size: 32px; margin-bottom: 0.5rem; }
  .btn-text { font-size: 15px; font-weight: 600; color: var(--text-primary); margin-bottom: 0.25rem; line-height: 1.3; }
  .btn-desc { font-size: 13px; color: var(--text-tertiary); line-height: 1.3; }

  .store-list {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .store-item {
    background: var(--card-bg);
    border: 2px solid var(--border-color);
    border-radius: 10px;
    padding: 1rem;
    text-align: left;
    cursor: pointer;
    transition: all 0.2s;
    display: flex;
    justify-content: space-between;
    align-items: center;
    color: var(--text-primary);
  }

  .store-item:hover {
    border-color: #cc0000;
    box-shadow: 0 4px 12px rgba(204, 0, 0, 0.1);
  }

  .store-info h4 { margin: 0 0 6px 0; color: var(--text-primary); font-weight: 600; font-size: 16px; }
  .address { margin: 4px 0; font-size: 13px; color: var(--text-secondary); }
  .street-address { margin: 2px 0 6px; font-size: 12px; color: #CC0000; font-weight: 600; }
  .case-count { margin: 4px 0 0; font-size: 12px; color: #0066cc; font-weight: 500; }
  .distance { margin: 6px 0 0 0; font-size: 12px; color: #CC0000; font-weight: 600; }
  .store-right { display: flex; flex-direction: column; align-items: flex-end; gap: 6px; }
  .store-num { background: rgba(204, 0, 0, 0.1); padding: 6px 10px; border-radius: 6px; font-weight: 700; font-size: 12px; color: #CC0000; }
  .store-cycle { font-size: 11px; font-weight: 600; color: #666; }
  .store-cases { font-size: 11px; font-weight: 600; color: #2e7d32; }

  .new-biz-banner {
    width: 100%; padding: 14px 16px; border-radius: 12px; font-size: 16px; font-weight: 700;
    background: linear-gradient(135deg, #1a73e8, #0d47a1); color: white;
    border: none; cursor: pointer; text-align: center; margin-bottom: 12px;
    display: flex; flex-direction: column; align-items: center; gap: 2px;
    transition: transform 0.1s;
  }
  .new-biz-banner:active { transform: scale(0.97); }
  .new-biz-hint { font-size: 11px; font-weight: 400; opacity: 0.8; }

  .ad-intel-banner {
    width: 100%; padding: 14px 16px; border-radius: 12px; font-size: 16px; font-weight: 700;
    background: linear-gradient(135deg, #7b2ff7, #2d6cdf); color: white;
    border: none; cursor: pointer; text-align: center; margin-bottom: 12px;
    display: flex; flex-direction: column; align-items: center; gap: 2px;
    transition: transform 0.1s;
  }
  .ad-intel-banner:active { transform: scale(0.97); }
  .ad-intel-hint { font-size: 11px; font-weight: 400; opacity: 0.85; line-height: 1.3; }

  .hotlist-banner {
    width: 100%; padding: 14px 16px; border-radius: 12px; font-size: 16px; font-weight: 800;
    background: linear-gradient(135deg, #ff6a00, #cc0000); color: white;
    border: none; cursor: pointer; text-align: center; margin-bottom: 12px;
    display: flex; flex-direction: column; align-items: center; gap: 3px;
    transition: transform 0.1s; box-shadow: 0 3px 12px rgba(204,0,0,0.28);
  }
  .hotlist-banner:active { transform: scale(0.97); }
  .hotlist-banner:disabled { opacity: 0.7; cursor: default; }
  .hotlist-hint { font-size: 11px; font-weight: 400; opacity: 0.9; line-height: 1.3; }

  .hotlist-signals { display: flex; flex-wrap: wrap; gap: 6px; margin: 4px 0 2px; }
  .hl-chip {
    font-size: 13.5px; font-weight: 700; padding: 8px 13px; border-radius: 999px;
    text-decoration: none; line-height: 1.4;
    background: var(--bg-secondary, #f1f1f1); color: var(--text-secondary, #555);
    border: 1px solid var(--border-color, #e3e3e3);
  }
  .hl-chip.hl-spend { background: rgba(204,0,0,0.10); color: #cc0000; border-color: rgba(204,0,0,0.25); }
  .hl-chip.hl-prox { background: rgba(10,125,44,0.10); color: #0a7d2c; border-color: rgba(10,125,44,0.25); }
  .hl-chip.hl-web { background: rgba(26,115,232,0.10); color: #1a73e8; border-color: rgba(26,115,232,0.25); }
  .hl-tappable { cursor: pointer; }
  .hl-caret { font-size: 8px; opacity: 0.7; margin-left: 1px; }
  .ad-signals { margin: 6px 0 4px; padding: 10px 12px; border-radius: 10px; background: var(--bg-secondary, #f7f7f7); border: 1px solid var(--border-color, #e3e3e3); }
  .ad-signals-head { margin: 0 0 6px; font-size: 12.5px; font-weight: 700; color: var(--text-primary, #222); }
  .ad-signals-list { margin: 0; padding: 0; list-style: none; display: flex; flex-direction: column; gap: 4px; }
  .ad-signals-list li { font-size: 12.5px; color: var(--text-secondary, #555); line-height: 1.35; }
  .as-ico { display: inline-block; width: 16px; }
  .ad-signals-link { display: inline-block; margin-top: 7px; font-size: 12px; font-weight: 700; color: #1a73e8; text-decoration: none; }
  .ad-signals-note { margin: 8px 0 0; font-size: 10.5px; color: var(--text-secondary, #888); line-height: 1.35; font-style: italic; }

  .saved-leads-banner {
    width: 100%; padding: 14px 16px; border-radius: 12px; font-size: 16px; font-weight: 700;
    background: linear-gradient(135deg, #0a7d2c, #05561d); color: white;
    border: none; cursor: pointer; text-align: center; margin-bottom: 12px;
    display: flex; flex-direction: column; align-items: center; gap: 2px;
    transition: transform 0.1s;
  }
  .saved-leads-banner:active { transform: scale(0.97); }
  .saved-leads-hint { font-size: 11px; font-weight: 400; opacity: 0.85; }

  .saved-store-scope {
    display: flex; align-items: center; justify-content: space-between; gap: 8px;
    background: rgba(10,125,44,0.1); border: 1px solid #0a7d2c;
    border-radius: 8px; padding: 8px 12px; margin-bottom: 12px;
    font-size: 13px; color: var(--text-primary, #222); flex-wrap: wrap;
  }
  .saved-scope-clear {
    background: #0a7d2c; color: white; border: none; border-radius: 6px;
    padding: 5px 10px; font-size: 12px; font-weight: 600; cursor: pointer;
  }
  .saved-scope-clear:active { transform: scale(0.96); }

  .category-grid, .subcat-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1rem;
    margin-bottom: 1rem;
  }

  .category-btn, .subcat-btn {
    background: var(--card-bg);
    border: 2px solid var(--border-color);
    border-radius: 8px;
    padding: 1rem;
    cursor: pointer;
    text-align: center;
    font-weight: 600;
    transition: all 0.2s;
    color: var(--text-primary);
  }

  .category-btn:hover, .subcat-btn:hover {
    border-color: #cc0000;
    background: rgba(204, 0, 0, 0.05);
  }

  .subcat-ico { font-size: 1.15em; margin-right: 2px; line-height: 1; }

  .prospect-toolbar { display: flex; flex-wrap: wrap; gap: 8px; margin: 12px 0; justify-content: space-between; align-items: center; }
  .sort-bar { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
  .sort-label { font-size: 12px; font-weight: 700; color: var(--text-secondary); text-transform: uppercase; flex-shrink: 0; }
  .sort-btn { padding: 6px 12px; border: 1px solid var(--border-color); border-radius: 16px; background: var(--card-bg); font-size: 12px; font-weight: 600; cursor: pointer; color: var(--text-secondary); transition: all 0.2s; white-space: nowrap; }
  .sort-btn.active { background: #CC0000; color: white; border-color: #CC0000; }
  .sort-btn:hover:not(.active) { border-color: #CC0000; color: #CC0000; }
  .view-toggle { display: flex; gap: 6px; flex-shrink: 0; }
  .prospect-list { display: flex; flex-direction: column; gap: 1rem; }

  .prospect-card {
    background: var(--card-bg, #ffffff);
    border-radius: 16px;
    padding: 18px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08);
    border: 2px solid #CC0000;
    color: var(--text-primary);
    transition: box-shadow 0.2s, border-color 0.2s;
    position: relative;
    overflow: hidden;
    user-select: none;
    -webkit-user-select: none;
    box-sizing: border-box;
    max-width: 100%;
  }
  .prospect-card:hover {
    box-shadow: 0 4px 14px rgba(204, 0, 0, 0.18);
    border-color: #A30000;
  }
  :global([data-theme='dark']) .prospect-card {
    background: #1e1e1e;
    border-color: #e23b3b;
  }
  :global([data-theme='dark']) .prospect-card:hover {
    border-color: #ff5a5a;
  }

  .prospect-header { display: flex; align-items: center; gap: 8px; margin-bottom: 8px; }
  .score-emoji { font-size: 20px; flex: none; }
  .prospect-card h4 { margin: 0; color: var(--text-primary); font-weight: 700; font-size: 16px; flex: 1; min-width: 0; line-height: 1.25; }
  .score-badge {
    flex: none;
    font-size: 13px;
    font-weight: 800;
    padding: 4px 10px;
    border-radius: 999px;
    letter-spacing: 0.2px;
    color: #fff;
    white-space: nowrap;
  }
  .score-badge.score-hot { background: linear-gradient(135deg, #ff6d00, #e53935); }
  .score-badge.score-warm { background: linear-gradient(135deg, #fbc02d, #f57f17); }
  .score-badge.score-cool { background: #90a4ae; }
  .prospect-address { margin: 6px 0 2px; font-size: 15px; font-weight: 600; color: var(--text-primary); line-height: 1.4; }
  .prospect-meta { display: flex; flex-wrap: wrap; gap: 6px; margin: 8px 0; }
  /* One horizontal line of info pills directly under the address. */
  .prospect-meta-line { margin: 6px 0 8px; align-items: center; }
  .meta-pill.meta-spend { color: #cc0000; background: rgba(204,0,0,0.08); border-color: rgba(204,0,0,0.22); cursor: pointer; font-family: inherit; }
  .meta-pill.meta-web { color: #1a73e8; background: rgba(26,115,232,0.08); border-color: rgba(26,115,232,0.22); text-decoration: none; }
  .meta-pill.meta-web:hover { text-decoration: underline; }
  .meta-pill .hl-caret { font-size: 10px; opacity: 0.7; }
  :global([data-theme='dark']) .meta-pill.meta-spend { background: rgba(204,0,0,0.16); border-color: rgba(204,0,0,0.35); color: #ff7a7a; }
  :global([data-theme='dark']) .meta-pill.meta-web { background: rgba(26,115,232,0.16); border-color: rgba(26,115,232,0.35); color: #7bb0ff; }
  .meta-pill {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    font-size: 13.5px;
    font-weight: 700;
    padding: 8px 13px;
    border-radius: 999px;
    background: var(--bg-secondary, #f2f3f5);
    color: var(--text-secondary, #555);
    border: 1px solid var(--border-color, #e6e6e6);
  }
  .meta-pill small { font-weight: 500; opacity: 0.75; }
  .meta-rating { color: #b26a00; background: #fff8e1; border-color: #ffe0a3; }
  /* Tappable rating -> opens Google reviews */
  .meta-rating-link {
    cursor: pointer;
    font-family: inherit;
    -webkit-tap-highlight-color: transparent;
    transition: filter 0.15s ease, transform 0.08s ease;
  }
  .meta-rating-link:hover { filter: brightness(0.97); text-decoration: none; }
  .meta-rating-link:active { transform: scale(0.96); }
  .meta-rating-ext { font-size: 10px; opacity: 0.7; margin-left: 1px; }
  :global([data-theme='dark']) .meta-pill { background: #2a2a2a; border-color: #3a3a3a; color: #bbb; }
  :global([data-theme='dark']) .meta-rating { background: #3a2f12; border-color: #5a4a1c; color: #ffcf6b; }

  /* ── Sales Tools segmented control ──────────────────── */
  .sales-tools-seg { margin-top: 2px; }
  .seg-label {
    display: block;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 0.6px;
    text-transform: uppercase;
    color: var(--text-tertiary, #999);
    margin: 0 0 5px 2px;
  }
  .seg-group {
    display: flex;
    gap: 0;
    background: var(--bg-secondary, #f0f1f3);
    border: 1px solid var(--border-color, #e2e2e2);
    border-radius: 10px;
    padding: 3px;
    width: 100%;
    box-sizing: border-box;
  }
  .seg-btn {
    flex: 1;
    min-width: 0;
    padding: 9px 4px;
    background: transparent;
    border: none;
    border-radius: 7px;
    cursor: pointer;
    font-size: 0.82rem;
    font-weight: 700;
    color: var(--text-secondary, #666);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    transition: all 0.15s;
  }
  .seg-btn:hover { color: var(--text-primary, #222); }
  .seg-btn.seg-active {
    background: var(--card-bg, #fff);
    color: #CC0000;
    box-shadow: 0 1px 3px rgba(0,0,0,0.12);
  }
  :global([data-theme='dark']) .seg-group { background: #262626; border-color: #3a3a3a; }
  :global([data-theme='dark']) .seg-btn.seg-active { background: #1e1e1e; color: #ff6b6b; }
  .prospect-phone { margin: 8px 0 4px; font-size: 17px; font-weight: 700; color: var(--text-primary); }
  .prospect-email { margin: 2px 0 10px; font-size: 14px; font-weight: 500; color: var(--text-secondary, #555); }
  .prospect-hours { margin: 4px 0 10px; font-size: 14.5px; font-weight: 600; color: var(--text-secondary); cursor: pointer; display: flex; align-items: center; flex-wrap: wrap; gap: 8px; }
  .prospect-hours .hours-text { font-weight: 600; }
  .open-now { display: inline-flex; align-items: center; gap: 3px; font-size: 13px; font-weight: 800; padding: 3px 10px; border-radius: 999px; letter-spacing: 0.2px; }
  .open-now-yes { color: #0a7d2c; background: rgba(10,125,44,0.12); border: 1px solid rgba(10,125,44,0.3); }
  .open-now-no { color: #cc0000; background: rgba(204,0,0,0.10); border: 1px solid rgba(204,0,0,0.28); }
  :global([data-theme='dark']) .open-now-yes { color: #5fd38a; background: rgba(10,125,44,0.22); }
  :global([data-theme='dark']) .open-now-no { color: #ff7a7a; background: rgba(204,0,0,0.20); }
  .hours-detail { background: var(--bg-secondary, #f5f5f5); border-radius: 8px; padding: 8px 12px; margin: 4px 0 8px; }
  .hours-line { margin: 2px 0; font-size: 11px; color: var(--text-secondary); }
  .hours-line.today-line { font-weight: 700; color: #CC0000; }
  :global([data-theme='dark']) .hours-detail { background: #2a2a2a; }

  .prospect-actions {
    display: flex;
    flex-direction: column;
    gap: 8px;
    padding-top: 10px;
    border-top: 1px solid var(--border-color);
    overflow: hidden;
    width: 100%;
    box-sizing: border-box;
  }

  .action-btn {
    flex: 1;
    min-width: 0;
    padding: 8px 4px;
    background: var(--hover-bg);
    border: 1px solid var(--border-color);
    border-radius: 8px;
    cursor: pointer;
    font-size: 0.82rem;
    text-decoration: none;
    text-align: center;
    font-weight: 600;
    transition: all 0.2s;
    color: var(--text-primary);
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
    box-sizing: border-box;
  }

  .action-btn:hover { background: #cc0000; color: white; }

  .action-row {
    display: flex;
    gap: 8px;
    width: 100%;
  }

  .action-row .action-btn { flex: 1; min-width: 0; }

  .full-width { width: 100%; flex: none !important; }

  .call-btn { background: #2e7d32 !important; color: white !important; border-color: #2e7d32 !important; }
  .call-btn:hover { background: #1b5e20 !important; }

  /* Color-coded buttons */
  .btn-green { background: #2e7d32 !important; color: white !important; border-color: #2e7d32 !important; }
  .btn-green:hover { background: #1b5e20 !important; }

  .btn-blue { background: #1565C0 !important; color: white !important; border-color: #1565C0 !important; }
  .btn-blue:hover { background: #0D47A1 !important; }

  .btn-purple { background: #6A1B9A !important; color: white !important; border-color: #6A1B9A !important; }
  .btn-purple:hover { background: #4A148C !important; }

  .btn-orange { background: #E65100 !important; color: white !important; border-color: #E65100 !important; }
  .btn-orange:hover { background: #BF360C !important; }

  /* Primary contact row = the focal point. Big, tall, bold buttons with a
     large clean line-icon on top and the label pinned to the BOTTOM so all
     four labels sit on the same baseline regardless of icon height. */
  .contact-row-primary { gap: 10px; margin-bottom: 10px; align-items: stretch; }
  .contact-row-primary .big-contact-btn {
    display: flex !important;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    min-height: 86px;
    padding: 14px 6px 12px !important;
    font-size: 1.02rem !important;
    font-weight: 800 !important;
    border-radius: 14px !important;
    box-shadow: 0 2px 6px rgba(0,0,0,0.12);
    white-space: normal;
    overflow: visible;
    text-overflow: clip;
  }
  .contact-row-primary .big-contact-btn .bcb-icon {
    flex: 1 1 auto;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .contact-row-primary .big-contact-btn .bcb-label {
    flex: 0 0 auto;
    line-height: 1.1;
    text-align: center;
    white-space: nowrap;
    max-width: 100%;
  }
  .contact-row-primary .big-contact-btn:active { transform: translateY(1px); }

  /* Address line = tap to navigate */
  .prospect-address-link { color: var(--text-secondary, #555); text-decoration: none; cursor: pointer; }
  .prospect-address-link:hover { text-decoration: underline; }
  .addr-copy-btn {
    background: none; border: none; cursor: pointer; font-size: 12px;
    padding: 0 4px; opacity: 0.6; vertical-align: middle;
  }
  .addr-copy-btn:hover { opacity: 1; }

  /* On-call banner */
  .oncall-banner {
    background: rgba(46,125,50,0.10); border: 1px solid rgba(46,125,50,0.30);
    color: #1b5e20; border-radius: 9px; padding: 8px 11px; font-size: 12.5px;
    font-weight: 700; margin-bottom: 10px;
  }
  :global([data-theme='dark']) .oncall-banner { background: rgba(46,125,50,0.16); color: #86d390; border-color: rgba(46,125,50,0.4); }

  /* Cached-results note + refresh */
  .cache-note {
    display: flex; align-items: center; flex-wrap: wrap; gap: 8px;
    font-size: 12.5px; color: var(--text-secondary, #777);
    background: var(--bg-secondary, #f4f5f7); border: 1px solid var(--border-color, #e6e6e6);
    border-radius: 9px; padding: 8px 11px; margin: 0 0 12px;
  }
  .cache-refresh-btn {
    margin-left: auto; padding: 6px 11px; border-radius: 8px;
    border: 1px solid rgba(26,115,232,0.35); background: rgba(26,115,232,0.08);
    color: #1a73e8; font-size: 12px; font-weight: 700; cursor: pointer;
  }
  .cache-refresh-btn:hover { background: rgba(26,115,232,0.16); }

  /* Contact row hierarchy: Call = one bold primary (green);
     Text / Email / Walk-In demoted to calm tinted-outline so the row
     isn't a rainbow of competing CTAs. Scoped to the first contact row. */
  /* Call / Text / Email / Walk-In all share the same SOLID saturation + white
     text (per Tyler) so the row reads as one consistent set of CTAs. */
  .prospect-actions .action-row .btn-green {
    background: #2e7d32 !important; color: #fff !important; border: 1px solid #2e7d32 !important;
    flex: 1 !important; font-weight: 800 !important;
  }
  .prospect-actions .action-row .btn-blue {
    background: #1565C0 !important; color: #fff !important; border: 1px solid #1565C0 !important; font-weight: 800 !important;
  }
  .prospect-actions .action-row .btn-blue:hover { background: #0D47A1 !important; color: #fff !important; }
  .prospect-actions .action-row .btn-purple {
    background: #6A1B9A !important; color: #fff !important; border: 1px solid #6A1B9A !important; font-weight: 800 !important;
  }
  .prospect-actions .action-row .btn-purple:hover { background: #4A148C !important; color: #fff !important; }
  .prospect-actions .action-row .btn-orange {
    background: #E65100 !important; color: #fff !important; border: 1px solid #E65100 !important; font-weight: 800 !important;
  }
  .prospect-actions .action-row .btn-orange:hover { background: #BF360C !important; color: #fff !important; }
  /* Dark mode: keep the same saturated fills + white text (no pale tints). */
  :global([data-theme='dark']) .prospect-actions .action-row .btn-green { background: #2e7d32 !important; color: #fff !important; border-color: #2e7d32 !important; }
  :global([data-theme='dark']) .prospect-actions .action-row .btn-blue { background: #1565C0 !important; color: #fff !important; border-color: #1565C0 !important; }
  :global([data-theme='dark']) .prospect-actions .action-row .btn-purple { background: #6A1B9A !important; color: #fff !important; border-color: #6A1B9A !important; }
  :global([data-theme='dark']) .prospect-actions .action-row .btn-orange { background: #E65100 !important; color: #fff !important; border-color: #E65100 !important; }

  .lead-claim-badge {
    display: flex; align-items: center; gap: 6px;
    background: #FFF3E0; border: 1px solid #FFB74D; border-radius: 8px;
    padding: 4px 10px; font-size: 12px; color: #E65100; font-weight: 600;
    margin-bottom: 6px;
  }
  :global([data-theme='dark']) .lead-claim-badge { background: #3e2723; border-color: #8d6e63; color: #ffcc80; }
  .release-lead-btn {
    background: none; border: none; color: #E65100; font-size: 14px; cursor: pointer; margin-left: auto; padding: 0 4px;
  }

  .lead-field-label { display: block; font-size: 11px; font-weight: 700; color: #666; margin: 6px 0 2px; text-transform: uppercase; letter-spacing: 0.5px; }
  :global([data-theme='dark']) .lead-field-label { color: #aaa; }
  .lead-field-input {
    width: 100%; padding: 8px 10px; border: 1px solid #ddd; border-radius: 6px; font-size: 14px;
    background: white; color: #333; box-sizing: border-box;
  }
  :global([data-theme='dark']) .lead-field-input { background: #1a1a1a; color: #eee; border-color: #444; }

  .btn-gray { background: #f5f5f5 !important; color: #333 !important; border-color: #ddd !important; }
  :global([data-theme='dark']) .btn-gray { background: #2a2a2a !important; color: #ddd !important; border-color: #444 !important; }
  .btn-gray:hover { background: #e0e0e0 !important; }

  .btn-outline { background: transparent !important; color: #CC0000 !important; border: 2px solid #CC0000 !important; }
  .btn-contract { background: #0a7a0a !important; color: white !important; border-color: #0a7a0a !important; }
  .btn-outline:hover { background: #CC0000 !important; color: white !important; }

  .btn-book-appt {
    display: block !important;
    width: 100% !important;
    flex: none !important;
    padding: 14px 16px !important;
    background: #CC0000 !important;
    color: white !important;
    border-color: #CC0000 !important;
    font-size: 1rem !important;
    font-weight: 700 !important;
    border-radius: 12px !important;
    text-align: center;
    text-decoration: none;
    letter-spacing: 0.3px;
    box-shadow: 0 2px 8px rgba(204, 0, 0, 0.3);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    box-sizing: border-box;
  }
  .btn-book-appt:hover { background: #aa0000 !important; box-shadow: 0 4px 12px rgba(204, 0, 0, 0.4); }
  /* Add Products button matches the Book Appointment size/prominence. */
  .btn-add-product {
    display: block !important;
    width: 100% !important;
    flex: none !important;
    padding: 14px 16px !important;
    margin-bottom: 8px !important;
    background: #0a7a0a !important;
    color: white !important;
    border-color: #0a7a0a !important;
    font-size: 1rem !important;
    font-weight: 700 !important;
    border-radius: 12px !important;
    text-align: center;
    text-decoration: none;
    letter-spacing: 0.3px;
    box-shadow: 0 2px 8px rgba(10, 122, 10, 0.3);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    box-sizing: border-box;
  }
  .btn-add-product:hover { background: #086808 !important; box-shadow: 0 4px 12px rgba(10, 122, 10, 0.4); }
  .btn-navigate {
    display: block !important;
    width: 100% !important;
    flex: none !important;
    padding: 14px 16px !important;
    background: #34a853 !important;
    color: white !important;
    border-color: #34a853 !important;
    font-size: 1rem !important;
    font-weight: 700 !important;
    border-radius: 12px !important;
    text-align: center;
    text-decoration: none;
    letter-spacing: 0.3px;
    box-shadow: 0 2px 8px rgba(52, 168, 83, 0.3);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    box-sizing: border-box;
  }
  .btn-navigate:hover { background: #2d8a46 !important; }
  .btn-showmap {
    display: block !important;
    width: 100% !important;
    flex: none !important;
    padding: 14px 16px !important;
    background: #1a73e8 !important;
    color: white !important;
    border-color: #1a73e8 !important;
    font-size: 1rem !important;
    font-weight: 700 !important;
    border-radius: 12px !important;
    text-align: center;
    box-shadow: 0 2px 8px rgba(26, 115, 232, 0.3);
    box-sizing: border-box;
  }
  .btn-showmap:hover { background: #0d47a1 !important; }
  .prospect-minimap {
    height: 250px;
    border-radius: 12px;
    overflow: hidden;
    border: 2px solid var(--border-color, #ddd);
    margin-top: 10px;
  }
  /* Tappable distance pill -> inline map popup near the pill */
  .meta-dist-link {
    cursor: pointer;
    font-family: inherit;
    -webkit-tap-highlight-color: transparent;
    transition: filter 0.15s ease, transform 0.08s ease;
  }
  .meta-dist-link:hover { filter: brightness(0.97); }
  .meta-dist-link:active { transform: scale(0.96); }
  .meta-dist-caret { font-size: 9px; opacity: 0.7; margin-left: 1px; }
  /* Map popup anchored right under the rating/distance row */
  .minimap-popup {
    margin-top: 10px;
    border: 1px solid var(--border-color, #e0e0e0);
    border-radius: 14px;
    overflow: hidden;
    background: var(--card-bg, #fff);
    box-shadow: 0 6px 20px rgba(0,0,0,0.14);
    animation: minimap-pop 0.18s ease;
  }
  @keyframes minimap-pop { from { opacity: 0; transform: translateY(-6px); } to { opacity: 1; transform: none; } }
  .minimap-popup-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 8px 12px;
    font-size: 13px;
    font-weight: 700;
    color: var(--text-primary, #333);
    background: var(--bg-secondary, #f5f6f8);
    border-bottom: 1px solid var(--border-color, #e6e6e6);
  }
  .minimap-popup-close {
    background: none;
    border: none;
    font-size: 16px;
    line-height: 1;
    cursor: pointer;
    color: var(--text-secondary, #888);
    padding: 2px 4px;
    border-radius: 6px;
  }
  .minimap-popup-close:hover { background: rgba(0,0,0,0.06); color: var(--text-primary, #333); }
  .minimap-popup-map {
    margin-top: 0;
    border: none;
    border-radius: 0;
    height: 240px;
  }
  :global([data-theme='dark']) .minimap-popup-head { background: #2a2a2a; }
  :global([data-theme='dark']) .minimap-popup-close:hover { background: rgba(255,255,255,0.08); }
  .text-btn { background: #1565C0 !important; color: white !important; border-color: #1565C0 !important; }
  .text-btn:hover { background: #0D47A1 !important; }

  .email-btn { background: #1565c0 !important; color: white !important; border-color: #1565c0 !important; }
  .email-btn:hover { background: #0d47a1 !important; }

  .notes-section, .email-section, .script-section {
    margin-top: 10px;
    padding: 10px;
    background: var(--hover-bg);
    border-radius: 8px;
  }

  .script-btn { background: #1565c0 !important; color: white !important; border-color: #1565c0 !important; }
  .script-btn:hover { background: #0d47a1 !important; }

  .script-title { margin: 0 0 10px; font-size: 15px; color: var(--text-primary); }

  .script-select-btn {
    display: block;
    width: 100%;
    padding: 10px 14px;
    margin-bottom: 8px;
    background: var(--card-bg);
    border: 2px solid var(--border-color);
    border-radius: 8px;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    text-align: left;
    color: var(--text-primary);
    transition: all 0.2s;
  }

  .script-select-btn:hover { border-color: #1565c0; background: #e3f2fd; }

  .script-preview-box {
    padding: 14px;
    background: var(--card-bg);
    border: 2px solid #1565c0;
    border-radius: 8px;
    margin-top: 8px;
  }

  .script-text {
    margin: 0 0 12px;
    font-size: 14px;
    line-height: 1.6;
    color: var(--text-primary);
  }

  .script-text:last-of-type { margin-bottom: 14px; }
  .script-text strong { color: #1565c0; }
  .script-text em { font-style: italic; color: #c62828; font-weight: 600; }

  .script-label {
    margin: 14px 0 8px;
    font-size: 13px;
    font-weight: 800;
    color: #1565c0;
    text-transform: uppercase;
    letter-spacing: .3px;
    border-bottom: 2px solid var(--border-color);
    padding-bottom: 4px;
  }
  .script-label:first-child { margin-top: 0; }
  .script-reminder {
    margin: 14px 0;
    padding: 10px 12px;
    background: rgba(255, 193, 7, .12);
    border-left: 4px solid #ffb300;
    border-radius: 6px;
    font-size: 13px;
    line-height: 1.5;
    color: var(--text-primary);
  }
  .script-notes {
    margin: 8px 0 14px;
    padding-left: 18px;
    font-size: 13px;
    line-height: 1.6;
    color: var(--text-secondary);
  }
  .script-notes li { margin-bottom: 6px; }

  /* ── OBJECTIONS & REBUTTALS ────────────────────────────── */
  .btn-objections {
    background: #fff3e0 !important;
    color: #e65100 !important;
    border: 1px solid #ffb74d !important;
    font-weight: 700 !important;
  }
  .btn-objections:hover { background: #ffe0b2 !important; border-color: #fb8c00 !important; }
  .objections-section {
    margin-top: 12px;
    padding: 14px;
    background: var(--card-bg, #fafafa);
    border: 1px solid var(--border-color, #eee);
    border-radius: 12px;
  }
  .objections-title { margin: 0 0 6px; font-size: 15px; color: var(--text-primary); }
  .objections-hint { margin: 0 0 6px; font-size: 12px; color: var(--text-secondary, #777); }
  .phrase-that-pays {
    margin: 0 0 12px;
    padding: 8px 10px;
    background: #fff8e1;
    border: 1px dashed #f9a825;
    border-radius: 8px;
    font-size: 13px;
    font-weight: 800;
    color: #e65100;
    text-align: center;
  }
  .objections-search {
    width: 100%;
    box-sizing: border-box;
    padding: 10px 12px;
    margin-bottom: 10px;
    border: 1px solid var(--border-color, #ddd);
    border-radius: 10px;
    font-size: 14px;
    background: var(--input-bg, #fff);
    color: var(--text-primary, #222);
  }
  .objection-card {
    border: 1px solid var(--border-color, #e4e4e4);
    border-radius: 10px;
    margin-bottom: 8px;
    overflow: hidden;
    background: var(--input-bg, #fff);
  }
  .objection-card.open { border-color: #fb8c00; box-shadow: 0 2px 8px rgba(251, 140, 0, 0.15); }
  .objection-q {
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    padding: 12px 14px;
    background: none;
    border: none;
    text-align: left;
    cursor: pointer;
    font-size: 14px;
    font-weight: 700;
    color: var(--text-primary, #222);
  }
  .objection-q-text { flex: 1; min-width: 0; line-height: 1.3; }
  .objection-arrow {
    flex: none;
    width: 24px;
    height: 24px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 50%;
    background: #fff3e0;
    color: #e65100;
    font-size: 18px;
    font-weight: 800;
    line-height: 1;
  }
  .objection-rebuttals { padding: 2px 14px 12px; }
  .rebuttal-row {
    display: flex;
    align-items: flex-start;
    gap: 8px;
    padding: 10px 0;
    border-top: 1px solid var(--border-color, #f0f0f0);
  }
  .rebuttal-row:first-child { border-top: none; }
  .rebuttal-num {
    flex: none;
    width: 20px;
    height: 20px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 50%;
    background: #e65100;
    color: #fff;
    font-size: 11px;
    font-weight: 800;
    margin-top: 2px;
  }
  .rebuttal-text {
    flex: 1;
    min-width: 0;
    margin: 0;
    font-size: 14px;
    line-height: 1.5;
    color: var(--text-primary, #333);
  }
  .rebuttal-copy {
    flex: none;
    padding: 4px 8px;
    background: none;
    border: 1px solid var(--border-color, #ddd);
    border-radius: 8px;
    cursor: pointer;
    font-size: 14px;
    line-height: 1;
  }
  .rebuttal-copy:hover { background: var(--card-bg, #f5f5f5); }
  .no-objections { font-size: 13px; color: var(--text-secondary, #888); text-align: center; padding: 10px; }

  .note-saved { margin: 4px 0 0; font-size: 11px; color: #2e7d32; font-weight: 600; text-align: right; }

  .notes-section textarea {
    width: 100%;
    padding: 8px;
    border: 1px solid var(--border-color);
    border-radius: 6px;
    font-size: 13px;
    font-family: inherit;
    resize: vertical;
    box-sizing: border-box;
    background: var(--input-bg);
    color: var(--text-primary);
  }

  .email-preview {
    margin: 0 0 6px;
    font-weight: 600;
    font-size: 13px;
    color: var(--text-primary);
  }

  .email-title {
    margin: 0 0 10px;
    font-size: 14px;
    font-weight: 600;
    color: var(--text-primary);
  }

  .email-tpl-btn {
    display: block;
    width: 100%;
    padding: 10px 12px;
    margin-bottom: 6px;
    background: var(--card-bg);
    border: 1px solid var(--border-color);
    border-radius: 8px;
    text-align: left;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    color: var(--text-primary);
  }

  .email-tpl-btn:hover {
    border-color: #CC0000;
    background: #fff5f5;
  }

  .email-tpl-btn.cat-tpl {
    border-color: #CC0000;
    background: #fff8f8;
  }
  .cat-badge {
    display: inline-block;
    font-size: 10px;
    font-weight: 700;
    color: #fff;
    background: #CC0000;
    border-radius: 6px;
    padding: 1px 6px;
    margin-left: 6px;
    vertical-align: middle;
  }
  :global([data-theme='dark']) .email-tpl-btn.cat-tpl { background: #2a1414; }

  .email-tpl-btn.prog-tpl {
    border-color: #1a73e8;
    background: #f5f9ff;
  }
  .prog-badge {
    display: inline-block;
    font-size: 10px;
    font-weight: 700;
    color: #fff;
    background: #1a73e8;
    border-radius: 6px;
    padding: 1px 6px;
    margin-left: 6px;
    vertical-align: middle;
  }
  :global([data-theme='dark']) .email-tpl-btn.prog-tpl { background: #0e1a2a; }

  .email-tpl-btn.featured-tpl {
    border: 2px solid #7c3aed;
    background: linear-gradient(135deg, #f5f3ff, #ede9fe);
    font-weight: 700;
  }
  :global([data-theme='dark']) .email-tpl-btn.featured-tpl { background: #1e1633; }
  .featured-badge {
    display: inline-block;
    font-size: 10px;
    font-weight: 800;
    color: #fff;
    background: linear-gradient(135deg, #7c3aed, #6d28d9);
    border-radius: 6px;
    padding: 1px 7px;
    margin-left: 6px;
    vertical-align: middle;
  }
  /* Selected/active template highlight */
  .email-tpl-btn.active-tpl {
    box-shadow: 0 0 0 2px #CC0000 inset;
    background: #fff5f5;
  }
  :global([data-theme='dark']) .email-tpl-btn.active-tpl { background: #2a1414; }

  /* Collapsible template group headers */
  .tpl-group-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    width: 100%;
    padding: 11px 12px;
    margin-bottom: 6px;
    background: var(--card-bg);
    border: 1px solid var(--border-color);
    border-radius: 8px;
    cursor: pointer;
    font-size: 13px;
    font-weight: 700;
    color: var(--text-primary);
  }
  .tpl-group-header:hover { border-color: #1a73e8; }
  .tpl-group-header.open {
    border-color: #1a73e8;
    border-bottom-left-radius: 0;
    border-bottom-right-radius: 0;
    margin-bottom: 0;
    background: #f5f9ff;
  }
  :global([data-theme='dark']) .tpl-group-header.open { background: #0e1a2a; }
  .tpl-group-title { display: flex; align-items: center; gap: 6px; }
  .tpl-group-meta { display: flex; align-items: center; gap: 8px; }
  .tpl-group-count {
    font-size: 11px;
    font-weight: 700;
    color: var(--text-secondary, #888);
    background: rgba(0,0,0,0.06);
    border-radius: 10px;
    padding: 1px 8px;
  }
  :global([data-theme='dark']) .tpl-group-count { background: rgba(255,255,255,0.08); }
  .tpl-group-chevron { font-size: 12px; color: var(--text-secondary, #888); width: 12px; text-align: center; }
  .tpl-group-body {
    border: 1px solid #1a73e8;
    border-top: none;
    border-bottom-left-radius: 8px;
    border-bottom-right-radius: 8px;
    padding: 8px 8px 4px;
    margin-bottom: 8px;
    background: #fafcff;
  }
  :global([data-theme='dark']) .tpl-group-body { background: #0a1420; }
  .tpl-group-item.email-tpl-btn { margin-bottom: 6px; }

  .email-research-hint {
    font-size: 12px;
    color: #6d28d9;
    background: #f5f3ff;
    border-radius: 8px;
    padding: 7px 10px;
    margin: 0 0 8px;
    font-style: italic;
  }
  .email-research-hint.done { color: #15803d; background: #f0fdf4; font-style: normal; }

  .email-to-row {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
    margin-bottom: 12px;
    padding: 8px 10px;
    border-radius: 8px;
    background: var(--card-bg, #f7f7f7);
    border: 1px solid var(--border-color, #e0e0e0);
  }
  .email-to-status { font-size: 12px; line-height: 1.4; flex: 1; min-width: 0; }
  .email-to-status.found { color: #1565c0; }
  .email-to-status.found em { color: #2e7d32; font-style: normal; font-weight: 600; }
  .email-to-status.scraping { color: #b26a00; }
  .email-to-status.missing { color: #999; }
  .email-scrub-btn {
    flex-shrink: 0;
    font-size: 12px;
    font-weight: 600;
    padding: 6px 10px;
    border: 1px solid #1565c0;
    color: #1565c0;
    background: transparent;
    border-radius: 8px;
    cursor: pointer;
  }
  .email-scrub-btn:hover { background: #1565c0; color: #fff; }
  .email-scrub-btn.deep { border-color: #6a1b9a; color: #6a1b9a; }
  .email-scrub-btn.deep:hover { background: #6a1b9a; color: #fff; }

  .email-alt-row {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 6px;
    margin: 4px 0 10px;
  }
  .email-alt-label { font-size: 11px; color: #888; margin-right: 2px; }
  .email-alt-btn {
    font-size: 11px;
    padding: 3px 8px;
    border: 1px solid #cfd8dc;
    background: #f5f7f9;
    color: #37474f;
    border-radius: 12px;
    cursor: pointer;
  }
  .email-alt-btn:hover { background: #1565c0; color: #fff; border-color: #1565c0; }

  .phone-picker {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
    margin: 6px 0 2px;
    padding: 8px 10px;
    background: #f5f9f5;
    border: 1px solid #cfe3cf;
    border-radius: 10px;
  }
  .phone-picker-label { font-size: 12px; font-weight: 700; color: #2e7d32; width: 100%; }
  .phone-opt {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: #fff;
    border: 1px solid #dcdcdc;
    border-radius: 20px;
    padding: 3px 6px 3px 12px;
  }
  .phone-opt.saved { border-color: #2e7d32; background: #e8f5e9; }
  .phone-opt-meta { display: flex; flex-direction: column; line-height: 1.15; font-size: 13px; font-weight: 600; color: #222; }
  .phone-opt-meta small { font-size: 10px; font-weight: 500; color: #888; }
  .phone-opt.saved .phone-opt-meta small { color: #2e7d32; }
  .phone-opt-btn {
    text-decoration: none;
    font-size: 15px;
    padding: 4px 6px;
    border-radius: 50%;
    background: #f0f0f0;
  }
  .phone-opt-btn:active { background: #d7d7d7; }

  .owner-found-row { margin: 2px 0 6px; }
  .owner-found-status { font-size: 12px; line-height: 1.4; color: #2e7d32; }
  .owner-found-status em { color: #2e7d32; font-style: normal; font-weight: 600; }

  .email-addons {
    margin-top: 10px;
    padding: 10px;
    border: 1px dashed var(--border-color, #ddd);
    border-radius: 8px;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .email-addon-toggle {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 13px;
    font-weight: 600;
    color: var(--text-primary);
    cursor: pointer;
  }
  .email-graphic-picker {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
  }
  .email-addon-label { font-size: 13px; font-weight: 600; color: var(--text-primary); }
  .email-graphic-select {
    flex: 1;
    min-width: 140px;
    padding: 6px 8px;
    border-radius: 8px;
    border: 1px solid var(--border-color, #ddd);
    font-size: 13px;
    background: var(--card-bg, #fff);
    color: var(--text-primary);
  }
  .email-graphic-thumb {
    width: 100%;
    max-width: 260px;
    border-radius: 8px;
    border: 1px solid var(--border-color, #ddd);
    align-self: center;
  }

  /* Video / image attachment */
  .email-attach {
    display: flex;
    flex-direction: column;
    gap: 6px;
    padding-top: 8px;
    border-top: 1px dashed var(--border-color, #ddd);
  }
  .email-attach-row { display: flex; gap: 6px; }
  .email-drive-input {
    flex: 1;
    min-width: 0;
    padding: 6px 8px;
    border-radius: 8px;
    border: 1px solid var(--border-color, #ddd);
    font-size: 13px;
    background: var(--card-bg, #fff);
    color: var(--text-primary);
  }
  .email-attach-add {
    padding: 6px 10px;
    border-radius: 8px;
    border: none;
    background: #1565c0;
    color: #fff;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    white-space: nowrap;
  }
  .email-attach-add:disabled { opacity: 0.5; cursor: default; }
  .email-drive-quick-label {
    display: block;
    font-size: 11px;
    color: #666;
    margin-top: 8px;
    line-height: 1.35;
  }
  .email-drive-quick {
    display: flex;
    gap: 6px;
    flex-wrap: wrap;
    margin-top: 4px;
  }
  .email-drive-quick-btn {
    flex: 1 1 0;
    min-width: 0;
    padding: 8px 10px;
    border-radius: 8px;
    border: 1px solid #0b8043;
    background: #e9f7ef;
    color: #0b8043;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .email-drive-quick-btn:active { background: #d4efdf; }
  .email-gallery-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    padding: 8px 10px;
    border-radius: 8px;
    border: 1px solid #1565c0;
    color: #1565c0;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    background: transparent;
  }
  .email-gallery-btn:active { background: #e3f0fc; }
  .email-gallery-btn.secondary { border-color: #888; color: #555; margin-left: 6px; }
  .email-attach-hint { font-size: 11px; color: #888; margin: 0; line-height: 1.4; }
  .email-embed-hint { font-size: 11px; color: #2c7a2c; margin: 8px 0 0; line-height: 1.4; background: #f0f9f0; border-radius: 6px; padding: 8px 10px; }
  /* Searchable testimonial picker (prospect email) */
  .email-testi-block { margin-bottom: 6px; }
  .email-testi-add { width: 100%; padding: 9px; background: #fff; color: #b8860b; border: 1.5px dashed #d4a017; border-radius: 8px; font-size: 13px; font-weight: 700; cursor: pointer; }
  .text-testi-block { margin: 6px 0 12px; }
  .email-testi-add:active { background: #fffbe6; }
  .email-testi-picker { background: #fffdf5; border: 1px solid #ecdca0; border-radius: 8px; padding: 10px; }
  .etp-head { display: flex; align-items: center; justify-content: space-between; font-size: 13px; margin-bottom: 6px; }
  .etp-close { background: none; border: none; font-size: 14px; cursor: pointer; color: #999; }
  .etp-search { width: 100%; padding: 8px 10px; border: 1px solid #ddd; border-radius: 6px; font-size: 14px; box-sizing: border-box; }
  .etp-hint { font-size: 12px; color: #999; margin: 8px 2px 2px; }
  .etp-results { max-height: 240px; overflow-y: auto; margin-top: 6px; display: flex; flex-direction: column; gap: 6px; }
  .etp-result { text-align: left; background: #fff; border: 1px solid #eee; border-radius: 6px; padding: 8px; cursor: pointer; display: flex; flex-direction: column; gap: 3px; }
  .etp-result:active { background: #f7f2df; }
  .etp-result-biz { font-weight: 700; font-size: 12.5px; color: #b8860b; }
  .etp-result-comment { font-size: 12px; color: #444; line-height: 1.35; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
  .email-testi-selected { background: #fffdf5; border: 1px solid #ecdca0; border-radius: 8px; padding: 10px; }
  .ets-head { display: flex; align-items: center; gap: 8px; font-size: 13px; font-weight: 700; color: #b8860b; margin-bottom: 4px; }
  .ets-change, .ets-remove { background: none; border: none; font-size: 12px; cursor: pointer; text-decoration: underline; }
  .ets-change { margin-left: auto; color: #1565c0; }
  .ets-remove { color: #CC0000; }
  .ets-biz { font-weight: 700; font-size: 12.5px; color: #b8860b; }
  .ets-comment { font-size: 12px; color: #444; line-height: 1.4; margin-top: 2px; display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden; }
  .email-attach-chip {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 8px 10px;
    background: #f1f8f4;
    border: 1px solid #cde9d6;
    border-radius: 8px;
    font-size: 13px;
  }
  :global([data-theme='dark']) .email-attach-chip { background: #1b3a2a; border-color: #2e6b47; }
  .eac-icon { font-size: 1rem; }
  .eac-name { flex: 1; font-weight: 600; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; color: var(--text-primary); }
  .eac-status { font-size: 11px; color: #888; white-space: nowrap; }
  .eac-status.ok { color: #2e7d32; font-weight: 600; }
  .eac-status.warn { color: #c0392b; white-space: normal; }
  .eac-remove { background: none; border: none; font-size: 1rem; color: #999; cursor: pointer; padding: 0 2px; }
  .email-share-btn {
    padding: 8px 10px;
    border-radius: 8px;
    border: none;
    background: #2e7d32;
    color: #fff;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
  }
  .email-share-btn:active { opacity: 0.85; }
  .email-btn-secondary {
    background: transparent !important;
    color: #1565c0 !important;
    border: 1px solid #1565c0 !important;
    margin-top: 8px;
  }
  .email-btn-secondary:hover { background: #e3f0fc !important; }

  .email-preview-box {
    margin-top: 12px;
    padding: 12px;
    background: white;
    border: 1px solid var(--border-color);
    border-radius: 8px;
  }

  .email-subject {
    margin: 0 0 8px;
    font-size: 13px;
    font-weight: 600;
    color: var(--text-primary);
  }

  .email-body-text {
    margin: 0 0 12px;
    font-size: 12px;
    color: var(--text-secondary);
    white-space: pre-line;
    line-height: 1.5;
    max-height: 200px;
    overflow-y: auto;
  }

  .status-select {
    padding: 0.5rem;
    border: 1px solid var(--border-color);
    border-radius: 4px;
    font-size: 0.9rem;
    background: var(--input-bg);
    color: var(--text-primary);
  }

  .delete-btn {
    padding: 0.5rem 1rem;
    background: #fee;
    color: #c33;
    border: 1px solid #fcc;
    border-radius: 4px;
    cursor: pointer;
  }

  .notes-input {
    width: 100%;
    margin-top: 0.5rem;
    padding: 0.5rem;
    border: 1px solid var(--border-color);
    border-radius: 4px;
    font-size: 0.9rem;
    min-height: 60px;
    resize: vertical;
    background: var(--input-bg);
    color: var(--text-primary);
  }

  @media (max-width: 600px) {
    .category-grid, .subcat-grid { grid-template-columns: 1fr; }
  }

  .custom-search-bar {
    display: flex;
    gap: 8px;
    margin-bottom: 12px;
  }

  .custom-search-bar input {
    flex: 1;
    padding: 12px;
    border: 2px solid #ddd;
    border-radius: 8px;
    font-size: 14px;
    font-family: inherit;
  }

  .custom-search-bar input:focus {
    border-color: #CC0000;
    outline: none;
  }

  .search-go-btn {
    padding: 12px 18px;
    background: #CC0000;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 16px;
    cursor: pointer;
    font-weight: 700;
  }

  .search-go-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .or-divider {
    text-align: center;
    color: var(--text-tertiary, #999);
    font-size: 12px;
    margin: 12px 0;
  }

  .calendar-booking { width: 100%; }
  .invite-row { margin-bottom: 8px; width: 100%; }
  .invite-select { width: 100%; padding: 10px 12px; border: 2px solid var(--border-color, #ddd); border-radius: 8px; font-size: 16px; background: var(--input-bg, white); color: var(--text-primary, #333); box-sizing: border-box; max-width: 100%; }
  .calendar-btn { background: #1a73e8 !important; color: white !important; }
  .calendar-btn:hover { background: #1557b0 !important; }
  /* Dibs / Store Claims */
  .store-item-wrap { position: relative; width: 100%; border-radius: 12px; overflow: hidden; background: var(--card-bg); border: 2px solid var(--border-color); }
  .store-item-wrap .store-item { border: none; border-radius: 0; width: 100%; }
  .store-item-wrap.store-claimed { border-color: #FF9800; border-left: 4px solid #FF9800; }
  .dibs-badge { display: flex; align-items: center; justify-content: space-between; padding: 6px 12px; background: #FFF3E0; font-size: 12px; font-weight: 600; color: #E65100; }
  .dibs-release { background: none; border: none; color: #E65100; font-size: 14px; cursor: pointer; padding: 2px 6px; font-weight: 700; }
  .dibs-claim-btn { width: 100%; padding: 8px; background: none; border: none; border-top: 1px dashed #FF9800; color: #E65100; font-size: 12px; font-weight: 600; cursor: pointer; }
  .dibs-claim-btn:hover { background: #FFF3E0; }
  :global([data-theme='dark']) .dibs-badge { background: #3e2c00; color: #FFB74D; }
  :global([data-theme='dark']) .dibs-claim-btn { border-top-color: #FF9800; color: #FFB74D; }
  :global([data-theme='dark']) .dibs-claim-btn:hover { background: #3e2c00; }

  /* ===== Smart Contacts (import/export) ===== */
  .notes-save-contact { width: 100%; margin-top: 10px; }
  .btn-teal { background: #e0f2f1 !important; color: #00695c !important; border-color: #80cbc4 !important; }
  .btn-teal:hover { background: #b2dfdb !important; }
  :global([data-theme='dark']) .btn-teal { background: #10302c !important; color: #80cbc4 !important; border-color: #2a4d48 !important; }

  .ct-intro { max-width: 620px; margin: 0 auto; }
  .ct-lead { font-size: 15px; line-height: 1.5; color: var(--text-primary, #333); background: var(--card-bg, #fff); border: 1px solid var(--border-color, #e8e8e8); border-radius: 12px; padding: 16px 18px; }
  .ct-lead strong { color: #00695c; }
  .ct-upload {
    display: block; text-align: center; margin: 18px 0 10px;
    background: linear-gradient(135deg, #00897b, #26a69a); color: #fff;
    padding: 16px; border-radius: 12px; font-size: 16px; font-weight: 700;
    cursor: pointer; box-shadow: 0 4px 14px rgba(0,137,123,0.3);
  }
  .ct-upload:hover { filter: brightness(1.05); }
  .ct-error { color: #c62828; font-size: 14px; text-align: center; margin: 8px 0; }
  .ct-how { margin-top: 20px; background: var(--bg-secondary, #f6f8f8); border: 1px solid var(--border-color, #e8e8e8); border-radius: 12px; padding: 16px; }
  .ct-how-head { font-weight: 800; font-size: 14px; color: var(--text-primary, #1a1a1a); margin-bottom: 12px; }
  .ct-how-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  .ct-how-card { background: var(--card-bg, #fff); border-radius: 10px; padding: 12px 14px; font-size: 13px; }
  .ct-how-card strong { display: block; color: #00695c; margin-bottom: 6px; }
  .ct-how-card ol { margin: 0; padding-left: 18px; color: var(--text-secondary, #555); line-height: 1.5; }
  .ct-how-card a { color: #00897b; }
  .ct-priv { margin: 12px 0 0; font-size: 12px; color: #888; text-align: center; }

  .ct-stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; margin-bottom: 14px; }
  .ct-stat { background: var(--card-bg, #fff); border: 1px solid var(--border-color, #e8e8e8); border-radius: 10px; padding: 12px 6px; text-align: center; }
  .ct-stat-num { font-size: 26px; font-weight: 800; color: var(--text-primary, #1a1a1a); }
  .ct-stat-lbl { font-size: 10.5px; color: #777; margin-top: 2px; line-height: 1.2; }
  .ct-stat.ct-cust { background: #e8f5e9; } .ct-stat.ct-cust .ct-stat-num { color: #2e7d32; }
  .ct-stat.ct-prosp { background: #e3f2fd; } .ct-stat.ct-prosp .ct-stat-num { color: #1565c0; }
  .ct-stat.ct-new { background: #fff3e0; } .ct-stat.ct-new .ct-stat-num { color: #e65100; }

  .ct-toolbar { display: flex; align-items: center; justify-content: space-between; gap: 10px; margin-bottom: 12px; flex-wrap: wrap; }
  .ct-filter { display: inline-flex; gap: 6px; }
  .ct-filter button { background: var(--card-bg, #fff); border: 1px solid var(--border-color, #ddd); border-radius: 20px; padding: 7px 14px; font-size: 13px; font-weight: 600; color: var(--text-secondary, #555); cursor: pointer; }
  .ct-filter button.active { background: #00897b; color: #fff; border-color: #00897b; }
  .ct-import-btn { background: #00897b; color: #fff; border: none; border-radius: 10px; padding: 9px 16px; font-size: 14px; font-weight: 700; cursor: pointer; }
  .ct-import-btn:hover { filter: brightness(1.05); }
  .ct-imported { background: #e8f5e9; color: #1b5e20; border-radius: 10px; padding: 10px 14px; font-size: 14px; font-weight: 600; margin-bottom: 12px; text-align: center; }

  .ct-list { display: flex; flex-direction: column; gap: 8px; }
  .ct-row { display: flex; align-items: center; gap: 10px; background: var(--card-bg, #fff); border: 1px solid var(--border-color, #e8e8e8); border-radius: 10px; padding: 10px 12px; }
  .ct-row-new { border-left: 3px solid #e65100; }
  .ct-row-cust { opacity: 0.72; }
  .ct-check { width: 18px; height: 18px; accent-color: #00897b; flex-shrink: 0; }
  .ct-check-spacer { width: 18px; flex-shrink: 0; }
  .ct-info { flex: 1; min-width: 0; }
  .ct-name { font-size: 14px; font-weight: 700; color: var(--text-primary, #1a1a1a); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .ct-person { font-weight: 500; color: #888; }
  .ct-sub { font-size: 12px; color: #888; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .ct-tag { font-size: 11px; font-weight: 700; padding: 4px 9px; border-radius: 20px; white-space: nowrap; flex-shrink: 0; }
  .ct-tag-customer { background: #e8f5e9; color: #2e7d32; }
  .ct-tag-prospect { background: #e3f2fd; color: #1565c0; }
  .ct-tag-new { background: #fff3e0; color: #e65100; }
  .ct-tag-person { background: #f0f0f0; color: #999; }
  :global([data-theme='dark']) .ct-lead, :global([data-theme='dark']) .ct-how-card, :global([data-theme='dark']) .ct-stat, :global([data-theme='dark']) .ct-row, :global([data-theme='dark']) .ct-filter button { background: #1e1e1e; border-color: #333; }
  :global([data-theme='dark']) .ct-how { background: #181818; border-color: #333; }
  @media (max-width: 480px) {
    .ct-stats { grid-template-columns: repeat(2, 1fr); }
    .ct-how-grid { grid-template-columns: 1fr; }
  }
</style>
