# manulab (goprotect-gehärteter Build)

Dies ist ein **gehärteter, vorkompilierter Binary-Build** von manulab — einer
fokussierten Human-in-the-Loop-Web-Security-Workbench. Wie ein Intercepting-Proxy, aber
gebaut um die Schwachstellenklassen, bei denen ein **Mensch einen Scanner
schlägt**: IDOR, BOLA, Business-Logic-Fehler und SSRF. Ein Scanner weiß nicht,
*wer was sehen darf* oder *wie ein legitimer Workflow aussieht* — manulab nimmt
die mechanische Reibung weg (als anderer Benutzer replayen, Antworten diffen,
Request-Sequenzen nachbauen, Out-of-Band-Callbacks einsammeln) und überlässt
das Urteil dir.

> ⚠️ **Nur für autorisierte Tests.** Nutze ein dediziertes Test-Browser-Profil
> und teste ausschließlich Ziele, für die du eine ausdrückliche Erlaubnis hast.
> TLS-Interception bedeutet, manulabs CA zu installieren — niemals im täglichen
> Browser.

## Was hier liegt

| Datei | Inhalt |
|---|---|
| `manulab` | Linux x86-64 Binary, mit goprotect/[garble](https://github.com/burrowers/garble) obfuskiert und gestrippt |
| `manulab.sha256` | SHA-256-Prüfsumme des Binaries |
| `BUILD.txt` | Vollständiger goprotect-Verify-Report dieses Builds |

```
sha256  1d2f18d29d5a5899fbc81e599078a26f2244161fd527da8334540e943ea290d7
size    42286400 bytes (~40 MiB)
target  ELF 64-bit LSB, x86-64, dynamically linked, stripped
```

Prüfen:

```sh
sha256sum -c manulab.sha256
chmod +x manulab
./manulab -h
```

## Schnellstart

```sh
./manulab                     # Proxy :8888, UI http://127.0.0.1:8080
```

1. UI unter **http://127.0.0.1:8080** öffnen.
2. **Install CA** klicken, `ca-cert.pem` herunterladen und in einem
   **dedizierten Test-Browser-Profil** als Zertifizierungs-*Autorität* trauen
   (niemals im täglichen Browser).
3. HTTP- **und** HTTPS-Proxy dieses Browsers auf **127.0.0.1:8888** stellen.
4. Ziel browsen — Requests laufen als *Flows* in den **Proxy**-Tab.
5. In **Identities** pro Test-Account ein Profil anlegen (Session-Cookie bzw.
   `Authorization`-Header einfügen); *replace auth/cookies* für einen sauberen
   Swap anlassen.
6. Datentragenden Request auswählen, **Send to Repeater →** (oder **Send to
   IDOR →**), als andere Identität replayen und den Diff lesen: der Request
   eines anderen Users, der mit *deinen* Daten beantwortet wird, ist das
   Leitsignal für Broken Access Control.

Capture mit `-scope example.com` eingrenzen; Arbeit im **Workspace**-Tab
sichern.

### Wichtigste Flags

```
-ui         Adresse der Web-UI / Control-API (Default 127.0.0.1:8080)
-proxy      Adresse des Intercepting-HTTP(S)-Proxys (Default :8888)
-scope      Komma-getrennte Host-Substrings zum Capturen (leer = alle)
-data       Verzeichnis für CA und State (Default ~/.config/manulab)
-db         SQLite-Datei zum Persistieren von Flows + Identities
-socks      Outbound durch SOCKS5 tunneln (host:port oder socks5://…)
-oob-http   Adresse des OOB-HTTP-Interaction-Listeners (Default :7399)
-oob-domain an diesen Host delegierte OOB-Basis-Domain (leer = Path-Token-Modus)
-oob-dns    UDP-Adresse des OOB-DNS-Listeners (leer = aus; braucht delegierte Domain)
```

## Wie dieser Build entstanden ist

Gebaut mit **goprotect** (Wrapper um
[garble](https://github.com/burrowers/garble) v0.18.0, Go 1.27.4):

```sh
goprotect build -src ./cmd/manulab -out ./manulab -verify
# intern:  garble -seed=random -literals build -ldflags="-s -w" -trimpath -o manulab .
#          strip --strip-all manulab
```

- **`-literals`** verschlüsselt String-/Zahlenliterale im eigenen Code.
- **`-seed=random`** → jeder Build hat andere Symbolnamen (verhindert Diffing
  zwischen Releases).
- **`-trimpath` + `-ldflags="-s -w"` + `strip`** entfernen absolute Pfade,
  DWARF-Debuginfo und die Symboltabelle.

Ergebnis laut Verify-Report (siehe `BUILD.txt`): Symboltabelle entfernt,
`go version -m` → `unknown` (Modulpfad + Dependencies weg), **0** absolute
Pfad-Leaks.

### Grenzen — ehrlich

Das ist **kein DRM** und hält keinen Reverser mit Zeit, Disassembler und
Debugger dauerhaft auf; es verteuert nur die statische Analyse.

- Go-Binaries tragen Laufzeit-Metadaten (pclntab, Typinfo für Reflection/GC),
  die man nicht entfernen kann, ohne das Programm zu brechen — Tools wie
  **GoReSym/redress** zielen genau darauf.
- Die eingebettete Web-UI (`web/`, HTML/JS) wird von garble **nicht**
  obfuskiert; Tab-/Engine-Namen bleiben deshalb als Strings im Binary.
- String-Literale in package-level **`const`** bleiben im Klartext (garble
  faltet sie vor der Transformation).

Der Quellcode ist nicht öffentlich veröffentlicht — verteilt wird bewusst nur
dieser gehärtete Binary-Build (genau der Zweck von goprotect).
