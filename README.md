
import React from "react"; import { BrowserRouter as Router, Routes, Route, Link } from "react-router-dom"; import { motion } from "framer-motion";

// Default export: App component (single-file multi-page React site) // Styling uses Tailwind CSS utility classes (assumes Tailwind is configured in project)

export default function App() { return ( <Router> <div className="min-h-screen flex flex-col font-sans text-gray-800"> <Header /> <main className="flex-1"> <Routes> <Route path="/" element={<Home />} /> <Route path="/about" element={<About />} /> <Route path="/services" element={<Services />} /> <Route path="/listings" element={<Listings />} /> <Route path="/blog" element={<Blog />} /> <Route path="/contact" element={<Contact />} /> <Route path="*" element={<NotFound />} /> </Routes> </main> <Footer /> </div> </Router> ); }

function Header() { return ( <header className="bg-white shadow-sm sticky top-0 z-40"> <div className="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between"> <Link to="/" className="flex items-center gap-3"> <div className="w-10 h-10 bg-gradient-to-br from-indigo-600 to-teal-400 rounded-lg flex items-center justify-center text-white font-bold">M</div> <div> <h1 className="text-lg font-semibold">Marketify</h1> <p className="text-xs text-gray-500">Marketing for Real Estate • Hospital • Insurance</p> </div> </Link>

<nav className="hidden md:flex items-center gap-6 text-sm">
      <NavLink to="/">Home</NavLink>
      <NavLink to="/about">About</NavLink>
      <NavLink to="/services">Services</NavLink>
      <NavLink to="/listings">Listings</NavLink>
      <NavLink to="/blog">Blog</NavLink>
      <NavLink to="/contact" className="px-4 py-2 bg-indigo-600 text-white rounded-md">Contact</NavLink>
    </nav>

    <MobileMenu />
  </div>
</header>

); }

function NavLink({ to, children, className = "" }) { return ( <Link to={to} className={hover:underline ${className}}> {children} </Link> ); }

function MobileMenu() { const [open, setOpen] = React.useState(false); return ( <div className="md:hidden"> <button onClick={() => setOpen((s) => !s)} className="p-2"> <svg width="24" height="24" viewBox="0 0 24 24" fill="none"> <path d="M4 6h16M4 12h16M4 18h16" stroke="#111827" strokeWidth="1.5" strokeLinecap="round" /> </svg> </button> {open && ( <div className="absolute right-4 mt-2 w-56 bg-white rounded-lg shadow-lg p-4"> <Link to="/" onClick={() => setOpen(false)} className="block py-2">Home</Link> <Link to="/about" onClick={() => setOpen(false)} className="block py-2">About</Link> <Link to="/services" onClick={() => setOpen(false)} className="block py-2">Services</Link> <Link to="/listings" onClick={() => setOpen(false)} className="block py-2">Listings</Link> <Link to="/contact" onClick={() => setOpen(false)} className="block py-2 font-semibold">Contact</Link> </div> )} </div> ); }

function Footer() { return ( <footer className="bg-gray-50 border-t mt-8"> <div className="max-w-6xl mx-auto px-6 py-8 flex flex-col md:flex-row justify-between gap-6"> <div> <h3 className="text-lg font-semibold">Marketify</h3> <p className="text-sm text-gray-600">Helping you turn visitors into customers with modern marketing and lead capture.</p> </div> <div className="flex gap-6"> <div> <h4 className="text-sm font-medium">Company</h4> <ul className="text-sm text-gray-600 mt-2"> <li><Link to="/about">About</Link></li> <li><Link to="/services">Services</Link></li> <li><Link to="/contact">Contact</Link></li> </ul> </div> <div> <h4 className="text-sm font-medium">Legal</h4> <ul className="text-sm text-gray-600 mt-2"> <li><a href="#">Privacy</a></li> <li><a href="#">Terms</a></li> </ul> </div> </div> </div> <div className="bg-white py-4 border-t"> <div className="max-w-6xl mx-auto px-6 text-sm text-gray-500">© {new Date().getFullYear()} Marketify. All rights reserved.</div> </div> </footer> ); }

// ---------- Pages ----------

function Home() { return ( <section className="max-w-6xl mx-auto px-6 py-12"> <Hero /> <Features /> <CallToAction /> </section> ); }

