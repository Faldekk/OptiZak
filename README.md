
# OptiŻak

### Smart Student Economy & Urban Optimization Platform

![Status](https://img.shields.io/badge/Status-Planning-orange)
![C#](https://img.shields.io/badge/C%23-.NET-512BD4)
![Python](https://img.shields.io/badge/Python-Optimization-3776AB)
![React](https://img.shields.io/badge/React-Frontend-61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1)
![Docker](https://img.shields.io/badge/Docker-Infrastructure-2496ED)

> Optimize your time. Optimize your budget.

## Overview

OptiŻak to projekt platformy wspierającej studentów
w optymalizacji codziennych wydatków, zarządzaniu
czasem oraz dostępie do lokalnych produktów i usług.

System łączy modelowanie ekonomiczne, optymalizację
matematyczną, analizę danych przestrzennych oraz
inżynierię oprogramowania.

Celem projektu jest opracowanie zintegrowanego
systemu wspomagania decyzji konsumenckich,
uwzględniającego nie tylko ceny, ale również
koszty transportu, wartość czasu, dostępność
usług i indywidualne preferencje użytkowników.

Projekt opracowany z myślą o programie
„Uczelnie Przyszłości”.

## Project Status

Early-stage development / MVP planning

Architektura, technologie oraz funkcjonalności
opisane w tym repozytorium stanowią plan rozwoju
projektu i mogą ulec zmianie.

## Problem Statement

Studenci funkcjonują w warunkach ograniczonych
zasobów finansowych i czasowych.

Istniejące rozwiązania, takie jak porównywarki cen,
aplikacje nawigacyjne i kalendarze, zazwyczaj
koncentrują się na pojedynczych aspektach
podejmowania decyzji.

OptiŻak ma połączyć te funkcjonalności w ramach
jednego silnika optymalizacyjnego.

Najważniejsze problemy:

- ograniczony budżet studentów,
- niewystarczająca przejrzystość lokalnych cen,
- nieefektywne planowanie codziennych obowiązków,
- pomijanie kosztu alternatywnego czasu,
- trudności w wyszukiwaniu dostępnych usług,
- niewykorzystane terminy u lokalnych usługodawców.

## Core Modules

| Module | Description |
|--------|-------------|
| OptiMap | Przestrzenna wizualizacja cen |
| OptiCost | Modelowanie kosztów ekonomicznych |
| OptiBasket | Optymalizacja koszyków zakupowych |
| OptiRoute | Optymalizacja tras |
| OptiMatch | Dopasowywanie dostępnych terminów |
| OptiSchedule | Optymalizacja harmonogramu |
| OptiScan | Pozyskiwanie danych z paragonów |
| OptiAnalytics | Analiza danych ekonomicznych |

Wszystkie moduły mają status planowanych funkcjonalności.

## Economic Model

OptiŻak wykorzystuje koncepcję uogólnionego kosztu
ekonomicznego, uwzględniającego zarówno bezpośrednie
wydatki, jak i koszt alternatywny czasu.

$$
C_i(x) = P(x) + K(x) + v_i T(x) + B_i(x)
$$

Where:

- P(x) — cena produktów i usług,
- K(x) — koszt transportu,
- T(x) — czas realizacji czynności,
- v_i — indywidualna wartość jednostki czasu,
- B_i(x) — wycena dodatkowych niedogodności.

### Objective Function

$$
\min_{x \in X_i} C_i(x)
$$

Optymalizacja odbywa się przy zachowaniu ograniczeń:

- Budget constraints
- Time constraints
- Location constraints
- Service availability
- User preferences

## Example Use Case

Student chce:

1. Zrobić zakupy spożywcze.
2. Zjeść obiad.
3. Skorzystać z usług fryzjera.
4. Zdążyć na zajęcia na uczelni.

OptiŻak analizuje dostępne lokalizacje, ceny,
godziny otwarcia, terminy i koszty przemieszczania.

Następnie generuje plan dnia minimalizujący
łączny koszt ekonomiczny użytkownika.

## Technology Stack

| Layer | Technology |
|-------|------------|
| Frontend | React, TypeScript |
| UI | Tailwind CSS |
| Backend | C#, ASP.NET Core |
| Optimization Engine | Python, FastAPI, Google OR-Tools |
| Scientific Computing | NumPy, SciPy, Pandas |
| Database | PostgreSQL |
| Spatial Database | PostGIS |
| ORM | Entity Framework Core |
| Mapping | MapLibre GL JS |
| Routing | Valhalla / OSRM |
| OCR | PaddleOCR |
| Machine Learning | Scikit-learn |
| Unit Testing | xUnit, Pytest |
| E2E Testing | Playwright |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Observability | OpenTelemetry |

Machine learning oraz OCR stanowią planowane
rozszerzenia, a nie wymagania podstawowego MVP.

## System Architecture

Projekt zakłada modularny monolit ASP.NET Core oraz wydzielony,
bezstanowy komponent obliczeniowy w Pythonie. Backend pozostaje
właścicielem logiki biznesowej, autoryzacji i trwałego stanu aplikacji.
Diagram przedstawia planowaną architekturę logiczną i komunikację,
a nie zależności kodu źródłowego.

```mermaid
flowchart TD
    U[Student] --> F[React / TypeScript]
    B[Business Partner] --> F

    subgraph BE["ASP.NET Core — Modular Monolith"]
        API["REST API / Authentication / Authorization"]
        O["Application Layer / Optimization Orchestrator"]
        subgraph MOD["Business Modules"]
            C[OptiCost]
            M[OptiMatch]
            S[OptiSchedule]
            P[OptiMap]
            K[OptiBasket]
            R[OptiRoute]
        end
        I["Infrastructure / Integration Adapters"]
        E["Data Ingestion / Validation / Normalization"]
        API --> O
        O --> C & M & S & P & K & R
        MOD --> I
        E --> I
    end

    F -->|HTTPS| API
    O -->|"Optimization request / result (REST + JSON)"| PY["Python / FastAPI / OR-Tools"]
    I -->|"EF Core / SQL / spatial queries"| DB[("PostgreSQL + PostGIS")]
    I -->|"Travel time / distance matrix"| RP["Routing Provider / OSRM or Valhalla"]
    EXT["External data / menus / prices / transit"] --> E
```

### Component Responsibilities

| Component | Responsibility |
|-----------|----------------|
| API | Walidacja żądań, uwierzytelnianie i autoryzacja, obsługa przypadków użycia |
| OptiCost | Wycena kosztów pieniężnych, czasu i niedogodności |
| OptiMatch | Dostępność usług, dopuszczalne dopasowania i rezerwacje |
| OptiSchedule | Ograniczenia czasowe, preferencje i harmonogram |
| OptiMap | Wyszukiwanie i prezentacja danych przestrzennych |
| OptiBasket | Produkty, ceny i dopuszczalne warianty koszyka |
| OptiRoute | Macierze czasów, odległości i kosztów podróży |
| Optimization Orchestrator | Zebranie danych, zbudowanie wspólnego problemu optymalizacyjnego i walidacja wyniku |
| Optimization Engine | Rozwiązywanie problemu matematycznego bez dostępu do bazy aplikacji |
| Integration Adapters | Komunikacja z dostawcami routingu i źródłami danych |
| Data Ingestion | Walidacja, normalizacja, deduplikacja oraz oznaczanie źródła i aktualności danych |

OptiScan i OptiAnalytics pozostają planowanymi rozszerzeniami.
OptiScan będzie zasilać proces pozyskiwania danych, a OptiAnalytics
korzystać z kontrolowanych odczytów danych analitycznych.

### Optimization Workflow

1. Użytkownik przesyła potrzeby, budżet, preferencje i ograniczenia czasowe.
2. Orchestrator pobiera przez jawne interfejsy modułów ceny, dostępność,
   koszty, lokalizacje i macierz podróży.
3. Backend tworzy wersjonowany kontrakt problemu optymalizacyjnego
   i przesyła go do silnika Python przez wewnętrzne REST API.
4. Silnik zwraca rozwiązanie, wartość funkcji celu, status solvera
   (np. optimal, feasible, infeasible lub unknown) oraz diagnostykę.
5. Backend weryfikuje ograniczenia i aktualność danych, a następnie
   przedstawia plan użytkownikowi. Rezerwacje wymagają osobnego
   potwierdzenia i transakcyjnej ponownej kontroli dostępności.

### Architectural Boundaries

- Moduły komunikują się przez jawne kontrakty; bez cyklicznych zależności.
- Orchestrator koordynuje moduły, ale nie przejmuje ich reguł biznesowych.
- Silnik Python nie odczytuje ani nie zapisuje bezpośrednio danych w PostgreSQL.
- Zewnętrzne źródła nie zapisują bezpośrednio do bazy: dane przechodzą
  przez adaptery, walidację i normalizację.
- Backend utrzymuje transakcje i ograniczenia unikalności rezerwacji.
- Komunikacja z solverem ma ograniczony czas wykonania; wynik wykonalny
  nie jest automatycznie uznawany za optimum.
- Kwoty pieniężne i wartości funkcji celu są jawnie rozróżniane.
  Wartość czasu nie zastępuje rzeczywistego ograniczenia budżetowego.

Na etapie MVP komunikacja z solverem będzie synchroniczna (REST + JSON)
z limitem czasu i kontrolą rozmiaru problemu. Kolejka zadań oraz
oddzielne usługi są opcjonalnym rozszerzeniem po pomiarach obciążenia.
OR-Tools dla C# stanowi alternatywę, jeśli utrzymywanie dwóch środowisk
uruchomieniowych okaże się nieuzasadnione.

## Software Engineering Principles

Projekt będzie rozwijany zgodnie z następującymi
praktykami inżynierii oprogramowania:

- Clean Architecture
- Modular Monolith
- Domain-Driven Design
- SOLID Principles
- Separation of Concerns
- Dependency Injection
- RESTful API Design
- Automated Testing
- Continuous Integration
- Privacy by Design

Zastosowanie poszczególnych wzorców będzie
uzależnione od rzeczywistych potrzeb projektu.

## Optimization Algorithms

| Algorithm | Application |
|-----------|-------------|
| Dijkstra / A* | Route optimization |
| Generalized TSP | Multi-location optimization |
| Integer Linear Programming | Basket optimization |
| Minimum Cost Flow | Resource allocation |
| CP-SAT | Scheduling and matching |
| Multi-objective Optimization | Decision support |
| Sensitivity Analysis | Economic model evaluation |

## Planned Project Structure

```text
OptiZak/
├── src/
│   ├── OptiZak.Domain/
│   ├── OptiZak.Application/
│   ├── OptiZak.Infrastructure/
│   └── OptiZak.API/
│
├── frontend/
│   ├── components/
│   ├── features/
│   ├── hooks/
│   ├── services/
│   └── pages/
│
├── optimization/
│   ├── solvers/
│   ├── constraints/
│   ├── cost_models/
│   └── simulations/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── research/
├── docs/
├── .github/
│   └── workflows/
├── docker-compose.yml
├── .gitignore
└── README.md
```

## Data Sources

Planowane źródła danych:

- OpenStreetMap
- Public transportation data
- Business-provided price lists
- Crowdsourced price observations
- Receipts and digital menus
- User preferences

Pozyskiwanie danych będzie uzależnione od
dostępności źródeł, warunków licencyjnych
oraz zgody partnerów biznesowych.

## Security & Data Privacy

- Role-Based Access Control (RBAC)
- Input validation
- Secure secret management
- Rate limiting
- Database transactions
- Data minimization
- GDPR compliance by design
- Automated backups
- Audit logging

System nie będzie sprzedawać pierwszeństwa
w dostępie do świadczeń medycznych.

Ewentualne rozszerzenie o usługi medyczne
będzie wymagało odrębnej analizy prawnej
i współpracy z placówkami.

## Research & Evaluation

Projekt zakłada przeprowadzenie badań
dotyczących skuteczności systemu.

### Key Performance Indicators

| Metric | Description |
|--------|-------------|
| Cost Reduction | Redukcja wydatków |
| Time Saved | Oszczędność czasu |
| Travel Efficiency | Efektywność tras |
| Matching Rate | Skuteczność dopasowania |
| User Satisfaction | Satysfakcja użytkowników |
| Data Accuracy | Wiarygodność danych cenowych |
| Solver Execution Time | Czas obliczeń |

Algorytmy będą porównywane z metodami bazowymi,
takimi jak wybór najtańszego produktu, wybór
najbliższej lokalizacji i planowanie zachłanne.

## Development Roadmap

### Phase 1 — Research & Architecture

- [ ] Market research
- [ ] User requirements
- [ ] Economic model
- [ ] System architecture
- [ ] Database design

### Phase 2 — Core MVP

- [ ] REST API
- [ ] Database integration
- [ ] Interactive price map
- [ ] Economic cost calculator
- [ ] Basic user interface

### Phase 3 — Optimization

- [ ] Route optimization
- [ ] Basket optimization
- [ ] Scheduling engine
- [ ] Appointment matching

### Phase 4 — Data Intelligence

- [ ] Receipt OCR
- [ ] Product normalization
- [ ] Price history
- [ ] Spatial economic analysis

### Phase 5 — Validation & Deployment

- [ ] Automated testing
- [ ] Security review
- [ ] User testing
- [ ] Pilot study
- [ ] Production deployment

## Installation

Installation instructions will be provided
after the initial MVP implementation.

## Future Development

- Progressive Web Application
- Mobile application
- Personalized recommendations
- Local business analytics
- Spatial price indices
- Predictive price modeling
- University partnerships
- Expansion to additional cities

## Project Vision

OptiŻak is not intended to be another
price comparison application.

Its objective is to develop an integrated
decision-support system that combines economics
and software engineering to improve the allocation
of limited financial and time resources.

## Author

**Faldekk**

- GitHub: https://github.com/Faldekk
- Portfolio: https://faldekk.github.io/Portfolio

## License

MIT — see [LICENSE](LICENSE).

---

**OptiŻak — Economics meets Software Engineering.**
