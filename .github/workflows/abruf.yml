// Holt neue Fahrten von MyWhoosh und legt sie verschlüsselt in fahrten/ ab.
// Läuft in GitHub Actions, ohne Abhängigkeiten. Die MyWhoosh-Schnittstelle ist nicht offiziell dokumentiert.
// Das Protokoll öffentlicher Repositories ist öffentlich: hier nur Anzahlen ausgeben, nie Namen oder Zugangsdaten.
import {webcrypto as wc, createHash, randomUUID} from "node:crypto";
import {existsSync, mkdirSync, readFileSync, rmSync, writeFileSync} from "node:fs";

const {MYWHOOSH_EMAIL: mail, MYWHOOSH_PASSWORT: pass, SEITEN_PASSWORT: seite} = process.env;
const LOGIN = process.env.LOGIN_URL || "https://services.mywhoosh.com/http-service/api/login";
const API = process.env.API_URL || "https://service14.mywhoosh.com/v2/rider/profile/";
const DIR = "fahrten", IDX = DIR + "/index.json", MAX = 300, PAUSE = +(process.env.PAUSE ?? 500);
const ende = m => {console.error("Fehler: " + m); process.exit(1)};
const warte = ms => new Promise(r => setTimeout(r, ms));

if (!mail && !pass && !seite) {console.log("Keine Secrets hinterlegt, Abruf übersprungen."); process.exit(0)}
if (!mail || !pass || !seite) ende("Es müssen alle drei Secrets gesetzt sein: MYWHOOSH_EMAIL, MYWHOOSH_PASSWORT, SEITEN_PASSWORT.");
if (seite.length < 12) ende("SEITEN_PASSWORT braucht mindestens 12 Zeichen.");
if (seite === pass) ende("SEITEN_PASSWORT darf nicht dein MyWhoosh-Passwort sein.");

async function schluessel(salt, iter) {
  const k = await wc.subtle.importKey("raw", new TextEncoder().encode(seite), "PBKDF2", false, ["deriveKey"]);
  return wc.subtle.deriveKey({name: "PBKDF2", hash: "SHA-256", salt: Buffer.from(salt, "base64"), iterations: iter}, k, {name: "AES-GCM", length: 256}, false, ["encrypt", "decrypt"]);
}
async function zu(key, daten) {
  const iv = wc.getRandomValues(new Uint8Array(12));
  return Buffer.concat([iv, Buffer.from(await wc.subtle.encrypt({name: "AES-GCM", iv}, key, daten))]);
}
async function post(url, body, token) {
  const r = await fetch(url, {method: "POST", signal: AbortSignal.timeout(30000), body: JSON.stringify(body),
    headers: {"Content-Type": "application/json", Accept: "application/json", ...(token ? {Authorization: "Bearer " + token} : {})}});
  if (!r.ok) throw Error("HTTP " + r.status);
  return r.json();
}

// Bestand lesen; bei neuem SEITEN_PASSWORT von vorn beginnen
let idx = existsSync(IDX) ? JSON.parse(readFileSync(IDX, "utf8")) : null, key;
if (idx) {
  key = await schluessel(idx.salt, idx.iter);
  const p = Buffer.from(idx.pruef, "base64");
  try {await wc.subtle.decrypt({name: "AES-GCM", iv: p.subarray(0, 12)}, key, p.subarray(12))}
  catch {console.log("SEITEN_PASSWORT wurde geändert, alle Fahrten werden neu geladen."); idx = null}
}
const neuAnfang = !idx;
if (!idx) {
  idx = {v: 1, salt: Buffer.from(wc.getRandomValues(new Uint8Array(16))).toString("base64"), iter: 600000, dateien: []};
  key = await schluessel(idx.salt, idx.iter);
  idx.pruef = (await zu(key, Buffer.from("rollenbuch"))).toString("base64");
}

let login;
try {
  login = await post(LOGIN, {Username: mail, Password: pass, Platform: "Android", Action: 1001, CorrelationId: randomUUID(), DeviceId: randomUUID(), Authorization: ""});
} catch (e) {ende("Anmeldung bei MyWhoosh nicht möglich (" + e.message + ").")}
if (!login.Success || !login.AccessToken) ende("MyWhoosh hat die Anmeldung abgelehnt. Prüfe MYWHOOSH_EMAIL und MYWHOOSH_PASSWORT.");

