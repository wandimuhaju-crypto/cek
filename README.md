import React, { useMemo, useState } from "react";
import { motion } from "framer-motion";
import {
  Sparkles,
  ShieldCheck,
  Truck,
  Star,
  MessageCircle,
  ShoppingBag,
  Search,
  Droplets,
  SprayCan,
  Home,
  Menu,
  X,
  CheckCircle2,
} from "lucide-react";

const CONTACT = {
  whatsapp: "https://wa.me/6281234567890?text=Halo%20DNS%20Clean%2C%20saya%20mau%20order",
  shopee: "#",
  tokopedia: "#",
};

const products = [
  {
    name: "DNS Anti Kutu Kasur",
    category: "Rumah",
    price: "Mulai Rp39.000",
    desc: "Solusi praktis untuk area kasur, sofa, lipatan, dan sudut tersembunyi.",
    tag: "Best Seller",
    emoji: "🛏️",
  },
  {
    name: "DNS Linen Spray",
    category: "Parfum",
    price: "Mulai Rp29.000",
    desc: "Bikin sprei, kamar, dan ruangan terasa lebih fresh dan nyaman.",
    tag: "Wangi Fresh",
    emoji: "🌸",
  },
  {
    name: "DNS Pelicin Setrika",
    category: "Laundry",
    price: "Mulai Rp25.000",
    desc: "Membantu pakaian lebih licin saat disetrika dan tetap harum.",
    tag: "Laundry",
    emoji: "👕",
  },
  {
    name: "DNS Parfume Laundry",
    category: "Laundry",
    price: "Mulai Rp35.000",
    desc: "Aroma tahan lama untuk kebutuhan laundry dan pakaian harian.",
    tag: "Favorit",
    emoji: "🧺",
  },
  {
    name: "DNS Anti Sumbat",
    category: "Dapur & Kamar Mandi",
    price: "Mulai Rp45.000",
    desc: "Untuk membantu mengatasi saluran mampet di rumah.",
    tag: "Praktis",
    emoji: "🚿",
  },
  {
    name: "Oven & Cookware Cleaner",
    category: "Dapur",
    price: "Mulai Rp49.000",
    desc: "Membersihkan kerak dan noda membandel pada alat dapur.",
    tag: "Dapur Bersih",
    emoji: "🍳",
  },
];

const categories = ["Semua", "Rumah", "Laundry", "Parfum", "Dapur", "Dapur & Kamar Mandi"];

function ProductMockup({ emoji }) {
  return (
    <div className="relative mx-auto flex h-36 w-28 items-end justify-center">
      <div className="absolute bottom-0 h-28 w-24 rounded-[1.8rem] border border-sky-100 bg-white shadow-lg">
        <div className="mx-auto mt-3 h-5 w-11 rounded-full bg-sky-100" />
        <div className="mx-auto mt-4 flex h-14 w-16 items-center justify-center rounded-2xl bg-gradient-to-br from-sky-50 to-emerald-50 text-3xl">
          {emoji}
        </div>
        <div className="mx-auto mt-3 h-2 w-14 rounded-full bg-sky-200" />
        <div className="mx-auto mt-2 h-2 w-10 rounded-full bg-emerald-200" />
      </div>
      <div className="absolute top-0 h-7 w-12 rounded-t-xl bg-white shadow-md" />
    </div>
  );
}

