TRINITY OMNI-CORE: Kompletná Wiki Dokumentácia
1. Úvod a Vízia Systému
TRINITY OMNI-CORE je moderný, autonómny a multi-agentový riadiaci systém umelej inteligencie. Je navrhnutý tak, aby fungoval ako centrálne riadiace jadro (orchestrátor) pre komplexnú vývojovú infraštruktúru, správu projektov, automatizáciu kódu a bezpečné vykonávanie I/O operácií.

Hlavnou myšlienkou projektu je preklenúť priepasť medzi pokročilými kognitívnymi schopnosťami moderných AI modelov (napríklad rodiny Google Gemini) a reálnym lokálnym prostredím vývojára. TRINITY nestojí len ako pasívny chatbot, ale ako aktívny systém, ktorý dokáže samostatne analyzovať zadania, delegovať ich na špecializovaných sub-agentov, kontrolovať ich bezpečnostné dopady a fyzicky zapisovať, testovať či spúšťať aplikácie na disku.

2. Architektúra a Multi-Agentová Hierarchia
Systém je postavený na hybridnej architektúre využívajúcej Google Agent Development Kit (ADK) pre logiku umelej inteligencie a Next.js s Flaskom pre aplikačnú vrstvu.

                    [ Používateľ / Basterix31 ]
                                 │
                                 ▼ (Next.js API /api/agent)
┌──────────────────────────────────────────────────────────────────┐
│                 TRINITY_Core (Root Orchestrator)                 │
│         - Globálny Vertex AI klient (gemini-3.5-flash)           │
│         - Ústava (Constitution) & ReAct slučka uvažovania        │
└────┬──────────────┬──────────────┬──────────────┬───────────┬──┘
     │              │              │              │           │
     ▼              ▼              ▼              ▼           ▼
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│App Builder│  │  DevOps  │  │ Research │  │ Security │  │    QA    │
│  Agent   │  │  Agent   │  │  Agent   │  │  Agent   │  │  Agent   │
└──────────┘  └──────────┘  └──────────┘  └──────────┘  └──────────┘
Hlavné komponenty architektúry:
TRINITY Core (Root Orchestrator): Centrálny mozog systému. Prijíma vstupy, spúšťa cyklus uvažovania (ReAct loop) a rozhoduje, ktorý sub-agent prevezme zodpovednosť.

AURA Interface: Vizualizačná a komunikačná vrstva (Next.js Dashboard + REST API), ktorá zabezpečuje okamžitú telemetriu a interakciu s používateľom.

Ústava (Constitution): Hard-coded bezpečnostná vrstva, ktorá funguje ako filter. Žiadna fyzická operácia (zápis súboru, spustenie procesu) nemôže prebehnúť bez toho, aby ju Ústava schválila.

3. Zoznam a Popis Šiestich Sub-Agentov
TRINITY deleguje prácu na špecializovaných agentov, čím drasticky znižuje chybovosť a zabraňuje halucináciám pri komplexných úlohách:

app_builder_agent (Application Builder): Špecialista na generovanie full-stack kódu. Vytvára multi-file projektové štruktúry, konfiguračné súbory a zabezpečuje fyzický zápis na disk.

devops_deploy_agent (DevOps & Cloud Specialist): Riadi Git workflowy, navrhuje CI/CD pipelines (GitHub Actions), spravuje Docker kontajnery a pripravuje skripty pre cloudový deployment.

research_agent (Research Specialist): Využíva nástroje GoogleSearchTool a UrlContextTool na vyhľadávanie aktuálnej dokumentácie, overovanie zmien v API a syntézu technických rešerší.

security_audit_agent (Security & Code Auditor): Analyzuje kód z hľadiska zraniteľností, kontroluje úniky tokenov, overuje prístupové práva a presadzuje pravidlá Ústavy.

qa_test_agent (QA & Test Engineer): Vytvára robustné testovacie suity (unit, integration, E2E), definuje okrajové prípady (edge cases) a navrhuje ladiace postupy.

database_architect (Database Architect): Navrhuje relačné (PostgreSQL, MySQL) aj NoSQL (MongoDB, Firestore) schémy, píše migračné skripty a optimalizuje výkon databázových dopytov.

4. Dátové Toky a Bezpečnostný Model (Sandboxing)
Tok príkazov v systéme prebieha v prísne kontrolovaných krokoch:

Vstup: Používateľ odošle príkaz cez konzolu AURA Dashboardu.

Normalizácia: Vstup prechádza cez API vrstvu a je doručený do TRINITY_Core.

Evaluácia Ústavou: Metóda validateActionAgainstConstitution skontroluje, či príkaz neobsahuje nebezpečné inštrukcie (napr. deštrukčné systémové príkazy).

Delegorvanie a Exekúcia: Core určí vhodného sub-agenta a spustí potrebný nástroj (napr. ApplicationBuilderSkill).

I/O Operácia: Súbory sú zapisované výhradne do izolovaných priečinkov (napr. generated_apps/), čím je chránené hostiteľské prostredie.

Spätná väzba: Výsledok operácie, spolu s podrobnými krokmi (telemetriou), sa vracia do živého terminálu na dashboarde.

5. Inštalácia a Spustenie (1-Click Setup)
Pre úspešné spustenie systému na vašom zariadení postupujte nasledovne:

Predpoklady:
Nainštalovaný Node.js (v18+)

Nainštalovaný Python (v3.11+)

Nastavené premenné prostredia pre Vertex AI / Gemini API (GEMINI_API_KEY)

Postup inštalácie:
Uistite sa, že máte v koreňovom priečinku pripravené súbory requirements.txt, package.json a inštalačný skript setup.sh.

Udeliť spustiteľné práva a spustiť skript:

Bash
chmod +x setup.sh
./setup.sh
Skript automaticky skontroluje prostredie, nainštaluje potrebné pythonovské balíčky (google-adk, flask, requests), stiahne Node.js moduly, vytvorí sandboxing priečinky a paralelne naštartuje Python ADK backend na porte 8000 spolu s Next.js AURA rozhraním na porte 3000.

6. Budúci Vývoj a Rozšíriteľnosť
TRINITY OMNI-CORE je navrhnutá s ohľadom na neustálu evolúciu (v súlade so Zákonom č. 7 – Rozšíriteľnosť):

Dynamický register skillov (dynamicEngine.ts): Umožňuje systému vytvárať a registrovať nové funkcie za behu bez nutnosti reštartu jadra.

Pamäťový systém (memory/engine.ts): Zabezpečuje perzistentné ukladanie kontextu, preferencií a histórie úloh.

TRINITY-LANG: Budúca syntaktická vrstva pre pokročilé skriptovanie komplexných autonómnych úloh priamo v systéme.