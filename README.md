import React, { useState, useEffect, useRef, useMemo } from "react";
import {
  BarChart, Bar, LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip,
  ResponsiveContainer, RadialBarChart, RadialBar, PolarAngleAxis
} from "recharts";
import {
  Moon, Sun, Calendar as CalendarIcon, LayoutDashboard, Wind, BarChart3,
  Flame, Trophy, BookOpen, User, Plus, Check, X, Pencil, SkipForward,
  ChevronLeft, ChevronRight, Bell, Sparkles, Droplets, Sunrise, Coffee,
  Smartphone, ShieldOff, BedDouble, Timer, Settings, LogOut, Mail, Lock,
  Eye, EyeOff, CircleCheck, MapPin, Thermometer, CloudRain, Cloud,
  CloudSun, CloudSnow, CloudLightning, RefreshCw, Bot, Send, Target,
  Music, Play, Pause, Volume2, AlarmClock, AlertTriangle
} from "lucide-react";

/* ----------------------------- helpers ----------------------------- */

const pad = (n) => String(n).padStart(2, "0");
const todayKey = (d = new Date()) =>
  `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`;

function hhmmToDate(hhmm, base = new Date()) {
  const [h, m] = hhmm.split(":").map(Number);
  const d = new Date(base);
  d.setHours(h, m, 0, 0);
  return d;
}

function diffMinutes(actual, scheduledHHMM) {
  const sched = hhmmToDate(scheduledHHMM, actual);
  return Math.round((actual.getTime() - sched.getTime()) / 60000);
}

function fmtDelay(min) {
  if (min === null || min === undefined) return "—";
  if (min <= 0) return "O'z vaqtida";
  const h = Math.floor(min / 60);
  const m = min % 60;
  if (h > 0) return `${h} soat ${m} daqiqa kech`;
  return `${m} daqiqa kech`;
}

function fmtDuration(hours) {
  if (hours === null || hours === undefined) return "—";
  const h = Math.floor(hours);
  const m = Math.round((hours - h) * 60);
  return `${h} soat ${m} daqiqa`;
}

const DEFAULT_TASKS = [
  { id: "t1", time: "01:35", title: "Uyga qaytish", icon: "home" },
  { id: "t2", time: "01:40", title: "Iliq dush qabul qilish", icon: "shower" },
  { id: "t3", time: "01:50", title: "Yengil ovqat (ixtiyoriy)", icon: "snack" },
  { id: "t4", time: "01:55", title: "Telefonni chetga qo'yish", icon: "phone" },
  { id: "t5", time: "01:57", title: "Nafas olish mashqi", icon: "breath" },
  { id: "t6", time: "02:00", title: "Uxlashga yotish", icon: "bed", isBed: true },
  { id: "t7", time: "09:00", title: "Uyg'onish", icon: "sun", isWake: true },
  { id: "t8", time: "09:05", title: "Bir stakan suv ichish", icon: "water" },
  { id: "t9", time: "09:10", title: "15-20 daqiqa quyosh nuri", icon: "sunrise" },
  { id: "t10", time: "09:30", title: "Nonushta qilish", icon: "breakfast" },
].map((t) => ({ ...t, done: false, failed: false, note: "", actualTime: null }));

const ICONS = {
  home: BedDouble, shower: Droplets, snack: Coffee, phone: Smartphone,
  breath: Wind, bed: Moon, sun: Sun, water: Droplets, sunrise: Sunrise,
  breakfast: Coffee, custom: Sparkles,
};

const ACHIEVEMENTS_DEF = [
  { id: "a1", title: "Birinchi kun", desc: "Birinchi kunlik rejani yakunladingiz", need: 1 },
  { id: "a2", title: "Mukammal hafta", desc: "7 kun ketma-ket 100%", need: 7 },
  { id: "a3", title: "Erta uyg'onuvchi", desc: "5 kun soat 09:00 da turdingiz", need: 5 },
  { id: "a4", title: "Uyqu ustasi", desc: "14 kunlik streak", need: 14 },
  { id: "a5", title: "Reja qahramoni", desc: "30 kunlik streak", need: 30 },
  { id: "a6", title: "Barqarorlik shohi", desc: "60 kunlik streak", need: 60 },
  { id: "a7", title: "Mukammal yil", desc: "365 kunlik streak", need: 365 },
];

const BADGES = [3, 7, 14, 30, 60, 100, 365];

const QUOTES = [
  "Yaxshi uyqu — ertangi kuningizga bergan eng katta sovg'angiz.",
  "Intizom kichik ishlarda tug'iladi: bugun ham vaqtida yoting.",
  "Har bir izchil kun — yangi odatning g'ishti.",
  "Tanangiz sizni tinglaydi. Bugun unga g'amxo'rlik ko'rsating.",
  "Barqarorlik — mukammallikdan ko'ra kuchliroq.",
  "Erta yotish, erta turish — sog'lom, boy va dono qiladi.",
];

const BREATHING_PATTERNS = [
  { id: "relax", label: "Osoyishta uyqu (4-2-6)", inhale: 4, hold: 2, exhale: 6, hold2: 0 },
  { id: "478", label: "4-7-8 chuqur uyqu texnikasi", inhale: 4, hold: 7, exhale: 8, hold2: 0 },
  { id: "box", label: "Box Breathing (4-4-4-4)", inhale: 4, hold: 4, exhale: 4, hold2: 4 },
  { id: "long", label: "Uzun chiqarish (5-2-8)", inhale: 5, hold: 2, exhale: 8, hold2: 0 },
];

function seedMonthData(year, month) {
  const days = new Date(year, month + 1, 0).getDate();
  const data = {};
  for (let d = 1; d <= days; d++) {
    const seed = (year * 97 + month * 31 + d * 13) % 10;
    let status = "empty";
    const dt = new Date(year, month, d);
    const now = new Date();
    if (dt > now) status = "empty";
    else if (seed < 6) status = "completed";
    else if (seed < 8) status = "partial";
    else status = "missed";
    const durSeed = (d * 7) % 5;
    data[d] = {
      status,
      duration: status === "empty" ? null : +(6.2 + durSeed * 0.35).toFixed(1),
      delay: status === "completed" ? 0 : status === "partial" ? 15 + (d % 3) * 10 : null,
    };
  }
  return data;
}

function genHeatmap(weeks = 20) {
  const cells = [];
  for (let w = weeks - 1; w >= 0; w--) {
    for (let d = 0; d < 7; d++) {
      const seed = (w * 7 + d) % 10;
      let level = seed < 2 ? 0 : seed < 4 ? 1 : seed < 6 ? 2 : seed < 8 ? 3 : 4;
      cells.push({ level });
    }
  }
  return cells;
}

const WEEKLY_SLEEP = [
  { day: "Du", soat: 6.8 }, { day: "Se", soat: 7.2 }, { day: "Cho", soat: 6.5 },
  { day: "Pa", soat: 7.4 }, { day: "Ju", soat: 6.9 }, { day: "Sha", soat: 7.6 },
  { day: "Ya", soat: 7.1 },
];
const WEEKLY_DELAY = [
  { day: "Du", daqiqa: 5 }, { day: "Se", daqiqa: 0 }, { day: "Cho", daqiqa: 22 },
  { day: "Pa", daqiqa: 0 }, { day: "Ju", daqiqa: 12 }, { day: "Sha", daqiqa: 35 },
  { day: "Ya", daqiqa: 8 },
];
const MONTHLY_SLEEP = [
  { hafta: "1-hafta", soat: 6.9 }, { hafta: "2-hafta", soat: 7.1 },
  { hafta: "3-hafta", soat: 7.3 }, { hafta: "4-hafta", soat: 7.0 },
];
const WAKE_TIME_DATA = [
  { day: "Du", vaqt: 9.1 }, { day: "Se", vaqt: 9.0 }, { day: "Cho", vaqt: 9.3 },
  { day: "Pa", vaqt: 8.9 }, { day: "Ju", vaqt: 9.2 }, { day: "Sha", vaqt: 9.5 },
  { day: "Ya", vaqt: 9.0 },
];

/* ----------------------------- glass card ----------------------------- */

function Glass({ children, className = "" }) {
  return (
    <div className={`rounded-3xl border border-white/10 bg-white/[0.04] backdrop-blur-xl shadow-[0_8px_32px_rgba(0,0,0,0.35)] ${className}`}>
      {children}
    </div>
  );
}

/* ----------------------------- Auth screen ----------------------------- */