// Nur Feldnamen und Typen, nie Werte: das Protokoll ist öffentlich
const form = (o, t = 0) => Array.isArray(o) ? `[${o.length}${o.length && t < 4 ? " x " + form(o[0], t + 1) : ""}]`
  : o && typeof o === "object" ? (t < 4 ? "{" + Object.entries(o).slice(0, 40).map(([k, v]) => k.replace(/[^\w]/g, "?").slice(0, 30) + ": " + form(v, t + 1)).join(", ") + "}" : "{…}")
  : o === null ? "null" : typeof o;
const NAMEN = ["results", "activities", "items", "docs", "rides", "rideHistory", "list", "rows", "data"];
function finde(o, t = 0) {
  if (Array.isArray(o)) return o;
  if (!o || typeof o !== "object" || t > 3) return null;
  for (const n of NAMEN) {const l = finde(o[n], t + 1); if (l) return l}
  return null;
}
const seiteHolen = (page, limit) => post(API + "activities", {page, limit, sortDate: "DESC"}, login.AccessToken);

const alle = new Map();
let limit = 0, liste, grund = "";
for (const l of [50, 20, 10]) {
  try {
    const d = await seiteHolen(1, l);
    liste = finde(d);
    if (liste) {limit = l; break}
    grund = "Aufbau der Antwort: " + form(d);
  } catch (e) {grund = e.message}
  console.log(`Abruf mit ${l} Fahrten pro Seite: ${grund}`);
  await warte(PAUSE);
}
if (!limit) ende("Fahrtenliste nicht lesbar. Schick die Zeilen darüber an Claude.");
if (liste.length && !liste.some(a => a?.activityFileId)) ende("Fahrten ohne Datei-Kennung. Aufbau eines Eintrags: " + form(liste[0]));
for (let page = 1; page <= 500;) {
  const vorher = alle.size;
  for (const a of liste) if (a?.activityFileId) alle.set(String(a.activityFileId), a);
  if (!liste.length || alle.size === vorher) break;
  await warte(PAUSE);
  try {
    const d = await seiteHolen(++page, limit);
    liste = finde(d);
    if (!liste) {console.log(`Seite ${page} enthält keine Liste, dort endet der Abruf. Aufbau: ${form(d)}`); break}
  } catch (e) {console.log(`Seite ${page} nicht lesbar (${e.message}), dort endet der Abruf.`); break}
}

if (neuAnfang) rmSync(DIR, {recursive: true, force: true});
mkdirSync(DIR, {recursive: true});
const da = new Set(idx.dateien);
const offen = [...alle].map(([id, a]) => [id, a, createHash("sha256").update(idx.salt + id).digest("hex").slice(0, 24)]).filter(x => !da.has(x[2]));
let neu = 0, fehl = 0;
for (const [id, a, datei] of offen.slice(0, MAX)) {
  try {
    const d = await post(API + "download-activity-file", {key: login.WhooshId, fileId: a.activityFileId}, login.AccessToken);
    if (d.error || typeof d.data !== "string") throw Error("kein Download");
    const r = await fetch(d.data, {signal: AbortSignal.timeout(60000)});
    if (!r.ok) throw Error("HTTP " + r.status);
    const inhalt = Buffer.from(await r.arrayBuffer());
    const kopf = Buffer.from(JSON.stringify({name: String(a.name ?? a.title ?? "")})), len = Buffer.alloc(4);
    len.writeUInt32LE(kopf.length);
    writeFileSync(`${DIR}/${datei}.bin`, await zu(key, Buffer.concat([len, kopf, inhalt])));
    idx.dateien.push(datei); neu++;
  } catch {fehl++}
  await warte(PAUSE);
}
if (neu || neuAnfang) writeFileSync(IDX, JSON.stringify(idx));
console.log(`${alle.size} Fahrten bei MyWhoosh, ${neu} neu geladen, ${fehl} fehlgeschlagen, ${Math.max(0, offen.length - MAX)} folgen beim nächsten Lauf.`);
if (!neu && (fehl > 2 || (fehl && !idx.dateien.length))) ende("Die Fahrten ließen sich nicht herunterladen. Vielleicht hat MyWhoosh die Schnittstelle geändert.");
