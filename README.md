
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
| Optimization Engine | Python, Google OR-Tools |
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

Projekt zakłada zastosowanie modularnego monolitu
z wydzielonym komponentem obliczeniowym.

```mermaid
flowchart TD
    U[Student] --> F[React Frontend]
    B[Business Partner] --> F

    F --> API[ASP.NET Core API]

    API --> C[OptiCost]
    API --> M[OptiMatch]
    API --> S[OptiSchedule]
    API --> P[OptiMap and OptiBasket]

    C --> O[Optimization Engine]
    M --> O
    S --> O
    P --> O

    O --> PY[Python and OR-Tools]

    API --> DB[(PostgreSQL and PostGIS)]
    API --> EXT[External Data Sources]
```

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

To be determined.

---

**OptiŻak — Economics meets Software Engineering.**