function AuthScreen({ onLogin }) {
  const [mode, setMode] = useState("login");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [name, setName] = useState("");
  const [showPass, setShowPass] = useState(false);
  const [msg, setMsg] = useState("");

  const submit = (e) => {
    e.preventDefault();
    if (mode === "forgot") { setMsg("Parolni tiklash havolasi (demo) yuborildi deb hisoblang."); return; }
    if (!email || !password) { setMsg("Iltimos email va parolni kiriting."); return; }
    onLogin({ name: name || email.split("@")[0], email });
  };

  return (
    <div className="min-h-screen w-full bg-[#0A0E1A] text-slate-100 flex items-center justify-center p-4 relative overflow-hidden">
      <div className="absolute -top-40 -left-40 w-96 h-96 rounded-full bg-violet-600/20 blur-[100px]" />
      <div className="absolute -bottom-40 -right-40 w-96 h-96 rounded-full bg-amber-500/10 blur-[100px]" />
      <Glass className="w-full max-w-md p-8 relative z-10">
        <div className="flex items-center gap-2 mb-6 justify-center">
          <div className="w-10 h-10 rounded-2xl bg-gradient-to-br from-violet-500 to-indigo-600 flex items-center justify-center">
            <Moon size={20} className="text-white" />
          </div>
          <span className="text-xl font-semibold tracking-tight">Nocturne</span>
        </div>
        <h1 className="text-center text-lg font-medium text-slate-200 mb-1">
          {mode === "login" && "Xush kelibsiz"}
          {mode === "signup" && "Ro'yxatdan o'tish"}
          {mode === "forgot" && "Parolni tiklash"}
        </h1>
        <p className="text-center text-sm text-slate-400 mb-6">
          {mode === "login" && "Uyqu va kunlik rejangizga qaytish uchun kiring"}
          {mode === "signup" && "Email orqali bepul hisob yarating"}
          {mode === "forgot" && "Ro'yxatdan o'tgan emailingizni kiriting"}
        </p>
        <form onSubmit={submit} className="space-y-3">
          {mode === "signup" && (
            <div className="relative">
              <User size={16} className="absolute left-3 top-3.5 text-slate-500" />
              <input value={name} onChange={(e) => setName(e.target.value)} placeholder="Ismingiz"
                className="w-full bg-white/5 border border-white/10 rounded-xl pl-9 pr-3 py-3 text-sm outline-none focus:border-violet-500 transition" />
            </div>
          )}
          <div className="relative">
            <Mail size={16} className="absolute left-3 top-3.5 text-slate-500" />
            <input value={email} onChange={(e) => setEmail(e.target.value)} type="email" placeholder="Email manzil"
              className="w-full bg-white/5 border border-white/10 rounded-xl pl-9 pr-3 py-3 text-sm outline-none focus:border-violet-500 transition" />
          </div>
          {mode !== "forgot" && (
            <div className="relative">
              <Lock size={16} className="absolute left-3 top-3.5 text-slate-500" />
              <input value={password} onChange={(e) => setPassword(e.target.value)} type={showPass ? "text" : "password"} placeholder="Parol"
                className="w-full bg-white/5 border border-white/10 rounded-xl pl-9 pr-9 py-3 text-sm outline-none focus:border-violet-500 transition" />
              <button type="button" onClick={() => setShowPass(!showPass)} className="absolute right-3 top-3.5 text-slate-500">
                {showPass ? <EyeOff size={16} /> : <Eye size={16} />}
              </button>
            </div>
          )}
          {msg && <p className="text-xs text-amber-300 bg-amber-500/10 rounded-lg px-3 py-2">{msg}</p>}
          <button type="submit" className="w-full bg-gradient-to-r from-violet-500 to-indigo-600 hover:opacity-90 transition rounded-xl py-3 text-sm font-medium shadow-lg shadow-violet-900/40">
            {mode === "login" && "Kirish"}
            {mode === "signup" && "Ro'yxatdan o'tish"}
            {mode === "forgot" && "Havola yuborish"}
          </button>
        </form>
        <div className="flex items-center justify-between mt-5 text-xs text-slate-400">
          {mode === "login" ? (
            <>
              <button onClick={() => setMode("forgot")} className="hover:text-slate-200">Parolni unutdingizmi?</button>
              <button onClick={() => setMode("signup")} className="hover:text-slate-200">Hisob yaratish →</button>
            </>
          ) : (
            <button onClick={() => setMode("login")} className="hover:text-slate-200 mx-auto">← Kirish sahifasiga qaytish</button>
          )}
        </div>
      </Glass>
    </div>
  );
}

/* ----------------------------- Nav ----------------------------- */

const NAV = [
  { id: "dashboard", label: "Bosh sahifa", icon: LayoutDashboard },
  { id: "calendar", label: "Kalendar", icon: CalendarIcon },
  { id: "routine", label: "Kunlik reja", icon: Sparkles },
  { id: "goals", label: "Qo'shimcha rejalar", icon: Target },
  { id: "breathing", label: "Nafas mashqi", icon: Wind },
  { id: "sounds", label: "Tovushlar", icon: Music },
  { id: "stats", label: "Statistika", icon: BarChart3 },
  { id: "journal", label: "Kundalik", icon: BookOpen },
  { id: "achievements", label: "Yutuqlar", icon: Trophy },
  { id: "ai", label: "AI Yordamchi", icon: Bot },
  { id: "profile", label: "Profil", icon: User },
];

function Sidebar({ active, setActive, user, onLogout }) {
  return (
    <div className="hidden md:flex flex-col w-64 shrink-0 border-r border-white/10 bg-white/[0.02] p-4 h-screen sticky top-0 overflow-y-auto">
      <div className="flex items-center gap-2 px-2 mb-8 mt-2">
        <div className="w-9 h-9 rounded-2xl bg-gradient-to-br from-violet-500 to-indigo-600 flex items-center justify-center">
          <Moon size={18} className="text-white" />
        </div>
        <span className="text-lg font-semibold">Nocturne</span>
      </div>
      <nav className="flex-1 space-y-1">
        {NAV.map((n) => {
          const Icon = n.icon;
          const isActive = active === n.id;
          return (
            <button key={n.id} onClick={() => setActive(n.id)}
              className={`w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm transition text-left ${
                isActive ? "bg-gradient-to-r from-violet-500/20 to-indigo-500/10 text-violet-200 border border-violet-500/30" : "text-slate-400 hover:text-slate-200 hover:bg-white/5"
              }`}>
              <Icon size={17} className="shrink-0" />
              {n.label}
            </button>
          );
        })}
      </nav>
      <div className="border-t border-white/10 pt-4 mt-4 px-1">
        <div className="flex items-center gap-2 mb-3">
          <div className="w-8 h-8 rounded-full bg-gradient-to-br from-amber-400 to-orange-500 flex items-center justify-center text-xs font-semibold text-white">
            {user.name?.[0]?.toUpperCase()}
          </div>
          <div className="min-w-0">
            <p className="text-xs font-medium text-slate-200 truncate">{user.name}</p>
            <p className="text-[11px] text-slate-500 truncate">{user.email}</p>
          </div>
        </div>
        <button onClick={onLogout} className="w-full flex items-center gap-2 text-xs text-slate-500 hover:text-rose-300 px-2 py-2 rounded-lg hover:bg-white/5 transition">
          <LogOut size={14} /> Chiqish
        </button>
      </div>
    </div>
  );
}

function MobileNav({ active, setActive }) {
  return (
    <div className="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-[#0A0E1A]/95 backdrop-blur-xl border-t border-white/10 flex overflow-x-auto no-scrollbar">
      {NAV.map((n) => {
        const Icon = n.icon;
        const isActive = active === n.id;
        return (
          <button key={n.id} onClick={() => setActive(n.id)}
            className={`flex flex-col items-center gap-1 py-2.5 px-4 min-w-[68px] text-[10px] shrink-0 ${isActive ? "text-violet-300" : "text-slate-500"}`}>
            <Icon size={18} />
            {n.label}
          </button>
        );
      })}
    </div>
  );
}

/* ----------------------------- Live clock ----------------------------- */

function useLiveClock() {
  const [now, setNow] = useState(new Date());
  useEffect(() => {
    const t = setInterval(() => setNow(new Date()), 1000);
    return () => clearInterval(t);
  }, []);
  return now;
}

function CircularProgress({ value, size = 110, stroke = 10, color = "#a78bfa", label, sub }) {
  const r = (size - stroke) / 2;
  const c = 2 * Math.PI * r;
  const offset = c - (value / 100) * c;
  return (
    <div className="relative" style={{ width: size, height: size }}>
      <svg width={size} height={size}>
        <circle cx={size / 2} cy={size / 2} r={r} stroke="rgba(255,255,255,0.08)" strokeWidth={stroke} fill="none" />
        <circle cx={size / 2} cy={size / 2} r={r} stroke={color} strokeWidth={stroke} fill="none"
          strokeDasharray={c} strokeDashoffset={offset} strokeLinecap="round"
          transform={`rotate(-90 ${size / 2} ${size / 2})`} style={{ transition: "stroke-dashoffset 0.6s ease" }} />
      </svg>
      <div className="absolute inset-0 flex flex-col items-center justify-center">
        <span className="text-xl font-semibold">{label ?? `${value}%`}</span>
        {sub && <span className="text-[10px] text-slate-500">{sub}</span>}
      </div>
    </div>
  );
}

function StatChip({ icon: Icon, label, value, color }) {
  return (
    <Glass className="p-4 flex items-center gap-3">
      <div className="w-10 h-10 rounded-xl flex items-center justify-center shrink-0" style={{ backgroundColor: `${color}20` }}>
        <Icon size={18} style={{ color }} />
      </div>
      <div className="min-w-0">
        <p className="text-[11px] text-slate-500">{label}</p>
        <p className="text-base font-semibold text-slate-100 truncate">{value}</p>
      </div>
    </Glass>
  );
}

/* ----------------------------- Weather / Location ----------------------------- */

const WEATHER_MAP = {
  0: { label: "Ochiq osmon", icon: Sun }, 1: { label: "Deyarli ochiq", icon: CloudSun },
  2: { label: "Qisman bulutli", icon: CloudSun }, 3: { label: "Bulutli", icon: Cloud },
  45: { label: "Tuman", icon: Cloud }, 48: { label: "Muzli tuman", icon: Cloud },
  51: { label: "Mayin yomg'ir", icon: CloudRain }, 61: { label: "Yomg'ir", icon: CloudRain },
  63: { label: "Kuchli yomg'ir", icon: CloudRain }, 71: { label: "Qor", icon: CloudSnow },
  80: { label: "Jala", icon: CloudRain }, 95: { label: "Momaqaldiroq", icon: CloudLightning },
};
function weatherInfo(code) {
  return WEATHER_MAP[code] || { label: "Ob-havo", icon: Cloud };
}

