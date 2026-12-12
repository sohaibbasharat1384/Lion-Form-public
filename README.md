# Lion Form — International Road Transport Management Platform

[فارسی](README.fa.md)

> **This is a public showcase.** The source code is private and is not included in this repository.

A Persian desktop platform for international road-haulage companies and their trade associations: CMRs, fleet and drivers, vehicle debts and company accounting, nationwide vehicle inquiry, violations and suspensions, Bale messaging and financial reports, on a secure multi-tenant API.

**Portfolio page:** https://sohaibbasharat.pro/en/projects/lion-form/

## Overview

Lion Form is an integrated platform for international road-haulage companies and their provincial trade associations, built for Lion Company. CMR consignment notes, fleet and driver management, vehicle inquiry, violations and suspensions, invoicing and financial reports all live in one Persian (RTL) desktop application backed by a secure multi-tenant API.

International hauliers issue a CMR consignment note for every trip and have to track their fleet, drivers, documents and debts; each province's trade association supervises its member companies, records violations, suspends vehicles or drivers and pulls reports. Before this project most of that work was done on paper, in scattered Excel files or in separate programs.

The system has three tiers and three kinds of user. The company portal issues and prints CMRs with a drag-and-drop form designer and autocomplete from earlier CMRs, and manages vehicles, trailers and drivers, owner and driver invoices and fleet reports. The association portal supervises member companies, runs nationwide vehicle inquiries (debt, violations, suspension), records violations and suspensions, approves out-of-province plates, reviews documents and produces basic and financial reports. The admin portal manages users and permissions, licences, server and error monitoring, user support and update scheduling.

Recent releases added company accounting (income and costs, office and fixed monthly costs, a profit-and-loss report with charts and profit per truck); vehicle debts with claims, payments and a summary of all claims, also visible in the nationwide inquiry; private messages between companies with search, and CMRs and statements sent through Bale, falling back to SMS when a number has no Bale account; a three-step CMR form that imports the trip from the road-transport system and prints the whole form on one A4 page with the company's stamp and logo; separate company users with a post and per-section permissions, and password recovery by SMS; service-driver fees with provincial tariffs and online payment with a split settlement; a notice to the covering company and its association when another company codes their truck; complaints and in-app notifications. The admin portal gained an overview report for presentations, server monitoring with SMS alerts, user support, update scheduling, software sale contracts and the management of Lion Company's other products. The look was redesigned too: the Kalameh typeface, a light theme, Iranian plates drawn as they appear on the truck and a “what's new” screen after every update.

Tenant data is isolated by scoping every query to the caller's company or association, and an HTTP test with 56 checks proves that no ID leaks to another tenant. Performance was measured on a dataset 40× the real data (about 400k waybills and 63k vehicles), adding scoped indexes, response compression and per-user rate limiting. A separate licence server signs activation tokens with RSA, and the client stores them with Windows DPAPI. Automatic migrations were rehearsed on a 443 MB database.

The client ships through ClickOnce with auto-update; the services run on Linux behind Nginx and systemd, and the deployment script does checksums, backups, health checks and automatic rollback. Quality is guarded by a server smoke test (47 scenarios), tenant-isolation HTTP tests and more than 500 automated UI checks.

## Features

- CMR issuing with a drag-and-drop form designer and autocomplete from the company's history
- Nationwide vehicle inquiry by chassis, engine, smart-card or plate number, scoped to the caller
- Violation, suspension and reinstatement history for every person, vehicle and company
- Unified document-expiry engine (insurance, smart card, tank test…) with SMS reminders
- Per-company SMS wallet with packages bought through a swappable payment-gateway layer
- Owner and driver invoices sent as secure SMS links
- Document upload, chassis-number matching and human review by the association
- Offline mode with a sync queue and a local SQLite cache
- Jalali calendar, fully RTL dark UI and Excel export
- Close to 200 standard, searchable error codes with help articles
- Company accounting: income and costs, fixed monthly costs, profit and loss with charts and profit per truck
- Vehicle debts with claims, payments and a summary of all the company's claims
- Private messages between companies; CMRs and statements sent through Bale, with SMS as the fallback
- Three-step CMR form, trip import from the road-transport system and A4 printing with the company stamp and logo
- Company users with a post and separate permissions, and password recovery by SMS
- Service-driver fees with provincial tariffs and online payment
- A notice to the covering company and its association when another company codes their truck
- Complaints, in-app notifications and a what's-new screen for every release
- Admin portal: overview report for presentations, server monitoring with SMS alerts, support, update scheduling and sale contracts
- The Kalameh typeface, a light theme and Iranian plates drawn as on the truck

