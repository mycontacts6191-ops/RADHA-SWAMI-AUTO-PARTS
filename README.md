# RADHA-SWAMI-AUTO-PARTS
import { Wrench, Phone, Mail } from "lucide-react";

export default function Footer() { const year = new Date().getFullYear(); const scrollTo = (id) => document.getElementById(id)?.scrollIntoView({ behavior: "smooth" });

return (
    <footer
        data-testid="site-footer"
        className="relative bg-black border-t border-[#262626] overflow-hidden"
    >
        {/* Massive type strip */}
        <div className="border-b border-[#262626] py-10 md:py-16 overflow-hidden">
            <div className="ticker-track flex gap-12 whitespace-nowrap">
                {[...Array(6)].map((_, i) => (
                    <span
                        key={i}
                        className="font-display uppercase tracking-tight text-neutral-800"
                        style={{ fontSize: "clamp(4rem, 12vw, 11rem)" }}
                    >
                        RADHA SWAMI{" "}
                        <span className="text-[#FFD700]">·</span> AUTO
                        PARTS <span className="text-[#FFD700]">·</span>
                    </span>
                ))}
            </div>
        </div>

        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 grid grid-cols-1 md:grid-cols-12 gap-8">
            <div className="md:col-span-5">
                <div className="flex items-center gap-2 mb-4">
                    <span className="w-9 h-9 grid place-items-center bg-[#FFD700] text-black">
                        <Wrench className="w-5 h-5" strokeWidth={2.5} />
                    </span>
                    <span className="font-display text-xl tracking-wider">
                        RADHA<span className="text-[#FFD700]">SWAMI</span>
                    </span>
                </div>
                <p className="text-sm text-neutral-400 max-w-sm leading-relaxed">
                    Family-owned auto parts house since 2017. Genuine
                    spares, mechanic-led service, no compromises.
                </p>
                <p
                    data-testid="footer-gstin"
                    className="text-xs text-neutral-500 mt-6 font-mono-rsa tracking-wider"
                >
                    GSTIN · 08CKRPK3589D1ZN
                </p>
            </div>

            <div className="md:col-span-3">
                <div className="font-mono-rsa text-[10px] uppercase tracking-[0.3em] text-neutral-500 mb-4">
                    Navigate
                </div>
                <ul className="space-y-2">
                    {[
                        "home",
                        "about",
                        "services",
                        "team",
                        "internship",
                        "contact",
                    ].map((s) => (
                        <li key={s}>
                            <button
                                data-testid={`footer-link-${s}`}
                                onClick={() => scrollTo(s)}
                                className="text-sm uppercase tracking-wider text-neutral-300 hover:text-[#FFD700]"
                            >
                                {s}
                            </button>
                        </li>
                    ))}
                </ul>
            </div>

            <div className="md:col-span-4">
                <div className="font-mono-rsa text-[10px] uppercase tracking-[0.3em] text-neutral-500 mb-4">
                    Reach Us
                </div>
                <ul className="space-y-3">
                    <li>
                        <a
                            href="tel:+919079633477"
                            data-testid="footer-phone-link"
                            className="inline-flex items-center gap-3 text-sm text-neutral-300 hover:text-[#FFD700]"
                        >
                            <Phone className="w-4 h-4" strokeWidth={2} />
                            +91 90796 33477
                        </a>
                    </li>
                    <li>
                        <a
                            href="mailto:mycontacts6191@gmail.com"
                            data-testid="footer-email-link"
                            className="inline-flex items-center gap-3 text-sm text-neutral-300 hover:text-[#FFD700] break-all"
                        >
                            <Mail
                                className="w-4 h-4 shrink-0"
                                strokeWidth={2}
                            />
                            mycontacts6191@gmail.com
                        </a>
                    </li>
                </ul>
            </div>
        </div>

        <div className="border-t border-[#262626]">
            <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 flex flex-col md:flex-row items-center justify-between gap-3">
                <p className="text-xs text-neutral-500">
                    © {year} Radha Swami Auto Parts. All rights reserved.
                </p>
                <p className="font-mono-rsa text-[10px] uppercase tracking-[0.3em] text-neutral-600">
                    Made with grease & precision in Jobner, Jaipur
                </p>
            </div>
        </div>
    </footer>
);

}