function WeatherLocation() {
  const [status, setStatus] = useState("idle");
  const [place, setPlace] = useState(null);
  const [weather, setWeather] = useState(null);
  const [roomTemp, setRoomTemp] = useState("");
  const tz = Intl.DateTimeFormat().resolvedOptions().timeZone;

  const detect = () => {
    if (!navigator.geolocation) { setStatus("error"); return; }
    setStatus("loading");
    navigator.geolocation.getCurrentPosition(
      async (pos) => {
        const { latitude, longitude } = pos.coords;
        try {
          const [wRes, gRes] = await Promise.all([
            fetch(`https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current=temperature_2m,relative_humidity_2m,weather_code&timezone=auto`),
            fetch(`https://api.bigdatacloud.net/data/reverse-geocode-client?latitude=${latitude}&longitude=${longitude}&localityLanguage=uz`),
          ]);
          const w = await wRes.json();
          const g = await gRes.json();
          setWeather({ temp: w?.current?.temperature_2m, humidity: w?.current?.relative_humidity_2m, code: w?.current?.weather_code });
          setPlace({ city: g?.city || g?.locality || g?.principalSubdivision || "Noma'lum", region: g?.principalSubdivision || "", country: g?.countryName || "" });
          setStatus("ok");
        } catch (e) { setStatus("error"); }
      },
      () => setStatus("denied"),
      { enableHighAccuracy: false, timeout: 10000 }
    );
  };

  const W = weather ? weatherInfo(weather.code) : null;

  return (
    <Glass className="p-5">
      <div className="flex items-center justify-between mb-4">
        <p className="text-xs uppercase tracking-wide text-slate-500 flex items-center gap-2">
          <MapPin size={14} className="text-violet-300" /> Joylashuv va ob-havo
        </p>
        <button onClick={detect} className="text-xs flex items-center gap-1 text-violet-300 hover:text-violet-200">
          <RefreshCw size={12} className={status === "loading" ? "animate-spin" : ""} /> Aniqlash
        </button>
      </div>

      {status === "idle" && (
        <button onClick={detect} className="w-full text-sm bg-white/5 hover:bg-white/10 border border-white/10 rounded-xl py-3 text-slate-300 transition">
          Joylashuvni aniqlash uchun bosing
        </button>
      )}
      {status === "loading" && <p className="text-sm text-slate-500">Aniqlanmoqda...</p>}
      {status === "denied" && (
        <p className="text-xs text-amber-300 bg-amber-500/10 rounded-lg px-3 py-2">
          Joylashuvga ruxsat berilmadi. Brauzer sozlamalaridan location ruxsatini yoqing.
        </p>
      )}
      {status === "error" && (
        <p className="text-xs text-rose-300 bg-rose-500/10 rounded-lg px-3 py-2">
          Ob-havo ma'lumotini olishning imkoni bo'lmadi. Internet aloqasini tekshirib qayta urinib ko'ring.
        </p>
      )}

      {status === "ok" && (
        <div className="space-y-4">
          <div className="flex items-center justify-between">
            <div>
              <p className="text-sm font-medium">{place.city}{place.region ? `, ${place.region}` : ""}</p>
              <p className="text-xs text-slate-500">{place.country} · {tz}</p>
            </div>
            {W && (
              <div className="flex items-center gap-2">
                <W.icon size={26} className="text-amber-300" />
                <div className="text-right">
                  <p className="text-lg font-semibold">{Math.round(weather.temp)}°C</p>
                  <p className="text-[11px] text-slate-500">{W.label}</p>
                </div>
              </div>
            )}
          </div>
          <div className="grid grid-cols-2 gap-3">
            <div className="bg-white/[0.03] rounded-xl p-3 border border-white/5">
              <p className="text-[11px] text-slate-500 flex items-center gap-1"><Droplets size={12} /> Namlik</p>
              <p className="text-sm font-medium mt-1">{weather.humidity ?? "—"}%</p>
            </div>
            <div className="bg-white/[0.03] rounded-xl p-3 border border-white/5">
              <p className="text-[11px] text-slate-500 flex items-center gap-1"><Thermometer size={12} /> Xona harorati</p>
              <input value={roomTemp} onChange={(e) => setRoomTemp(e.target.value)} placeholder="Kiriting (°C)" inputMode="numeric"
                className="text-sm font-medium mt-1 bg-transparent outline-none w-full placeholder:text-slate-600 placeholder:font-normal" />
            </div>
          </div>
          <p className="text-[11px] text-slate-600 leading-relaxed">
            Xona harorati brauzer orqali avtomatik o'lchanmaydi (qurilmalarda bunday sensor yo'q) — shu sabab qo'lda kiritish uchun maydon qo'yildi. Tashqi harorat va joylashuv esa avtomatik aniqlanadi.
          </p>
        </div>
      )}
    </Glass>
  );
}

/* ----------------------------- Sleep summary (auto calc) ----------------------------- */

function useSleepStats(tasks) {
  return useMemo(() => {
    const bed = tasks.find((t) => t.isBed);
    const wake = tasks.find((t) => t.isWake);
    const bedActual = bed?.actualTime ? new Date(bed.actualTime) : null;
    const wakeActual = wake?.actualTime ? new Date(wake.actualTime) : null;
    const bedDelay = bedActual ? diffMinutes(bedActual, bed.time) : null;
    const wakeDelay = wakeActual ? diffMinutes(wakeActual, wake.time) : null;
    let duration = null;
    if (bedActual && wakeActual) {
      let ms = wakeActual.getTime() - bedActual.getTime();
      if (ms < 0) ms += 24 * 3600 * 1000;
      duration = ms / 3600000;
    }
    return { bed, wake, bedActual, wakeActual, bedDelay, wakeDelay, duration };
  }, [tasks]);
}

function SleepSummary({ tasks }) {
  const s = useSleepStats(tasks);
  return (
    <Glass className="p-5">
      <p className="text-xs uppercase tracking-wide text-slate-500 mb-4 flex items-center gap-2">
        <AlarmClock size={14} className="text-violet-300" /> Uyqu hisob-kitobi (avtomatik)
      </p>
      <div className="grid grid-cols-2 gap-3 mb-3">
        <div className="bg-white/[0.03] rounded-xl p-3 border border-white/5">
          <p className="text-[11px] text-slate-500">Yotish (reja / haqiqiy)</p>
          <p className="text-sm font-medium mt-1">
            02:00 / {s.bedActual ? s.bedActual.toLocaleTimeString("uz-UZ", { hour: "2-digit", minute: "2-digit" }) : "—"}
          </p>
          <p className={`text-xs mt-0.5 ${s.bedDelay > 0 ? "text-rose-400" : "text-emerald-400"}`}>{fmtDelay(s.bedDelay)}</p>
        </div>
        <div className="bg-white/[0.03] rounded-xl p-3 border border-white/5">
          <p className="text-[11px] text-slate-500">Uyg'onish (reja / haqiqiy)</p>
          <p className="text-sm font-medium mt-1">
            09:00 / {s.wakeActual ? s.wakeActual.toLocaleTimeString("uz-UZ", { hour: "2-digit", minute: "2-digit" }) : "—"}
          </p>
          <p className={`text-xs mt-0.5 ${s.wakeDelay > 0 ? "text-rose-400" : "text-emerald-400"}`}>{fmtDelay(s.wakeDelay)}</p>
        </div>
      </div>
      <div className="bg-gradient-to-r from-violet-500/10 to-indigo-500/5 rounded-xl p-3 border border-violet-500/20 flex items-center justify-between">
        <span className="text-sm text-slate-300">Jami uxlagan vaqt</span>
        <span className="text-lg font-semibold text-violet-200">{s.duration ? fmtDuration(s.duration) : "hali hisoblanmagan"}</span>
      </div>
      {s.bed?.note && <p className="text-xs text-slate-500 mt-3 italic">"{s.bed.note}"</p>}
    </Glass>
  );
}

/* ----------------------------- Dashboard ----------------------------- */

function Dashboard({ tasks, user, streak, sleepScore, quote }) {
  const now = useLiveClock();
  const doneCount = tasks.filter((t) => t.done).length;
  const progress = Math.round((doneCount / tasks.length) * 100) || 0;
  const nextTask = tasks.find((t) => !t.done && !t.failed);
  const weekday = now.toLocaleDateString("uz-UZ", { weekday: "long" });
  const dateStr = now.toLocaleDateString("uz-UZ", { day: "numeric", month: "long", year: "numeric" });
  const timeStr = now.toLocaleTimeString("uz-UZ", { hour: "2-digit", minute: "2-digit", second: "2-digit" });

  return (
    <div className="space-y-5">
      <div className="flex flex-col sm:flex-row sm:items-end sm:justify-between gap-3">
        <div>
          <p className="text-slate-400 text-sm capitalize">{weekday}, {dateStr}</p>
          <h1 className="text-2xl md:text-3xl font-semibold mt-1">
            Xayrli kun, <span className="bg-gradient-to-r from-violet-300 to-amber-200 bg-clip-text text-transparent">{user.name}</span>
          </h1>
        </div>
        <Glass className="px-4 py-2 flex items-center gap-2">
          <Timer size={16} className="text-violet-300" />
          <span className="text-lg font-mono tabular-nums">{timeStr}</span>
        </Glass>
      </div>

      <div className="grid grid-cols-2 md:grid-cols-4 gap-3">
        <StatChip icon={Flame} label="Joriy streak" value={`${streak} kun`} color="#fb923c" />
        <StatChip icon={Trophy} label="Uyqu bahosi" value={`${sleepScore}/100`} color="#a78bfa" />
        <StatChip icon={Moon} label="Uxlash vaqti" value="02:00" color="#818cf8" />
        <StatChip icon={Sun} label="Uyg'onish" value="09:00" color="#fbbf24" />
      </div>

      <div className="grid md:grid-cols-3 gap-4">
        <Glass className="p-6 md:col-span-1 flex flex-col items-center justify-center gap-3">
          <CircularProgress value={progress} color="#a78bfa" sub="bugungi progress" />
          <p className="text-xs text-slate-500 text-center">{doneCount} / {tasks.length} vazifa bajarildi</p>
        </Glass>
        <Glass className="p-6 md:col-span-2">
          <p className="text-xs text-slate-500 mb-3 uppercase tracking-wide">Navbatdagi vazifa</p>
          {nextTask ? (
            <div className="flex items-center gap-4">
              <div className="w-12 h-12 rounded-2xl bg-violet-500/15 flex items-center justify-center">
                {React.createElement(ICONS[nextTask.icon] || Sparkles, { size: 22, className: "text-violet-300" })}
              </div>
              <div>
                <p className="text-lg font-medium">{nextTask.title}</p>
                <p className="text-sm text-slate-500">{nextTask.time}</p>
              </div>
            </div>
          ) : (
            <div className="flex items-center gap-3 text-emerald-300">
              <CircleCheck size={22} /> <span>Bugungi barcha vazifalar bajarildi!</span>
            </div>
          )}
          <div className="mt-5 pt-5 border-t border-white/10 flex items-start gap-3">
            <Sparkles size={16} className="text-amber-300 mt-0.5 shrink-0" />
            <p className="text-sm text-slate-400 italic">{quote}</p>
          </div>
        </Glass>
      </div>

      <div className="grid md:grid-cols-2 gap-4">
        <SleepSummary tasks={tasks} />
        <WeatherLocation />
      </div>

      <div className="grid md:grid-cols-2 gap-4">
        <Glass className="p-5">
          <p className="text-xs text-slate-500 mb-4 uppercase tracking-wide">Haftalik progress</p>
          <ResponsiveContainer width="100%" height={140}>
            <BarChart data={WEEKLY_SLEEP}>
              <XAxis dataKey="day" stroke="#64748b" fontSize={11} tickLine={false} axisLine={false} />
              <YAxis hide />
              <Tooltip contentStyle={{ background: "#12172a", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 12, fontSize: 12 }} />
              <Bar dataKey="soat" radius={[6, 6, 6, 6]} fill="#a78bfa" />
            </BarChart>
          </ResponsiveContainer>
        </Glass>
        <Glass className="p-5">
          <p className="text-xs text-slate-500 mb-4 uppercase tracking-wide">Oylik progress</p>
          <ResponsiveContainer width="100%" height={140}>
            <LineChart data={MONTHLY_SLEEP}>
              <XAxis dataKey="hafta" stroke="#64748b" fontSize={11} tickLine={false} axisLine={false} />
              <YAxis hide domain={[6, 8]} />
              <Tooltip contentStyle={{ background: "#12172a", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 12, fontSize: 12 }} />
              <Line type="monotone" dataKey="soat" stroke="#fbbf24" strokeWidth={2.5} dot={{ r: 4, fill: "#fbbf24" }} />
            </LineChart>
          </ResponsiveContainer>
        </Glass>
      </div>
    </div>
  );
}