function Header() {
  const [open, setOpen] = useState(false);
  const nav = ["Produk", "Keunggulan", "Bundling", "Kontak"];

  return (
    <header className="sticky top-0 z-50 border-b border-white/60 bg-white/85 backdrop-blur-xl">
      <div className="mx-auto flex max-w-7xl items-center justify-between px-4 py-3 sm:px-6 lg:px-8">
        <a href="#home" className="flex items-center gap-3">
          <div className="flex h-11 w-11 items-center justify-center rounded-full bg-sky-600 text-white shadow-md">
            <Droplets size={24} />
          </div>
          <div>
            <p className="text-lg font-black tracking-tight text-sky-700">DNS CLEAN</p>
            <p className="-mt-1 text-xs font-medium text-slate-500">Cleaning Solutions</p>
          </div>
        </a>

        <nav className="hidden items-center gap-7 md:flex">
          {nav.map((item) => (
            <a key={item} href={`#${item.toLowerCase()}`} className="text-sm font-semibold text-slate-600 transition hover:text-sky-700">
              {item}
            </a>
          ))}
        </nav>

        <div className="hidden items-center gap-2 md:flex">
          <a href={CONTACT.shopee} className="rounded-full border border-sky-200 px-4 py-2 text-sm font-bold text-sky-700 hover:bg-sky-50">
            Shopee
          </a>
          <a href={CONTACT.whatsapp} className="rounded-full bg-sky-600 px-4 py-2 text-sm font-bold text-white shadow-md hover:bg-sky-700">
            Order WA
          </a>
        </div>

        <button onClick={() => setOpen(!open)} className="rounded-xl border p-2 md:hidden" aria-label="Buka menu">
          {open ? <X /> : <Menu />}
        </button>
      </div>

      {open && (
        <div className="border-t bg-white px-4 py-4 md:hidden">
          <div className="flex flex-col gap-3">
            {nav.map((item) => (
              <a key={item} href={`#${item.toLowerCase()}`} onClick={() => setOpen(false)} className="rounded-xl px-3 py-2 font-semibold text-slate-700 hover:bg-sky-50">
                {item}
              </a>
            ))}
            <a href={CONTACT.whatsapp} className="rounded-xl bg-sky-600 px-3 py-3 text-center font-bold text-white">
              Order via WhatsApp
            </a>
          </div>
        </div>
      )}
    </header>
  );
}

function Hero() {
  return (
    <section id="home" className="relative overflow-hidden bg-gradient-to-br from-sky-50 via-white to-emerald-50">
      <div className="absolute -left-20 top-20 h-72 w-72 rounded-full bg-sky-200/40 blur-3xl" />
      <div className="absolute -right-24 bottom-10 h-80 w-80 rounded-full bg-emerald-200/40 blur-3xl" />

      <div className="mx-auto grid max-w-7xl items-center gap-10 px-4 py-16 sm:px-6 lg:grid-cols-2 lg:px-8 lg:py-24">
        <motion.div initial={{ opacity: 0, y: 18 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.6 }}>
          <div className="mb-5 inline-flex items-center gap-2 rounded-full border border-emerald-200 bg-white px-4 py-2 text-sm font-bold text-emerald-700 shadow-sm">
            <Sparkles size={17} /> Solusi kebersihan rumah & laundry
          </div>
          <h1 className="text-4xl font-black leading-tight tracking-tight text-slate-900 sm:text-5xl lg:text-6xl">
            Produk pembersih <span className="text-sky-700">DNS Clean</span> untuk rumah lebih bersih dan wangi.
          </h1>
          <p className="mt-5 max-w-xl text-base leading-8 text-slate-600 sm:text-lg">
            Temukan produk pembersih, pewangi laundry, anti sumbat, hingga solusi kebersihan kasur. Cocok untuk kebutuhan rumah, laundry, dan toko online.
          </p>
          <div className="mt-8 flex flex-col gap-3 sm:flex-row">
            <a href={CONTACT.whatsapp} className="inline-flex items-center justify-center gap-2 rounded-full bg-sky-600 px-6 py-4 text-base font-black text-white shadow-lg shadow-sky-200 transition hover:-translate-y-0.5 hover:bg-sky-700">
              <MessageCircle size={20} /> Order Sekarang
            </a>
            <a href="#produk" className="inline-flex items-center justify-center gap-2 rounded-full border border-slate-200 bg-white px-6 py-4 text-base font-black text-slate-800 shadow-sm transition hover:-translate-y-0.5 hover:bg-slate-50">
              <ShoppingBag size={20} /> Lihat Produk
            </a>
          </div>
          <div className="mt-8 grid max-w-xl grid-cols-3 gap-3">
            {["Aman digunakan", "Wangi fresh", "Siap kirim"].map((item) => (
              <div key={item} className="rounded-2xl border border-white bg-white/80 p-4 text-center shadow-sm">
                <CheckCircle2 className="mx-auto mb-2 text-emerald-600" size={20} />
                <p className="text-xs font-bold text-slate-600 sm:text-sm">{item}</p>
              </div>
            ))}
          </div>
        </motion.div>

        <motion.div initial={{ opacity: 0, scale: 0.96 }} animate={{ opacity: 1, scale: 1 }} transition={{ duration: 0.7 }} className="relative">
          <div className="relative rounded-[2rem] border border-white bg-white/80 p-5 shadow-2xl shadow-sky-100 backdrop-blur">
            <div className="rounded-[1.5rem] bg-gradient-to-br from-sky-100 via-white to-emerald-100 p-5">
              <div className="mb-5 flex items-center justify-between rounded-2xl bg-white p-4 shadow-sm">
                <div>
                  <p className="text-sm font-bold text-slate-500">Promo Live</p>
                  <p className="text-xl font-black text-slate-900">Hari Ini</p>
                </div>
                <Star className="fill-yellow-400 text-yellow-400" />
              </div>
              <div className="grid grid-cols-2 gap-4">
                {products.slice(0, 4).map((p) => (
                  <div key={p.name} className="rounded-3xl bg-white p-4 shadow-sm">
                    <ProductMockup emoji={p.emoji} />
                    <p className="mt-3 line-clamp-1 text-center text-sm font-black text-slate-800">{p.name.replace("DNS ", "")}</p>
                  </div>
                ))}
              </div>
            </div>
          </div>
          <div className="absolute -bottom-5 -left-4 rounded-2xl bg-emerald-600 px-5 py-4 text-white shadow-lg">
            <p className="text-xs font-bold opacity-80">Bundling hemat</p>
            <p className="text-lg font-black">Siap jualan online</p>
          </div>
        </motion.div>
      </div>
    </section>
  );
}

