<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Main Dining Room Order Pad</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
          colors: {
            slateNavy: '#07111f',
            panel: '#0d1b2e',
            card: '#12243c',
            parchment: '#0a1626',
            brass: '#d4af37',
            brassSoft: '#f0d77f',
            ink: '#f5f7fa',
            muted: '#9fb0c7'
          }
        }
      }
    };
  </script>
  <style>
    body {
      background: radial-gradient(circle at top, #152b49 0%, #07111f 62%);
      color: #f5f7fa;
      min-height: 100vh;
    }
    .glass-panel {
      background: rgba(13, 27, 46, 0.92);
      border: 1px solid rgba(212, 175, 55, 0.25);
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.35);
    }
    .seat-pill {
      transition: transform 0.12s ease, border-color 0.12s ease;
    }
    .seat-pill:active {
      transform: scale(0.98);
    }
  </style>
</head>
<body class="antialiased selection:bg-brass/30 selection:text-brassSoft">
  <div class="max-w-7xl mx-auto px-3 sm:px-6 py-4 sm:py-6 space-y-4">
    <!-- Top Header -->
    <header class="glass-panel rounded-2xl p-3.5 sm:p-4 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <div>
          <div class="flex items-center gap-2">
            <span class="inline-block w-2.5 h-2.5 rounded-full bg-brass"></span>
            <span class="text-[11px] uppercase tracking-[0.2em] text-brassSoft font-semibold">Cruise Dining Service</span>
          </div>
          <h1 class="text-xl sm:text-2xl font-extrabold tracking-tight text-ink">Main Dining Room Order Pad</h1>
        </div>
        <div id="tableTabs" class="flex flex-wrap items-center gap-1.5"></div>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <button type="button" onclick="renameActiveTable()" class="px-3 py-2 rounded-xl bg-parchment border border-white/15 text-xs font-semibold text-ink hover:border-brass transition cursor-pointer">
          Rename
        </button>
        <button type="button" onclick="removeActiveTable()" class="px-3 py-2 rounded-xl bg-parchment border border-rose-400/30 text-xs font-semibold text-rose-200 hover:border-rose-400 transition cursor-pointer">
          - Table
        </button>
        <button type="button" onclick="addTable()" class="px-3 py-2 rounded-xl bg-parchment border border-brass/35 text-xs font-bold text-brassSoft hover:border-brass transition cursor-pointer">
          + Table
        </button>
        <button type="button" onclick="openMenuModal()" class="px-3 py-2 rounded-xl bg-card border border-brass/35 text-xs font-semibold text-brassSoft hover:border-brass transition cursor-pointer">
          Manage Menu
        </button>
        <button type="button" onclick="openPosModal()" class="px-3 py-2 rounded-xl bg-card border border-white/15 text-xs font-semibold text-ink hover:border-brass/60 transition cursor-pointer">
          POS Summary
        </button>
        <button type="button" onclick="openKitchenPickupModal()" class="px-3 py-2 rounded-xl bg-parchment border border-brass/50 text-xs font-extrabold text-brassSoft hover:border-brass transition cursor-pointer">
          Kitchen Pickup (<span id="pickupCount">0</span>)
        </button>
        <button type="button" onclick="openServeModal()" class="px-3 py-2 rounded-xl bg-parchment border border-brass/35 text-xs font-semibold text-brassSoft hover:border-brass transition cursor-pointer">
          Serve Seat (<span id="servedCount">0</span>)
        </button>
        <button type="button" onclick="openHistoryModal()" class="px-3 py-2 rounded-xl bg-card border border-white/15 text-xs font-semibold text-ink hover:border-brass/60 transition cursor-pointer">
          History (<span id="historyCount">0</span>)
        </button>
        <button type="button" onclick="openPolicyModal()" class="px-3 py-2 rounded-xl bg-parchment border border-white/15 text-xs font-semibold text-ink hover:border-brass/60 transition cursor-pointer">
          Policy
        </button>
        <button type="button" onclick="submitOrder()" class="px-4 py-2 rounded-xl bg-brass text-slateNavy text-xs font-extrabold hover:bg-brassSoft transition cursor-pointer">
          Send Order
        </button>
      </div>
    </header>

    <!-- Main Workspace -->
    <main class="grid grid-cols-1 lg:grid-cols-12 gap-4">
      <!-- Seats, Table Notes & Menu -->
      <div class="lg:col-span-8 space-y-4">
        <section class="glass-panel rounded-2xl p-4">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 mb-3">
            <div class="flex flex-wrap items-center gap-2">
              <h2 id="activeTableTitle" class="text-base sm:text-lg font-bold text-ink">Table 1</h2>
              <input
                id="activeTableNameInput"
                type="text"
                oninput="updateActiveTableName(this.value)"
                placeholder="Table name / #"
                aria-label="Table name"
                class="w-36 sm:w-44 px-2.5 py-1 rounded-xl bg-parchment border border-brass/35 text-xs font-bold text-brassSoft placeholder:text-muted focus:outline-none focus:border-brass"
              />
              <p id="activeSeatSubtitle" class="text-xs text-muted">Active Seat: Seat 1</p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <select id="tableOccasionSelect" onchange="updateTableOccasion(this.value)" class="px-2.5 py-1.5 rounded-xl bg-parchment border border-brass/35 text-xs font-semibold text-brassSoft focus:outline-none focus:border-brass cursor-pointer">
                <option value="">Special Occasion: None</option>
                <option value="Birthday">Birthday</option>
                <option value="Anniversary">Anniversary</option>
                <option value="Honeymoon">Honeymoon</option>
                <option value="Celebration">Celebration</option>
                <option value="__custom__">Other (Custom)...</option>
              </select>
              <input
                id="tableOccasionCustomInput"
                type="text"
                oninput="updateCustomTableOccasion(this.value)"
                placeholder="Type custom occasion..."
                class="hidden px-2.5 py-1.5 rounded-xl bg-parchment border border-brass/40 text-xs text-ink placeholder:text-muted focus:outline-none focus:border-brass"
              />
              <button type="button" onclick="openServeModal()" class="px-3 py-1.5 rounded-xl bg-parchment border border-brass/30 text-xs font-semibold text-ink hover:border-brass transition cursor-pointer">
                Serve View
              </button>
              <button type="button" onclick="removeSeat()" class="px-3 py-1.5 rounded-xl bg-parchment border border-rose-400/30 text-xs font-semibold text-rose-200 hover:border-rose-400 transition cursor-pointer">
                - Seat
              </button>
              <button type="button" onclick="addSeat()" class="px-3 py-1.5 rounded-xl bg-brass text-slateNavy text-xs font-bold hover:bg-brassSoft transition cursor-pointer">
                + Add Seat
              </button>
            </div>
          </div>

          <!-- Table Notes / Allergies -->
          <div class="mb-3 p-2.5 rounded-xl bg-parchment/90 border border-brass/25">
            <label for="tableNotesInput" class="block text-[11px] font-bold uppercase tracking-wider text-brassSoft mb-1">
              Table Notes / Allergies (<span id="tableNotesLabel">Table 1</span>)
            </label>
            <textarea
              id="tableNotesInput"
              rows="2"
              oninput="updateTableNotes(this.value)"
              placeholder="e.g., Celebrating anniversary, Serve appetizers together, Severe shellfish allergy..."
              class="w-full px-2.5 py-1.5 rounded-lg bg-card border border-white/15 text-xs text-ink placeholder:text-muted focus:outline-none focus:border-brass resize-none"
            ></textarea>
          </div>

          <div id="seatGrid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-2.5"></div>
        </section>

        <!-- Menu Cards -->
        <section class="glass-panel rounded-2xl p-4">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 mb-3">
            <div class="flex flex-wrap items-center gap-2">
              <h2 class="text-base sm:text-lg font-bold text-ink">Dining Menu</h2>
              <select id="activeNightSelect" onchange="switchMenuNight(this.value)" class="px-2.5 py-1 rounded-xl bg-parchment border border-brass/35 text-xs font-bold text-brassSoft focus:outline-none focus:border-brass cursor-pointer"></select>
            </div>
            <div id="categoryTabs" class="flex flex-wrap gap-1.5"></div>
          </div>
          <p class="mb-3 px-3 py-2 rounded-xl bg-parchment/80 border border-brass/25 text-[11px] text-muted leading-snug">
            <span class="font-bold text-brassSoft">Premium Selections Note:</span> Available for an additional charge. Prices may vary depending on the ship and sailing. Please check the current onboard menu before confirming the price.
          </p>
          <div id="menuGrid" class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-3 gap-3"></div>
        </section>
      </div>

      <!-- Order Summary -->
      <aside class="lg:col-span-4">
        <section class="glass-panel rounded-2xl p-4 sticky top-4 space-y-3">
          <div class="flex items-center justify-between border-b border-white/10 pb-2.5">
            <div>
              <h2 class="text-base font-bold text-ink">Order Summary</h2>
              <p id="summaryMeta" class="text-xs text-muted">0 items</p>
            </div>
            <div class="flex items-center gap-2">
              <span class="px-2.5 py-1 rounded-lg bg-parchment border border-brass/35 text-[11px] font-extrabold text-brassSoft">
                Total Qty: <span id="summaryHeaderQty">0</span> <span class="text-muted font-semibold">(All: <span id="summaryAllTablesQty">0</span>)</span>
              </span>
              <button type="button" onclick="clearActiveTableOrders()" class="px-2.5 py-1 rounded-lg bg-parchment border border-white/15 text-xs text-muted hover:text-ink hover:border-brass/40 transition cursor-pointer">
                Clear Table
              </button>
            </div>
          </div>

          <div id="summaryOccasionBanner" class="hidden p-2 rounded-xl bg-parchment border border-brass/35 text-xs font-semibold text-brassSoft"></div>
          <div id="summaryNotesBanner" class="hidden p-2 rounded-xl bg-parchment border border-amber-400/35 text-xs text-ink"></div>

          <!-- Kitchen / Item Totals & Preferences Breakdown -->
          <div id="summaryItemTotalsSection" class="hidden p-2.5 rounded-xl bg-parchment/90 border border-brass/25 space-y-1.5">
            <div class="text-[10px] font-extrabold uppercase tracking-wider text-brassSoft">Item Totals & Preferences</div>
            <div id="summaryItemTotals" class="space-y-1 text-xs"></div>
          </div>

          <div id="summaryList" class="space-y-2 max-h-[50vh] overflow-y-auto pr-1"></div>

          <div class="border-t border-white/10 pt-3 space-y-2 text-sm">
            <div class="flex justify-between text-xs text-muted">
              <span>Total Items (Active Table)</span>
              <span id="summaryTotalItems" class="font-bold text-ink">0</span>
            </div>
            <div class="flex justify-between text-xs text-brassSoft">
              <span>Total Qty (All Tables)</span>
              <span id="summaryAllTablesTotalItems" class="font-extrabold">0</span>
            </div>
            <div class="flex items-center justify-between gap-2 text-xs">
              <span class="text-muted">Discount</span>
              <select id="tableDiscountSelect" onchange="updateTableDiscount(this.value)" class="px-2 py-1 rounded-lg bg-parchment border border-white/15 text-ink font-semibold cursor-pointer">
                <option value="0">0%</option>
                <option value="5">5%</option>
                <option value="10">10%</option>
                <option value="15">15%</option>
                <option value="20">20%</option>
                <option value="30">30%</option>
              </select>
            </div>
            <div class="flex justify-between text-muted">
              <span>Active Seat Subtotal</span>
              <span id="seatSubtotal" class="font-semibold text-ink">$0.00</span>
            </div>
            <div class="flex justify-between text-base font-extrabold text-brassSoft">
              <span>Table Total</span>
              <span id="tableTotal">$0.00</span>
            </div>
            <div class="p-2.5 rounded-xl bg-parchment/90 border border-brass/25 space-y-1.5 text-xs">
              <div class="flex items-center justify-between gap-2">
                <span class="text-brassSoft font-semibold">Gratuity (Ref)</span>
                <div class="flex items-center gap-1">
                  <button type="button" onclick="setTableGratuityPercent(15)" class="px-1.5 py-0.5 rounded bg-card border border-white/10 text-[10px] hover:border-brass cursor-pointer">15%</button>
                  <button type="button" onclick="setTableGratuityPercent(18)" class="px-1.5 py-0.5 rounded bg-card border border-white/10 text-[10px] hover:border-brass cursor-pointer">18%</button>
                  <button type="button" onclick="setTableGratuityPercent(20)" class="px-1.5 py-0.5 rounded bg-card border border-white/10 text-[10px] hover:border-brass cursor-pointer">20%</button>
                  <input id="gratuityPercentInput" type="number" min="0" max="50" step="1" onchange="setTableGratuityPercent(this.value)" class="w-14 px-1.5 py-0.5 rounded bg-card border border-brass/35 text-right font-bold text-brassSoft" />
                  <span class="text-muted">%</span>
                </div>
              </div>
              <div class="flex justify-between text-muted">
                <span>Est. Gratuity</span>
                <span id="gratuityAmount" class="font-semibold text-ink">$0.00</span>
              </div>
              <p class="text-[10px] text-muted leading-snug">
                Standard cruise dining reference is 18% gratuity (adjustable per table or via Policy if sailing rules change).
              </p>
            </div>
          </div>
        </section>
      </aside>
    </main>
  </div>

  <!-- Reusable Modal -->
  <div id="modalBackdrop" class="fixed inset-0 z-50 hidden bg-black/75 backdrop-blur-sm items-center justify-center p-4">
    <div class="glass-panel rounded-2xl w-full max-w-3xl max-h-[88vh] flex flex-col overflow-hidden">
      <div class="px-5 py-3.5 border-b border-white/10 flex items-center justify-between">
        <h3 id="modalTitle" class="text-base sm:text-lg font-bold text-brassSoft">Modal</h3>
        <button type="button" onclick="closeModal()" class="px-2.5 py-1 rounded-lg bg-parchment border border-white/15 text-xs font-semibold text-ink hover:border-brass cursor-pointer">
          Close
        </button>
      </div>
      <div id="modalBody" class="p-5 overflow-y-auto space-y-3 text-sm"></div>
    </div>
  </div>

  <!-- Toast -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 hidden px-4 py-2.5 rounded-xl bg-brass text-slateNavy text-xs sm:text-sm font-bold shadow-xl"></div>

  <!-- Quick Jump to Order Summary (Mobile/Tablet) -->
  <button
    type="button"
    onclick="document.getElementById('summaryList')?.closest('aside')?.scrollIntoView({ behavior: 'smooth' })"
    class="lg:hidden fixed bottom-5 left-4 z-40 px-3.5 py-2.5 rounded-xl bg-card border border-brass/50 text-xs font-extrabold text-brassSoft shadow-xl cursor-pointer"
  >
    View Order Summary ↑↓
  </button>

  <script>
    const STORAGE_STATE_KEY = 'cruise_orderpad_state_v1';
    const STORAGE_MENU_KEY = 'cruise_orderpad_menu_v1';
    const STORAGE_MENU_NIGHTS_KEY = 'cruise_orderpad_menu_nights_v1';
    const STORAGE_ACTIVE_NIGHT_KEY = 'cruise_orderpad_active_night_v1';
    const STORAGE_HISTORY_KEY = 'cruise_orderpad_history_v1';
    const STORAGE_DEFAULT_GRAT_KEY = 'cruise_orderpad_default_grat_v1';

    function makeComplimentaryItem(id, name, category, description, photo = '') {
      return { id, name, category, price: 0, isPremium: false, description, photo };
    }

    function makePremiumItem(id, name, category, price, description, photo = '') {
      return { id, name, category, price: Number(price) || 0, isPremium: true, description, photo };
    }

    const PREMIUM_SELECTIONS = [
      (nightKey) => makePremiumItem(
        `${nightKey}_p1`,
        'Maine Lobster Tail',
        'Premium',
        16.99,
        'Broiled lobster tail served with melted butter, seasonal vegetables and your choice of mashed potatoes or rice.'
      ),
      (nightKey) => makePremiumItem(
        `${nightKey}_p2`,
        'Chops Grille Filet Mignon',
        'Premium',
        19.99,
        'Grilled beef tenderloin served with your choice of sauce, seasonal vegetables and your choice of baked potato, mashed potatoes or rice.'
      ),
      (nightKey) => makePremiumItem(
        `${nightKey}_p3`,
        'Surf & Turf',
        'Premium',
        34.99,
        'A combination of Maine lobster tail and filet mignon, served with your choice of sauce, seasonal vegetables and your choice of potato or rice.'
      )
    ];

    function withPremiumSelections(nightKey, items) {
      const drinks = [
        makeComplimentaryItem(`${nightKey}_dr1`, 'Iced Tea', 'Drinks', 'Chilled freshly brewed tea served over ice.'),
        makeComplimentaryItem(`${nightKey}_dr2`, 'Freshly Brewed Coffee', 'Drinks', 'Hot freshly brewed regular or decaffeinated coffee.'),
        makeComplimentaryItem(`${nightKey}_dr3`, 'Hot Tea Selection', 'Drinks', 'Assorted black, green, or herbal teas served hot.'),
        makeComplimentaryItem(`${nightKey}_dr4`, 'Lemonade', 'Drinks', 'Refreshing sweet and tart lemon beverage served chilled.'),
        makeComplimentaryItem(`${nightKey}_dr5`, 'Ice Water / Sparkling Water', 'Drinks', 'Chilled dining room water served with lemon upon request.'),
        makeComplimentaryItem(`${nightKey}_dr6`, 'Milk / Chocolate Milk', 'Drinks', 'Chilled regular or chocolate milk.')
      ];
      return [...items, ...drinks, ...PREMIUM_SELECTIONS.map(fn => fn(nightKey))];
    }

    const DEFAULT_MENU_NIGHTS = {
      '1. Welcome Aboard': withPremiumSelections('n1', [
        makeComplimentaryItem('n1_a1', 'Spinach and Artichoke Dip', 'Appetizers', 'A creamy blend of spinach, artichokes, and cheese, served warm with bread or crispy chips for dipping.'),
        makeComplimentaryItem('n1_a2', 'Chilled Shrimp Cocktail', 'Appetizers', 'Chilled, tender shrimp served with a tangy cocktail sauce, usually flavored with tomato, horseradish, and lemon.'),
        makeComplimentaryItem('n1_a3', 'Roasted Tomato Soup', 'Appetizers', 'A smooth and comforting soup made from roasted tomatoes, offering a rich, slightly sweet, and savory flavor.'),
        makeComplimentaryItem('n1_a4', 'Caesar Salad', 'Appetizers', 'Crisp romaine lettuce tossed with creamy Caesar dressing, Parmesan cheese, and crunchy croutons.'),
        makeComplimentaryItem('n1_a5', 'Escargots à la Bourguignonne', 'Appetizers', 'French-style snails baked in garlic butter, parsley, and herbs. Rich, buttery, and savory.'),
        makeComplimentaryItem('n1_a6', 'Crispy Crab Cake', 'Appetizers', 'Seasoned crab meat mixed with breadcrumbs and herbs, shaped into a cake and pan-fried until golden and crispy.'),
        makeComplimentaryItem('n1_m1', 'Pan-Roasted Fish Fillet', 'Main Courses', 'A tender fish fillet cooked in a pan until lightly golden, typically served with vegetables and a savory sauce.'),
        makeComplimentaryItem('n1_m2', 'Southern Fried Chicken', 'Main Courses', 'Chicken coated in seasoned flour and fried until golden and crispy outside while remaining juicy inside.'),
        makeComplimentaryItem('n1_m3', 'New York Strip Steak', 'Main Courses', "A flavorful cut of beef known for its firm texture and rich taste, grilled or seared to the guest's preferred doneness."),
        makeComplimentaryItem('n1_m4', 'Slow Roasted Prime Rib', 'Main Courses', 'A premium cut of beef slowly roasted until tender and juicy, traditionally served with natural meat juices or au jus.'),
        makeComplimentaryItem('n1_m5', 'Spaghetti Bolognese', 'Main Courses', 'Spaghetti pasta topped with a hearty Italian-style meat sauce made with ground meat, tomatoes, and herbs.'),
        makeComplimentaryItem('n1_m6', 'Herb-Crusted Stuffed Portobello', 'Main Courses', 'A large Portobello mushroom filled with a savory stuffing and topped with seasoned herbs and breadcrumbs.'),
        makeComplimentaryItem('n1_m7', 'Grilled Chicken Breast', 'Main Courses', 'Tender chicken breast seasoned and grilled, usually served with vegetables, potatoes, or a light sauce.'),
        makeComplimentaryItem('n1_m8', 'Aromatic Chicken Saag', 'Main Courses', 'Chicken cooked in a flavorful Indian-style spinach sauce with aromatic spices and a creamy texture.'),
        makeComplimentaryItem('n1_d1', 'Key Lime Pie', 'Desserts', 'A refreshing pie made with tart Key lime juice and creamy filling on a sweet biscuit crust.'),
        makeComplimentaryItem('n1_d2', 'Royal Cheesecake', 'Desserts', 'A rich and creamy cheesecake with a smooth cheese filling and a sweet crust, often served with a fruit topping.'),
        makeComplimentaryItem('n1_d3', 'Boston Cream Pie', 'Desserts', 'A soft sponge cake layered with vanilla custard and finished with a smooth chocolate glaze.'),
        makeComplimentaryItem('n1_d4', 'Dark Chocolate Custard', 'Desserts', 'A rich, smooth chocolate dessert with a creamy custard texture and deep cocoa flavor.'),
        makeComplimentaryItem('n1_d5', 'Peanut-Caramel Bar', 'Desserts', 'A sweet dessert bar combining crunchy peanuts, chewy caramel, and a rich sweet base.'),
        makeComplimentaryItem('n1_d6', 'Ice Cream', 'Desserts', 'A cold and creamy frozen dessert available in selected flavors.'),
        makeComplimentaryItem('n1_d7', 'Artisan Cheese Plate', 'Desserts', 'A selection of assorted cheeses served with accompaniments such as crackers, fruit, or preserves.')
      ]),
      '2. A Taste of France': withPremiumSelections('n2', [
        makeComplimentaryItem('n2_a1', 'Iceberg Wedge Salad', 'Appetizers', 'A quarter wedge of crisp iceberg lettuce topped with creamy dressing and assorted garnishes.'),
        makeComplimentaryItem('n2_a2', 'Classic Caesar Salad', 'Appetizers', 'Fresh romaine lettuce tossed with Caesar dressing, Parmesan cheese, and crunchy croutons.'),
        makeComplimentaryItem('n2_a3', 'Creamy Butternut Squash Soup', 'Appetizers', 'A smooth soup made from roasted butternut squash, with a naturally sweet flavor and creamy consistency.'),
        makeComplimentaryItem('n2_a4', 'Baked French Onion Soup', 'Appetizers', 'A traditional French soup made with slowly caramelized onions in a rich broth, usually topped with toasted bread and melted cheese.'),
        makeComplimentaryItem('n2_a5', 'Escargots à la Bourguignonne', 'Appetizers', 'Snails baked in garlic butter, parsley, and herbs, creating a rich and savory French appetizer.'),
        makeComplimentaryItem('n2_a6', 'Crispy Buttermilk Calamari', 'Appetizers', 'Tender squid rings coated in seasoned buttermilk batter and fried until golden and crispy.'),
        makeComplimentaryItem('n2_m1', 'Fragrant Herb-Crusted Salmon', 'Main Courses', 'A salmon fillet topped with aromatic herbs and seasoning, cooked until tender and flaky.'),
        makeComplimentaryItem('n2_m2', 'Chicken Cordon Bleu', 'Main Courses', 'Chicken breast stuffed with ham and cheese, coated in breadcrumbs, and cooked until golden brown.'),
        makeComplimentaryItem('n2_m3', 'Classic Beef Bourguignon', 'Main Courses', 'A traditional French beef stew slowly braised with red wine, mushrooms, onions, and herbs until tender.'),
        makeComplimentaryItem('n2_m4', 'Roasted Beef Tenderloin', 'Main Courses', 'A premium, naturally tender cut of beef roasted and served with a savory sauce or accompanying vegetables.'),
        makeComplimentaryItem('n2_m5', 'Seafood Linguine', 'Main Courses', 'Linguine pasta combined with assorted seafood and tossed in a flavorful sauce, often with garlic, herbs, and tomatoes.'),
        makeComplimentaryItem('n2_m6', 'Spring Pea and Asparagus Risotto', 'Main Courses', 'Creamy Italian rice slowly cooked in broth with green peas and asparagus, creating a rich and delicate dish.'),
        makeComplimentaryItem('n2_m7', 'Curried Lamb Rogan Josh', 'Main Courses', 'A traditional Indian-inspired lamb curry slowly cooked with aromatic spices in a rich, flavorful sauce.'),
        makeComplimentaryItem('n2_d1', 'Warm Apple Crumble', 'Desserts', 'Baked apples topped with a buttery, crumbly mixture, usually served warm.'),
        makeComplimentaryItem('n2_d2', 'Crème Brûlée', 'Desserts', 'A smooth vanilla custard topped with a thin layer of caramelized sugar that cracks when tapped with a spoon.'),
        makeComplimentaryItem('n2_d3', 'Toasted Almond Cream Puffs', 'Desserts', 'Light pastry shells filled with creamy filling and finished with toasted almonds.'),
        makeComplimentaryItem('n2_d4', 'Cappuccino Chocolate Cake', 'Desserts', 'A soft chocolate cake combining rich cocoa flavor with the aroma and taste of coffee.'),
        makeComplimentaryItem('n2_d5', 'Dark Chocolate Chip Cookies', 'Desserts', 'Sweet, baked cookies filled with dark chocolate chips, offering a soft or slightly crunchy texture.'),
        makeComplimentaryItem('n2_d6', 'Ice Cream', 'Desserts', 'A cold and creamy frozen dessert available in selected flavors.'),
        makeComplimentaryItem('n2_d7', 'Artisan Cheese Plate', 'Desserts', 'A selection of assorted cheeses served with crackers, fruit, or other complementary accompaniments.')
      ]),
      '3. A Taste of Mexico': withPremiumSelections('n3', [
        makeComplimentaryItem('n3_a1', 'Caesar Salad', 'Appetizers', 'Crisp romaine lettuce tossed with creamy Caesar dressing, Parmesan cheese, and croutons.'),
        makeComplimentaryItem('n3_a2', 'Chilled Shrimp Cocktail', 'Appetizers', 'Chilled shrimp served with a tangy cocktail sauce, often accompanied by lemon.'),
        makeComplimentaryItem('n3_a3', 'Roasted Poblano Pepper Soup', 'Appetizers', 'A smooth soup made with roasted poblano peppers, offering a mild smoky flavor and gentle heat.'),
        makeComplimentaryItem('n3_a4', 'Tortilla Soup', 'Appetizers', 'A traditional Mexican-style soup made with a seasoned tomato-based broth, often topped with crispy tortilla strips.'),
        makeComplimentaryItem('n3_a5', 'Grilled Sweet Corn Cakes', 'Appetizers', 'Small savory cakes made with sweet corn, grilled or pan-cooked until golden and lightly crisp.'),
        makeComplimentaryItem('n3_a6', 'Escargots à la Bourguignonne', 'Appetizers', 'Snails baked in garlic butter, parsley, and herbs, served as a rich and savory appetizer.'),
        makeComplimentaryItem('n3_m1', 'Chili-Lime Crusted Salmon', 'Main Courses', 'Salmon coated with chili and lime seasoning, delivering a combination of mild heat and refreshing citrus flavor.'),
        makeComplimentaryItem('n3_m2', 'Grilled Chicken Breast', 'Main Courses', 'Seasoned chicken breast grilled until tender and juicy, usually served with vegetables or a side dish.'),
        makeComplimentaryItem('n3_m3', 'Pulled Pork Enchilada', 'Main Courses', 'Soft tortillas filled with slow-cooked shredded pork, covered with flavorful sauce and traditionally topped with cheese.'),
        makeComplimentaryItem('n3_m4', 'Carne Asada', 'Main Courses', 'Marinated beef grilled over high heat, sliced, and served with a savory seasoning that highlights its smoky flavor.'),
        makeComplimentaryItem('n3_m5', 'Spaghetti Bolognese', 'Main Courses', 'Spaghetti pasta served with a hearty ground-meat and tomato sauce seasoned with herbs.'),
        makeComplimentaryItem('n3_m6', 'Crunchy Chili-Crusted Tofu Tacos', 'Main Courses', 'Crispy tofu coated with chili seasoning and served in taco shells or tortillas with complementary toppings.'),
        makeComplimentaryItem('n3_m7', 'Butter Chicken', 'Main Courses', 'A popular Indian-style dish featuring tender chicken in a creamy tomato-based sauce with butter and aromatic spices.'),
        makeComplimentaryItem('n3_d1', 'Caramel Flan', 'Desserts', 'A smooth baked custard dessert topped with sweet golden caramel sauce.'),
        makeComplimentaryItem('n3_d2', 'Tres Leches', 'Desserts', 'A soft sponge cake soaked in three kinds of milk, creating a moist and creamy texture.'),
        makeComplimentaryItem('n3_d3', 'Warm Apple Cobbler', 'Desserts', 'Warm baked apples covered with a soft biscuit-like topping, often served with ice cream.'),
        makeComplimentaryItem('n3_d4', 'Coconut Layer Cake', 'Desserts', 'A soft layered cake filled or topped with coconut-flavored cream and shredded coconut.'),
        makeComplimentaryItem('n3_d5', 'Vegan Toffee Cheesecake', 'Desserts', 'A plant-based cheesecake-style dessert with a sweet, rich toffee flavor and creamy texture.'),
        makeComplimentaryItem('n3_d6', 'Ice Cream', 'Desserts', 'A cold and creamy frozen dessert available in selected flavors.'),
        makeComplimentaryItem('n3_d7', 'Artisan Cheese Plate', 'Desserts', 'An assortment of selected cheeses served with crackers, fruit, or preserves.')
      ]),
      '4. A Taste of Italy': withPremiumSelections('n4', [
        makeComplimentaryItem('n4_a1', 'Beef Carpaccio', 'Appetizers', 'Very thin slices of raw beef served chilled, traditionally accompanied by olive oil, lemon, Parmesan, and greens.'),
        makeComplimentaryItem('n4_a2', 'Italian Minestrone', 'Appetizers', 'A traditional Italian vegetable soup made with seasonal vegetables, beans, and sometimes pasta in a savory broth.'),
        makeComplimentaryItem('n4_a3', 'Garden Salad', 'Appetizers', 'A fresh combination of mixed greens and assorted vegetables, usually served with a choice of dressing.'),
        makeComplimentaryItem('n4_a4', 'Caesar Salad', 'Appetizers', 'Romaine lettuce tossed with Caesar dressing, Parmesan cheese, and crunchy croutons.'),
        makeComplimentaryItem('n4_a5', 'Crispy Parmesan Arancini', 'Appetizers', 'Italian rice balls filled with savory ingredients, coated in breadcrumbs, and fried until golden and crispy.'),
        makeComplimentaryItem('n4_a6', 'Golden Polenta Fries', 'Appetizers', 'Polenta made from ground cornmeal, shaped into fries, and cooked until golden and crispy outside.'),
        makeComplimentaryItem('n4_m1', 'Pan-Seared Fillet of Sole', 'Main Courses', 'A delicate white fish fillet cooked in a hot pan until lightly golden, with a tender and flaky texture.'),
        makeComplimentaryItem('n4_m2', 'Chicken Parmesan', 'Main Courses', 'Breaded chicken topped with tomato sauce and melted cheese, usually served with pasta.'),
        makeComplimentaryItem('n4_m3', 'Lasagna al Forno', 'Main Courses', 'Traditional baked Italian pasta layered with meat sauce, cheese, and creamy béchamel or other sauce.'),
        makeComplimentaryItem('n4_m4', 'New York Strip Steak', 'Main Courses', "A flavorful beef steak with a firm texture, cooked to the guest's requested doneness."),
        makeComplimentaryItem('n4_m5', 'Creamy Mushroom Risotto', 'Main Courses', 'Italian rice slowly cooked in broth with mushrooms, creating a creamy and rich dish.'),
        makeComplimentaryItem('n4_m6', 'Meatless Spaghetti Bolognese', 'Main Courses', 'Spaghetti served with a plant-based or vegetable-based alternative to traditional meat Bolognese sauce.'),
        makeComplimentaryItem('n4_m7', 'Grilled Chicken Breast', 'Main Courses', 'Seasoned chicken breast grilled until tender and juicy, served with suitable sides.'),
        makeComplimentaryItem('n4_m8', 'Spiced Lamb Kofta', 'Main Courses', 'Ground lamb mixed with aromatic herbs and spices, shaped into patties or skewers and grilled or cooked until tender.'),
        makeComplimentaryItem('n4_d1', 'Lemon Curd Tartlet', 'Desserts', 'A small pastry shell filled with smooth lemon curd, offering a sweet and refreshing citrus flavor.'),
        makeComplimentaryItem('n4_d2', 'Italian Chocolate-Hazelnut Cake', 'Desserts', 'A rich chocolate cake combined with hazelnut flavor, creating a smooth and nutty dessert.'),
        makeComplimentaryItem('n4_d3', 'Tiramisu', 'Desserts', 'A classic Italian dessert made with coffee-soaked ladyfingers layered with mascarpone cream and dusted with cocoa powder.'),
        makeComplimentaryItem('n4_d4', 'Coffee Pot de Crème', 'Desserts', 'A rich and silky French-style baked custard infused with coffee flavor.'),
        makeComplimentaryItem('n4_d5', 'Crumbly Oat and Berry Bar', 'Desserts', 'A sweet baked bar made with oats and berries, offering a combination of fruity flavor and crumbly texture.'),
        makeComplimentaryItem('n4_d6', 'Ice Cream', 'Desserts', 'A cold and creamy frozen dessert available in selected flavors.'),
        makeComplimentaryItem('n4_d7', 'Artisan Cheese Plate', 'Desserts', 'A selection of assorted cheeses served with crackers, fruit, or preserves.')
      ]),
      '5. A Taste of the Caribbean': withPremiumSelections('n5', [
        makeComplimentaryItem('n5_a1', 'Tofu and Avocado Salad', 'Appetizers', 'A refreshing salad combining soft tofu and creamy avocado with fresh vegetables and a light dressing.'),
        makeComplimentaryItem('n5_a2', 'Green Lentil Soup', 'Appetizers', 'A hearty soup made with green lentils, vegetables, and herbs, offering a mild earthy flavor.'),
        makeComplimentaryItem('n5_a3', 'Baked French Onion Soup', 'Appetizers', 'Caramelized onions cooked in a rich broth, usually topped with toasted bread and melted cheese.'),
        makeComplimentaryItem('n5_a4', 'Caesar Salad', 'Appetizers', 'Crisp romaine lettuce with Caesar dressing, Parmesan cheese, and crunchy croutons.'),
        makeComplimentaryItem('n5_a5', 'Asian-Style Pork Bao Tacos', 'Appetizers', 'Soft bao-style buns filled with seasoned pork and Asian-inspired toppings and sauces.'),
        makeComplimentaryItem('n5_a6', 'Crispy Coconut Jumbo Shrimp', 'Appetizers', 'Large shrimp coated in a crispy coconut-breadcrumb mixture and fried until golden, often served with a dipping sauce.'),
        makeComplimentaryItem('n5_m1', 'Garlic-Herb Buttered Tiger Shrimp', 'Main Courses', 'Large tiger shrimp cooked with butter, garlic, and herbs, creating a rich and savory seafood dish.'),
        makeComplimentaryItem('n5_m2', 'Caribbean-Style Chicken', 'Main Courses', 'Chicken seasoned with Caribbean-inspired spices and herbs, cooked until tender and full of flavor.'),
        makeComplimentaryItem('n5_m3', 'Jerk Seasoned Pork Chop', 'Main Courses', "A pork chop marinated with Jamaican-style jerk seasoning, known for its combination of spices, heat, and aromatic herbs."),
        makeComplimentaryItem('n5_m4', 'New York Strip Steak', 'Main Courses', "A flavorful beef steak with a firm texture, grilled or seared to the guest's preferred doneness."),
        makeComplimentaryItem('n5_m5', 'Pesto Tagliatelle', 'Main Courses', 'Flat ribbon-shaped pasta tossed with pesto sauce, traditionally made from basil, garlic, olive oil, cheese, and nuts.'),
        makeComplimentaryItem('n5_m6', 'Stuffed Grilled Eggplant', 'Main Courses', 'Eggplant filled with a savory vegetable or other stuffing, then grilled or baked until tender.'),
        makeComplimentaryItem('n5_m7', 'Rustic Chicken Korma', 'Main Courses', 'Tender chicken cooked in a rich, mildly spiced sauce, traditionally prepared with cream, yogurt, nuts, or aromatic spices.'),
        makeComplimentaryItem('n5_d1', 'Pineapple Sunshine Cake', 'Desserts', 'A soft cake featuring sweet pineapple flavor, often finished with a light frosting or fruit topping.'),
        makeComplimentaryItem('n5_d2', 'Carrot Cake', 'Desserts', 'A moist cake made with grated carrots and warm spices, commonly topped with cream cheese frosting.'),
        makeComplimentaryItem('n5_d3', 'Royal Chocolate Cake', 'Desserts', 'A rich and indulgent chocolate cake with a soft texture and deep chocolate flavor.'),
        makeComplimentaryItem('n5_d4', 'Warm Blueberry Cobbler', 'Desserts', 'Baked blueberries topped with a soft biscuit-like crust, usually served warm.'),
        makeComplimentaryItem('n5_d5', 'Chocolate Brownie', 'Desserts', 'A dense and moist chocolate dessert with a rich cocoa flavor, sometimes containing nuts or chocolate pieces.'),
        makeComplimentaryItem('n5_d6', 'Ice Cream', 'Desserts', 'A cold and creamy frozen dessert available in selected flavors.'),
        makeComplimentaryItem('n5_d7', 'Artisan Cheese Plate', 'Desserts', 'A selection of assorted cheeses served with crackers, fruit, or preserves.')
      ]),
      '6. A Taste of Asia': withPremiumSelections('n6', [
        makeComplimentaryItem('n6_a1', 'Salmon Gravlax', 'Appetizers', 'Thin slices of salmon cured with salt, sugar, and dill, served chilled with a delicate and slightly salty flavor.'),
        makeComplimentaryItem('n6_a2', 'Chilled Shrimp Cocktail', 'Appetizers', 'Chilled shrimp served with a tangy cocktail sauce and often accompanied by lemon.'),
        makeComplimentaryItem('n6_a3', 'Tom Yum Soup', 'Appetizers', 'A popular Thai soup known for its hot and sour flavor, traditionally prepared with lemongrass, lime, chili, and herbs.'),
        makeComplimentaryItem('n6_a4', 'Caesar Salad', 'Appetizers', 'Fresh romaine lettuce tossed with creamy Caesar dressing, Parmesan cheese, and crunchy croutons.'),
        makeComplimentaryItem('n6_a5', 'Spring Rolls', 'Appetizers', 'Thin wrappers filled with vegetables and sometimes meat or seafood, served fresh or fried depending on preparation.'),
        makeComplimentaryItem('n6_a6', 'Pan-Seared Dumplings', 'Appetizers', 'Small dough-wrapped parcels filled with seasoned meat or vegetables, pan-seared until golden on the bottom.'),
        makeComplimentaryItem('n6_m1', 'Salmon Teriyaki', 'Main Courses', 'Salmon cooked and glazed with Japanese-style teriyaki sauce, a sweet and savory mixture commonly made with soy sauce.'),
        makeComplimentaryItem('n6_m2', 'Kung Pao Chicken', 'Main Courses', 'A Chinese-style stir-fried chicken dish with peanuts, vegetables, and a savory, spicy sauce.'),
        makeComplimentaryItem('n6_m3', 'New York Strip Steak', 'Main Courses', "A flavorful cut of beef grilled or seared to the guest's preferred level of doneness."),
        makeComplimentaryItem('n6_m4', 'Sweet and Sour Pork', 'Main Courses', 'Pieces of pork cooked in a sweet and tangy sauce, commonly combined with pineapple, peppers, and onions.'),
        makeComplimentaryItem('n6_m5', 'Shrimp Pad Thai', 'Main Courses', 'Thai rice noodles stir-fried with shrimp, egg, and a sweet, sour, and savory sauce, often served with peanuts and lime.'),
        makeComplimentaryItem('n6_m6', 'Stir-Fried Vegetables', 'Main Courses', 'A colorful combination of vegetables quickly cooked over high heat with seasoning or a light sauce.'),
        makeComplimentaryItem('n6_m7', 'Grilled Chicken Breast', 'Main Courses', 'Seasoned chicken breast grilled until tender and juicy, usually served with vegetables or other sides.'),
        makeComplimentaryItem('n6_m8', 'Chicken Biryani', 'Main Courses', 'An aromatic rice dish cooked with chicken, fragrant spices, and herbs, traditionally layered or combined during cooking.'),
        makeComplimentaryItem('n6_d1', 'Matcha Passion Fruit Cake', 'Desserts', 'A cake combining the earthy flavor of Japanese green tea with the sweet and tangy taste of passion fruit.'),
        makeComplimentaryItem('n6_d2', 'Royal Chocolate Cake', 'Desserts', 'A rich chocolate dessert with a soft cake texture and deep cocoa flavor.'),
        makeComplimentaryItem('n6_d3', 'Banh Flan', 'Desserts', 'A Vietnamese-style caramel custard dessert with a smooth, delicate texture and sweet caramel topping.'),
        makeComplimentaryItem('n6_d4', 'Mango Tapioca Pearl', 'Desserts', 'A sweet dessert made with mango and small tapioca pearls, often combined with coconut milk or a creamy base.'),
        makeComplimentaryItem('n6_d5', 'Lychee Tart', 'Desserts', 'A pastry tart featuring sweet and fragrant lychee fruit, usually combined with a creamy filling.'),
        makeComplimentaryItem('n6_d6', 'Ice Cream', 'Desserts', 'A cold and creamy frozen dessert available in selected flavors.'),
        makeComplimentaryItem('n6_d7', 'Artisan Cheese Plate', 'Desserts', 'A selection of assorted cheeses served with crackers, fruit, or preserves.')
      ]),
      '7. The Royal Night': withPremiumSelections('n7', [
        makeComplimentaryItem('n7_a1', 'Avocado and Melon Salad', 'Appetizers', 'A refreshing combination of creamy avocado and sweet melon, often served with greens and a light dressing.'),
        makeComplimentaryItem('n7_a2', 'Caesar Salad', 'Appetizers', 'Crisp romaine lettuce tossed with Caesar dressing, Parmesan cheese, and crunchy croutons.'),
        makeComplimentaryItem('n7_a3', 'Chilled Shrimp Cocktail', 'Appetizers', 'Chilled shrimp served with a tangy cocktail sauce, usually accompanied by lemon.'),
        makeComplimentaryItem('n7_a4', 'Escargots à la Bourguignonne', 'Appetizers', 'Snails baked in garlic butter, parsley, and herbs, offering a rich and savory flavor.'),
        makeComplimentaryItem('n7_a5', 'Baked French Onion Soup', 'Appetizers', 'A classic onion soup made with caramelized onions and rich broth, usually finished with toasted bread and melted cheese.'),
        makeComplimentaryItem('n7_a6', 'Vidalia Onion Tart', 'Appetizers', 'A savory pastry tart filled with sweet Vidalia onions, often combined with cream, cheese, or herbs.'),
        makeComplimentaryItem('n7_m1', 'Lemon-Butter Baked Cod', 'Main Courses', 'A mild and flaky cod fillet baked with lemon and butter, creating a light and delicate seafood dish.'),
        makeComplimentaryItem('n7_m2', 'Cheese Tortellini', 'Main Courses', 'Ring-shaped pasta filled with cheese, served with a complementary sauce such as cream, tomato, or butter sauce.'),
        makeComplimentaryItem('n7_m3', 'Chicken Marsala', 'Main Courses', 'Chicken cooked in a savory Marsala wine sauce, commonly prepared with mushrooms.'),
        makeComplimentaryItem('n7_m4', 'Stuffed Red Bell Pepper', 'Main Courses', 'A red bell pepper filled with a seasoned mixture, which may include rice, vegetables, meat, or cheese.'),
        makeComplimentaryItem('n7_m5', 'New York Strip Steak', 'Main Courses', "A flavorful beef steak with a firm texture, prepared to the guest's requested doneness."),
        makeComplimentaryItem('n7_m6', 'Grilled Chicken Breast', 'Main Courses', 'Seasoned chicken breast grilled until tender and juicy, usually served with vegetables or a side dish.'),
        makeComplimentaryItem('n7_m7', 'Maine Lobster Tail', 'Main Courses', 'A premium lobster tail with sweet, delicate meat, commonly steamed or broiled and served with melted butter.'),
        makeComplimentaryItem('n7_m8', 'Spicy Shrimp Jalfrezi', 'Main Courses', 'Shrimp cooked in a spicy Indian-style sauce with peppers, onions, tomatoes, and aromatic spices.'),
        makeComplimentaryItem('n7_d1', 'Baked Alaska', 'Desserts', 'A classic dessert consisting of cake and ice cream covered with a layer of meringue, traditionally browned on the outside.'),
        makeComplimentaryItem('n7_d2', 'Warm Chocolate Cake', 'Desserts', 'A soft and rich chocolate cake served warm, sometimes with a gooey chocolate center.'),
        makeComplimentaryItem('n7_d3', 'Strawberry Shortcake', 'Desserts', 'A light cake or biscuit layered with fresh strawberries and whipped cream.'),
        makeComplimentaryItem('n7_d4', 'Red Velvet Cake', 'Desserts', 'A soft, mildly chocolate-flavored red cake commonly layered with smooth cream cheese frosting.'),
        makeComplimentaryItem('n7_d5', 'Banana-Cocoa Custard', 'Desserts', 'A creamy custard dessert combining the sweet flavor of banana with rich cocoa or chocolate.'),
        makeComplimentaryItem('n7_d6', 'Ice Cream', 'Desserts', 'A cold and creamy frozen dessert available in selected flavors.'),
        makeComplimentaryItem('n7_d7', 'Artisan Cheese Plate', 'Desserts', 'A selection of assorted cheeses served with crackers, fruit, or preserves.')
      ]),
      '8. Bon Voyage': withPremiumSelections('n8', [
        makeComplimentaryItem('n8_a1', 'Mediterranean Tapas Medley', 'Appetizers', 'A selection of small Mediterranean-style appetizers, which may include olives, vegetables, cheeses, and other savory bites.'),
        makeComplimentaryItem('n8_a2', 'Pan-Seared Asparagus', 'Appetizers', 'Fresh asparagus cooked in a hot pan until tender with a lightly browned exterior, usually seasoned with salt, pepper, or garlic.'),
        makeComplimentaryItem('n8_a3', 'Chilled Shrimp Cocktail', 'Appetizers', 'Chilled shrimp served with a tangy cocktail sauce, often accompanied by lemon.'),
        makeComplimentaryItem('n8_a4', 'Baked French Onion Soup', 'Appetizers', 'Caramelized onions simmered in a rich broth, traditionally topped with toasted bread and melted cheese.'),
        makeComplimentaryItem('n8_a5', 'Caesar Salad', 'Appetizers', 'Romaine lettuce tossed with Caesar dressing, Parmesan cheese, and crunchy croutons.'),
        makeComplimentaryItem('n8_a6', 'Seafood Cake', 'Appetizers', 'A savory cake made from mixed seafood, shaped and cooked until golden, often served with a complementary sauce.'),
        makeComplimentaryItem('n8_m1', 'Pecan Crusted Salmon', 'Main Courses', 'A salmon fillet coated with chopped pecans and seasoning, creating a crunchy nutty crust with tender fish inside.'),
        makeComplimentaryItem('n8_m2', 'Autumn Turkey Dinner', 'Main Courses', 'Roasted turkey served with traditional seasonal accompaniments, which may include stuffing, vegetables, gravy, or cranberry sauce.'),
        makeComplimentaryItem('n8_m3', 'Braised Lamb', 'Main Courses', 'Lamb slowly cooked in liquid with herbs and seasonings until tender and flavorful.'),
        makeComplimentaryItem('n8_m4', 'Grilled Steak', 'Main Courses', "A cut of beef seasoned and grilled to the guest's requested doneness, served with a sauce or accompanying sides."),
        makeComplimentaryItem('n8_m5', 'Spaghetti Bolognese', 'Main Courses', 'Spaghetti pasta topped with a rich ground-meat and tomato sauce seasoned with herbs.'),
        makeComplimentaryItem('n8_m6', 'Vegetable and Greek Moussaka', 'Main Courses', 'A Greek-inspired baked layered dish featuring vegetables, commonly eggplant, tomato sauce, and a creamy topping.'),
        makeComplimentaryItem('n8_m7', 'Grilled Chicken Breast', 'Main Courses', 'Seasoned chicken breast grilled until tender and juicy, usually served with vegetables or potatoes.'),
        makeComplimentaryItem('n8_m8', 'Chicken Chettinad', 'Main Courses', 'A South Indian-style chicken curry known for its bold spices, aromatic seasoning, and rich, flavorful sauce.'),
        makeComplimentaryItem('n8_d1', 'Warm Apple Cobbler', 'Desserts', 'Baked apples topped with a soft biscuit-like crust, usually served warm and sometimes accompanied by ice cream.'),
        makeComplimentaryItem('n8_d2', 'Crema Catalana', 'Desserts', 'A traditional Spanish custard dessert flavored with citrus and cinnamon, topped with a thin layer of caramelized sugar.'),
        makeComplimentaryItem('n8_d3', 'Dark Chocolate Brownie', 'Desserts', 'A dense and rich chocolate dessert with an intense cocoa flavor and a moist texture.'),
        makeComplimentaryItem('n8_d4', 'Layered Peach Trifle', 'Desserts', 'A layered dessert combining peaches, cake pieces, and creamy custard or whipped cream.'),
        makeComplimentaryItem('n8_d5', 'Black Forest Tart', 'Desserts', 'A chocolate-based tart inspired by Black Forest cake, traditionally combining chocolate, cherries, and cream.'),
        makeComplimentaryItem('n8_d6', 'Ice Cream', 'Desserts', 'A cold and creamy frozen dessert available in selected flavors.'),
        makeComplimentaryItem('n8_d7', 'Artisan Cheese Plate', 'Desserts', 'A selection of assorted cheeses served with crackers, fruit, or preserves.')
      ])
    };

    function loadDefaultGratuity() {
      try {
        const v = parseFloat(localStorage.getItem(STORAGE_DEFAULT_GRAT_KEY) || '18');
        return Number.isFinite(v) && v >= 0 && v <= 50 ? v : 18;
      } catch {
        return 18;
      }
    }

    function createDefaultState() {
      const defGrat = loadDefaultGratuity();
      return {
        activeTableId: 't1',
        activeCategory: 'All',
        tables: [
          {
            id: 't1',
            name: 'Table 1',
            occasion: '',
            notes: '',
            discountPercent: 0,
            gratuityPercent: defGrat,
            activeSeatId: 's1',
            seats: [
              { id: 's1', label: 'Seat 1', guestName: 'Guest 1', orders: [] },
              { id: 's2', label: 'Seat 2', guestName: 'Guest 2', orders: [] }
            ]
          }
        ]
      };
    }

    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function formatMoney(num) {
      return '$' + (Number(num) || 0).toFixed(2);
    }

    let appState = loadAppState();
    let menuNights = loadMenuNights();
    let activeNight = loadActiveNight();
    let menuItems = menuNights[activeNight] || [];
    let orderHistory = loadHistory();
    let editingMenuId = null;
    let draftMenuPhoto = '';

    function loadAppState() {
      const defGrat = loadDefaultGratuity();
      try {
        const raw = localStorage.getItem(STORAGE_STATE_KEY);
        if (!raw) return createDefaultState();
        const parsed = JSON.parse(raw);
        if (!Array.isArray(parsed.tables) || !parsed.tables.length) return createDefaultState();
        parsed.tables.forEach((t, idx) => {
          t.name = t.name || `Table ${idx + 1}`;
          t.occasion = t.occasion || '';
          t.notes = t.notes || '';
          t.discountPercent = Number(t.discountPercent) || 0;
          t.gratuityPercent = Number.isFinite(Number(t.gratuityPercent)) ? Number(t.gratuityPercent) : defGrat;
          if (!Array.isArray(t.seats) || !t.seats.length) {
            t.seats = [{ id: 's1', label: 'Seat 1', guestName: 'Guest 1', orders: [] }];
          }
          t.seats.forEach((s, sIdx) => {
            s.label = s.label || `Seat ${sIdx + 1}`;
            s.guestName = s.guestName || `Guest ${sIdx + 1}`;
            s.orders = Array.isArray(s.orders) ? s.orders : [];
          });
          if (!t.seats.some(s => s.id === t.activeSeatId)) t.activeSeatId = t.seats[0].id;
        });
        if (!parsed.tables.some(t => t.id === parsed.activeTableId)) parsed.activeTableId = parsed.tables[0].id;
        parsed.activeCategory = parsed.activeCategory || 'All';
        return parsed;
      } catch {
        return createDefaultState();
      }
    }

    function saveAppState() {
      try { localStorage.setItem(STORAGE_STATE_KEY, JSON.stringify(appState)); } catch {}
    }

    function loadMenuNights() {
      try {
        const raw = localStorage.getItem(STORAGE_MENU_NIGHTS_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && typeof parsed === 'object' && Object.keys(parsed).length >= 8 && parsed['1. Welcome Aboard']) return parsed;
        }
      } catch {}
      return JSON.parse(JSON.stringify(DEFAULT_MENU_NIGHTS));
    }

    function loadActiveNight() {
      try {
        const saved = localStorage.getItem(STORAGE_ACTIVE_NIGHT_KEY);
        if (saved && menuNights[saved]) return saved;
      } catch {}
      return Object.keys(menuNights)[0] || '1. Welcome Aboard';
    }

    function saveMenu() {
      menuNights[activeNight] = menuItems;
      try {
        localStorage.setItem(STORAGE_MENU_NIGHTS_KEY, JSON.stringify(menuNights));
        localStorage.setItem(STORAGE_ACTIVE_NIGHT_KEY, activeNight);
        localStorage.setItem(STORAGE_MENU_KEY, JSON.stringify(menuItems));
      } catch {}
    }

    function switchMenuNight(nightName) {
      if (!nightName || !menuNights[nightName]) return;
      activeNight = nightName;
      menuItems = menuNights[activeNight];
      appState.activeCategory = 'All';
      saveMenu();
      saveAppState();
      renderMenu();
      if (document.getElementById('modalBackdrop')?.classList.contains('flex') &&
          document.getElementById('modalTitle')?.textContent === 'Manage Menu') {
        renderMenuModalContent();
      }
      showToast(`Switched menu to ${activeNight}`);
    }

    function addMenuNight() {
      const input = document.getElementById('newNightName');
      const name = (input?.value || '').trim();
      if (!name) {
        showToast('Enter a theme night name (e.g., French Night).');
        return;
      }
      if (!menuNights[name]) {
        menuNights[name] = [];
      }
      if (input) input.value = '';
      switchMenuNight(name);
    }

    function loadHistory() {
      try {
        const raw = localStorage.getItem(STORAGE_HISTORY_KEY);
        const parsed = raw ? JSON.parse(raw) : [];
        return Array.isArray(parsed) ? parsed : [];
      } catch {
        return [];
      }
    }

    function saveHistory() {
      try { localStorage.setItem(STORAGE_HISTORY_KEY, JSON.stringify(orderHistory)); } catch {}
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.remove('hidden');
      clearTimeout(showToast._timer);
      showToast._timer = setTimeout(() => el.classList.add('hidden'), 2400);
    }

    function getActiveTable() {
      return appState.tables.find(t => t.id === appState.activeTableId) || appState.tables[0];
    }

    function getActiveSeat(table = getActiveTable()) {
      return table.seats.find(s => s.id === table.activeSeatId) || table.seats[0];
    }

    function openModal(title, html) {
      document.getElementById('modalTitle').textContent = title;
      document.getElementById('modalBody').innerHTML = html;
      const backdrop = document.getElementById('modalBackdrop');
      backdrop.classList.remove('hidden');
      backdrop.classList.add('flex');
    }

    function closeModal() {
      const backdrop = document.getElementById('modalBackdrop');
      backdrop.classList.add('hidden');
      backdrop.classList.remove('flex');
    }

    function addTable() {
      const id = 't' + Date.now();
      const num = appState.tables.length + 1;
      const defGrat = loadDefaultGratuity();
      appState.tables.push({
        id,
        name: `Table ${num}`,
        occasion: '',
        notes: '',
        discountPercent: 0,
        gratuityPercent: defGrat,
        activeSeatId: 's1',
        seats: [
          { id: 's1', label: 'Seat 1', guestName: 'Guest 1', orders: [] },
          { id: 's2', label: 'Seat 2', guestName: 'Guest 2', orders: [] }
        ]
      });
      appState.activeTableId = id;
      saveAppState();
      renderAll();
      showToast(`Added Table ${num}`);
    }

    function removeActiveTable() {
      if (appState.tables.length <= 1) {
        showToast('At least one table must remain.');
        return;
      }
      const idx = appState.tables.findIndex(t => t.id === appState.activeTableId);
      const removed = appState.tables[idx];
      appState.tables.splice(idx, 1);
      appState.activeTableId = appState.tables[Math.max(0, idx - 1)].id;
      saveAppState();
      renderAll();
      showToast(`Removed ${removed.name}`);
    }

    function renameActiveTable() {
      const table = getActiveTable();
      openModal('Rename Table', `
        <div class="space-y-3">
          <input id="renameTableInput" type="text" value="${escapeHtml(table.name)}" onkeydown="if(event.key==='Enter')confirmRenameTable()" class="w-full px-3 py-2 rounded-xl bg-parchment border border-brass/35 text-ink focus:outline-none focus:border-brass" />
          <div class="flex justify-end gap-2">
            <button type="button" onclick="closeModal()" class="px-3 py-2 rounded-xl bg-card border border-white/15 text-xs">Cancel</button>
            <button type="button" onclick="confirmRenameTable()" class="px-4 py-2 rounded-xl bg-brass text-slateNavy font-bold text-xs cursor-pointer">Save</button>
          </div>
        </div>
      `);
      setTimeout(() => document.getElementById('renameTableInput')?.focus(), 50);
    }

    function confirmRenameTable() {
      const val = (document.getElementById('renameTableInput')?.value || '').trim();
      if (!val) return;
      const table = getActiveTable();
      table.name = val;
      saveAppState();
      closeModal();
      renderAll();
      showToast(`Renamed to ${val}`);
    }

    function updateActiveTableName(val) {
      const table = getActiveTable();
      table.name = val;
      saveAppState();
      const displayName = (table.name || '').trim() || 'Untitled Table';
      const titleEl = document.getElementById('activeTableTitle');
      const labelEl = document.getElementById('tableNotesLabel');
      if (titleEl) titleEl.textContent = displayName;
      if (labelEl) labelEl.textContent = displayName;
      renderTableTabsOnly();
      renderSummary();
    }

    function selectTable(id) {
      appState.activeTableId = id;
      saveAppState();
      renderAll();
    }

    function addSeat() {
      const table = getActiveTable();
      const num = table.seats.length + 1;
      const id = 's' + Date.now();
      table.seats.push({ id, label: `Seat ${num}`, guestName: `Guest ${num}`, orders: [] });
      table.activeSeatId = id;
      saveAppState();
      renderAll();
    }

    function removeSeat(seatId) {
      const table = getActiveTable();
      if (table.seats.length <= 1) {
        showToast('At least one seat must remain.');
        return;
      }
      const targetId = seatId || table.activeSeatId;
      const idx = table.seats.findIndex(s => s.id === targetId);
      if (idx === -1) return;
      const removed = table.seats[idx];
      table.seats.splice(idx, 1);
      if (table.activeSeatId === targetId) {
        table.activeSeatId = table.seats[Math.max(0, idx - 1)].id;
      }
      saveAppState();
      renderAll();
      showToast(`Removed ${removed.label}`);
    }

    function selectSeat(seatId) {
      const table = getActiveTable();
      table.activeSeatId = seatId;
      saveAppState();
      renderSeats();
      renderSummary();
    }

    function updateGuestName(seatId, guestName) {
      const table = getActiveTable();
      const seat = table.seats.find(s => s.id === seatId);
      if (!seat) return;
      seat.guestName = guestName;
      saveAppState();
      renderSummary();
    }

    function updateSeatLabel(seatId, label) {
      const table = getActiveTable();
      const seat = table.seats.find(s => s.id === seatId);
      if (!seat) return;
      seat.label = label;
      saveAppState();
      const sub = document.getElementById('activeSeatSubtitle');
      if (sub && table.activeSeatId === seatId) {
        const displayLabel = (seat.label || '').trim() || 'Seat';
        sub.textContent = `Active Seat: ${displayLabel} (${seat.guestName || 'Guest'})`;
      }
      renderSummary();
    }

    function updateTableOccasion(occasion) {
      const table = getActiveTable();
      const customInput = document.getElementById('tableOccasionCustomInput');
      if (occasion === '__custom__') {
        if (customInput) {
          customInput.classList.remove('hidden');
          customInput.value = table.occasion && !['Birthday', 'Anniversary', 'Honeymoon', 'Celebration'].includes(table.occasion) ? table.occasion : '';
          customInput.focus();
          table.occasion = customInput.value.trim();
        }
      } else {
        if (customInput) {
          customInput.classList.add('hidden');
          customInput.value = '';
        }
        table.occasion = occasion || '';
      }
      saveAppState();
      renderTableTabsOnly();
      renderSummary();
    }

    function updateCustomTableOccasion(val) {
      const table = getActiveTable();
      table.occasion = (val || '').trim();
      saveAppState();
      renderTableTabsOnly();
      renderSummary();
    }

    function updateTableNotes(notes) {
      const table = getActiveTable();
      table.notes = notes;
      saveAppState();
      renderSummary();
    }

    function updateTableDiscount(val) {
      const table = getActiveTable();
      table.discountPercent = Math.max(0, Math.min(100, Number(val) || 0));
      saveAppState();
      renderSummary();
    }

    function setTableGratuityPercent(val) {
      const table = getActiveTable();
      const num = Math.max(0, Math.min(50, Number(val) || 0));
      table.gratuityPercent = num;
      saveAppState();
      renderSummary();
    }

    function addOrderItem(menuId, qty = 1) {
      const item = menuItems.find(m => m.id === menuId);
      if (!item) return;
      const table = getActiveTable();
      const seat = getActiveSeat(table);
      const safeQty = Math.max(1, Math.min(50, Number(qty) || 1));
      const createdOrders = [];

      for (let i = 0; i < safeQty; i++) {
        const newOrder = {
          uid: 'o_' + Date.now() + '_' + i + '_' + Math.random().toString(36).slice(2, 6),
          menuId: item.id,
          name: item.name,
          price: Number(item.price) || 0,
          note: '',
          served: false,
          servedAtGuest: false
        };
        seat.orders.push(newOrder);
        createdOrders.push(newOrder);
      }

      saveAppState();
      renderSeats();
      renderMenu();
      renderSummary();
      showToast(`Added ${safeQty}x ${item.name} to ${seat.label}`);

      const uidsAttr = encodeURIComponent(JSON.stringify(createdOrders.map(o => o.uid)));
      openModal(`Quick Note — ${item.name}`, `
        <div class="space-y-3">
          <div class="text-xs text-muted">Added to <span class="font-bold text-brassSoft">${escapeHtml(table.name)} • ${escapeHtml(seat.label)} (${escapeHtml(seat.guestName)})</span></div>
          <div class="flex items-center justify-between gap-3 p-2.5 rounded-xl bg-parchment border border-white/10">
            <span class="text-xs font-bold text-ink">Quantity</span>
            <div class="flex items-center gap-2">
              <button type="button" onclick="adjustQuickNoteQty('${escapeHtml(item.id)}', '${uidsAttr}', -1)" class="w-8 h-8 rounded-lg bg-card border border-white/15 text-sm font-extrabold cursor-pointer">-</button>
              <input
                id="quickNoteQtyInput"
                type="number"
                min="1"
                max="50"
                step="1"
                value="${safeQty}"
                onchange="setQuickNoteQty('${escapeHtml(item.id)}', '${uidsAttr}', this.value)"
                class="w-16 px-2 py-1 text-center rounded-lg bg-card border border-brass/40 text-sm font-extrabold text-brassSoft focus:outline-none focus:border-brass"
              />
              <button type="button" onclick="adjustQuickNoteQty('${escapeHtml(item.id)}', '${uidsAttr}', 1)" class="w-8 h-8 rounded-lg bg-card border border-white/15 text-sm font-extrabold cursor-pointer">+</button>
            </div>
          </div>
          <input id="quickNoteInput" type="text" placeholder="e.g., No onions, medium rare, dressing on side..." class="w-full px-3 py-2 rounded-xl bg-parchment border border-brass/35 text-sm text-ink placeholder:text-muted focus:outline-none focus:border-brass" />
          <div class="flex flex-wrap justify-end gap-2">
            <button type="button" onclick="closeModal()" class="px-3.5 py-2 rounded-xl bg-card border border-white/15 text-xs font-semibold cursor-pointer">Skip (No Note)</button>
            <button type="button" data-uids="${uidsAttr}" onclick="saveQuickNoteBatch(this.dataset.uids)" class="px-4 py-2 rounded-xl bg-brass text-slateNavy text-xs font-extrabold cursor-pointer">Save Qty & Note</button>
          </div>
        </div>
      `);
      setTimeout(() => document.getElementById('quickNoteInput')?.focus(), 50);
    }

    function adjustQuickNoteQty(menuId, encodedUids, delta) {
      let uids = [];
      try { uids = JSON.parse(decodeURIComponent(encodedUids)); } catch { uids = []; }
      const table = getActiveTable();
      const seat = getActiveSeat(table);
      const item = menuItems.find(m => m.id === menuId);
      if (!item) return;

      if (delta > 0) {
        const newOrder = {
          uid: 'o_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
          menuId: item.id,
          name: item.name,
          price: Number(item.price) || 0,
          note: '',
          served: false,
          servedAtGuest: false
        };
        seat.orders.push(newOrder);
        uids.push(newOrder.uid);
      } else if (uids.length > 1) {
        const removedUid = uids.pop();
        seat.orders = seat.orders.filter(o => o.uid !== removedUid);
      }

      saveAppState();
      renderSeats();
      renderMenu();
      renderSummary();

      const inputEl = document.getElementById('quickNoteQtyInput');
      if (inputEl && document.activeElement !== inputEl) inputEl.value = String(uids.length);
      const nextAttr = encodeURIComponent(JSON.stringify(uids));
      document.querySelectorAll('#modalBody [data-uids]').forEach(btn => {
        btn.dataset.uids = nextAttr;
      });
    }

    function setQuickNoteQty(menuId, encodedUids, nextQtyRaw) {
      let uids = [];
      try { uids = JSON.parse(decodeURIComponent(encodedUids)); } catch { uids = []; }
      const targetQty = Math.max(1, Math.min(50, Math.floor(Number(nextQtyRaw) || 1)));
      const table = getActiveTable();
      const seat = getActiveSeat(table);
      const item = menuItems.find(m => m.id === menuId);
      if (!item) return;

      while (uids.length < targetQty) {
        const newOrder = {
          uid: 'o_' + Date.now() + '_' + uids.length + '_' + Math.random().toString(36).slice(2, 6),
          menuId: item.id,
          name: item.name,
          price: Number(item.price) || 0,
          note: '',
          served: false,
          servedAtGuest: false
        };
        seat.orders.push(newOrder);
        uids.push(newOrder.uid);
      }

      while (uids.length > targetQty) {
        const removedUid = uids.pop();
        seat.orders = seat.orders.filter(o => o.uid !== removedUid);
      }

      saveAppState();
      renderSeats();
      renderMenu();
      renderSummary();

      const inputEl = document.getElementById('quickNoteQtyInput');
      if (inputEl) inputEl.value = String(uids.length);
      const nextAttr = encodeURIComponent(JSON.stringify(uids));
      document.querySelectorAll('#modalBody [data-uids]').forEach(btn => {
        btn.dataset.uids = nextAttr;
      });
    }

    function saveQuickNoteBatch(encodedUids) {
      let uids = [];
      try { uids = JSON.parse(decodeURIComponent(encodedUids)); } catch { uids = []; }
      const val = (document.getElementById('quickNoteInput')?.value || '').trim();
      if (val && uids.length) {
        uids.forEach(uid => updateOrderNote(uid, val));
        showToast(`Saved note for ${uids.length} item${uids.length === 1 ? '' : 's'}!`);
      }
      renderSummary();
      closeModal();
    }

    function adjustItemQty(menuId, delta) {
      const table = getActiveTable();
      const seat = getActiveSeat(table);
      if (delta > 0) return addOrderItem(menuId, 1);
      const idx = seat.orders.findIndex(o => o.menuId === menuId);
      if (idx !== -1) {
        seat.orders.splice(idx, 1);
        saveAppState();
        renderSeats();
        renderMenu();
        renderSummary();
      }
    }

    function adjustOrderUidQty(menuId, uid, delta) {
      const table = getActiveTable();
      const seat = getActiveSeat(table);
      if (delta > 0) {
        const source = seat.orders.find(o => o.uid === uid);
        const item = menuItems.find(m => m.id === menuId);
        if (!item) return;
        seat.orders.push({
          uid: 'o_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
          menuId: item.id,
          name: item.name,
          price: Number(item.price) || 0,
          note: source?.note || '',
          served: false,
          servedAtGuest: false
        });
      } else {
        seat.orders = seat.orders.filter(o => o.uid !== uid);
      }
      saveAppState();
      renderSeats();
      renderMenu();
      renderSummary();
    }

    function updateOrderNote(uid, note) {
      const table = getActiveTable();
      for (const s of table.seats) {
        const found = s.orders.find(o => o.uid === uid);
        if (found) {
          found.note = note;
          saveAppState();
          break;
        }
      }
    }

    function clearActiveTableOrders() {
      const table = getActiveTable();
      table.seats.forEach(s => { s.orders = []; });
      saveAppState();
      renderSeats();
      renderSummary();
      showToast(`Cleared orders for ${table.name}`);
    }

    function openItemLightbox(menuId) {
      const item = menuItems.find(m => m.id === menuId);
      if (!item) return;
      const photoHtml = item.photo
        ? `<img src="${escapeHtml(item.photo)}" alt="${escapeHtml(item.name)}" class="w-full max-h-80 object-cover rounded-xl border border-brass/30" onerror="this.style.display='none'" />`
        : `<div class="w-full h-44 rounded-xl bg-parchment border border-white/10 flex items-center justify-center text-muted text-xs">No photo attached</div>`;
      openModal(item.name, `
        <div class="space-y-4">
          ${photoHtml}
          <div class="flex items-center justify-between">
            <span class="px-2.5 py-1 rounded-lg bg-parchment border border-brass/30 text-xs font-semibold text-brassSoft">${escapeHtml(item.category)}</span>
            <span class="text-lg font-extrabold text-brassSoft">${formatMoney(item.price)}</span>
          </div>
          <p class="text-sm text-ink/90 leading-relaxed">${escapeHtml(item.description || 'No description provided.')}</p>
          <div class="flex justify-end gap-2">
            <button type="button" onclick="closeModal()" class="px-3.5 py-2 rounded-xl bg-card border border-white/15 text-xs font-semibold">Close</button>
            <button type="button" onclick="addOrderItem('${escapeHtml(item.id)}'); closeModal();" class="px-4 py-2 rounded-xl bg-brass text-slateNavy text-xs font-extrabold cursor-pointer">+ Add to Active Seat</button>
          </div>
        </div>
      `);
    }

    function openMenuModal() {
      editingMenuId = null;
      draftMenuPhoto = '';
      renderMenuModalContent();
    }

    function startEditMenu(id) {
      const item = menuItems.find(m => m.id === id);
      if (!item) return;
      editingMenuId = item.id;
      draftMenuPhoto = item.photo || '';
      renderMenuModalContent();
    }

    function handlePhotoUpload(input) {
      const file = input.files && input.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        const img = new Image();
        img.onload = () => {
          const canvas = document.createElement('canvas');
          const maxW = 640;
          const scale = Math.min(1, maxW / img.width);
          canvas.width = Math.round(img.width * scale);
          canvas.height = Math.round(img.height * scale);
          const ctx = canvas.getContext('2d');
          ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
          draftMenuPhoto = canvas.toDataURL('image/jpeg', 0.78);
          const urlInput = document.getElementById('menuPhotoUrl');
          if (urlInput) urlInput.value = draftMenuPhoto;
          showToast('Photo compressed and ready');
        };
        img.src = reader.result;
      };
      reader.readAsDataURL(file);
    }

    function saveMenuItem() {
      const name = (document.getElementById('menuName')?.value || '').trim();
      const category = (document.getElementById('menuCategory')?.value || 'Main Courses').trim();
      const isPremium = category === 'Premium' || Boolean(document.getElementById('menuIsPremium')?.checked);
      const rawPrice = parseFloat(document.getElementById('menuPrice')?.value || '0') || 0;
      const price = isPremium ? Math.max(0, rawPrice) : 0;
      const description = (document.getElementById('menuDesc')?.value || '').trim();
      const photoUrl = (document.getElementById('menuPhotoUrl')?.value || draftMenuPhoto || '').trim();
      if (!name) return showToast('Please enter a dish name.');

      if (editingMenuId) {
        const existing = menuItems.find(m => m.id === editingMenuId);
        if (existing) {
          existing.name = name;
          existing.category = category;
          existing.isPremium = isPremium;
          existing.price = price;
          existing.description = description;
          existing.photo = photoUrl;
        }
        showToast(`Updated ${name}`);
      } else {
        menuItems.push({ id: 'm_' + Date.now(), name, category, isPremium, price, description, photo: photoUrl });
        showToast(`Added ${name}`);
      }

      editingMenuId = null;
      draftMenuPhoto = '';
      saveMenu();
      renderMenu();
      renderMenuModalContent();
    }

    function deleteMenuItem(id) {
      menuItems = menuItems.filter(m => m.id !== id);
      if (editingMenuId === id) editingMenuId = null;
      saveMenu();
      renderMenu();
      renderMenuModalContent();
      showToast('Menu item removed');
    }

    function resetDefaultMenu() {
      menuNights = JSON.parse(JSON.stringify(DEFAULT_MENU_NIGHTS));
      activeNight = '1. Welcome Aboard';
      menuItems = menuNights[activeNight];
      editingMenuId = null;
      draftMenuPhoto = '';
      saveMenu();
      renderMenu();
      renderMenuModalContent();
      showToast('Reset menu to Vision of the Seas defaults');
    }

    function renderMenuModalContent() {
      const editingItem = editingMenuId ? menuItems.find(m => m.id === editingMenuId) : null;
      const nightsHtml = Object.keys(menuNights).map(n =>
        `<option value="${escapeHtml(n)}" ${n === activeNight ? 'selected' : ''}>${escapeHtml(n)}</option>`
      ).join('');

      openModal('Manage Menu', `
        <div class="space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2 p-3 rounded-xl bg-parchment border border-brass/25">
            <div class="flex flex-wrap items-center gap-2">
              <select onchange="switchMenuNight(this.value)" class="px-2.5 py-1.5 rounded-lg bg-card border border-brass/35 text-xs font-bold text-brassSoft">${nightsHtml}</select>
              <input id="newNightName" type="text" placeholder="New night (e.g. French Night)" class="px-2.5 py-1.5 rounded-lg bg-card border border-white/15 text-xs text-ink" />
              <button type="button" onclick="addMenuNight()" class="px-3 py-1.5 rounded-lg bg-brass text-slateNavy text-xs font-bold cursor-pointer">+ Night</button>
            </div>
            <button type="button" onclick="resetDefaultMenu()" class="px-3 py-1.5 rounded-lg bg-card border border-rose-400/35 text-xs text-rose-200 cursor-pointer">Reset Defaults</button>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 p-3 rounded-xl bg-parchment/80 border border-white/10">
            <input id="menuName" type="text" value="${escapeHtml(editingItem?.name || '')}" placeholder="Dish name" class="px-3 py-2 rounded-lg bg-card border border-white/15 text-xs text-ink" />
            <select id="menuCategory" class="px-3 py-2 rounded-lg bg-card border border-white/15 text-xs text-ink">
              ${['Appetizers', 'Main Courses', 'Desserts', 'Drinks', 'Premium'].map(c => `<option value="${c}" ${editingItem?.category === c ? 'selected' : ''}>${c}</option>`).join('')}
            </select>
            <input id="menuPrice" type="number" step="0.5" value="${editingItem?.isPremium || editingItem?.category === 'Premium' ? editingItem.price : ''}" placeholder="Premium price ($) — $0 for regular" class="px-3 py-2 rounded-lg bg-card border border-white/15 text-xs text-ink" />
            <label class="flex items-center gap-2 px-3 py-2 rounded-lg bg-card border border-white/15 text-xs text-brassSoft cursor-pointer">
              <input id="menuIsPremium" type="checkbox" ${editingItem?.isPremium || editingItem?.category === 'Premium' ? 'checked' : ''} class="accent-brass" />
              <span>Premium Selection (charge price)</span>
            </label>
            <input id="menuPhotoUrl" type="text" value="${escapeHtml(editingItem?.photo || '')}" placeholder="Photo URL or uploaded image" class="sm:col-span-2 px-3 py-2 rounded-lg bg-card border border-white/15 text-xs text-ink" />
            <input id="menuDesc" type="text" value="${escapeHtml(editingItem?.description || '')}" placeholder="Description" class="sm:col-span-2 px-3 py-2 rounded-lg bg-card border border-white/15 text-xs text-ink" />
            <div class="sm:col-span-2 flex flex-wrap items-center justify-between gap-2">
              <label class="px-3 py-1.5 rounded-lg bg-card border border-brass/30 text-xs text-brassSoft cursor-pointer">
                Upload Photo
                <input type="file" accept="image/*" onchange="handlePhotoUpload(this)" class="hidden" />
              </label>
              <div class="flex gap-2">
                ${editingItem ? `<button type="button" onclick="openMenuModal()" class="px-3 py-1.5 rounded-lg bg-card border border-white/15 text-xs cursor-pointer">Cancel Edit</button>` : ''}
                <button type="button" onclick="saveMenuItem()" class="px-4 py-1.5 rounded-lg bg-brass text-slateNavy text-xs font-extrabold cursor-pointer">${editingItem ? 'Update Dish' : 'Add Dish'}</button>
              </div>
            </div>
          </div>

          <div class="space-y-2 max-h-72 overflow-y-auto pr-1">
            ${menuItems.map(m => {
              const showPrice = m.isPremium || m.category === 'Premium' || (Number(m.price) || 0) > 0;
              return `
              <div class="flex items-center justify-between gap-3 p-2.5 rounded-xl bg-parchment border border-white/10">
                <div class="min-w-0">
                  <div class="font-bold text-ink text-xs sm:text-sm truncate">${escapeHtml(m.name)} <span class="text-brassSoft">${showPrice ? formatMoney(m.price) : 'Included'}</span></div>
                  <div class="text-[11px] text-muted truncate">${escapeHtml(m.category)} • ${escapeHtml(m.description || '')}</div>
                </div>
                <div class="flex items-center gap-1.5 shrink-0">
                  <button type="button" onclick="startEditMenu('${escapeHtml(m.id)}')" class="px-2.5 py-1 rounded-lg bg-card border border-brass/30 text-xs text-brassSoft cursor-pointer">Edit</button>
                  <button type="button" onclick="deleteMenuItem('${escapeHtml(m.id)}')" class="px-2.5 py-1 rounded-lg bg-card border border-rose-400/30 text-xs text-rose-200 cursor-pointer">Delete</button>
                </div>
              </div>
            `;
            }).join('')}
          </div>
        </div>
      `);
    }

    function openPolicyModal() {
      const defGrat = loadDefaultGratuity();
      openModal('Dining & Gratuity Policy', `
        <div class="space-y-4">
          <p class="text-xs text-muted leading-relaxed">
            Default reference gratuity is 18%. Update it here if cruise line policy changes, or apply it across all existing tables.
          </p>
          <div class="flex items-center gap-3">
            <label for="defaultGratuityInput" class="text-xs font-bold text-brassSoft">Default Gratuity (%)</label>
            <input id="defaultGratuityInput" type="number" min="0" max="50" step="1" value="${defGrat}" class="w-24 px-3 py-1.5 rounded-xl bg-parchment border border-brass/35 text-sm font-bold text-ink" />
          </div>
          <div class="flex flex-wrap justify-end gap-2">
            <button type="button" onclick="savePolicySettings(false)" class="px-3.5 py-2 rounded-xl bg-card border border-white/15 text-xs font-semibold cursor-pointer">Save Default Only</button>
            <button type="button" onclick="savePolicySettings(true)" class="px-4 py-2 rounded-xl bg-brass text-slateNavy text-xs font-extrabold cursor-pointer">Save & Apply to All Tables</button>
          </div>
        </div>
      `);
    }

    function savePolicySettings(applyToAll) {
      const val = Math.max(0, Math.min(50, Number(document.getElementById('defaultGratuityInput')?.value || 18)));
      try { localStorage.setItem(STORAGE_DEFAULT_GRAT_KEY, String(val)); } catch {}
      if (applyToAll) {
        appState.tables.forEach(t => { t.gratuityPercent = val; });
        saveAppState();
      }
      closeModal();
      renderSummary();
      showToast(applyToAll ? `Default gratuity set to ${val}% for all tables` : `Default gratuity set to ${val}%`);
    }

    function openServeModal() {
      const table = getActiveTable();
      const allOrders = table.seats.flatMap(s => s.orders);
      const pendingPickupCount = allOrders.filter(o => !o.served && !o.servedAtGuest).length;
      const pickedUpNotServedCount = allOrders.filter(o => o.served && !o.servedAtGuest).length;
      const servedGuestCount = allOrders.filter(o => Boolean(o.servedAtGuest)).length;
      const tableTabsHtml = appState.tables.map(t => {
        const isActive = t.id === table.id;
        const label = (t.name || '').trim() || 'Table';
        const unservedCount = t.seats.reduce((sum, s) => sum + s.orders.filter(o => !o.servedAtGuest).length, 0);
        return `
          <button
            type="button"
            onclick="selectTable('${escapeHtml(t.id)}'); openServeModal();"
            class="px-2.5 py-1 rounded-lg text-xs font-bold border transition cursor-pointer ${
              isActive
                ? 'bg-brass text-slateNavy border-brass'
                : 'bg-parchment text-ink border-white/15 hover:border-brass/50'
            }"
          >
            ${escapeHtml(label)} (${unservedCount})
          </button>
        `;
      }).join('');

      openModal(`Serve View — ${table.name}`, `
        <div class="space-y-3">
          <div class="flex flex-wrap items-center gap-1.5 pb-1 border-b border-white/10">
            <span class="text-[11px] font-bold uppercase tracking-wider text-muted mr-1">Tables:</span>
            ${tableTabsHtml}
          </div>
          <div class="flex flex-wrap items-center justify-between gap-2 p-2.5 rounded-xl bg-card border border-brass/30 text-xs">
            <div class="flex flex-wrap items-center gap-2">
              <span class="px-2 py-0.5 rounded-lg bg-amber-400/15 border border-amber-400/40 font-bold text-amber-200">
                Not Picked Up: ${pendingPickupCount}
              </span>
              <span class="px-2 py-0.5 rounded-lg bg-sky-400/15 border border-sky-400/40 font-bold text-sky-200">
                Picked Up: ${pickedUpNotServedCount}
              </span>
              <span class="px-2 py-0.5 rounded-lg bg-emerald-400/15 border border-emerald-400/40 font-bold text-emerald-300">
                Served: ${servedGuestCount}
              </span>
            </div>
            <div class="flex items-center gap-1.5">
              <button type="button" onclick="openKitchenPickupModal()" class="px-2.5 py-1 rounded-lg bg-parchment border border-brass/35 text-brassSoft font-bold text-xs cursor-pointer">
                Kitchen Pickup
              </button>
              <button type="button" onclick="markAllPickedUpAsServed()" class="px-3 py-1 rounded-lg bg-brass text-slateNavy font-extrabold text-xs cursor-pointer">
                Mark Picked Up as Served
              </button>
            </div>
          </div>
          ${table.seats.map(s => {
            const seatUnserved = s.orders.filter(o => !o.servedAtGuest).length;
            return `
            <div class="p-3 rounded-xl bg-parchment border border-white/10 space-y-2">
              <div class="flex items-center justify-between gap-2">
                <div class="font-bold text-brassSoft text-xs sm:text-sm">${escapeHtml(s.label)} — ${escapeHtml(s.guestName)}</div>
                <span class="text-[11px] font-bold ${seatUnserved > 0 ? 'text-amber-200' : 'text-emerald-300'}">
                  ${seatUnserved > 0 ? `${seatUnserved} to serve` : 'All served'}
                </span>
              </div>
              ${s.orders.length ? s.orders.map(o => {
                const isServed = Boolean(o.servedAtGuest);
                const isPicked = Boolean(o.served);
                const badgeClass = isServed
                  ? 'bg-emerald-400/15 text-emerald-300'
                  : (isPicked ? 'bg-sky-400/15 text-sky-200' : 'bg-amber-400/15 text-amber-200');
                const badgeText = isServed ? 'Served' : (isPicked ? 'Picked Up (Ready to Serve)' : 'Not Picked Up');

                return `
                <div class="flex flex-wrap items-center justify-between gap-2 p-2 rounded-lg bg-card/70 border ${isServed ? 'border-emerald-400/30' : (isPicked ? 'border-sky-400/35' : 'border-amber-400/35')} text-xs">
                  <div class="min-w-0 flex-1">
                    <span class="${isServed ? 'line-through text-muted' : 'text-ink font-semibold'}">
                      ${escapeHtml(o.name)} ${o.note ? `<span class="text-brassSoft font-normal">(${escapeHtml(o.note)})</span>` : ''}
                    </span>
                    <span class="ml-2 px-2 py-0.5 rounded-md text-[10px] font-extrabold ${badgeClass}">
                      ${badgeText}
                    </span>
                  </div>
                  <div class="flex items-center gap-1.5 shrink-0">
                    ${!isServed ? `
                      <button
                        type="button"
                        onclick="toggleOrderServedAtGuest('${escapeHtml(s.id)}','${escapeHtml(o.uid)}',true); openServeModal();"
                        class="px-2.5 py-1 rounded-lg bg-emerald-400 text-slateNavy font-extrabold text-[11px] hover:bg-emerald-300 cursor-pointer"
                      >
                        Mark Served
                      </button>
                    ` : `
                      <button
                        type="button"
                        onclick="toggleOrderServedAtGuest('${escapeHtml(s.id)}','${escapeHtml(o.uid)}',false); openServeModal();"
                        class="px-2.5 py-1 rounded-lg bg-parchment border border-amber-400/40 text-amber-200 font-bold text-[11px] hover:border-amber-300 cursor-pointer"
                      >
                        Un-Serve
                      </button>
                    `}
                    <span class="text-muted">${formatMoney(o.price)}</span>
                  </div>
                </div>
              `;
              }).join('') : '<div class="text-xs text-muted">No orders yet</div>'}
            </div>
          `;
          }).join('')}
        </div>
      `);
    }

    function toggleOrderServed(seatId, uid, served) {
      const table = getActiveTable();
      const seat = table.seats.find(s => s.id === seatId);
      const order = seat?.orders.find(o => o.uid === uid);
      if (order) {
        order.served = served;
        if (!served) order.servedAtGuest = false;
        saveAppState();
        renderSummary();
        renderPickupCount();
      }
    }

    function toggleOrderServedForTable(tableId, seatId, uid, served) {
      const table = appState.tables.find(t => t.id === tableId) || getActiveTable();
      const seat = table.seats.find(s => s.id === seatId);
      const order = seat?.orders.find(o => o.uid === uid);
      if (order) {
        order.served = served;
        if (!served) order.servedAtGuest = false;
        saveAppState();
        renderSummary();
        renderPickupCount();
      }
    }

    function toggleOrderServedAtGuest(seatId, uid, servedAtGuest) {
      const table = getActiveTable();
      const seat = table.seats.find(s => s.id === seatId);
      const order = seat?.orders.find(o => o.uid === uid);
      if (order) {
        order.servedAtGuest = Boolean(servedAtGuest);
        if (servedAtGuest) order.served = true;
        saveAppState();
        renderSummary();
        renderPickupCount();
        showToast(servedAtGuest ? `Marked ${order.name} as Served` : `Returned ${order.name} to Picked Up`);
      }
    }

    function markAllPickedUpAsServed() {
      const table = getActiveTable();
      let count = 0;
      table.seats.forEach(s => s.orders.forEach(o => {
        if (o.served && !o.servedAtGuest) {
          o.servedAtGuest = true;
          count += 1;
        }
      }));
      saveAppState();
      renderSummary();
      renderPickupCount();
      openServeModal();
      showToast(count ? `Marked ${count} item${count === 1 ? '' : 's'} as Served` : 'No picked-up items waiting to be served');
    }

    function openKitchenPickupModal() {
      const allOrders = appState.tables.flatMap(t =>
        t.seats.flatMap(s =>
          s.orders.map(o => ({
            ...o,
            tableId: t.id,
            tableName: (t.name || '').trim() || 'Table',
            seatId: s.id,
            seatLabel: s.label,
            guestName: s.guestName
          }))
        )
      );
      const pendingOrders = allOrders.filter(o => !o.served);
      const pickedUpOrders = allOrders.filter(o => o.served);

      const getPickupCourse = (menuId, name) => {
        const menuItem =
          menuItems.find(m => m.id === menuId) ||
          Object.values(menuNights).flat().find(m => m.id === menuId || m.name === name);
        const category = menuItem?.category || 'Main Courses';
        const lowerName = String(name || '').toLowerCase();
        const lowerDesc = String(menuItem?.description || '').toLowerCase();

        if (category === 'Appetizers') {
          const isCold =
            lowerName.includes('chilled') ||
            lowerName.includes('salad') ||
            lowerName.includes('carpaccio') ||
            lowerName.includes('gravlax') ||
            lowerDesc.includes('served chilled') ||
            lowerDesc.includes('chilled');
          return isCold
            ? { key: 'Cold Appetizers', rank: 1 }
            : { key: 'Appetizers', rank: 2 };
        }
        if (category === 'Main Courses') return { key: 'Main Courses', rank: 3 };
        if (category === 'Desserts') return { key: 'Desserts', rank: 4 };
        if (category === 'Drinks') return { key: 'Drinks', rank: 5 };
        if (category === 'Premium') return { key: 'Premium Selections', rank: 6 };
        return { key: category, rank: 7 };
      };

      const itemMap = new Map();
      for (const o of pendingOrders) {
        const key = o.menuId || o.name;
        if (!itemMap.has(key)) {
          const course = getPickupCourse(o.menuId, o.name);
          itemMap.set(key, {
            name: o.name,
            courseKey: course.key,
            courseRank: course.rank,
            totalQty: 0,
            prefCounts: new Map(),
            seats: []
          });
        }
        const entry = itemMap.get(key);
        entry.totalQty += 1;
        const pref = (o.note || '').trim() || 'No note';
        entry.prefCounts.set(pref, (entry.prefCounts.get(pref) || 0) + 1);
        entry.seats.push(o);
      }

      const sortedEntries = Array.from(itemMap.values()).sort((a, b) => {
        if (a.courseRank !== b.courseRank) return a.courseRank - b.courseRank;
        return a.name.localeCompare(b.name);
      });

      let lastCourseKey = '';
      const itemsHtml = sortedEntries.length
        ? sortedEntries.map(entry => {
            const sectionHeader = entry.courseKey !== lastCourseKey
              ? `<div class="pt-1 pb-0.5 text-[11px] font-extrabold uppercase tracking-wider text-brassSoft border-b border-brass/25">${escapeHtml(entry.courseKey)}</div>`
              : '';
            lastCourseKey = entry.courseKey;

            const prefsBadges = Array.from(entry.prefCounts.entries())
              .map(([pref, count]) => `<span class="px-2 py-0.5 rounded-lg bg-card border border-brass/30 text-[11px] font-bold text-brassSoft">${count} ${escapeHtml(pref)}</span>`)
              .join(' ');
            const seatRows = entry.seats.map(o => `
              <label class="flex items-center justify-between gap-2 px-2.5 py-1.5 rounded-lg bg-card/80 border border-white/10 text-xs cursor-pointer">
                <span>
                  <input type="checkbox" onchange="toggleOrderServedForTable('${escapeHtml(o.tableId)}','${escapeHtml(o.seatId)}','${escapeHtml(o.uid)}',this.checked); openKitchenPickupModal();" class="mr-2 accent-brass" />
                  <span class="px-1.5 py-0.5 rounded bg-parchment border border-brass/30 text-[10px] font-bold text-brassSoft mr-1">${escapeHtml(o.tableName)}</span>
                  <strong class="text-ink">${escapeHtml(o.seatLabel)}</strong> (${escapeHtml(o.guestName)})
                  ${o.note ? `<span class="text-amber-200">• ${escapeHtml(o.note)}</span>` : ''}
                </span>
                <span class="text-[10px] text-muted">Mark Picked Up</span>
              </label>
            `).join('');

            return `
              ${sectionHeader}
              <div class="p-3 rounded-xl bg-parchment border border-brass/25 space-y-2">
                <div class="flex items-center justify-between gap-2">
                  <div class="text-sm font-extrabold text-ink">${entry.totalQty}× ${escapeHtml(entry.name)}</div>
                  <span class="text-[11px] font-bold text-emerald-300">${escapeHtml(entry.courseKey)}</span>
                </div>
                <div class="flex flex-wrap gap-1.5">${prefsBadges}</div>
                <div class="space-y-1.5 pt-1">${seatRows}</div>
              </div>
            `;
          }).join('')
        : '<div class="p-4 rounded-xl bg-parchment border border-white/10 text-center text-xs text-muted">Walang pending items para i-pick up sa kusina sa lahat ng tables.</div>';

      const pickedUpSectionHtml = pickedUpOrders.length
        ? `
          <div class="p-3 rounded-xl bg-parchment/80 border border-emerald-400/30 space-y-2">
            <div class="flex items-center justify-between">
              <div class="text-xs font-extrabold uppercase tracking-wider text-emerald-300">Picked Up Items (${pickedUpOrders.length})</div>
              <span class="text-[10px] text-muted">I-click ang Un-Pick Up kung nagkamali</span>
            </div>
            <div class="space-y-1.5 max-h-48 overflow-y-auto pr-1">
              ${pickedUpOrders.map(o => `
                <div class="flex items-center justify-between gap-2 px-2.5 py-1.5 rounded-lg bg-card/70 border border-white/10 text-xs">
                  <span class="line-through text-muted">
                    <span class="no-underline px-1.5 py-0.5 rounded bg-parchment border border-brass/25 text-[10px] font-bold text-brassSoft mr-1">${escapeHtml(o.tableName)}</span>
                    <strong class="text-ink/80">${escapeHtml(o.seatLabel)}</strong> (${escapeHtml(o.guestName)}) • ${escapeHtml(o.name)}
                    ${o.note ? `<span class="text-amber-200/80">• ${escapeHtml(o.note)}</span>` : ''}
                  </span>
                  <button
                    type="button"
                    onclick="toggleOrderServedForTable('${escapeHtml(o.tableId)}','${escapeHtml(o.seatId)}','${escapeHtml(o.uid)}',false); openKitchenPickupModal(); showToast('Returned ${escapeHtml(o.name)} to Pending');"
                    class="px-2.5 py-1 rounded-lg bg-parchment border border-amber-400/40 text-[11px] font-bold text-amber-200 hover:border-amber-300 cursor-pointer shrink-0"
                  >
                    Un-Pick Up
                  </button>
                </div>
              `).join('')}
            </div>
          </div>
        `
        : '';

      openModal(`Kitchen Pickup — All Tables (${appState.tables.length})`, `
        <div class="space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2 p-2.5 rounded-xl bg-card border border-brass/30 text-xs">
            <span class="text-muted">All Tables Pending: <strong class="text-brassSoft">${pendingOrders.length}</strong> • Picked Up: <strong class="text-emerald-300">${pickedUpOrders.length}</strong></span>
            <div class="flex flex-wrap items-center gap-2">
              <button type="button" onclick="openServeModal()" class="px-2.5 py-1 rounded-lg bg-parchment border border-brass/40 text-xs font-bold text-brassSoft hover:border-brass cursor-pointer">Serve View</button>
              ${pickedUpOrders.length > 0 ? `<button type="button" onclick="resetTablePickupStatus()" class="px-2.5 py-1 rounded-lg bg-parchment border border-white/15 text-xs text-ink cursor-pointer">Un-Pick Up All</button>` : ''}
              ${pendingOrders.length > 0 ? `<button type="button" onclick="markAllTablePickedUp()" class="px-3 py-1 rounded-lg bg-brass text-slateNavy font-extrabold text-xs cursor-pointer">Mark All Picked Up</button>` : ''}
            </div>
          </div>
          <div class="space-y-2.5 max-h-[45vh] overflow-y-auto pr-1">${itemsHtml}</div>
          ${pickedUpSectionHtml}
        </div>
      `);
    }

    function markAllTablePickedUp() {
      appState.tables.forEach(t => t.seats.forEach(s => s.orders.forEach(o => { o.served = true; })));
      saveAppState();
      renderSummary();
      renderPickupCount();
      openKitchenPickupModal();
      showToast('All tables items marked picked up');
    }

    function resetTablePickupStatus() {
      appState.tables.forEach(t => t.seats.forEach(s => s.orders.forEach(o => { o.served = false; o.servedAtGuest = false; })));
      saveAppState();
      renderSummary();
      renderPickupCount();
      openKitchenPickupModal();
      showToast('Reset pickup status for all tables');
    }

    function renderPickupCount() {
      const el = document.getElementById('pickupCount');
      const servedEl = document.getElementById('servedCount');
      const pending = appState.tables.reduce((tSum, t) =>
        tSum + t.seats.reduce((sum, s) => sum + s.orders.filter(o => !o.served && !o.servedAtGuest).length, 0), 0);
      const table = getActiveTable();
      const served = table.seats.reduce((sum, s) => sum + s.orders.filter(o => Boolean(o.servedAtGuest)).length, 0);
      if (el) el.textContent = String(pending);
      if (servedEl) servedEl.textContent = String(served);
    }

    function computeTableTotals(table) {
      const rawSubtotal = table.seats.reduce((sum, s) => sum + s.orders.reduce((a, o) => a + (Number(o.price) || 0), 0), 0);
      const discountPercent = Number(table.discountPercent) || 0;
      const discountedTotal = rawSubtotal * (1 - discountPercent / 100);
      const gratPct = Number.isFinite(Number(table.gratuityPercent)) ? Number(table.gratuityPercent) : loadDefaultGratuity();
      const gratuityAmount = discountedTotal * (gratPct / 100);
      return { rawSubtotal, discountPercent, discountedTotal, gratPct, gratuityAmount };
    }

    function openPosModal() {
      const table = getActiveTable();
      const totals = computeTableTotals(table);
      const totalQty = table.seats.reduce((sum, s) => sum + s.orders.length, 0);
      const allTablesQty = appState.tables.reduce((tSum, t) =>
        tSum + t.seats.reduce((sum, s) => sum + s.orders.length, 0), 0);
      openModal(`POS Summary — ${table.name}`, `
        <div class="space-y-3">
          <div class="flex items-center justify-between p-2.5 rounded-xl bg-parchment border border-brass/30 text-xs font-bold text-brassSoft">
            <span>Total Order Quantity (Active Table / All Tables)</span>
            <span>${totalQty} item${totalQty === 1 ? '' : 's'} / ${allTablesQty} total</span>
          </div>
          ${table.seats.map(s => {
            const sub = s.orders.reduce((a, o) => a + (Number(o.price) || 0), 0);
            return `
              <div class="flex items-center justify-between p-2.5 rounded-xl bg-parchment border border-white/10 text-xs sm:text-sm">
                <span>${escapeHtml(s.label)} (${escapeHtml(s.guestName)}) • ${s.orders.length} items</span>
                <span class="font-bold text-brassSoft">${formatMoney(sub)}</span>
              </div>
            `;
          }).join('')}
          <div class="p-3 rounded-xl bg-card border border-brass/30 space-y-1 text-xs sm:text-sm">
            <div class="flex justify-between"><span>Raw Subtotal</span><span>${formatMoney(totals.rawSubtotal)}</span></div>
            <div class="flex justify-between"><span>Discount (${totals.discountPercent}%)</span><span>-${formatMoney(totals.rawSubtotal - totals.discountedTotal)}</span></div>
            <div class="flex justify-between font-extrabold text-brassSoft"><span>Table Total</span><span>${formatMoney(totals.discountedTotal)}</span></div>
            <div class="flex justify-between text-muted"><span>Est. Gratuity (${totals.gratPct}%)</span><span>${formatMoney(totals.gratuityAmount)}</span></div>
          </div>
        </div>
      `);
    }

    function submitOrder() {
      const table = getActiveTable();
      const totalItems = table.seats.reduce((a, s) => a + s.orders.length, 0);
      if (!totalItems) return showToast('No items to send for this table.');
      const totals = computeTableTotals(table);
      orderHistory.unshift({
        id: 'h_' + Date.now(),
        time: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }),
        tableName: table.name,
        night: activeNight,
        occasion: table.occasion || '',
        notes: table.notes || '',
        itemsCount: totalItems,
        total: totals.discountedTotal,
        gratuityPercent: totals.gratPct,
        gratuityAmount: totals.gratuityAmount
      });
      saveHistory();
      renderHistoryCount();
      showToast(`Sent ${table.name} order (${totalItems} items)`);
    }

    function openHistoryModal() {
      openModal('Sent Order History', `
        <div class="space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2 pb-2 border-b border-white/10">
            <div class="flex items-center gap-2">
              <span class="text-xs text-muted">Total sent orders: <strong class="text-brassSoft">${orderHistory.length}</strong></span>
              ${orderHistory.length ? `
                <button type="button" onclick="toggleSelectAllHistory(true)" class="px-2 py-1 rounded-lg bg-parchment border border-white/15 text-[11px] text-ink hover:border-brass cursor-pointer">
                  Select All
                </button>
                <button type="button" onclick="toggleSelectAllHistory(false)" class="px-2 py-1 rounded-lg bg-parchment border border-white/15 text-[11px] text-muted hover:text-ink cursor-pointer">
                  Unselect
                </button>
              ` : ''}
            </div>
            ${orderHistory.length ? `
              <div class="flex items-center gap-2">
                <button type="button" onclick="deleteSelectedHistory()" class="px-3 py-1.5 rounded-lg bg-card border border-amber-400/40 text-xs font-bold text-amber-200 hover:border-amber-300 cursor-pointer">
                  Delete Selected
                </button>
                <button type="button" onclick="clearOrderHistory()" class="px-3 py-1.5 rounded-lg bg-parchment border border-rose-400/40 text-xs font-bold text-rose-200 hover:border-rose-300 cursor-pointer">
                  Clear History
                </button>
              </div>
            ` : ''}
          </div>
          <div class="space-y-2.5">
            ${orderHistory.length ? orderHistory.map(h => `
              <div class="p-3 rounded-xl bg-parchment border border-white/10 text-xs sm:text-sm flex items-start justify-between gap-3">
                <label class="flex items-start gap-2.5 flex-1 min-w-0 cursor-pointer">
                  <input type="checkbox" class="history-select-cb mt-1 accent-brass shrink-0" value="${escapeHtml(h.id)}" />
                  <div class="space-y-1 flex-1 min-w-0">
                    <div class="flex justify-between gap-2 font-bold text-brassSoft">
                      <span class="truncate">${escapeHtml(h.tableName)} • ${escapeHtml(h.night || '')}</span>
                      <span class="shrink-0">${formatMoney(h.total)}</span>
                    </div>
                    <div class="text-xs text-muted">${h.time} • ${h.itemsCount} items • Gratuity ref ${h.gratuityPercent ?? 18}% (${formatMoney(h.gratuityAmount || 0)})</div>
                    ${h.notes ? `<div class="text-xs text-amber-200">Note: ${escapeHtml(h.notes)}</div>` : ''}
                  </div>
                </label>
                <button
                  type="button"
                  onclick="deleteHistoryItem('${escapeHtml(h.id)}')"
                  class="px-2.5 py-1 rounded-lg bg-card border border-rose-400/35 text-[11px] font-bold text-rose-200 hover:border-rose-300 cursor-pointer shrink-0"
                >
                  Delete
                </button>
              </div>
            `).join('') : '<div class="text-muted text-xs">No orders sent yet.</div>'}
          </div>
        </div>
      `);
    }

    function toggleSelectAllHistory(checked) {
      document.querySelectorAll('#modalBody .history-select-cb').forEach(cb => {
        cb.checked = Boolean(checked);
      });
    }

    function deleteHistoryItem(id) {
      const prevLen = orderHistory.length;
      orderHistory = orderHistory.filter(h => h.id !== id);
      if (orderHistory.length === prevLen) return;
      saveHistory();
      renderHistoryCount();
      openHistoryModal();
      showToast('Removed selected history entry');
    }

    function deleteSelectedHistory() {
      const selectedIds = new Set(
        Array.from(document.querySelectorAll('#modalBody .history-select-cb:checked')).map(cb => cb.value)
      );
      if (!selectedIds.size) {
        showToast('Pumili muna ng history entry na buburahin.');
        return;
      }
      orderHistory = orderHistory.filter(h => !selectedIds.has(h.id));
      saveHistory();
      renderHistoryCount();
      openHistoryModal();
      showToast(`Deleted ${selectedIds.size} history entr${selectedIds.size === 1 ? 'y' : 'ies'}`);
    }

    function clearOrderHistory() {
      orderHistory = [];
      saveHistory();
      renderHistoryCount();
      openHistoryModal();
      showToast('Order history cleared');
    }

    function renderHistoryCount() {
      const el = document.getElementById('historyCount');
      if (el) el.textContent = String(orderHistory.length);
      renderPickupCount();
    }

    function renderTableTabsOnly() {
      const container = document.getElementById('tableTabs');
      const table = getActiveTable();
      if (!container) return;
      container.innerHTML = appState.tables.map(t => {
        const active = t.id === table.id;
        const label = (t.name || '').trim() || 'Table';
        return `
          <button type="button" onclick="selectTable('${escapeHtml(t.id)}')" class="px-3 py-1.5 rounded-xl text-xs font-bold border transition cursor-pointer ${
            active ? 'bg-brass text-slateNavy border-brass' : 'bg-parchment text-ink border-white/15 hover:border-brass/50'
          }">
            ${escapeHtml(label)}${t.occasion ? ' ★' : ''}
          </button>
        `;
      }).join('');
    }

    function renderTables() {
      const table = getActiveTable();
      const titleEl = document.getElementById('activeTableTitle');
      const nameInput = document.getElementById('activeTableNameInput');
      const labelEl = document.getElementById('tableNotesLabel');
      const notesEl = document.getElementById('tableNotesInput');
      const occSelect = document.getElementById('tableOccasionSelect');
      const occCustom = document.getElementById('tableOccasionCustomInput');

      const displayName = (table.name || '').trim() || 'Untitled Table';
      if (titleEl) titleEl.textContent = displayName;
      if (nameInput && document.activeElement !== nameInput) nameInput.value = table.name || '';
      if (labelEl) labelEl.textContent = displayName;
      if (notesEl && document.activeElement !== notesEl) notesEl.value = table.notes || '';

      const presets = ['', 'Birthday', 'Anniversary', 'Honeymoon', 'Celebration'];
      if (occSelect && occCustom) {
        if (presets.includes(table.occasion)) {
          occSelect.value = table.occasion;
          occCustom.classList.add('hidden');
        } else {
          occSelect.value = '__custom__';
          occCustom.classList.remove('hidden');
          if (document.activeElement !== occCustom) occCustom.value = table.occasion;
        }
      }
      renderTableTabsOnly();
    }

    function renderSeats() {
      const table = getActiveTable();
      const seat = getActiveSeat(table);
      const sub = document.getElementById('activeSeatSubtitle');
      if (sub) sub.textContent = `Active Seat: ${seat.label} (${seat.guestName || 'Guest'})`;

      const grid = document.getElementById('seatGrid');
      if (!grid) return;
      grid.innerHTML = table.seats.map(s => {
        const active = s.id === seat.id;
        const total = s.orders.reduce((a, o) => a + (Number(o.price) || 0), 0);
        return `
          <div onclick="selectSeat('${escapeHtml(s.id)}')" class="seat-pill p-3 rounded-xl border cursor-pointer space-y-1.5 ${
            active ? 'bg-card border-brass ring-1 ring-brass/50' : 'bg-parchment border-white/10 hover:border-brass/40'
          }">
            <div class="flex items-center justify-between gap-2 text-xs">
              <input
                type="text"
                value="${escapeHtml(s.label)}"
                onclick="event.stopPropagation()"
                oninput="updateSeatLabel('${escapeHtml(s.id)}', this.value)"
                onblur="if(!this.value.trim()) updateSeatLabel('${escapeHtml(s.id)}', 'Seat');"
                placeholder="Seat label (e.g. Seat 1)"
                aria-label="Seat label"
                class="w-24 px-1.5 py-0.5 rounded bg-slateNavy/80 border border-brass/25 text-xs font-extrabold text-brassSoft focus:outline-none focus:border-brass"
              />
              <div class="flex items-center gap-2 shrink-0">
                <span class="font-bold text-ink">${formatMoney(total)}</span>
                ${table.seats.length > 1 ? `
                  <button
                    type="button"
                    onclick="event.stopPropagation(); removeSeat('${escapeHtml(s.id)}');"
                    title="Remove seat"
                    class="px-1.5 py-0.5 rounded bg-slateNavy/80 border border-rose-400/30 text-[10px] font-bold text-rose-200 hover:border-rose-400 cursor-pointer"
                  >
                    ✕
                  </button>
                ` : ''}
              </div>
            </div>
            <input
              type="text"
              value="${escapeHtml(s.guestName)}"
              onclick="event.stopPropagation()"
              oninput="updateGuestName('${escapeHtml(s.id)}', this.value)"
              placeholder="Guest name"
              class="w-full px-2 py-1 rounded-lg bg-slateNavy/80 border border-white/10 text-xs text-ink focus:outline-none focus:border-brass"
            />
            <div class="text-[11px] text-muted">${s.orders.length} item${s.orders.length === 1 ? '' : 's'}</div>
          </div>
        `;
      }).join('');
    }

    function renderMenu() {
      const nightSelect = document.getElementById('activeNightSelect');
      if (nightSelect) {
        nightSelect.innerHTML = Object.keys(menuNights).map(n =>
          `<option value="${escapeHtml(n)}" ${n === activeNight ? 'selected' : ''}>${escapeHtml(n)}</option>`
        ).join('');
      }
      const cats = ['All', 'Appetizers', 'Main Courses', 'Desserts', 'Drinks', 'Premium'];
      const tabs = document.getElementById('categoryTabs');
      if (tabs) {
        tabs.innerHTML = cats.map(c => {
          const active = appState.activeCategory === c;
          return `<button type="button" onclick="setCategory('${c}')" class="px-2.5 py-1 rounded-lg text-xs font-bold border cursor-pointer ${
            active ? 'bg-brass text-slateNavy border-brass' : 'bg-parchment text-muted border-white/10 hover:text-ink'
          }">${c}</button>`;
        }).join('');
      }

      const table = getActiveTable();
      const seat = getActiveSeat(table);
      const filtered = appState.activeCategory === 'All'
        ? menuItems
        : menuItems.filter(m => m.category === appState.activeCategory);

      const grid = document.getElementById('menuGrid');
      if (!grid) return;
      grid.innerHTML = filtered.map(m => {
        const qty = seat.orders.filter(o => o.menuId === m.id).length;
        const showPrice = m.isPremium || m.category === 'Premium' || (Number(m.price) || 0) > 0;
        return `
          <article class="rounded-xl bg-parchment border border-white/10 overflow-hidden flex flex-col justify-between">
            <div>
              ${m.photo ? `<img src="${escapeHtml(m.photo)}" alt="${escapeHtml(m.name)}" onclick="openItemLightbox('${escapeHtml(m.id)}')" class="w-full h-32 object-cover cursor-pointer border-b border-white/10" onerror="this.style.display='none'" />` : ''}
              <div class="p-3 space-y-1">
                <div class="flex items-start justify-between gap-2">
                  <h3 onclick="openItemLightbox('${escapeHtml(m.id)}')" class="font-bold text-sm text-ink cursor-pointer hover:text-brassSoft">${escapeHtml(m.name)}</h3>
                  <span class="text-xs font-extrabold ${showPrice ? 'text-brassSoft' : 'text-emerald-300'} shrink-0">${showPrice ? formatMoney(m.price) : 'Included'}</span>
                </div>
                <p class="text-[11px] text-muted line-clamp-2">${escapeHtml(m.description || '')}</p>
              </div>
            </div>
            <div class="px-3 pb-3 flex items-center justify-between gap-2">
              <span class="text-[10px] uppercase tracking-wider text-muted">${escapeHtml(m.category)}</span>
              <div class="flex items-center gap-1.5">
                ${qty > 0 ? `<button type="button" onclick="adjustItemQty('${escapeHtml(m.id)}', -1)" class="w-7 h-7 rounded-lg bg-card border border-white/15 text-xs font-bold cursor-pointer">-</button>` : ''}
                ${qty > 0 ? `<span class="text-xs font-extrabold text-brassSoft w-5 text-center">${qty}</span>` : ''}
                <button type="button" onclick="addOrderItem('${escapeHtml(m.id)}')" class="px-3 py-1.5 rounded-lg bg-brass text-slateNavy text-xs font-extrabold hover:bg-brassSoft cursor-pointer">+ Add</button>
              </div>
            </div>
          </article>
        `;
      }).join('');
    }

    function setCategory(cat) {
      appState.activeCategory = cat;
      saveAppState();
      renderMenu();
    }

    function renderSummary() {
      const table = getActiveTable();
      const allItems = table.seats.flatMap(s => s.orders.map(o => ({ ...o, seatId: s.id, seatLabel: s.label, guestName: s.guestName })));
      const meta = document.getElementById('summaryMeta');
      if (meta) meta.textContent = `${allItems.length} item${allItems.length === 1 ? '' : 's'} • ${table.name}`;
      const totalItemsEl = document.getElementById('summaryTotalItems');
      if (totalItemsEl) totalItemsEl.textContent = String(allItems.length);
      const headerQtyEl = document.getElementById('summaryHeaderQty');
      if (headerQtyEl) headerQtyEl.textContent = String(allItems.length);
      const allTablesQty = appState.tables.reduce((tSum, t) =>
        tSum + t.seats.reduce((sum, s) => sum + s.orders.length, 0), 0);
      const allTablesQtyHeaderEl = document.getElementById('summaryAllTablesQty');
      if (allTablesQtyHeaderEl) allTablesQtyHeaderEl.textContent = String(allTablesQty);
      const allTablesTotalItemsEl = document.getElementById('summaryAllTablesTotalItems');
      if (allTablesTotalItemsEl) allTablesTotalItemsEl.textContent = String(allTablesQty);

      // Build Item Totals & Preferences breakdown across all seats on the active table
      const totalsSection = document.getElementById('summaryItemTotalsSection');
      const totalsList = document.getElementById('summaryItemTotals');
      if (totalsSection && totalsList) {
        if (!allItems.length) {
          totalsSection.classList.add('hidden');
          totalsList.innerHTML = '';
        } else {
          const itemMap = new Map();
          for (const o of allItems) {
            const key = o.menuId || o.name;
            if (!itemMap.has(key)) {
              itemMap.set(key, { name: o.name, totalQty: 0, prefCounts: new Map() });
            }
            const entry = itemMap.get(key);
            entry.totalQty += 1;
            const pref = (o.note || '').trim() || 'No note';
            entry.prefCounts.set(pref, (entry.prefCounts.get(pref) || 0) + 1);
          }

          totalsSection.classList.remove('hidden');
          totalsList.innerHTML = Array.from(itemMap.values()).map(item => {
            const prefsText = Array.from(item.prefCounts.entries())
              .map(([pref, count]) => `${count} ${escapeHtml(pref)}`)
              .join(' · ');
            return `
              <div class="flex flex-col gap-0.5 py-1 border-b border-white/5 last:border-b-0">
                <div class="flex items-center justify-between gap-2">
                  <span class="font-bold text-ink">${item.totalQty}× ${escapeHtml(item.name)}</span>
                  <span class="text-[10px] font-semibold text-brassSoft">Total: ${item.totalQty}</span>
                </div>
                <div class="text-[11px] text-muted">${prefsText}</div>
              </div>
            `;
          }).join('');
        }
      }

      const grouped = [];
      const groupMap = new Map();
      for (const o of allItems) {
        const key = `${o.seatId}::${o.menuId}::${(o.note || '').trim()}::${o.served ? '1' : '0'}`;
        if (!groupMap.has(key)) {
          const entry = { ...o, qty: 1, uids: [o.uid] };
          groupMap.set(key, entry);
          grouped.push(entry);
        } else {
          const entry = groupMap.get(key);
          entry.qty += 1;
          entry.uids.push(o.uid);
        }
      }

      const list = document.getElementById('summaryList');
      if (list) {
        list.innerHTML = grouped.length ? grouped.map(g => `
          <div class="p-2.5 rounded-xl bg-parchment border border-white/10 space-y-1.5">
            <div class="flex items-center justify-between gap-2 text-xs">
              <span class="font-bold text-ink ${g.servedAtGuest ? 'line-through text-emerald-300/80' : ''}">
                ${g.qty}× ${escapeHtml(g.name)}
                ${g.servedAtGuest ? '<span class="ml-1 text-[10px] font-extrabold text-emerald-300 no-underline">[Served]</span>' : (g.served ? '<span class="ml-1 text-[10px] font-extrabold text-sky-200 no-underline">[Picked Up]</span>' : '')}
              </span>
              <span class="font-bold text-brassSoft">${formatMoney((Number(g.price) || 0) * g.qty)}</span>
            </div>
            <div class="flex items-center justify-between gap-2">
              <span class="text-[10px] text-muted">${escapeHtml(g.seatLabel)} (${escapeHtml(g.guestName)})</span>
              <div class="flex items-center gap-1">
                <button type="button" onclick="adjustOrderUidQty('${escapeHtml(g.menuId)}', '${escapeHtml(g.uids[g.uids.length - 1])}', -1)" class="w-6 h-6 rounded bg-card border border-white/15 text-xs font-bold cursor-pointer">-</button>
                <span class="text-[11px] font-extrabold text-brassSoft px-1">${g.qty}</span>
                <button type="button" onclick="adjustOrderUidQty('${escapeHtml(g.menuId)}', '${escapeHtml(g.uids[0])}', 1)" class="w-6 h-6 rounded bg-card border border-white/15 text-xs font-bold cursor-pointer">+</button>
              </div>
            </div>
            <input
              type="text"
              value="${escapeHtml(g.note || '')}"
              oninput="updateGroupNote('${escapeHtml(g.seatId)}', '${escapeHtml(g.menuId)}', '${escapeHtml(g.note || '')}', this.value)"
              placeholder="Add note..."
              class="w-full px-2 py-1 rounded-lg bg-card border border-white/10 text-[11px] text-ink focus:outline-none focus:border-brass"
            />
          </div>
        `).join('') : '<div class="text-xs text-muted py-4 text-center">No items ordered yet.</div>';
      }

      const discountSelect = document.getElementById('tableDiscountSelect');
      const totals = computeTableTotals(table);
      if (discountSelect) discountSelect.value = String(totals.discountPercent);

      const occBanner = document.getElementById('summaryOccasionBanner');
      if (occBanner) {
        if (table.occasion) {
          occBanner.textContent = `Special Occasion: ${table.occasion}`;
          occBanner.classList.remove('hidden');
        } else {
          occBanner.classList.add('hidden');
        }
      }

      const notesBanner = document.getElementById('summaryNotesBanner');
      if (notesBanner) {
        if (table.notes && table.notes.trim()) {
          notesBanner.textContent = `Table Notes: ${table.notes.trim()}`;
          notesBanner.classList.remove('hidden');
        } else {
          notesBanner.classList.add('hidden');
        }
      }

      const activeSeat = getActiveSeat(table);
      const seatSub = activeSeat.orders.reduce((sum, o) => sum + (Number(o.price) || 0), 0);

      const seatSubEl = document.getElementById('seatSubtotal');
      if (seatSubEl) seatSubEl.textContent = formatMoney(seatSub);

      const tableTotalEl = document.getElementById('tableTotal');
      if (tableTotalEl) tableTotalEl.textContent = formatMoney(totals.discountedTotal);

      const gratInput = document.getElementById('gratuityPercentInput');
      if (gratInput && document.activeElement !== gratInput) {
        gratInput.value = String(totals.gratPct);
      }

      const gratAmtEl = document.getElementById('gratuityAmount');
      if (gratAmtEl) gratAmtEl.textContent = formatMoney(totals.gratuityAmount);
    }

    function updateGroupNote(seatId, menuId, prevNote, nextNote) {
      const table = getActiveTable();
      const seat = table.seats.find(s => s.id === seatId);
      if (!seat) return;
      seat.orders.forEach(o => {
        if (o.menuId === menuId && (o.note || '') === prevNote) {
          o.note = nextNote;
        }
      });
      saveAppState();
    }

    function renderAll() {
      renderTables();
      renderSeats();
      renderMenu();
      renderSummary();
      renderHistoryCount();
      renderPickupCount();
    }

    document.getElementById('modalBackdrop')?.addEventListener('click', (e) => {
      if (e.target.id === 'modalBackdrop') closeModal();
    });

    renderAll();
  </script>
</body>
</html>