/* ----------------------------- Calendar (premium) ----------------------------- */

function CalendarView() {
  const [cursor, setCursor] = useState(new Date());
  const [view, setView] = useState("month");
  const [selectedDay, setSelectedDay] = useState(new Date().getDate());

  const year = cursor.getFullYear();
  const month = cursor.getMonth();
  const monthData = useMemo(() => seedMonthData(year, month), [year, month]);
  const daysInMonth = new Date(year, month + 1, 0).getDate();
  const firstDow = (new Date(year, month, 1).getDay() + 6) % 7;

  const statusStyle = {
    completed: "bg-gradient-to-br from-emerald-500/90 to-emerald-600/70 text-white shadow-md shadow-emerald-900/30",
    partial: "bg-gradient-to-br from-amber-500/90 to-orange-500/70 text-white shadow-md shadow-amber-900/30",
    missed: "bg-gradient-to-br from-rose-500/80 to-rose-600/60 text-white shadow-md shadow-rose-900/30",
    empty: "bg-white/[0.04] text-slate-500 hover:bg-white/[0.08]",
  };

  const monthLabel = cursor.toLocaleDateString("uz-UZ", { month: "long", year: "numeric" });
  const cells = [];
  for (let i = 0; i < firstDow; i++) cells.push(null);
  for (let d = 1; d <= daysInMonth; d++) cells.push(d);
  const isToday = (d) => todayKey(new Date(year, month, d)) === todayKey();

  const weekDates = useMemo(() => {
    const base = new Date(year, month, selectedDay || 1);
    const dow = (base.getDay() + 6) % 7;
    const monday = new Date(base);
    monday.setDate(base.getDate() - dow);
    return Array.from({ length: 7 }, (_, i) => {
      const d = new Date(monday);
      d.setDate(monday.getDate() + i);
      return d;
    });
  }, [year, month, selectedDay]);

  const info = monthData[selectedDay];

  return (
    <div className="space-y-4">
      <div className="flex items-center justify-between">
        <h2 className="text-xl font-semibold">Kalendar</h2>
        <div className="flex items-center gap-2 bg-white/[0.03] p-1 rounded-xl border border-white/10">
          <button onClick={() => setView("month")} className={`text-xs px-3 py-1.5 rounded-lg transition ${view === "month" ? "bg-violet-500/20 text-violet-200" : "text-slate-400"}`}>Oy</button>
          <button onClick={() => setView("week")} className={`text-xs px-3 py-1.5 rounded-lg transition ${view === "week" ? "bg-violet-500/20 text-violet-200" : "text-slate-400"}`}>Hafta</button>
        </div>
      </div>

      <div className="grid lg:grid-cols-3 gap-4">
        <Glass className="p-5 lg:col-span-2 bg-gradient-to-b from-violet-500/[0.06] to-transparent">
          <div className="flex items-center justify-between mb-5">
            <button onClick={() => setCursor(new Date(year, month - 1, 1))} className="p-2 rounded-xl hover:bg-white/5 border border-white/5"><ChevronLeft size={16} /></button>
            <div className="flex items-center gap-3">
              <p className="font-semibold text-lg capitalize">{monthLabel}</p>
              <button onClick={() => { setCursor(new Date()); setSelectedDay(new Date().getDate()); }} className="text-xs px-2.5 py-1 rounded-lg bg-violet-500/15 hover:bg-violet-500/25 text-violet-200 border border-violet-500/20">Bugun</button>
            </div>
            <button onClick={() => setCursor(new Date(year, month + 1, 1))} className="p-2 rounded-xl hover:bg-white/5 border border-white/5"><ChevronRight size={16} /></button>
          </div>

          {view === "month" ? (
            <>
              <div className="grid grid-cols-7 gap-2 text-center text-[11px] text-slate-500 mb-2 font-medium">
                {["Du", "Se", "Cho", "Pa", "Ju", "Sha", "Ya"].map((d) => <div key={d}>{d}</div>)}
              </div>
              <div className="grid grid-cols-7 gap-2">
                {cells.map((d, i) => {
                  if (d === null) return <div key={i} />;
                  const status = monthData[d].status;
                  return (
                    <button key={i} onClick={() => setSelectedDay(d)}
                      className={`aspect-square rounded-2xl text-sm font-medium flex items-center justify-center relative transition-all hover:scale-105 ${statusStyle[status]} ${
                        selectedDay === d ? "ring-2 ring-white/80 scale-105" : ""
                      } ${isToday(d) ? "outline outline-2 outline-blue-400 outline-offset-1" : ""}`}>
                      {d}
                    </button>
                  );
                })}
              </div>
            </>
          ) : (
            <div className="grid grid-cols-7 gap-2">
              {weekDates.map((d, i) => {
                const inThisMonth = d.getMonth() === month;
                const status = inThisMonth ? monthData[d.getDate()]?.status : "empty";
                return (
                  <button key={i} onClick={() => { setCursor(new Date(d.getFullYear(), d.getMonth(), 1)); setSelectedDay(d.getDate()); }}
                    className={`rounded-2xl p-3 flex flex-col items-center gap-2 transition-all hover:scale-105 ${statusStyle[status] || "bg-white/[0.04] text-slate-500"}`}>
                    <span className="text-[10px] uppercase opacity-80">{d.toLocaleDateString("uz-UZ", { weekday: "short" })}</span>
                    <span className="text-lg font-semibold">{d.getDate()}</span>
                  </button>
                );
              })}
            </div>
          )}

          <div className="flex flex-wrap gap-4 mt-6 text-[11px] text-slate-400 border-t border-white/10 pt-4">
            <div className="flex items-center gap-1.5"><span className="w-2.5 h-2.5 rounded-full bg-emerald-500" /> Bajarilgan</div>
            <div className="flex items-center gap-1.5"><span className="w-2.5 h-2.5 rounded-full bg-amber-500" /> Qisman</div>
            <div className="flex items-center gap-1.5"><span className="w-2.5 h-2.5 rounded-full bg-rose-500" /> O'tkazib yuborilgan</div>
            <div className="flex items-center gap-1.5"><span className="w-2.5 h-2.5 rounded-full border-2 border-blue-400" /> Bugun</div>
          </div>
        </Glass>

        <Glass className="p-5">
          <p className="text-sm font-medium text-slate-200 mb-1">{selectedDay}-{monthLabel}</p>
          <p className="text-xs text-slate-500 mb-4">Kun bo'yicha ma'lumot</p>
          {info?.status === "empty" ? (
            <p className="text-sm text-slate-500">Bu kun uchun hali ma'lumot yo'q.</p>
          ) : (
            <div className="space-y-3">
              <div className="flex items-center justify-between bg-white/[0.03] rounded-xl p-3 border border-white/5">
                <span className="text-xs text-slate-500">Uxlagan vaqt</span>
                <span className="text-sm font-medium">{info?.duration ? fmtDuration(info.duration) : "—"}</span>
              </div>
              <div className="flex items-center justify-between bg-white/[0.03] rounded-xl p-3 border border-white/5">
                <span className="text-xs text-slate-500">Kechikish</span>
                <span className={`text-sm font-medium ${info?.delay > 0 ? "text-amber-300" : "text-emerald-300"}`}>{info?.delay ? `${info.delay} daqiqa` : "O'z vaqtida"}</span>
              </div>
              <div className={`text-center text-xs font-medium rounded-xl py-2 ${
                info?.status === "completed" ? "bg-emerald-500/15 text-emerald-300" :
                info?.status === "partial" ? "bg-amber-500/15 text-amber-300" : "bg-rose-500/15 text-rose-300"
              }`}>
                {info?.status === "completed" && "To'liq bajarilgan"}
                {info?.status === "partial" && "Qisman bajarilgan"}
                {info?.status === "missed" && "O'tkazib yuborilgan"}
              </div>
            </div>
          )}
        </Glass>
      </div>
    </div>
  );
}

/* ----------------------------- Routine ----------------------------- */