function Hero() { return ( <div className="grid md:grid-cols-2 gap-8 items-center py-12"> <div> <motion.h2 initial={{ y: 20, opacity: 0 }} animate={{ y: 0, opacity: 1 }} transition={{ duration: 0.5 }} className="text-3xl md:text-4xl font-extrabold leading-tight"> Grow your business with targeted marketing </motion.h2> <p className="mt-4 text-gray-600">Specialized campaigns for real estate, hospitals, and insurance — designed to generate high-quality leads and close more deals.</p>

<div className="mt-6 flex gap-4">
      <Link to="/contact" className="px-5 py-3 bg-indigo-600 text-white rounded-md">Get a Free Consultation</Link>
      <a href="#services" className="px-5 py-3 border rounded-md text-gray-700">View Services</a>
    </div>

    <LeadForm className="mt-8 max-w-md" />
  </div>

  <div className="flex items-center justify-center">
    <div className="w-full max-w-md bg-gradient-to-br from-indigo-50 to-teal-50 border rounded-xl p-6">
      <h3 className="font-semibold">Example Case Study</h3>
      <p className="text-sm text-gray-600 mt-2">A local hospital increased online appointments by 48% in 3 months using targeted ad campaigns and a better booking funnel.</p>
      <ul className="mt-4 text-sm text-gray-700 space-y-2">
        <li>• Ads + Landing Page Optimization</li>
        <li>• Local SEO + Google Business Profile</li>
        <li>• Conversion Rate Optimization</li>
      </ul>
    </div>
  </div>
</div>

); }

