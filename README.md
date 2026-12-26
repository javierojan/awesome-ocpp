# Awesome OCPP [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for the **Open Charge Point Protocol (OCPP)** and the wider
> EV-charging software stack: servers (CSMS), client libraries, simulators, roaming (OCPI),
> hardware firmware and the standards behind them.

OCPP is the open protocol between an EV charger and the platform that manages it. If a charger
speaks standard OCPP, it can be pointed at any compatible back-end by changing one URL — which is
the whole reason the ecosystem below exists.

Every entry was checked to be alive on the date of the last commit. Pull requests welcome:
one line per entry, alphabetical within a section, no marketing copy.

## Contents

- [Standards and specifications](#standards-and-specifications)
- [Open-source CSMS (servers)](#open-source-csms-servers)
- [Client and server libraries](#client-and-server-libraries)
- [Charge point simulators](#charge-point-simulators)
- [Charger-side firmware and stacks](#charger-side-firmware-and-stacks)
- [Roaming: OCPI and hubs](#roaming-ocpi-and-hubs)
- [Hosted CSMS with a public API](#hosted-csms-with-a-public-api)
- [Data and maps](#data-and-maps)
- [Testing and certification](#testing-and-certification)
- [Reading](#reading)

## Standards and specifications

- [Open Charge Alliance — OCPP](https://openchargealliance.org/protocols/open-charge-point-protocol/) - The protocol's home. OCPP 1.6 (JSON and SOAP), 2.0.1 and 2.1 specifications, free after registration.
- [OCPI specification](https://github.com/ocpi/ocpi) - Open Charge Point Interface: the roaming protocol between operators (CPO) and service providers (eMSP). Versions 2.1.1, 2.2.1 and 2.3.
- [EVRoaming Foundation](https://evroaming.org/) - Maintains OCPI and coordinates the roaming community.

## Open-source CSMS (servers)

- [CitrineOS](https://github.com/citrineos/citrineos-core) - OCPP 2.0.1 CSMS in TypeScript, backed by the Linux Foundation Energy.
- [EVerest ocpp-csms](https://github.com/EVerest/ocpp-csms) - A minimal CSMS that answers "friendly"; useful as a test back-end for the EVerest stack.
- [evtivity-csms](https://github.com/EVtivity/evtivity-csms) - OCPP 1.6 and 2.1 CSMS.
- [gregszalay/ocpp-csms](https://github.com/gregszalay/ocpp-csms) - Extendable OCPP 2.0.1 CSMS.
- [MaEVe](https://github.com/thoughtworks/maeve-csms) - Experimental CSMS by Thoughtworks with OCPP 2.0.1 and ISO 15118 Plug & Charge support.
- [OCPP.Core](https://github.com/dallmann-consulting/OCPP.Core) - OCPP server and management UI in .NET Core.
- [SteVe](https://github.com/steve-community/steve) - The veteran open-source OCPP 1.6 server in Java. Still the most-used reference implementation.

## Client and server libraries

- [ChargeTimeEU/Java-OCA-OCPP](https://github.com/ChargeTimeEU/Java-OCA-OCPP) - Java client and server library for OCPP 1.5, 1.6 and 2.0.1.
- [lorenzodonini/ocpp-go](https://github.com/lorenzodonini/ocpp-go) - Go implementation of OCPP 1.6 and 2.0.1.
- [mikuso/ocpp-rpc](https://github.com/mikuso/ocpp-rpc) - Node.js client and server for the RPC-over-WebSocket framing used by OCPP-J.
- [mobilityhouse/ocpp](https://github.com/mobilityhouse/ocpp) - Python implementation of OCPP 1.6 and 2.0.1. The de facto library for Python back-ends.
- [OpenChargingCloud/WWCP_OCPP](https://github.com/OpenChargingCloud/WWCP_OCPP) - C# OCPP 1.6 / 2.0.1 / 2.1 with the WWCP framework.
- [voltbras/go-ocpp](https://github.com/voltbras/go-ocpp) - OCPP 1.5 and 1.6 in Go.

## Charge point simulators

- [JavaIsJavaScript/OCPP-1.6-CP-Simulator](https://github.com/JavaIsJavaScript/OCPP-1.6-CP-Simulator) - Single-page browser simulator for OCPP 1.6J. Rough, but nothing to install.
- [JavaIsJavaScript/OCPP-2.0-CP-Simulator](https://github.com/JavaIsJavaScript/OCPP-2.0-CP-Simulator) - The same idea for OCPP 2.0.
- [javierojan/ocpp-virtual-charger](https://github.com/javierojan/ocpp-virtual-charger) - OCPP 1.6J wall charger for the browser or Node.js, no dependencies: full sessions, network outages with queued MeterValues, Reset/ChangeAvailability that act, and AuthorizationKey provisioning in Node. [Live demo](https://askacharge.com/askacharge/virtual-charger/). Disclosure: by the maintainers of this list.
- [kubarskii/OCPP-J-CP-Simulator](https://github.com/kubarskii/OCPP-J-CP-Simulator) - Simple OCPP 1.6 charge point simulator.
- [matth-x/MicroOcppSimulator](https://github.com/matth-x/MicroOcppSimulator) - Runs the MicroOcpp firmware library on a desktop, so the simulator behaves like real embedded hardware.
- [oglimmer/scriptable-ocpp-chargepoint-simulator](https://github.com/oglimmer/scriptable-ocpp-chargepoint-simulator) - Scriptable OCPP 1.6J simulator for automated test scenarios.
- [ozgurbayram/OCPPSimulator](https://github.com/ozgurbayram/OCPPSimulator) - Web-based simulator for testing chargers and CSMS integrations.
- [SAP/e-mobility-charging-stations-simulator](https://github.com/SAP/e-mobility-charging-stations-simulator) - OCPP-J simulator able to run many stations at once; good for load tests.
- [shiv3/ocpp-cp-simulator](https://github.com/shiv3/ocpp-cp-simulator) - Charge point simulator built for AI-agent testing and CSMS development.
- [solidstudiosh/ocpp-virtual-charge-point](https://github.com/solidstudiosh/ocpp-virtual-charge-point) - Terminal-based, configurable virtual charging station.
- [vasyas/charger-simulator](https://github.com/vasyas/charger-simulator) - OCPP charger simulator.

## Charger-side firmware and stacks

- [ChargePi-go](https://github.com/ChargePi/ChargePi-go) - Charge point framework for Linux boards (Raspberry Pi and similar) with OCPP.
- [EVerest](https://github.com/EVerest/EVerest) - Full open-source EV charging firmware stack (OCPP, ISO 15118, hardware abstraction), a Linux Foundation Energy project.
- [evcc](https://github.com/evcc-io/evcc) - Solar-aware home charging controller that talks to dozens of wallboxes, including over OCPP.
- [MicroOcpp](https://github.com/matth-x/MicroOcpp) - OCPP 1.6 / 2.0.1 client for microcontrollers (ESP32, Arduino).

## Roaming: OCPI and hubs

- [extrawest OCPI 2.2.1 CPO server](https://github.com/extrawest/Extrawest-OCPI-2.2.1-CPO-Server) and [eMSP server](https://github.com/extrawest/Extrawest-OCPI-2.2.1-EMSP-Server) - Java libraries implementing both sides of OCPI 2.2.1.
- [GIREVE](https://www.gireve.com/) - French roaming hub.
- [gocpi](https://github.com/shiv3/gocpi) - OCPI 2.2.1 / 2.3.0 library for Go.
- [Hubject](https://www.hubject.com/) - The largest roaming hub (OICP), also a Plug & Charge PKI operator.
- [IZIVIA/ocpi-toolkit](https://github.com/IZIVIA/ocpi-toolkit) - Kotlin library for OCPI operations.
- [ocpi.io](https://ocpi.io/) - OCPI test and documentation tooling.

## Hosted CSMS with a public API

Commercial platforms that publish a machine-readable API contract, so they can be scripted or
driven by an agent. Listed only if the OpenAPI document or equivalent is public.

- [askacharge.com](https://askacharge.com/askacharge/docs.html) - OCPP 1.6J / 2.0.1 and OCPI 2.2 CSMS for small and medium operators, flat €20/month. Public [OpenAPI](https://askacharge.com/askacharge/openapi.json), a [remote MCP server](https://github.com/javierojan/askacharge-mcp) for AI agents and a [Python SDK](https://github.com/javierojan/askacharge-python). Disclosure: this list is maintained by the people behind it.
- [EzDIS](https://www.ezdis.net/en/free-ocpp-server) - OCPP 1.6J / 2.0.1 and OCPI 2.2.1 / 2.3.0 CSMS (1st charger free, flat monthly tiers, 0% per-kWh commission). Public [remote MCP server](https://www.ezdis.net/en/connect-ai-mcp) with [MCP server card](https://www.ezdis.net/.well-known/mcp/server-card.json) and open-source [Home Assistant integration](https://github.com/EzDIS-App/Home-Assistant-EzDIS).

## Data and maps

- [Open Charge Map](https://openchargemap.org/) - The open, crowd-sourced global registry of charging locations, with an API. [Source on GitHub](https://github.com/OpenChargeMap).

## Testing and certification

- [EzDIS OCPP Live Test Server](https://www.ezdis.net/en/free-ocpp-server/ocpp-test-server) - Free no-signup online OCPP 1.6J / 2.0.1 tester over ws/wss for real chargers with live frame inspection (BootNotification, Heartbeat, StatusNotification, MeterValues), downloadable raw frames and shareable reports. Not an official certification.
- [OCA certification and the OCTT](https://openchargealliance.org/certification/) - The OCPP Compliance Testing Tool and the official certification programme. Note the difference: a product can be *tested* with the OCTT without being *certified* by the Alliance.

## Reading

- [Charge point management software: what it is, what it costs and how to choose](https://askacharge.com/askacharge/en/blog/charge-point-management-software.html) - Plain guide to CSMS pricing models and vendor questions.
- [Your charger manufacturer shut down: how to get back in control](https://askacharge.com/askacharge/en/blog/fabricante-cargadores-cerrado-ocpp.html) - What to do when the back-end behind your chargers goes dark, and how to re-point OCPP hardware.
- [The best EV charging management software in 2026](https://askacharge.com/askacharge/en/blog/mejores-software-gestion-cargadores.html) - Eleven CSMS platforms compared, with the prices that are actually public.

## License

[CC0 1.0](LICENSE) — public domain. Do what you want with it.