## Tech stack

WPF, VB.NET, .NET Framework 4.8, Material Design in XAML, ASP.NET Core (.NET 10), Minimal API, Razor Pages, JWT, SQLite, Bale API, Zibal, Nginx, systemd, ClickOnce, RTL UI

## My role

Full-stack developer: architecture, desktop client, API, licence server, deployment and testing

_A private commercial product of Lion Company, with releases published to a staging server. All data in the screenshots is sample data._

## Screenshots

![Lion Form company portal: quick-access tiles, fleet and driver status cards, the alerts list and frequently used portals](screenshots/01.webp)
*Lion Form company portal: quick-access tiles, fleet and driver status cards, the alerts list and frequently used portals*

![Admin overview report in presentation mode: companies, associations, vehicles and CMRs with monthly charts](screenshots/02.webp)
*Admin overview report in presentation mode: companies, associations, vehicles and CMRs with monthly charts*

![The three-step CMR form: vehicle, driver and goods](screenshots/03.webp)
*The three-step CMR form: vehicle, driver and goods*

![CMR print preview on a single A4 page with the company stamp and logo](screenshots/04.webp)
*CMR print preview on a single A4 page with the company stamp and logo*

![Vehicle debts: claims, payments and a summary of all the company's claims](screenshots/05.webp)
*Vehicle debts: claims, payments and a summary of all the company's claims*

![Nationwide vehicle inquiry: debts, violations and suspensions across every company and province](screenshots/06.webp)
*Nationwide vehicle inquiry: debts, violations and suspensions across every company and province*

![Annual report of company-owned trucks: income, costs and profit per truck](screenshots/07.webp)
*Annual report of company-owned trucks: income, costs and profit per truck*

![Owner and driver statement, sent as a secure link through Bale or SMS](screenshots/08.webp)
*Owner and driver statement, sent as a secure link through Bale or SMS*

![Messages and attachments: private correspondence between companies and the association, with search](screenshots/09.webp)
*Messages and attachments: private correspondence between companies and the association, with search*

![Permanent and service drivers with documents, visas, passports and smart cards](screenshots/10.webp)
*Permanent and service drivers with documents, visas, passports and smart cards*

![Trailers and the truck each one is attached to, with Iranian and transit plates](screenshots/11.webp)
*Trailers and the truck each one is attached to, with Iranian and transit plates*

![Violations and fines with the place and payment status](screenshots/12.webp)
*Violations and fines with the place and payment status*

![Covered-vehicle report with filters and Excel / PDF export](screenshots/13.webp)
*Covered-vehicle report with filters and Excel / PDF export*

![The company's driver report](screenshots/14.webp)
*The company's driver report*

![Company users with a post and separate permissions for each section](screenshots/15.webp)
*Company users with a post and separate permissions for each section*

![Filing and following up complaints](screenshots/16.webp)
*Filing and following up complaints*

![Trade association dashboard: the province's statistics, charts and quick access](screenshots/17.webp)
*Trade association dashboard: the province's statistics, charts and quick access*

![The association's member companies with status, search and Excel export](screenshots/18.webp)
*The association's member companies with status, search and Excel export*

![Sign-in screen with the workspace choice: company, association or admin](screenshots/19.webp)
*Sign-in screen with the workspace choice: company, association or admin*

---

Built by **Sohaib Basharat** · [sohaibbasharat.pro](https://sohaibbasharat.pro/en/)