function TaskRow({ task, onComplete, onFail, onEdit, onDelete, onNote }) {
  const Icon = ICONS[task.icon] || Sparkles;
  const [editing, setEditing] = useState(false);
  const [title, setTitle] = useState(task.title);
  const [note, setNote] = useState(task.note || "");

  const delay = task.actualTime && (task.isBed || task.isWake) ? diffMinutes(new Date(task.actualTime), task.time) : null;
  const showReason = task.done && delay > 5;

  return (
    <div className={`p-3.5 rounded-2xl border transition group ${
      task.done ? "bg-emerald-500/[0.06] border-emerald-500/20" : task.failed ? "bg-rose-500/[0.05] border-rose-500/20" : "bg-white/[0.03] border-white/10"
    }`}>
      <div className="flex items-start gap-3">
        <div className="flex flex-col gap-1.5 mt-0.5 shrink-0">
          <button onClick={() => onComplete(task.id)}
            className={`w-6 h-6 rounded-full border-2 flex items-center justify-center transition ${
              task.done ? "bg-emerald-500 border-emerald-500" : "border-slate-600 hover:border-emerald-400"
            }`}>
            <Check size={13} className={task.done ? "text-white" : "text-transparent"} />
          </button>
          <button onClick={() => onFail(task.id)}
            className={`w-6 h-6 rounded-full border-2 flex items-center justify-center transition ${
              task.failed ? "bg-rose-500 border-rose-500" : "border-slate-600 hover:border-rose-400"
            }`}>
            <X size={13} className={task.failed ? "text-white" : "text-transparent"} />
          </button>
        </div>

        <div className="w-9 h-9 rounded-xl bg-white/5 flex items-center justify-center shrink-0">
          <Icon size={16} className="text-violet-300" />
        </div>

        <div className="flex-1 min-w-0">
          {editing ? (
            <input value={title} onChange={(e) => setTitle(e.target.value)}
              onBlur={() => { onEdit(task.id, title); setEditing(false); }} autoFocus
              className="bg-white/5 border border-violet-400/40 rounded-lg px-2 py-1 text-sm w-full outline-none" />
          ) : (
            <p className={`text-sm font-medium ${task.done ? "line-through text-slate-500" : task.failed ? "text-rose-300" : "text-slate-200"}`}>{task.title}</p>
          )}
          <div className="flex items-center gap-2 flex-wrap">
            <p className="text-xs text-slate-500">{task.time}</p>
            {task.done && (task.isBed || task.isWake) && (
              <span className={`text-[11px] px-1.5 py-0.5 rounded-md ${delay > 0 ? "bg-rose-500/15 text-rose-300" : "bg-emerald-500/15 text-emerald-300"}`}>
                {delay > 0 ? `${delay} daqiqa kechikdi` : "o'z vaqtida"}
              </span>
            )}
          </div>
          <input value={note} onChange={(e) => { setNote(e.target.value); onNote(task.id, e.target.value); }}
            placeholder="Izoh qo'shish..."
            className="mt-1.5 w-full bg-transparent text-xs text-slate-400 placeholder:text-slate-600 outline-none border-b border-transparent focus:border-white/10 py-0.5" />
          {showReason && (
            <div className="mt-2 flex items-start gap-1.5 text-amber-300 bg-amber-500/10 rounded-lg px-2.5 py-1.5">
              <AlertTriangle size={13} className="mt-0.5 shrink-0" />
              <p className="text-[11px]">Rejadan {delay} daqiqa kechikdingiz — yuqoridagi izoh maydoniga sababini yozib qo'ying.</p>
            </div>
          )}
        </div>

        <div className="flex items-center gap-1 shrink-0 opacity-0 group-hover:opacity-100 transition">
          <button onClick={() => setEditing(true)} className="p-1.5 rounded-lg hover:bg-white/10 text-slate-500"><Pencil size={14} /></button>
          <button onClick={() => onDelete(task.id)} className="p-1.5 rounded-lg hover:bg-rose-500/10 text-rose-400/70"><SkipForward size={14} /></button>
        </div>
      </div>
    </div>
  );
}

function Routine({ tasks, setTasks }) {
  const [newTitle, setNewTitle] = useState("");
  const [newTime, setNewTime] = useState("");
  const [showAdd, setShowAdd] = useState(false);

  const complete = (id) => setTasks((prev) => prev.map((t) => t.id === id ? { ...t, done: !t.done, failed: false, actualTime: !t.done ? new Date().toISOString() : null } : t));
  const fail = (id) => setTasks((prev) => prev.map((t) => t.id === id ? { ...t, failed: !t.failed, done: false, actualTime: null } : t));
  const edit = (id, title) => setTasks((prev) => prev.map((t) => t.id === id ? { ...t, title } : t));
  const del = (id) => setTasks((prev) => prev.filter((t) => t.id !== id));
  const note = (id, note) => setTasks((prev) => prev.map((t) => t.id === id ? { ...t, note } : t));

  const addTask = () => {
    if (!newTitle.trim() || !newTime.trim()) return;
    setTasks((prev) => [...prev, {
      id: `custom-${Date.now()}`, time: newTime, title: newTitle, icon: "custom", done: false, failed: false, note: "", actualTime: null, custom: true,
    }].sort((a, b) => a.time.localeCompare(b.time)));
    setNewTitle(""); setNewTime(""); setShowAdd(false);
  };

  const night = tasks.filter((t) => t.time < "06:00");
  const morning = tasks.filter((t) => !night.includes(t));
  const doneCount = tasks.filter((t) => t.done).length;

  return (
    <div className="space-y-5">
      <div className="flex items-center justify-between">
        <div>
          <h2 className="text-xl font-semibold">Bugungi reja</h2>
          <p className="text-sm text-slate-500">{doneCount}/{tasks.length} vazifa bajarildi</p>
        </div>
        <button onClick={() => setShowAdd(!showAdd)} className="flex items-center gap-1.5 text-sm bg-gradient-to-r from-violet-500 to-indigo-600 px-4 py-2 rounded-xl font-medium hover:opacity-90 transition">
          <Plus size={16} /> Vazifa qo'shish
        </button>
      </div>

      {showAdd && (
        <Glass className="p-4 flex flex-col sm:flex-row gap-2">
          <input value={newTime} onChange={(e) => setNewTime(e.target.value)} placeholder="Vaqt (masalan 09:15)" className="bg-white/5 border border-white/10 rounded-xl px-3 py-2 text-sm outline-none focus:border-violet-400 sm:w-40" />
          <input value={newTitle} onChange={(e) => setNewTitle(e.target.value)} placeholder="Masalan: Toza havoda sayr qilish" className="bg-white/5 border border-white/10 rounded-xl px-3 py-2 text-sm outline-none focus:border-violet-400 flex-1" />
          <button onClick={addTask} className="bg-emerald-500/20 text-emerald-300 border border-emerald-500/30 rounded-xl px-4 py-2 text-sm">Qo'shish</button>
        </Glass>
      )}

      <div>
        <p className="text-xs uppercase tracking-wide text-slate-500 mb-2 flex items-center gap-2"><Moon size={13} /> Tungi rejim</p>
        <div className="space-y-2">{night.map((t) => <TaskRow key={t.id} task={t} onComplete={complete} onFail={fail} onEdit={edit} onDelete={del} onNote={note} />)}</div>
      </div>
      <div>
        <p className="text-xs uppercase tracking-wide text-slate-500 mb-2 flex items-center gap-2"><Sun size={13} /> Ertalabki rejim</p>
        <div className="space-y-2">{morning.map((t) => <TaskRow key={t.id} task={t} onComplete={complete} onFail={fail} onEdit={edit} onDelete={del} onNote={note} />)}</div>
      </div>
    </div>
  );
}

/* ----------------------------- Goals ----------------------------- */

