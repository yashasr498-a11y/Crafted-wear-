import React, { useState } from "react"; import { motion, AnimatePresence } from "framer-motion";

// Single-file React component for a luxury-youth POD brand landing + shop // Requirements: Tailwind CSS and framer-motion installed in your project // Usage: drop into src/App.jsx of a Create React App / Vite + Tailwind setup

const SAMPLE_PRODUCTS = [ { id: 1, name: "Midnight Edit Tee", price: 1299, tag: "Limited Drop", desc: "Premium bio-washed cotton. Oversized luxury fit.", img: "https://picsum.photos/seed/tee1/800/800", theme: "Minimal", }, { id: 2, name: "Neon Script Hoodie", price: 2299, tag: "Drop #02", desc: "Soft fleece inside. Perfect for nights out.", img: "https://picsum.photos/seed/hoodie2/800/800", theme: "Street", }, { id: 3, name: "Aurora Oversized Tee", price: 1499, tag: "Best Seller", desc: "Floaty drape, premium print that lasts.", img: "https://picsum.photos/seed/tee3/800/800", theme: "Art", }, { id: 4, name: "Signature Tote", price: 699, tag: "Accessory", desc: "Heavy canvas tote with embroidered logo.", img: "https://picsum.photos/seed/tote4/800/800", theme: "Minimal", }, ];