function LeadForm({ className = "" }) { const [name, setName] = React.useState(""); const [email, setEmail] = React.useState(""); const [phone, setPhone] = React.useState(""); const [submitted, setSubmitted] = React.useState(false);

function handleSubmit(e) { e.preventDefault(); // For a real site: send to API / CRM. Here we fake submit and show success. setSubmitted(true); setTimeout(() => setSubmitted(false), 4000); }

return ( <form onSubmit={handleSubmit} className={${className} bg-white shadow p-4 rounded-md}> <div className="grid grid-cols-1 md:grid-cols-3 gap-2"> <input required value={name} onChange={(e) => setName(e.target.value)} placeholder="Name" className="p-2 border rounded" /> <input required value={email} onChange={(e) => setEmail(e.target.value)} placeholder="Email" type="email" className="p-2 border rounded" /> <input value={phone} onChange={(e) => setPhone(e.target.value)} placeholder="Phone (optional)" className="p-2 border rounded" /> </div> <div className="mt-3 flex items-center justify-between"> <button type="submit" className="px-4 py-2 bg-teal-600 text-white rounded-md">Request Callback</button> {submitted && <span className="text-sm text-green-600">Thanks — we'll reach out soon.</span>} </div> </form> ); }

function Features() { const cards = [ { title: "Lead Generation", desc: "Targeted funnels, ad campaigns and landing pages." }, { title: "Local SEO", desc: "Get found on Google and map listings by local customers." }, { title: "Reputation", desc: "Review generation and management for trust-building." }, ]; return ( <div id="services" className="mt-12 grid md:grid-cols-3 gap-6"> {cards.map((c) => ( <div key={c.title} className="bg-white p-6 rounded-lg shadow"> <h4 className="font-semibold">{c.title}</h4> <p className="mt-2 text-sm text-gray-600">{c.desc}</p> </div> ))} </div> ); }

function CallToAction() { return ( <div className="mt-12 bg-gradient-to-r from-indigo-600 to-teal-500 text-white p-8 rounded-lg"> <div className="max-w-4xl mx-auto flex flex-col md:flex-row items-center justify-between"> <div> <h3 className="text-xl font-bold">Ready to grow?</h3> <p className="mt-1 text-sm">Book a free 30-minute strategy call and get a custom plan for your business.</p> </div> <Link to="/contact" className="mt-4 md:mt-0 px-5 py-3 bg-white text-indigo-700 rounded-md font-medium">Book a strategy call</Link> </div> </div> ); }

// ---------- Other pages ----------

function About() { return ( <section className="max-w-4xl mx-auto px-6 py-12"> <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} transition={{ duration: 0.4 }}> <h2 className="text-2xl font-bold">About Marketify</h2> <p className="mt-4 text-gray-600">We specialize in digital marketing for real estate agencies, hospitals and insurance brokers. Our team brings expertise in paid ads, content marketing, local SEO, and conversion optimization.</p>

<div className="mt-8 grid md:grid-cols-2 gap-6">
      <div className="bg-white p-6 rounded shadow">
        <h4 className="font-semibold">Our Mission</h4>
        <p className="mt-2 text-sm text-gray-600">Help mission-driven organisations grow sustainably by focusing on measurable ROI and strong user experience.</p>
      </div>

      <div className="bg-white p-6 rounded shadow">
        <h4 className="font-semibold">Our Process</h4>
        <ol className="list-decimal list-inside mt-2 text-sm text-gray-600">
          <li>Research & Audit</li>
          <li>Strategy & Campaign Build</li>
          <li>Measure & Optimize</li>
        </ol>
      </div>
    </div>
  </motion.div>
</section>

); }

function Services() { const services = [ { title: "Paid Ads (Google & Meta)", desc: "Campaign creation, A/B testing, and optimization." }, { title: "Landing Page Design", desc: "High-converting pages tailored to each audience." }, { title: "Local SEO & GBP", desc: "Maps optimization and local presence management." }, { title: "Content & Email", desc: "Thought leadership, nurture flows and retention." }, ]; return ( <section className="max-w-6xl mx-auto px-6 py-12"> <h2 className="text-2xl font-bold">Services</h2> <p className="text-gray-600 mt-2">Flexible packages designed to scale with your business.</p> <div className="mt-6 grid md:grid-cols-2 gap-6"> {services.map((s) => ( <div key={s.title} className="bg-white p-6 rounded shadow"> <h4 className="font-semibold">{s.title}</h4> <p className="mt-2 text-sm text-gray-600">{s.desc}</p> <Link to="/contact" className="mt-4 inline-block text-sm text-indigo-600">Get a quote</Link> </div> ))} </div> </section> ); }

function Listings() { // Generic page: in real estate this would be properties; in hospital this could be departments; in insurance this could be policies const items = Array.from({ length: 6 }).map((_, i) => ({ title: Sample Item ${i + 1}, desc: Short description for item ${i + 1}., })); return ( <section className="max-w-6xl mx-auto px-6 py-12"> <h2 className="text-2xl font-bold">Listings</h2> <p className="mt-2 text-gray-600">Explore our featured listings and offerings.</p> <div className="mt-6 grid md:grid-cols-3 gap-6"> {items.map((it) => ( <div key={it.title} className="bg-white p-4 rounded shadow"> <div className="h-40 bg-gray-100 rounded mb-3 flex items-center justify-center">Image</div> <h4 className="font-semibold">{it.title}</h4> <p className="text-sm text-gray-600">{it.desc}</p> <Link to="/contact" className="mt-3 inline-block text-sm text-indigo-600">Enquire</Link> </div> ))} </div> </section> ); }

function Blog() { const posts = Array.from({ length: 3 }).map((_, i) => ({ title: Marketing Tip ${i + 1}, excerpt: Quick tip to improve conversions for your business. })); return ( <section className="max-w-4xl mx-auto px-6 py-12"> <h2 className="text-2xl font-bold">Blog</h2> <div className="mt-6 space-y-4"> {posts.map((p) => ( <article key={p.title} className="bg-white p-4 rounded shadow"> <h3 className="font-semibold">{p.title}</h3> <p className="text-sm text-gray-600 mt-2">{p.excerpt}</p> <Link to="/blog" className="text-sm text-indigo-600 mt-2 inline-block">Read more</Link> </article> ))} </div> </section> ); }

function Contact() { const [message, setMessage] = React.useState(""); const [name, setName] = React.useState(""); const [email, setEmail] = React.useState(""); const [sent, setSent] = React.useState(false);

function send(e) { e.preventDefault(); setSent(true); // In production: POST to an API or send to a CRM setTimeout(() => setSent(false), 4000); }

return ( <section className="max-w-4xl mx-auto px-6 py-12"> <h2 className="text-2xl font-bold">Contact Us</h2> <p className="mt-2 text-gray-600">Fill out the form and we'll get back to you within one business day.</p>

<form onSubmit={send} className="mt-6 bg-white p-6 rounded shadow">
    <div className="grid md:grid-cols-2 gap-4">
      <input required value={name} onChange={(e) => setName(e.target.value)} placeholder="Your name" className="p-2 border rounded" />
      <input required value={email} onChange={(e) => setEmail(e.target.value)} placeholder="Your email" type="email" className="p-2 border rounded" />
    </div>
    <textarea required value={message} onChange={(e) => setMessage(e.target.value)} placeholder="How can we help you?" className="w-full mt-4 p-2 border rounded h-32" />
    <div className="mt-4 flex items-center justify-between">
      <button className="px-4 py-2 bg-indigo-600 text-white rounded">Send Message</button>
      {sent && <span className="text-sm text-green-600">Message sent — thanks!</span>}
    </div>
  </form>

  <div className="mt-8 grid md:grid-cols-2 gap-6">
    <div className="bg-white p-6 rounded shadow">
      <h4 className="font-semibold">Office</h4>
      <p className="text-sm text-gray-600 mt-2">123 Main St, Your City</p>
      <p className="text-sm text-gray-600">Phone: +1 555 123 4567</p>
    </div>

    <div className="bg-white p-6 rounded shadow">
      <h4 className="font-semibold">Business Hours</h4>
      <p className="text-sm text-gray-600 mt-2">Mon - Fri: 9am - 6pm</p>
      <p className="text-sm text-gray-600">Sat: 10am - 2pm</p>
    </div>
  </div>
</section>

); }

function NotFound() { return ( <section className="max-w-4xl mx-auto px-6 py-24 text-center"> <h2 className="text-3xl font-bold">Page not found</h2> <p className="mt-4 text-gray-600">The page you were looking for doesn't exist.</p> <Link to="/" className="mt-6 inline-block px-4 py-2 bg-indigo-600 text-white rounded">Back to Home</Link> </section> ); }