function Goals({ goals, setGoals }) {
  const [title, setTitle] = useState("");
  const [desc, setDesc] = useState("");
  const [date, setDate] = useState("");

  const add = () => {
    if (!title.trim()) return;
    setGoals((prev) => [...prev, { id: `g-${Date.now()}`, title, desc, date, done: false }]);
    setTitle(""); setDesc(""); setDate("");
  };
  const toggle = (id) => setGoals((prev) => prev.map((g) => g.id === id ? { ...g, done: !g.done } : g));
  const del = (id) => setGoals((prev) => prev.filter((g) => g.id !== id));

  const doneCount = goals.filter((g) => g.done).length;
  const pct = goals.length ? Math.round((doneCount / goals.length) * 100) : 0;

  return (
    <div className="space-y-5">
      <div className="flex items-center justify-between">
        <div>
          <h2 className="text-xl font-semibold">Qo'shimcha rejalar</h2>
          <p className="text-sm text-slate-500">Kunlik rutinadan tashqari shaxsiy maqsad va rejalaringiz</p>
        </div>
        {goals.length > 0 && <CircularProgress value={pct} size={70} stroke={7} color="#34d399" />}
      </div>

      <Glass className="p-4 space-y-2">
        <input value={title} onChange={(e) => setTitle(e.target.value)} placeholder="Reja nomi (masalan: Haftada 3 marta sport zali)"
          className="w-full bg-white/5 border border-white/10 rounded-xl px-3 py-2 text-sm outline-none focus:border-violet-400" />
        <div className="flex flex-col sm:flex-row gap-2">
          <input value={desc} onChange={(e) => setDesc(e.target.value)} placeholder="Qisqacha izoh (ixtiyoriy)"
            className="flex-1 bg-white/5 border border-white/10 rounded-xl px-3 py-2 text-sm outline-none focus:border-violet-400" />
          <input value={date} onChange={(e) => setDate(e.target.value)} type="date"
            className="bg-white/5 border border-white/10 rounded-xl px-3 py-2 text-sm outline-none focus:border-violet-400 sm:w-44" />
          <button onClick={add} className="bg-gradient-to-r from-violet-500 to-indigo-600 rounded-xl px-4 py-2 text-sm font-medium flex items-center gap-1.5 justify-center">
            <Plus size={15} /> Qo'shish
          </button>
        </div>
      </Glass>

      <div className="space-y-2">
        {goals.length === 0 && <p className="text-sm text-slate-500 text-center py-8">Hali reja qo'shilmagan. Yuqoridagi maydondan boshlang.</p>}
        {goals.map((g) => (
          <Glass key={g.id} className={`p-4 flex items-center gap-3 ${g.done ? "border-emerald-500/20 bg-emerald-500/[0.04]" : ""}`}>
            <button onClick={() => toggle(g.id)} className={`w-6 h-6 rounded-full border-2 flex items-center justify-center shrink-0 ${g.done ? "bg-emerald-500 border-emerald-500" : "border-slate-600"}`}>
              {g.done && <Check size={13} className="text-white" />}
            </button>
            <div className="flex-1 min-w-0">
              <p className={`text-sm font-medium ${g.done ? "line-through text-slate-500" : "text-slate-200"}`}>{g.title}</p>
              {g.desc && <p className="text-xs text-slate-500 mt-0.5">{g.desc}</p>}
              {g.date && <p className="text-[11px] text-violet-300 mt-0.5">{g.date}</p>}
            </div>
            <button onClick={() => del(g.id)} className="p-1.5 rounded-lg hover:bg-rose-500/10 text-rose-400/70 shrink-0"><X size={15} /></button>
          </Glass>
        ))}
      </div>
    </div>
  );
}

/* ----------------------------- Breathing ----------------------------- */

function Breathing() {
  const [patternId, setPatternId] = useState("relax");
  const pattern = BREATHING_PATTERNS.find((p) => p.id === patternId);
  const [running, setRunning] = useState(false);
  const [phase, setPhase] = useState("inhale");
  const [phaseTime, setPhaseTime] = useState(pattern.inhale);
  const [totalLeft, setTotalLeft] = useState(300);
  const timerRef = useRef(null);

  const order = pattern.hold2 > 0 ? ["inhale", "hold", "exhale", "hold2"] : ["inhale", "hold", "exhale"];
  const durations = { inhale: pattern.inhale, hold: pattern.hold, exhale: pattern.exhale, hold2: pattern.hold2 };
  const phaseLabel = { inhale: "Nafas oling", hold: "Ushlab turing", exhale: "Nafas chiqaring", hold2: "Ushlab turing" };

  const switchPattern = (id) => {
    setRunning(false);
    const p = BREATHING_PATTERNS.find((x) => x.id === id);
    setPatternId(id); setPhase("inhale"); setPhaseTime(p.inhale); setTotalLeft(300);
  };

  useEffect(() => {
    if (!running) return;
    timerRef.current = setInterval(() => {
      setTotalLeft((tl) => { if (tl <= 1) { setRunning(false); return 0; } return tl - 1; });
      setPhaseTime((pt) => {
        if (pt <= 1) {
          setPhase((ph) => {
            const idx = order.indexOf(ph);
            const next = order[(idx + 1) % order.length];
            setPhaseTime(durations[next]);
            return next;
          });
          return pt;
        }
        return pt - 1;
      });
    }, 1000);
    return () => clearInterval(timerRef.current);
  }, [running, phase, order]);

  const reset = () => { setRunning(false); setPhase("inhale"); setPhaseTime(pattern.inhale); setTotalLeft(300); };
  const scale = phase === "inhale" ? 1.35 : phase === "exhale" ? 0.8 : 1.15;
  const mm = String(Math.floor(totalLeft / 60)).padStart(2, "0");
  const ss = String(totalLeft % 60).padStart(2, "0");

  return (
    <div className="flex flex-col items-center justify-center py-6 space-y-7">
      <div className="text-center">
        <h2 className="text-xl font-semibold">Nafas olish mashqi</h2>
        <p className="text-sm text-slate-500 mt-1">Uxlashdan oldin sizga mos texnikani tanlang</p>
      </div>

      <div className="flex flex-wrap gap-2 justify-center max-w-lg">
        {BREATHING_PATTERNS.map((p) => (
          <button key={p.id} onClick={() => switchPattern(p.id)}
            className={`text-xs px-3.5 py-2 rounded-xl border transition ${patternId === p.id ? "bg-violet-500/20 border-violet-400/40 text-violet-200" : "border-white/10 text-slate-400 hover:bg-white/5"}`}>
            {p.label}
          </button>
        ))}
      </div>

      <div className="relative w-64 h-64 flex items-center justify-center">
        <div className="absolute rounded-full bg-gradient-to-br from-violet-500/40 to-indigo-500/30 border border-violet-400/30"
          style={{ width: 200, height: 200, transform: `scale(${scale})`, transition: "transform 1s ease-in-out" }} />
        <div className="absolute rounded-full bg-gradient-to-br from-violet-500/20 to-indigo-500/10"
          style={{ width: 240, height: 240, transform: `scale(${scale * 0.95})`, transition: "transform 1.2s ease-in-out" }} />
        <div className="relative z-10 text-center">
          <p className="text-2xl font-semibold">{phaseLabel[phase]}</p>
          <p className="text-4xl font-light mt-1 tabular-nums">{phaseTime}</p>
        </div>
      </div>

      <div className="text-center">
        <p className="text-sm text-slate-500">Qolgan vaqt</p>
        <p className="text-2xl font-mono tabular-nums">{mm}:{ss}</p>
      </div>

      <div className="flex gap-3">
        {!running ? (
          <button onClick={() => setRunning(true)} className="px-6 py-3 rounded-xl bg-gradient-to-r from-violet-500 to-indigo-600 font-medium text-sm">
            {totalLeft === 300 ? "Boshlash" : "Davom ettirish"}
          </button>
        ) : (
          <button onClick={() => setRunning(false)} className="px-6 py-3 rounded-xl bg-white/10 font-medium text-sm">To'xtatish</button>
        )}
        <button onClick={reset} className="px-6 py-3 rounded-xl border border-white/10 text-slate-400 text-sm">Qayta boshlash</button>
      </div>

      {totalLeft === 0 && (
        <Glass className="px-5 py-3 flex items-center gap-2 text-emerald-300">
          <CircleCheck size={18} /> Mashq yakunlandi. Yaxshi tunlar!
        </Glass>
      )}
    </div>
  );
}

/* ----------------------------- Sounds ----------------------------- */

function makeNoiseBuffer(ctx, type) {
  const bufferSize = 2 * ctx.sampleRate;
  const buffer = ctx.createBuffer(1, bufferSize, ctx.sampleRate);
  const output = buffer.getChannelData(0);
  let lastOut = 0;
  for (let i = 0; i < bufferSize; i++) {
    const white = Math.random() * 2 - 1;
    if (type === "brown") { lastOut = (lastOut + 0.02 * white) / 1.02; output[i] = lastOut * 3.2; }
    else { output[i] = white; }
  }
  return buffer;
}

const SOUND_OPTIONS = [
  { id: "white", label: "Oq shovqin", desc: "Bir xil chastotali sokin fon shovqini" },
  { id: "brown", label: "Jigarrang shovqin", desc: "Chuqur, past chastotali tinchlantiruvchi shovqin" },
  { id: "rain", label: "Yomg'ir effekti", desc: "Filtrlangan shovqin orqali yaratilgan yomg'ir tovushi" },
];

function SoundPlayer() {
  const [playingId, setPlayingId] = useState(null);
  const [volume, setVolume] = useState(0.4);
  const ctxRef = useRef(null);
  const nodesRef = useRef(null);

  const stop = () => {
    if (nodesRef.current) { try { nodesRef.current.source.stop(); } catch (e) {} nodesRef.current = null; }
    setPlayingId(null);
  };

  const play = (id) => {
    stop();
    const ctx = ctxRef.current || new (window.AudioContext || window.webkitAudioContext)();
    ctxRef.current = ctx;
    const buffer = makeNoiseBuffer(ctx, id === "brown" ? "brown" : "white");
    const source = ctx.createBufferSource();
    source.buffer = buffer;
    source.loop = true;
    const gain = ctx.createGain();
    gain.gain.value = volume;

    if (id === "rain") {
      const filter = ctx.createBiquadFilter();
      filter.type = "lowpass";
      filter.frequency.value = 1400;
      const lfo = ctx.createOscillator();
      const lfoGain = ctx.createGain();
      lfo.frequency.value = 0.3;
      lfoGain.gain.value = 0.15;
      lfo.connect(lfoGain);
      lfoGain.connect(gain.gain);
      lfo.start();
      source.connect(filter);
      filter.connect(gain);
    } else {
      source.connect(gain);
    }
    gain.connect(ctx.destination);
    source.start();
    nodesRef.current = { source, gain };
    setPlayingId(id);
  };

  useEffect(() => { if (nodesRef.current) nodesRef.current.gain.gain.value = volume; }, [volume]);
  useEffect(() => () => stop(), []);

  return (
    <Glass className="p-5">
      <p className="text-xs uppercase tracking-wide text-slate-500 mb-4 flex items-center gap-2"><Music size={14} className="text-violet-300" /> Tinchlantiruvchi tovushlar</p>
      <div className="space-y-2 mb-4">
        {SOUND_OPTIONS.map((s) => (
          <div key={s.id} className={`flex items-center gap-3 p-3 rounded-xl border transition ${playingId === s.id ? "bg-violet-500/10 border-violet-400/30" : "bg-white/[0.03] border-white/10"}`}>
            <button onClick={() => (playingId === s.id ? stop() : play(s.id))}
              className={`w-10 h-10 rounded-xl flex items-center justify-center shrink-0 ${playingId === s.id ? "bg-violet-500 text-white" : "bg-white/5 text-violet-300"}`}>
              {playingId === s.id ? <Pause size={16} /> : <Play size={16} />}
            </button>
            <div className="flex-1 min-w-0">
              <p className="text-sm font-medium">{s.label}</p>
              <p className="text-xs text-slate-500">{s.desc}</p>
            </div>
          </div>
        ))}
      </div>
      <div className="flex items-center gap-3">
        <Volume2 size={16} className="text-slate-500 shrink-0" />
        <input type="range" min="0" max="1" step="0.01" value={volume} onChange={(e) => setVolume(+e.target.value)} className="w-full accent-violet-500" />
      </div>
      <p className="text-[11px] text-slate-600 mt-3">Tovushlar brauzeringizda to'g'ridan-to'g'ri generatsiya qilinadi — internetdan audio fayl yuklanmaydi.</p>
    </Glass>
  );
}

const SLEEP_STORY = {
  title: "Sokin o'rmon sayohati",
  text: "Ko'zlaringizni yuming va chuqur nafas oling. Tasavvur qiling: siz sokin, oy nuriga to'lgan o'rmon yo'lkasida sekin qadam tashlayapsiz. Barglar shitirlaydi, uzoqdan mayin shamol esadi. Har bir qadam bilan tanangiz yengillashadi. Yelkalaringiz bo'shashadi, nafasingiz sekinlashadi. Yo'lka yumshoq moxlar bilan qoplangan, oyoqlaringiz ostida iliqlik his qilasiz. Uzoqda kichik bir buloq shivirlaydi, uning ovozi sizni tinchlantiradi. Har bir nafas bilan siz tobora chuqurroq osoyishtalikka cho'mib borasiz. Bu yerda vaqt sekinlashadi, tashvishlar orqada qoladi. Faqat siz, oy nuri va tinch o'rmon ovozlari qoladi. Ko'zlaringiz og'irlashadi, tanangiz butunlay bo'shashadi. Endi o'zingizni uyquga qo'yib yuboring...",
};

function StoryPlayer() {
  const [playing, setPlaying] = useState(false);
  const supported = typeof window !== "undefined" && "speechSynthesis" in window;

  const play = () => {
    if (!supported) return;
    window.speechSynthesis.cancel();
    const utter = new SpeechSynthesisUtterance(SLEEP_STORY.text);
    utter.rate = 0.85;
    utter.pitch = 0.95;
    utter.onend = () => setPlaying(false);
    window.speechSynthesis.speak(utter);
    setPlaying(true);
  };
  const stop = () => { window.speechSynthesis.cancel(); setPlaying(false); };

  return (
    <Glass className="p-5">
      <p className="text-xs uppercase tracking-wide text-slate-500 mb-4 flex items-center gap-2"><BookOpen size={14} className="text-violet-300" /> Uxlash uchun hikoya</p>
      <p className="text-sm font-medium mb-2">{SLEEP_STORY.title}</p>
      <p className="text-xs text-slate-500 leading-relaxed mb-4 line-clamp-4">{SLEEP_STORY.text}</p>
      {supported ? (
        <button onClick={playing ? stop : play} className="flex items-center gap-2 text-sm bg-gradient-to-r from-violet-500 to-indigo-600 px-4 py-2.5 rounded-xl font-medium">
          {playing ? <><Pause size={15} /> To'xtatish</> : <><Play size={15} /> Ovozli o'qishni boshlash</>}
        </button>
      ) : (
        <p className="text-xs text-amber-300">Bu brauzerda ovozli o'qish (text-to-speech) qo'llab-quvvatlanmaydi.</p>
      )}
      <p className="text-[11px] text-slate-600 mt-3">Brauzeringizning ovozli sintez tizimi orqali o'qib beriladi — tashqi audio fayl talab qilinmaydi.</p>
    </Glass>
  );
}

function MeditationTimer() {
  const [duration, setDuration] = useState(300);
  const [left, setLeft] = useState(300);
  const [running, setRunning] = useState(false);
  useEffect(() => {
    if (!running) return;
    const t = setInterval(() => setLeft((l) => { if (l <= 1) { setRunning(false); return 0; } return l - 1; }), 1000);
    return () => clearInterval(t);
  }, [running]);
  const mm = String(Math.floor(left / 60)).padStart(2, "0");
  const ss = String(left % 60).padStart(2, "0");
  return (
    <Glass className="p-5">
      <p className="text-xs uppercase tracking-wide text-slate-500 mb-4 flex items-center gap-2"><Timer size={14} className="text-violet-300" /> Meditatsiya taymeri</p>
      <div className="flex gap-2 mb-4">
        {[5, 10, 15, 20].map((m) => (
          <button key={m} onClick={() => { setDuration(m * 60); setLeft(m * 60); setRunning(false); }}
            className={`text-xs px-3 py-1.5 rounded-lg border ${duration === m * 60 ? "bg-violet-500/20 border-violet-400/40 text-violet-200" : "border-white/10 text-slate-400"}`}>
            {m} daq
          </button>
        ))}
      </div>
      <p className="text-3xl font-mono tabular-nums text-center mb-4">{mm}:{ss}</p>
      <div className="flex gap-2 justify-center">
        <button onClick={() => setRunning((r) => !r)} className="px-5 py-2 rounded-xl bg-gradient-to-r from-violet-500 to-indigo-600 text-sm font-medium">{running ? "Pauza" : "Boshlash"}</button>
        <button onClick={() => { setRunning(false); setLeft(duration); }} className="px-5 py-2 rounded-xl border border-white/10 text-sm text-slate-400">Qayta</button>
      </div>
    </Glass>
  );
}

function Sounds() {
  return (
    <div className="space-y-5">
      <h2 className="text-xl font-semibold">Tinchlantiruvchi tovushlar va mashqlar</h2>
      <div className="grid md:grid-cols-2 gap-4">
        <SoundPlayer />
        <StoryPlayer />
      </div>
      <MeditationTimer />
    </div>
  );
}

/* ----------------------------- Stats ----------------------------- */

function Heatmap() {
  const cells = useMemo(() => genHeatmap(20), []);
  const colors = ["bg-white/5", "bg-emerald-900/60", "bg-emerald-700/70", "bg-emerald-500/80", "bg-emerald-400"];
  return (
    <div className="grid grid-flow-col grid-rows-7 gap-1 overflow-x-auto pb-2">
      {cells.map((c, i) => <div key={i} className={`w-3 h-3 rounded-[3px] ${colors[c.level]}`} />)}
    </div>
  );
}

function Stats({ sleepScore, tasks }) {
  return (
    <div className="space-y-5">
      <h2 className="text-xl font-semibold">Statistika</h2>
      <div className="grid md:grid-cols-3 gap-4">
        <Glass className="p-5 flex flex-col items-center">
          <RadialBarChart width={140} height={140} innerRadius="70%" outerRadius="100%" data={[{ value: sleepScore, fill: "#a78bfa" }]} startAngle={90} endAngle={-270}>
            <PolarAngleAxis type="number" domain={[0, 100]} angleAxisId={0} tick={false} />
            <RadialBar background={{ fill: "rgba(255,255,255,0.06)" }} dataKey="value" cornerRadius={20} />
          </RadialBarChart>
          <p className="text-2xl font-semibold -mt-20">{sleepScore}</p>
          <p className="text-xs text-slate-500 mt-16">Uyqu bahosi (0-100)</p>
        </Glass>
        <StatChip icon={BedDouble} label="O'rtacha uyqu" value="7.1 soat" color="#818cf8" />
        <StatChip icon={Trophy} label="Eng yaxshi hafta" value="7.6 soat" color="#34d399" />
      </div>

      <SleepSummary tasks={tasks} />

      <Glass className="p-5">
        <p className="text-xs text-slate-500 mb-4 uppercase tracking-wide">Haftalik uyqu (soat)</p>
        <ResponsiveContainer width="100%" height={180}>
          <BarChart data={WEEKLY_SLEEP}>
            <CartesianGrid strokeDasharray="3 3" stroke="rgba(255,255,255,0.05)" vertical={false} />
            <XAxis dataKey="day" stroke="#64748b" fontSize={11} tickLine={false} axisLine={false} />
            <YAxis stroke="#64748b" fontSize={11} tickLine={false} axisLine={false} />
            <Tooltip contentStyle={{ background: "#12172a", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 12, fontSize: 12 }} />
            <Bar dataKey="soat" radius={[6, 6, 6, 6]} fill="#a78bfa" />
          </BarChart>
        </ResponsiveContainer>
      </Glass>

      <div className="grid md:grid-cols-2 gap-4">
        <Glass className="p-5">
          <p className="text-xs text-slate-500 mb-4 uppercase tracking-wide">Kechikish daqiqalari (haftalik)</p>
          <ResponsiveContainer width="100%" height={160}>
            <BarChart data={WEEKLY_DELAY}>
              <XAxis dataKey="day" stroke="#64748b" fontSize={11} tickLine={false} axisLine={false} />
              <YAxis stroke="#64748b" fontSize={11} tickLine={false} axisLine={false} />
              <Tooltip contentStyle={{ background: "#12172a", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 12, fontSize: 12 }} />
              <Bar dataKey="daqiqa" radius={[6, 6, 6, 6]} fill="#fb7185" />
            </BarChart>
          </ResponsiveContainer>
        </Glass>
        <Glass className="p-5">
          <p className="text-xs text-slate-500 mb-4 uppercase tracking-wide">Uyg'onish vaqti (24h format)</p>
          <ResponsiveContainer width="100%" height={160}>
            <LineChart data={WAKE_TIME_DATA}>
              <XAxis dataKey="day" stroke="#64748b" fontSize={11} tickLine={false} axisLine={false} />
              <YAxis stroke="#64748b" fontSize={11} tickLine={false} axisLine={false} domain={[8.5, 9.8]} />
              <Tooltip contentStyle={{ background: "#12172a", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 12, fontSize: 12 }} />
              <Line type="monotone" dataKey="vaqt" stroke="#34d399" strokeWidth={2.5} dot={{ r: 4, fill: "#34d399" }} />
            </LineChart>
          </ResponsiveContainer>
        </Glass>
      </div>

      <Glass className="p-5">
        <p className="text-xs text-slate-500 mb-4 uppercase tracking-wide">Faollik xaritasi (so'nggi 20 hafta)</p>
        <Heatmap />
      </Glass>
    </div>
  );
}

/* ----------------------------- Journal ----------------------------- */

function Journal() {
  const [mood, setMood] = useState(3);
  const [energy, setEnergy] = useState(3);
  const [stress, setStress] = useState(2);
  const [notes, setNotes] = useState("");
  const [dream, setDream] = useState("");
  const [saved, setSaved] = useState(false);
  const emojis = ["😞", "😕", "😐", "🙂", "😄"];

  return (
    <div className="space-y-5 max-w-2xl">
      <h2 className="text-xl font-semibold">Kundalik jurnal</h2>
      <Glass className="p-5 space-y-5">
        <div>
          <p className="text-sm text-slate-400 mb-2">Kayfiyat: <span className="text-2xl align-middle">{emojis[mood - 1]}</span></p>
          <input type="range" min="1" max="5" value={mood} onChange={(e) => setMood(+e.target.value)} className="w-full accent-violet-500" />
        </div>
        <div>
          <p className="text-sm text-slate-400 mb-2">Energiya darajasi: {energy}/5</p>
          <input type="range" min="1" max="5" value={energy} onChange={(e) => setEnergy(+e.target.value)} className="w-full accent-amber-400" />
        </div>
        <div>
          <p className="text-sm text-slate-400 mb-2">Stress darajasi: {stress}/5</p>
          <input type="range" min="1" max="5" value={stress} onChange={(e) => setStress(+e.target.value)} className="w-full accent-rose-400" />
        </div>
        <div>
          <p className="text-sm text-slate-400 mb-2">Bugungi qaydlar</p>
          <textarea value={notes} onChange={(e) => setNotes(e.target.value)} rows={3} placeholder="Bugun qanday kun bo'ldi?" className="w-full bg-white/5 border border-white/10 rounded-xl px-3 py-2 text-sm outline-none focus:border-violet-400 resize-none" />
        </div>
        <div>
          <p className="text-sm text-slate-400 mb-2">Tush haqida qaydlar</p>
          <textarea value={dream} onChange={(e) => setDream(e.target.value)} rows={2} placeholder="Biror narsa tush ko'rdingizmi?" className="w-full bg-white/5 border border-white/10 rounded-xl px-3 py-2 text-sm outline-none focus:border-violet-400 resize-none" />
        </div>
        <button onClick={() => { setSaved(true); setTimeout(() => setSaved(false), 2000); }} className="bg-gradient-to-r from-violet-500 to-indigo-600 px-5 py-2.5 rounded-xl text-sm font-medium">
          {saved ? "Saqlandi ✓" : "Yozuvni saqlash"}
        </button>
      </Glass>
    </div>
  );
}

/* ----------------------------- Achievements ----------------------------- */

function Achievements({ streak }) {
  return (
    <div className="space-y-6">
      <h2 className="text-xl font-semibold">Yutuqlar va nishonlar</h2>
      <div>
        <p className="text-xs uppercase tracking-wide text-slate-500 mb-3">Streak nishonlari</p>
        <div className="grid grid-cols-3 sm:grid-cols-4 md:grid-cols-7 gap-3">
          {BADGES.map((b) => {
            const unlocked = streak >= b;
            return (
              <Glass key={b} className={`p-4 flex flex-col items-center gap-1.5 ${unlocked ? "" : "opacity-40"}`}>
                <div className={`w-12 h-12 rounded-2xl flex items-center justify-center ${unlocked ? "bg-gradient-to-br from-amber-400 to-orange-500" : "bg-white/5"}`}>
                  <Trophy size={20} className={unlocked ? "text-white" : "text-slate-500"} />
                </div>
                <p className="text-xs font-medium">{b} kun</p>
              </Glass>
            );
          })}
        </div>
      </div>
      <div>
        <p className="text-xs uppercase tracking-wide text-slate-500 mb-3">Yutuq kartalari</p>
        <div className="grid sm:grid-cols-2 lg:grid-cols-3 gap-3">
          {ACHIEVEMENTS_DEF.map((a) => {
            const unlocked = streak >= a.need;
            return (
              <Glass key={a.id} className={`p-4 flex items-center gap-3 ${unlocked ? "border-violet-400/30" : "opacity-50"}`}>
                <div className={`w-11 h-11 rounded-xl flex items-center justify-center shrink-0 ${unlocked ? "bg-violet-500/20 text-violet-300" : "bg-white/5 text-slate-600"}`}>
                  <Trophy size={18} />
                </div>
                <div>
                  <p className="text-sm font-medium">{a.title}</p>
                  <p className="text-xs text-slate-500">{a.desc}</p>
                </div>
              </Glass>
            );
          })}
        </div>
      </div>
    </div>
  );
}

/* ----------------------------- AI Assistant ----------------------------- */

function AIAssistant({ tasks, goals, streak, sleepScore }) {
  const s = useSleepStats(tasks);
  const [messages, setMessages] = useState([
    { role: "assistant", text: "Salom! Men sizning shaxsiy uyqu va reja yordamchingizman. Uyqu grafigingiz, kechikishlar, streak yoki qo'shimcha rejalaringiz haqida savol berishingiz mumkin." },
  ]);
  const [input, setInput] = useState("");
  const [loading, setLoading] = useState(false);
  const endRef = useRef(null);

  useEffect(() => { endRef.current?.scrollIntoView({ behavior: "smooth" }); }, [messages, loading]);

  const send = async () => {
    if (!input.trim() || loading) return;
    const userMsg = { role: "user", text: input };
    const newMessages = [...messages, userMsg];
    setMessages(newMessages);
    setInput("");
    setLoading(true);

    const context = `Foydalanuvchi ma'lumotlari:
- Joriy streak: ${streak} kun
- Uyqu bahosi: ${sleepScore}/100
- Yotish kechikishi: ${s.bedDelay ?? "ma'lum emas"} daqiqa
- Uxlagan vaqti: ${s.duration ? s.duration.toFixed(1) + " soat" : "ma'lum emas"}
- Qo'shimcha rejalar soni: ${goals.length}, bajarilgan: ${goals.filter((g) => g.done).length}
Sen — o'zbek tilida gaplashadigan, do'stona va qisqa maslahatlar beruvchi uyqu va kunlik rutina bo'yicha AI yordamchisan. Har doim o'zbek tilida, iliq va amaliy javob ber.`;

    try {
      const res = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-6",
          max_tokens: 1000,
          system: context,
          messages: newMessages.map((m) => ({ role: m.role === "assistant" ? "assistant" : "user", content: m.text })),
        }),
      });
      const data = await res.json();
      const textBlock = (data.content || []).map((c) => c.text || "").join("\n").trim();
      setMessages((prev) => [...prev, { role: "assistant", text: textBlock || "Kechirasiz, javob olishning imkoni bo'lmadi." }]);
    } catch (e) {
      setMessages((prev) => [...prev, { role: "assistant", text: "Uzr, hozir javob berishda xatolik yuz berdi. Birozdan so'ng qayta urinib ko'ring." }]);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="space-y-4 h-full flex flex-col">
      <div>
        <h2 className="text-xl font-semibold flex items-center gap-2"><Bot size={20} className="text-violet-300" /> AI Yordamchi</h2>
        <p className="text-sm text-slate-500">Uyqu va rejalaringiz haqida real vaqtda maslahat oling</p>
      </div>
      <Glass className="p-4 flex-1 flex flex-col min-h-[420px] max-h-[560px]">
        <div className="flex-1 overflow-y-auto space-y-3 pr-1">
          {messages.map((m, i) => (
            <div key={i} className={`flex ${m.role === "user" ? "justify-end" : "justify-start"}`}>
              <div className={`max-w-[85%] rounded-2xl px-4 py-2.5 text-sm ${
                m.role === "user" ? "bg-gradient-to-r from-violet-500 to-indigo-600 text-white" : "bg-white/[0.05] border border-white/10 text-slate-200"
              }`}>
                {m.text}
              </div>
            </div>
          ))}
          {loading && (
            <div className="flex justify-start">
              <div className="bg-white/[0.05] border border-white/10 rounded-2xl px-4 py-2.5 text-sm text-slate-400">Yozmoqda...</div>
            </div>
          )}
          <div ref={endRef} />
        </div>
        <div className="flex items-center gap-2 mt-3 pt-3 border-t border-white/10">
          <input value={input} onChange={(e) => setInput(e.target.value)} onKeyDown={(e) => e.key === "Enter" && send()}
            placeholder="Savolingizni yozing..." className="flex-1 bg-white/5 border border-white/10 rounded-xl px-3 py-2.5 text-sm outline-none focus:border-violet-400" />
          <button onClick={send} disabled={loading} className="w-10 h-10 rounded-xl bg-gradient-to-r from-violet-500 to-indigo-600 flex items-center justify-center shrink-0 disabled:opacity-50">
            <Send size={16} />
          </button>
        </div>
      </Glass>
    </div>
  );
}