function Products() {
  const [active, setActive] = useState("Semua");
  const [search, setSearch] = useState("");

  const filtered = useMemo(() => {
    return products.filter((p) => {
      const matchCategory = active === "Semua" || p.category === active;
      const matchSearch = p.name.toLowerCase().includes(search.toLowerCase()) || p.desc.toLowerCase().includes(search.toLowerCase());
      return matchCategory && matchSearch;
    });
  }, [active, search]);

  return (
    <section id="produk" className="bg-white py-16 sm:py-20">
      <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div className="mx-auto max-w-2xl text-center">
          <p className="text-sm font-black uppercase tracking-[0.2em] text-sky-600">Produk DNS Clean</p>
          <h2 className="mt-3 text-3xl font-black tracking-tight text-slate-900 sm:text-4xl">Pilih produk sesuai kebutuhan pelanggan</h2>
          <p className="mt-4 text-slate-600">Website ini bisa dipakai sebagai katalog online, landing page iklan, atau halaman order via WhatsApp.</p>
        </div>

        <div className="mt-10 flex flex-col gap-4 lg:flex-row lg:items-center lg:justify-between">
          <div className="flex flex-wrap gap-2">
            {categories.map((cat) => (
              <button key={cat} onClick={() => setActive(cat)} className={`rounded-full px-4 py-2 text-sm font-bold transition ${active === cat ? "bg-sky-600 text-white shadow-md" : "bg-slate-100 text-slate-600 hover:bg-sky-50 hover:text-sky-700"}`}>
                {cat}
              </button>
            ))}
          </div>
          <div className="relative w-full lg:w-80">
            <Search className="absolute left-4 top-1/2 -translate-y-1/2 text-slate-400" size={18} />
            <input value={search} onChange={(e) => setSearch(e.target.value)} placeholder="Cari produk..." className="w-full rounded-full border border-slate-200 py-3 pl-11 pr-4 outline-none ring-sky-100 focus:border-sky-400 focus:ring-4" />
          </div>
        </div>

        <div className="mt-8 grid gap-5 sm:grid-cols-2 lg:grid-cols-3">
          {filtered.map((product) => (
            <motion.article key={product.name} layout className="group rounded-[2rem] border border-slate-100 bg-white p-5 shadow-sm transition hover:-translate-y-1 hover:shadow-xl">
              <div className="rounded-[1.5rem] bg-gradient-to-br from-sky-50 to-emerald-50 p-5">
                <div className="mb-3 flex items-center justify-between">
                  <span className="rounded-full bg-white px-3 py-1 text-xs font-black text-emerald-700 shadow-sm">{product.tag}</span>
                  <span className="text-xs font-bold text-slate-500">{product.category}</span>
                </div>
                <ProductMockup emoji={product.emoji} />
              </div>
              <div className="mt-5">
                <h3 className="text-xl font-black text-slate-900">{product.name}</h3>
                <p className="mt-2 min-h-[48px] text-sm leading-6 text-slate-600">{product.desc}</p>
                <div className="mt-5 flex items-center justify-between gap-3">
                  <p className="font-black text-sky-700">{product.price}</p>
                  <a href={CONTACT.whatsapp} className="rounded-full bg-slate-900 px-4 py-2 text-sm font-bold text-white transition hover:bg-sky-700">
                    Order
                  </a>
                </div>
              </div>
            </motion.article>
          ))}
        </div>
      </div>
    </section>
  );
}

