# Awesome Air Traffic Control [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Directing aircraft through controlled airspace and on the ground.

Software a controller, a trainee, or someone studying the job would use or learn from: simulators, network radar clients, data and navigation tooling, and training material.

Out of scope: flight simulators and pilot-side add-ons, flight trackers, and airline or airport management games where the traffic runs itself. Games built around working a radar picture are in scope and kept in their own section.

Entries are alphabetical within each section. The ordering is not a ranking, and there are no ratings, prices, or maintenance-status labels here on purpose.

Maintained by the author of SECTOR.mx, which is listed under the same rules as everything else.

## Contents

- [Simulators](#simulators)
  - [Open source](#open-source)
  - [Proprietary](#proprietary)
- [Arcade and strategy games](#arcade-and-strategy-games)
- [Network controller clients](#network-controller-clients)
- [Scenario builders](#scenario-builders)
- [Research](#research)
- [Tools and data](#tools-and-data)
  - [Speech recognition](#speech-recognition)
- [Training and reference](#training-and-reference)
- [Related lists](#related-lists)

## Simulators

### Open source

- [ATC Scenario Generator](https://github.com/soitirakis/atc-scenario-generator) - Browser-based en-route radar training simulator that builds scenarios and injects for a chosen country, sector and traffic level on real AIP data, starting with Romania's Bucharest ACC.
- [ATC-pie](https://sourceforge.net/projects/atc-pie/) - Simulation with solo, multiplayer and teacher-student sessions, connecting to FGMS and FSD networks and integrating with FlightGear.
- [Auto Traffic Control](https://auto-traffic-control.com/) - Game played by writing a program that safely manages the airspace above two airports.
- [Co-ATC](https://github.com/yegors/co-atc) - Simulator that uses local SDRs for ADS-B telemetry and VHF comms, with optional AI capabilities.
- [omniatc](https://github.com/SOF3/omniatc) - Radar ATC simulator written in Rust, playable in the browser or on Windows, macOS and Linux.
- [OpenATC](https://github.com/Srinath-exe/OpenSkyATC) - Ground, tower and approach control by voice at San Francisco, New York JFK, Paris, Dubai, Singapore and Tokyo, in the browser or on Android, with the speech models running on the device.
- [openScope](https://www.openscope.co/) - Browser-based radar simulator with community-contributed airports.
- [SaunaSim](https://saunasim.com) - Simulated ATC sessions for training controllers, on the VATSIM sweatbox server or private FSD servers.
- [TRACS](https://github.com/denimchickensoft/TRACS/) - Desktop control suite for DCS World multiplayer servers, with approach, carrier, air intercept and air battle manager scopes.
- [Vice](https://pharr.org/vice/) - Simulation of the STARS system for TRACON and the ERAM system for enroute, with single-player and multi-controller modes.
- [YAAT](https://github.com/leftos/yaat) - Instructor desktop client for VATSIM controller training, with simulated traffic worked in CRC, for Windows, macOS and Linux.

### Proprietary

- [ACS Simulator](https://acs-simulator.github.io/acs-simulator/) - Area control in the sectors of Roma ACC and Milano ACC, in Italian, played in the browser or downloaded for macOS, Windows and Linux.
- [Air Traffic Greenlight](https://store.steampowered.com/app/1861880/Air_Traffic_Greenlight/) - Control aircraft where radar coverage is limited, across 12 cities and 25 airports built on real elevation data.
- [Airflow](https://store.steampowered.com/app/1693800/Airflow/) - Approach control at Seattle ARTCC in early access, with Salt Lake City as a separate region.
- [Airport Madness 3D](https://store.steampowered.com/app/445770/Airport_Madness_3D/) - Tower control from a 3D tower cab, with airport layouts and terrain built from real-world data.
- [Airside ATC](https://airsideatc.com/) - Tower and ground control at any airport in Microsoft Flight Simulator 2024, by voice or by click.
- [Airwave](https://arwv.cc/) - Open-world sim covering approach, departure, tower and ground at any airport, with voice control and multiplayer, in alpha.
- [Approach Control (Remastered)](https://bigfatsimulations.com/game/approachcontrolremastered) - Approach control across 10 radar sectors with ICAO separation and wake turbulence spacing, designed by real-world controllers, with voice recognition on PC and Mac.
- [ATC Radar Simulator](https://atcradarsimulator.com/) - Browser-based approach control at 30 real airports, with spoken pilot read-backs, step-by-step training missions and a version made for phones.
- [ATC Simulator 2](https://www.atcsimulator.com/) - Standalone TRACON simulator for Windows, used at universities in the United States.
- [ATC Tower Simulator](https://atcradarsimulator.com/tower-simulator) - Browser-based tower and ground control in 3D at 17 real airports, with flight strips, a ground radar and spoken radio calls.
- [ATC-SIM](https://atc-sim.com/) - Browser-based approach control at major international airports, with adjustable difficulty and wind.
- [ATC7700](https://atc7700.com/) - Browser-based approach and ground control at 23 airports, with real incidents rebuilt as missions.
- [Endless ATC](https://store.steampowered.com/app/666610/Endless_ATC/) - Approach control at nine real-world airports, with wind, wake turbulence, go-arounds and pilot speech.
- [Expedite Climb](https://expediteclimb-us.firebaseapp.com/) - Browser-based en-route and approach control at Denver and Miami, with voice control.
- [Flight Level](https://store.steampowered.com/app/2105450/Flight_Level/) - Area and approach control with built-in airspace and scenario editors, made by radar controllers.
- [Global ATC Simulator](https://store.steampowered.com/app/270830/Global_ATC_Simulator/) - Tower, approach and departure control at close to 14,000 airports, using the NavDataPro database.
- [Heathrow Air Traffic Control](https://bbcmicro.co.uk/game.php?id=1373) - Bring aircraft in to land at Heathrow, in a 1984 BBC Micro game playable in the browser.
- [I am an Air Traffic Controller 4](https://store.steampowered.com/app/1348390/) - Tower control at Tokyo Haneda, with scenario-based play across the airport's four runways.
- [London Control](https://londoncontrol.com/) - Area, terminal and approach positions across London, Scottish and Terminal Control airspace, with voice recognition and AIRAC-sourced flight plans.
- [LotAtc](https://www.lotatc.com/) - ATC and GCI simulator for DCS World, with client and server software that can also run standalone.
- [MultiScope](https://store.steampowered.com/app/4832540/MultiScope_Air_Traffic_Control/) - Approach control at Amsterdam Schiphol, with push-to-talk voice recognition on Windows.
- [ProjectATC](https://www.projectatc.com/) - Browser-based simulator with five connected positions from clearance through approach, at ten US airports.
- [Radar Identified](https://radar-identified.com/) - Enroute control across five German and four US Northeast sectors, for Windows and macOS.
- [radarcontrol.io](https://radarcontrol.io/) - Browser-based simulation of real center, TRACON and tower airspaces, controlled by typing ATC commands or by writing JavaScript.
- [RNP Zero](https://sim.rnpzero.com/) - Browser-based TRACON control at Amsterdam, San Francisco, Tokyo Haneda and Hong Kong, with traffic flown to the published procedures and a friend able to work the tower from anywhere.
- [SECTOR.mx](https://sector.mx) - Approach and enroute control in Mexican and US airspace, with Spanish and English voice control.
- [Skybound ATC](https://etellal.itch.io/skybound-atc) - Browser-based approach control with ILS procedures and emergencies, at airports including St. Barth, Hamburg and Heathrow.
- [Terminal Approach Control Replay](https://hmisimulations.com/terminal-approach-control-replay) - Terminal radar control driven by recorded real-world flights and weather at Las Vegas, Portland, Mumbai and Madrid, on STARS-style and ICAO-style scopes, for Windows.
- [Tower! Simulator 3](https://store.steampowered.com/app/2176130/Tower_Simulator_3/) - Tower control from a 3D tower cab across eleven airports, with voice recognition and multiplayer splitting ground, tower and departure.
- [TWRCTRL](https://twrctrl.com/) - Browser-based tower and ground control, from pushback and taxi through takeoff, landing and vacating, with clearances typed into a radio field.
- [Unmatched Air Traffic Control](https://play.google.com/store/apps/details?id=com.vector3d.uatc) - Guide aircraft to landing, parking and takeoff at a busy airport, on Android and Windows.
- [Vectavor](https://vectavor.vercel.app/) - Browser-based Heathrow simulator where arrivals and departures fly their published STARs and SIDs and the controller keeps them separated, with typed commands and holding at BIG, OCK, LAM and BNN.
- [vectorheavy](https://vectorheavy.com/play) - Free browser-based ATC simulator.
- [VoiceATC Simulator](https://store.steampowered.com/app/3529560/VoiceATC_Simulator/) - Arrival and departure traffic by voice or by clicking aircraft labels, with local speech recognition and Navigraph AIRAC support.
- [Xavius Air Traffic Control Center](http://www.xavius.com/atcc.html) - Approach and enroute radar sectors in the New York, Chicago and Los Angeles facilities.
- [Zulu Shift](https://zulushift.com/) - Browser-based Heathrow delivery, ground, tower and director positions plus UK terminal and area control, by voice or mouse, with AI controllers working the other seats.

## Arcade and strategy games

Games built around a radar picture rather than around the job itself.

- [Air Defender](https://store.steampowered.com/app/3985030/Air_Defender/) - Manage a nation's air defenses, analyzing radar contacts and scrambling interceptors.
- [Airpordle](https://airpordle.com/) - Land planes by drawing lines to the runway, in a black-and-white browser game.
- [Airport Simulator](https://airport.apunen.com/) - Land planes by drawing a path in 3D.
- [Mini Airways](https://store.steampowered.com/app/2289650/Mini_Airways__ATC_simulator/) - Manage takeoffs and landings and prevent crashes.
- [OptiFlight](https://www.krishsuchdev.com/OptiFlight) - Route planes between airports on a growing map, in the style of Mini Metro.

## Network controller clients

Software for controlling on live virtual networks rather than against simulated traffic alone.

- [CRC](https://vnas.vatsim.net/crc) - Controlling client simulating US National Airspace System displays including STARS, ERAM, ASDE-X and the tower cab, part of the vNAS suite.
- [EuroScope](https://www.euroscope.hu/wp/) - VATSIM radar scope, extensible through plugins.
- [vatSys](https://virtualairtrafficsystem.com/) - Controller client for VATSIM, modeled on the Eurocat/TopSky ATC system.
- [VRC](https://vrc.rosscarlson.dev/) - Radar client for VATSIM, designed for multi-monitor setups.

## Scenario builders

Tools that write training scenarios for another simulator or radar client to run.

- [CRC Sweatbox Builder](https://github.com/GrandpaRex/crc-sweatbox-builder) - Web app for building vNAS ATCTrainer training scenarios from traffic rules, flown in CRC on the sweatbox servers.
- [sb_scenario_generator](https://github.com/frazerxyz/sb_scenario_generator) - EuroScope sweatbox scenario generator for VATSIM, written in Rust, for Windows.
- [Sweatbox Builder](https://github.com/FlyingfrogFR/Sweatbox-Builder) - Desktop app for building EuroScope sweatbox training scenarios, with rule-based traffic generation, SimBrief and VATSIM import, and .scn export.
- [Sweatbox Scenario Generator (SSG)](https://www.creativeshrimp.dev/products/ssg.html) - Desktop app that creates vNAS sweatbox scenarios using live FAA SWIM data for flight plans, callsigns and routing.
- [sweatbox-scenario-generator](https://github.com/lilymeoww/sweatbox-scenario-generator) - Generates EuroScope files for aerodrome control training sessions on the sweatbox.

## Research

Simulators and environments built for studying the air traffic system rather than for practising the job. Open software only, not a bibliography: much of the work in this field (NASA's FACET and Sherlock, EUROCONTROL's NEST and BADA) is internal or license-gated and has no public release to link.

- [AirTrafficSim](https://github.com/HKUST-OCTAD-LAB/AirTrafficSim) - Web-based air traffic simulation and visualization platform for ATM research, with an integrated weather database.
- [BluebirdATC](https://github.com/project-bluebird/BluebirdATC) - Digital twin of UK airspace for ATC simulation and a training environment for AI agents, from the NATS, Exeter and Alan Turing Institute partnership.
- [BlueSky](https://github.com/TUDelft-CNS-ATM/bluesky) - Open source air traffic simulator from TU Delft, for fast-time simulation of conventional and UTM traffic.
- [BlueSky-Gym](https://github.com/TUDelft-CNS-ATM/bluesky-gym) - Gymnasium-style environments for reinforcement learning research in air traffic management, built on BlueSky.
- [Mercury](https://github.com/UoW-ATM/Mercury) - Agent-based simulator of European air transport mobility, tracking passengers through connections alongside aircraft trajectories.

## Tools and data

- [OpenAP](https://github.com/junzis/openap) - Open aircraft performance model and Python toolkit, covering drag, thrust, fuel burn and flight phases.
- [pyModeS](https://github.com/junzis/pyModeS) - Python decoder for Mode S and ADS-B signals.
- [pyopensky](https://github.com/open-aviation/pyopensky) - Python interface to the OpenSky Network database.
- [runways-in-use](https://github.com/L13w/runways-in-use) - Parses D-ATIS to determine active runway configurations at US airports, available via API.
- [SimAware TRACON](https://github.com/vatsimnetwork/simaware-tracon-project) - Updated TRACON boundaries for SimAware.
- [traffic](https://github.com/xoolive/traffic) - Toolbox for processing and analysing air traffic data from ADS-B sources and EUROCONTROL DDR files.

### Speech recognition

- [ATCO2 corpus](https://www.atco2.org/data) - Air traffic control speech collected from public radio channels for speech recognition and language understanding research: a 4-hour manually transcribed test set with tagged callsigns, commands and values (1 hour free), and 5,281 hours of pseudo-transcribed speech.
- [ATCOSIM](https://www.spsc.tugraz.at/databases-and-tools/atcosim-air-traffic-control-simulation-speech-corpus.html) - Ten hours of controller speech recorded during real-time ATC simulations, with orthographic transcriptions, from Graz University of Technology and the Eurocontrol Experimental Centre.
- [OpenATC ATC-ASR 110M](https://huggingface.co/srinath-exe/openatc-asr-110m) - NVIDIA Parakeet TDT-CTC 110M fine-tuned on air traffic control speech (callsigns, phonetic letters, grouped numbers, phraseology), exported to run offline in the browser and on phones.
- [UWB-ATCC](https://lindat.mff.cuni.cz/repository/xmlui/handle/11858/00-097C-0000-0001-CCA1-0) - Twenty hours of recorded communication between air traffic controllers and pilots, manually transcribed and labelled with the speaker's role, from the University of West Bohemia.
- [Whisper Large v3 fine-tuned for ATC](https://huggingface.co/jacktol/whisper-large-v3-finetuned-for-ATC) - OpenAI's Whisper Large v3 fine-tuned on air traffic control communications, for short transmissions between pilots and controllers.

## Training and reference

- [NASA Sector 33 Classroom](https://atcsim.nasa.gov/simulator/sim2/sector33.html) - Exercises for participants to resolve distance-rate-time conflicts with realistic ATC scenarios.
- [Visual Vectoring](https://visualvectoring.com/) - On-demand simulation training for air traffic control, aimed at ANSPs, training organizations and universities.

## Related lists

- [atmdata](https://open-aviation.github.io/atmdata/) - Curated index of air traffic management data sources and tools.
- [awesome-aviation](https://github.com/arrangedbits/awesome-aviation) - General aviation resources, from learning to fly to simulation and careers.
- [awesome-flying](https://github.com/bauidch/awesome-flying) - Flying and aviation tools.
- [awesome-vatsim](https://github.com/Epse/awesome-vatsim) - Open source projects for the VATSIM network.
- [open-source-aviation](https://github.com/lucianosrp/open-source-aviation) - Open source aviation projects and data.

## Contributing

Additions are welcome, including your own project. See [CONTRIBUTING.md](CONTRIBUTING.md).