/* ----------------------------- Profile ----------------------------- */

function Profile({ user, notifOn, setNotifOn }) {
  const tz = Intl.DateTimeFormat().resolvedOptions().timeZone;
  return (
    <div className="space-y-5 max-w-2xl">
      <h2 className="text-xl font-semibold">Profil va sozlamalar</h2>
      <Glass className="p-5 flex items-center gap-4">
        <div className="w-16 h-16 rounded-2xl bg-gradient-to-br from-amber-400 to-orange-500 flex items-center justify-center text-xl font-semibold text-white">
          {user.name?.[0]?.toUpperCase()}
        </div>
        <div>
          <p className="font-medium">{user.name}</p>
          <p className="text-sm text-slate-500">{user.email}</p>
        </div>
      </Glass>
      <Glass className="p-5 space-y-4">
        <p className="text-xs uppercase tracking-wide text-slate-500">Bildirishnomalar</p>
        <div className="flex items-center justify-between">
          <div className="flex items-center gap-2 text-sm"><Bell size={16} className="text-violet-300" /> Kunlik eslatmalarni yoqish</div>
          <button onClick={() => setNotifOn(!notifOn)} className={`w-11 h-6 rounded-full transition relative ${notifOn ? "bg-violet-500" : "bg-white/10"}`}>
            <span className={`absolute top-0.5 w-5 h-5 rounded-full bg-white transition ${notifOn ? "left-5.5 translate-x-0.5" : "left-0.5"}`} />
          </button>
        </div>
      </Glass>
      <Glass className="p-5 space-y-3">
        <p className="text-xs uppercase tracking-wide text-slate-500">Umumiy sozlamalar</p>
        {[
          { icon: Settings, label: "Vaqt mintaqasi (avtomatik)", value: tz },
          { icon: ShieldOff, label: "Til", value: "O'zbekcha" },
          { icon: Moon, label: "Mavzu", value: "Qorong'i (Dark Mode)" },
        ].map((r, i) => (
          <div key={i} className="flex items-center justify-between text-sm py-1.5">
            <div className="flex items-center gap-2 text-slate-300"><r.icon size={15} className="text-slate-500" /> {r.label}</div>
            <span className="text-slate-500">{r.value}</span>
          </div>
        ))}
      </Glass>
      <Glass className="p-5 flex flex-col sm:flex-row gap-3">
        <button className="flex-1 text-sm border border-white/10 rounded-xl py-2.5 hover:bg-white/5">CSV eksport qilish</button>
        <button className="flex-1 text-sm border border-white/10 rounded-xl py-2.5 hover:bg-white/5">PDF hisobot</button>
        <button className="flex-1 text-sm border border-rose-500/30 text-rose-300 rounded-xl py-2.5 hover:bg-rose-500/10">Hisobni o'chirish</button>
      </Glass>
    </div>
  );
}