function Benefits() {
  const items = [
    { icon: ShieldCheck, title: "Produk terpercaya", desc: "Cocok untuk kebutuhan rumah tangga, laundry, dan kebersihan harian." },
    { icon: SprayCan, title: "Praktis digunakan", desc: "Mudah diaplikasikan dengan panduan penggunaan yang simpel." },
    { icon: Truck, title: "Siap kirim", desc: "Arahkan pembeli ke WhatsApp, Shopee, atau Tokopedia." },
    { icon: Home, title: "Banyak kebutuhan", desc: "Mulai dari kamar, pakaian, dapur, lantai, sampai saluran air." },
  ];

  return (
    <section id="keunggulan" className="bg-slate-50 py-16 sm:py-20">
      <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div className="grid gap-10 lg:grid-cols-[0.9fr_1.1fr] lg:items-center">
          <div>
            <p className="text-sm font-black uppercase tracking-[0.2em] text-emerald-600">Kenapa DNS Clean?</p>
            <h2 className="mt-3 text-3xl font-black tracking-tight text-slate-900 sm:text-4xl">Bikin pembeli lebih yakin sebelum checkout.</h2>
            <p className="mt-4 leading-8 text-slate-600">Bagian ini bisa dipakai untuk menjelaskan keunggulan brand, manfaat produk, dan alasan kenapa pelanggan harus beli sekarang.</p>
          </div>
          <div className="grid gap-4 sm:grid-cols-2">
            {items.map((item) => (
              <div key={item.title} className="rounded-[2rem] border border-white bg-white p-6 shadow-sm">
                <div className="mb-4 flex h-12 w-12 items-center justify-center rounded-2xl bg-sky-100 text-sky-700">
                  <item.icon />
                </div>
                <h3 className="text-lg font-black text-slate-900">{item.title}</h3>
                <p className="mt-2 text-sm leading-6 text-slate-600">{item.desc}</p>
              </div>
            ))}
          </div>
        </div>
      </div>
    </section>
  );
}

