# motortirana
rent a moto
import { useEffect, useState } from "react";
import { Compass, X } from "lucide-react";

const links = [
  { label: "Fleet", href: "#fleet" },
  { label: "Experience", href: "#experience" },
  { label: "How It Works", href: "#how" },
  { label: "Reserve", href: "#reserve" },
];

export default function Navbar() {
  const [scrolled, setScrolled] = useState(false);
  const [open, setOpen] = useState(false);
  const [angle, setAngle] = useState(0);

  useEffect(() => {
    const onScroll = () => setScrolled(window.scrollY > 40);
    window.addEventListener("scroll", onScroll, { passive: true });
    return () => window.removeEventListener("scroll", onScroll);
  }, []);

  useEffect(() => {
    const onMove = (e) => {
      const cx = window.innerWidth / 2;
      const cy = window.innerHeight / 2;
      const theta = Math.atan2(e.clientY - cy, e.clientX - cx) * (180 / Math.PI);
      setAngle(theta + 90);
    };
    window.addEventListener("mousemove", onMove);
    return () => window.removeEventListener("mousemove", onMove);
  }, []);

  const go = (href) => {
    setOpen(false);
    document.querySelector(href)?.scrollIntoView({ behavior: "smooth" });
  };

  return (
    <>
      <header
        className={`fixed top-0 left-0 right-0 z-50 transition-all duration-500 ${
          scrolled ? "py-3 bg-background/80 backdrop-blur-md" : "py-6 bg-transparent"
        }`}
      >
        <div className="mx-auto max-w-screen-2xl px-[8vw] flex items-center justify-between">
          <a
            href="#top"
            onClick={(e) => { e.preventDefault(); go("#top"); }}
            className="font-display text-xl md:text-2xl tracking-tight leading-none"
          >
            MOTOR<span className="text-accent">TIRANA</span>
          </a>

          <nav className="hidden md:flex items-center gap-10">
            {links.map((l) => (
              <button
                key={l.label}
                onClick={() => go(l.href)}
                className="font-mono-tech text-xs uppercase tracking-widest text-foreground/70 hover:text-accent transition-colors"
              >
                {l.label}
              </button>
            ))}
          </nav>

          <button
            className="md:hidden relative w-10 h-10 flex items-center justify-center"
            onClick={() => setOpen((v) => !v)}
            aria-label="Menu"
          >
            {open ? (
              <X className="w-6 h-6" />
            ) : (
              <Compass
                className="w-6 h-6 transition-transform duration-150"
                style={{ transform: `rotate(${angle}deg)` }}
              />
            )}
          </button>
        </div>
      </header>

      {open && (
        <div className="fixed inset-0 z-40 bg-background md:hidden flex flex-col items-center justify-center gap-8">
          {links.map((l) => (
            <button
              key={l.label}
              onClick={() => go(l.href)}
              className="font-display text-4xl tracking-tight"
            >
              {l.label}
            </button>
          ))}
        </div>
      )}
    </>
  );
}