/* ----------------------------- App ----------------------------- */

export default function App() {
  const [user, setUser] = useState(null);
  const [active, setActive] = useState("dashboard");
  const [tasks, setTasks] = useState(DEFAULT_TASKS);
  const [goals, setGoals] = useState([]);
  const [notifOn, setNotifOn] = useState(true);
  const [streak] = useState(6);
  const [sleepScore] = useState(82);
  const quote = useMemo(() => QUOTES[new Date().getDate() % QUOTES.length], []);

  if (!user) return <AuthScreen onLogin={setUser} />;

  return (
    <div className="min-h-screen w-full bg-[#0A0E1A] text-slate-100 flex">
      <style>{`
        .no-scrollbar::-webkit-scrollbar { display: none; }
        * { scrollbar-width: thin; scrollbar-color: rgba(255,255,255,0.15) transparent; }
      `}</style>
      <div className="fixed inset-0 pointer-events-none overflow-hidden">
        <div className="absolute top-[-10%] left-[10%] w-[500px] h-[500px] rounded-full bg-violet-600/10 blur-[120px]" />
        <div className="absolute bottom-[-10%] right-[5%] w-[500px] h-[500px] rounded-full bg-amber-500/[0.06] blur-[120px]" />
      </div>

      <Sidebar active={active} setActive={setActive} user={user} onLogout={() => setUser(null)} />

      <main className="flex-1 p-4 md:p-8 pb-24 md:pb-8 relative z-10 max-w-6xl mx-auto w-full">
        {active === "dashboard" && <Dashboard tasks={tasks} user={user} streak={streak} sleepScore={sleepScore} quote={quote} />}
        {active === "calendar" && <CalendarView />}
        {active === "routine" && <Routine tasks={tasks} setTasks={setTasks} />}
        {active === "goals" && <Goals goals={goals} setGoals={setGoals} />}
        {active === "breathing" && <Breathing />}
        {active === "sounds" && <Sounds />}
        {active === "stats" && <Stats sleepScore={sleepScore} tasks={tasks} />}
        {active === "journal" && <Journal />}
        {active === "achievements" && <Achievements streak={streak} />}
        {active === "ai" && <AIAssistant tasks={tasks} goals={goals} streak={streak} sleepScore={sleepScore} />}
        {active === "profile" && <Profile user={user} notifOn={notifOn} setNotifOn={setNotifOn} />}
      </main>

      <MobileNav active={active} setActive={setActive} />
    </div>
  );
}