function Bundle() {
  return (
    <section id="bundling" className="bg-white py-16 sm:py-20">
      <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div className="overflow-hidden rounded-[2.5rem] bg-gradient-to-br from-sky-700 to-emerald-700 shadow-2xl shadow-sky-100">
          <div className="grid gap-8 p-6 sm:p-10 lg:grid-cols-2 lg:p-14">
            <div className="text-white">
              <p className="inline-flex rounded-full bg-white/15 px-4 py-2 text-sm font-black backdrop-blur">Paket hemat untuk jualan</p>
              <h2 className="mt-6 text-3xl font-black tracking-tight sm:text-4xl">Buat promo bundling agar pembeli lebih cepat checkout.</h2>
              <p className="mt-4 leading-8 text-sky-50">Contoh paket bisa diubah sesuai stok: Anti Kutu Kasur + Linen Spray, Paket Laundry Fresh, atau Paket Dapur Bersih.</p>
              <div className="mt-7 flex flex-col gap-3 sm:flex-row">
                <a href={CONTACT.whatsapp} className="rounded-full bg-white px-6 py-4 text-center font-black text-sky-700 shadow-lg hover:bg-sky-50">
                  Tanya Paket
                </a>
                <a href={CONTACT.tokopedia} className="rounded-full border border-white/40 px-6 py-4 text-center font-black text-white hover:bg-white/10">
                  Tokopedia
                </a>
              </div>
            </div>

            <div className="grid gap-4 sm:grid-cols-2">
              {["FreshNest Bundle", "Laundry Fresh Pack", "Dapur Bersih Pack", "Rumah Wangi Pack"].map((bundle, idx) => (
                <div key={bundle} className="rounded-[2rem] bg-white/95 p-5 shadow-lg">
                  <div className="mb-4 flex h-12 w-12 items-center justify-center rounded-2xl bg-emerald-100 text-2xl">
                    {idx === 0 ? "🛏️" : idx === 1 ? "🧺" : idx === 2 ? "🍳" : "🏠"}
                  </div>
                  <h3 className="font-black text-slate-900">{bundle}</h3>
                  <p className="mt-2 text-sm leading-6 text-slate-600">Paket promo yang bisa dipasang untuk live, katalog, dan marketplace.</p>
                </div>
              ))}
            </div>
          </div>
        </div>
      </div>
    </section>
  );
}

function Contact() {
  return (
    <section id="kontak" className="bg-slate-950 py-16 text-white sm:py-20">
      <div className="mx-auto max-w-5xl px-4 text-center sm:px-6 lg:px-8">
        <p className="text-sm font-black uppercase tracking-[0.2em] text-sky-300">Siap order?</p>
        <h2 className="mt-3 text-3xl font-black tracking-tight sm:text-5xl">Hubungi DNS Clean dan mulai belanja produk kebersihan favoritmu.</h2>
        <p className="mx-auto mt-5 max-w-2xl leading-8 text-slate-300">Klik tombol di bawah untuk diarahkan ke WhatsApp atau marketplace. Link bisa diganti sesuai toko resmi milik DNS Clean.</p>
        <div className="mt-8 flex flex-col justify-center gap-3 sm:flex-row">
          <a href={CONTACT.whatsapp} className="inline-flex items-center justify-center gap-2 rounded-full bg-sky-500 px-7 py-4 font-black text-white shadow-lg shadow-sky-950 hover:bg-sky-400">
            <MessageCircle /> WhatsApp
          </a>
          <a href={CONTACT.shopee} className="inline-flex items-center justify-center gap-2 rounded-full bg-white px-7 py-4 font-black text-slate-950 hover:bg-slate-100">
            <ShoppingBag /> Shopee
          </a>
          <a href={CONTACT.tokopedia} className="inline-flex items-center justify-center gap-2 rounded-full border border-white/20 px-7 py-4 font-black text-white hover:bg-white/10">
            <ShoppingBag /> Tokopedia
          </a>
        </div>
      </div>
    </section>
  );
}

export default function DNSCleanWebsite() {
  return (
    <main className="min-h-screen bg-white font-sans text-slate-900">
      <Header />
      <Hero />
      <Products />
      <Benefits />
      <Bundle />
      <Contact />
      <footer className="bg-slate-950 px-4 pb-8 text-center text-sm text-slate-500">
        © 2026 DNS Clean. Website katalog & landing page penjualan.
      </footer>
    </main>
  );
}