export default function App() { const [products] = useState(SAMPLE_PRODUCTS); const [selected, setSelected] = useState(null); const [query, setQuery] = useState(""); const [filter, setFilter] = useState("All"); const [cart, setCart] = useState([]);

const filtered = products.filter((p) => { const byQuery = p.name.toLowerCase().includes(query.toLowerCase()); const byFilter = filter === "All" || p.theme === filter; return byQuery && byFilter; });

function addToCart(product) { setCart((c) => [...c, product]); alert(${product.name} added to cart); }

return ( <div className="min-h-screen bg-[#FBF8F5] text-slate-900 font-sans"> <header className="max-w-6xl mx-auto px-6 py-6 flex items-center justify-between"> <div className="flex items-center gap-3"> <div className="w-10 h-10 rounded-2xl bg-black text-white flex items-center justify-center font-bold">C</div> <div> <div className="text-xl font-semibold">Craftr</div> <div className="text-xs text-slate-500">Wear Your Story</div> </div> </div>

<nav className="hidden md:flex gap-6 items-center text-sm">
      <a href="#drops" className="hover:underline">Drops</a>
      <a href="#shop" className="hover:underline">Shop</a>
      <a href="#about" className="hover:underline">About</a>
      <a href="#contact" className="hover:underline">Contact</a>
      <button
        onClick={() => alert('Replace this with proper checkout flow')}
        className="ml-4 px-4 py-2 rounded-2xl shadow-sm bg-black text-white text-sm"
      >
        Cart ({cart.length})
      </button>
    </nav>

    <div className="md:hidden">
      <button onClick={() => alert('Mobile menu placeholder')} className="px-3 py-2 rounded-md border">Menu</button>
    </div>
  </header>

  <main className="max-w-6xl mx-auto px-6">
    {/* HERO */}
    <section className="grid md:grid-cols-2 gap-8 items-center mt-6">
      <motion.div
        initial={{ opacity: 0, x: -30 }}
        animate={{ opacity: 1, x: 0 }}
        transition={{ duration: 0.6 }}
        className="py-12"
      >
        <h1 className="text-4xl md:text-5xl font-extrabold leading-tight">Limited drops. Infinite attitude.</h1>
        <p className="mt-4 text-slate-600 max-w-xl">A luxury-youth label built for expression. Premium fabrics, small runs, big personality. Drop culture meets couture fit.</p>

        <div className="mt-6 flex gap-3">
          <a href="#shop" className="px-5 py-3 rounded-2xl bg-black text-white font-semibold shadow-md">Explore Collection</a>
          <button onClick={() => alert('Join waitlist placeholder')} className="px-5 py-3 rounded-2xl border">Join Waitlist</button>
        </div>

        <div className="mt-8 flex gap-4 text-sm text-slate-500">
          <div className="p-3 bg-white rounded-2xl shadow-sm">Free shipping over ₹2,000</div>
          <div className="p-3 bg-white rounded-2xl shadow-sm">Sustainably sourced cotton</div>
        </div>
      </motion.div>

      <motion.div
        initial={{ opacity: 0, scale: 0.96 }}
        animate={{ opacity: 1, scale: 1 }}
        transition={{ duration: 0.6 }}
        className="relative"
      >
        <div className="rounded-3xl overflow-hidden shadow-2xl">
          <img src="https://picsum.photos/seed/hero/1200/900" alt="hero" className="w-full h-[420px] object-cover" />
        </div>
        <div className="absolute -bottom-6 left-6 bg-white rounded-2xl p-4 shadow-lg border">
          <div className="text-xs text-slate-500">Now live</div>
          <div className="font-semibold">Drop #03 — Neon Edit</div>
        </div>
      </motion.div>
    </section>

    {/* Trending / Drops */}
    <section id="drops" className="mt-20">
      <h2 className="text-2xl font-bold">Trending Drops</h2>
      <p className="text-slate-600 mt-2 max-w-2xl">Curated small runs — crafted details, premium prints.</p>

      <div className="grid sm:grid-cols-2 lg:grid-cols-4 gap-6 mt-6">
        {products.map((p) => (
          <motion.div
            key={p.id}
            whileHover={{ y: -6 }}
            className="bg-white rounded-2xl p-4 shadow-sm transform"
          >
            <div className="relative rounded-xl overflow-hidden">
              <img src={p.img} alt={p.name} className="w-full h-56 object-cover" />
              <div className="absolute top-3 left-3 bg-black text-white px-3 py-1 rounded-full text-xs">{p.tag}</div>
            </div>
            <div className="mt-3">
              <div className="flex items-center justify-between">
                <div>
                  <div className="font-semibold">{p.name}</div>
                  <div className="text-xs text-slate-500 mt-1">{p.desc}</div>
                </div>
                <div className="font-semibold">₹{p.price}</div>
              </div>

              <div className="mt-4 flex gap-3">
                <button onClick={() => setSelected(p)} className="flex-1 px-3 py-2 rounded-2xl border">Quick view</button>
                <button onClick={() => addToCart(p)} className="px-4 py-2 rounded-2xl bg-black text-white">Add</button>
              </div>
            </div>
          </motion.div>
        ))}
      </div>
    </section>

    {/* Shop (search + filters) */}
    <section id="shop" className="mt-20">
      <div className="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
        <div>
          <h3 className="text-xl font-bold">Shop</h3>
          <p className="text-slate-600 text-sm">Luxury finishes. Youth energy.</p>
        </div>

        <div className="flex gap-3 items-center">
          <input
            value={query}
            onChange={(e) => setQuery(e.target.value)}
            placeholder="Search products..."
            className="px-4 py-2 rounded-2xl border bg-white"
          />

          <select value={filter} onChange={(e) => setFilter(e.target.value)} className="px-4 py-2 rounded-2xl border bg-white">
            <option>All</option>
            <option>Minimal</option>
            <option>Street</option>
            <option>Art</option>
          </select>
        </div>
      </div>

      <div className="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 mt-6">
        {filtered.map((p) => (
          <ProductCard key={p.id} p={p} onQuick={() => setSelected(p)} onAdd={() => addToCart(p)} />
        ))}
      </div>
    </section>

    {/* About */}
    <section id="about" className="mt-20 bg-white rounded-2xl p-8 shadow-sm">
      <div className="grid md:grid-cols-2 gap-6 items-center">
        <div>
          <h3 className="text-2xl font-bold">About Craftr</h3>
          <p className="text-slate-600 mt-4">Born from a love of street culture and premium tailoring, Craftr makes small-run apparel for people who want to stand out without shouting. We use POD for low waste and focus on fit, finish, and storytelling.</p>

          <ul className="mt-4 text-sm text-slate-600 space-y-2">
            <li>• Small drops (limited runs)</li>
            <li>• Premium fabrics & fit</li>
            <li>• Sustainable packaging</li>
          </ul>
        </div>

        <div className="rounded-xl overflow-hidden">
          <img src="https://picsum.photos/seed/about/800/600" alt="about" className="w-full h-64 object-cover rounded-xl" />
        </div>
      </div>
    </section>

    {/* Contact */}
    <section id="contact" className="mt-12 py-12">
      <div className="bg-gradient-to-r from-[#F7F3EE] to-white rounded-2xl p-8 md:p-12 shadow-sm">
        <div className="max-w-3xl">
          <h4 className="text-xl font-bold">Stay in the loop</h4>
          <p className="text-slate-600 mt-2">Join the tribe and get early access to drops + 10% off your first order.</p>

          <form
            onSubmit={(e) => {
              e.preventDefault();
              alert('Subscribed — replace with Mailchimp / Klaviyo integration');
            }}
            className="mt-4 flex gap-3"
          >
            <input required placeholder="Your email" className="flex-1 px-4 py-3 rounded-2xl border bg-white" />
            <button className="px-6 py-3 rounded-2xl bg-black text-white">Join</button>
          </form>
        </div>
      </div>
    </section>

    <footer className="mt-16 py-8 text-sm text-slate-500 text-center">
      © {new Date().getFullYear()} Craftr • Crafted in India • Terms • Privacy
    </footer>
  </main>

  {/* Product Modal */}
  <AnimatePresence>
    {selected && (
      <motion.div
        initial={{ opacity: 0 }}
        animate={{ opacity: 1 }}
        exit={{ opacity: 0 }}
        className="fixed inset-0 bg-black/40 flex items-center justify-center z-50 p-4"
        onClick={() => setSelected(null)}
      >
        <motion.div
          initial={{ y: 20, scale: 0.98 }}
          animate={{ y: 0, scale: 1 }}
          exit={{ y: 20, scale: 0.98 }}
          className="bg-white rounded-3xl max-w-3xl w-full overflow-hidden shadow-2xl"
          onClick={(e) => e.stopPropagation()}
        >
          <div className="grid md:grid-cols-2">
            <div className="p-6">
              <img src={selected.img} alt={selected.name} className="w-full h-80 object-cover rounded-xl" />
            </div>
            <div className="p-6">
              <div className="flex items-center justify-between">
                <div>
                  <div className="text-xs text-slate-500">{selected.tag}</div>
                  <h3 className="text-2xl font-bold">{selected.name}</h3>
                </div>
                <div className="font-bold text-xl">₹{selected.price}</div>
              </div>

              <p className="mt-4 text-slate-600">{selected.desc}</p>

              <div className="mt-6 flex gap-3">
                <button onClick={() => addToCart(selected)} className="px-5 py-3 rounded-2xl bg-black text-white">Add to cart</button>
                <button onClick={() => alert('Customize flow placeholder')} className="px-5 py-3 rounded-2xl border">Customize</button>
              </div>

              <div className="mt-6 text-sm text-slate-500">Fit notes: Model is 6'0" & wears M. For oversize, size up.</div>
            </div>
          </div>
        </motion.div>
      </motion.div>
    )}
  </AnimatePresence>
</div>

); }

function ProductCard({ p, onQuick, onAdd }) { return ( <motion.div whileHover={{ y: -6 }} className="bg-white rounded-2xl p-4 shadow-sm"> <div className="relative rounded-xl overflow-hidden"> <img src={p.img} alt={p.name} className="w-full h-64 object-cover rounded-xl" /> <div className="absolute top-3 left-3 bg-black text-white px-3 py-1 rounded-full text-xs">{p.tag}</div> </div>

<div className="mt-3">
    <div className="flex items-center justify-between">
      <div>
        <div className="font-semibold">{p.name}</div>
        <div className="text-xs text-slate-500 mt-1">{p.desc}</div>
      </div>
      <div className="font-semibold">₹{p.price}</div>
    </div>

    <div className="mt-4 flex gap-3">
      <button onClick={onQuick} className="flex-1 px-3 py-2 rounded-2xl border">Quick view</button>
      <button onClick={onAdd} className="px-4 py-2 rounded-2xl bg-black text-white">Add</button>
    </div>
  </div>
</motion.div>

); }
