<a href="https://www.venurize.com"><img src="assets/banner.svg" width="100%" alt="Reed Stelfox. Founder of Venurize, building SEVRANTH, intelligence for the physical world."></a>

<a href="https://www.venurize.com"><img src="assets/btn-site.svg" height="40" alt="venurize.com"></a>&nbsp;
<a href="https://www.venurize.com/sevranth#film"><img src="assets/btn-film.svg" height="40" alt="Watch the SEVRANTH film"></a>&nbsp;
<a href="https://linkedin.com/in/ReedStelfox"><img src="assets/btn-linkedin.svg" height="40" alt="LinkedIn"></a>&nbsp;
<a href="mailto:hello@venurize.com"><img src="assets/btn-email.svg" height="40" alt="Email Venurize"></a>

## SEVRANTH

<a href="https://www.venurize.com/sevranth#film"><img src="assets/sevranth.webp" width="100%" alt="SEVRANTH, intelligence for the physical world. A flight over orchard rows from the SEVRANTH film, with the four parts and where each stands: Core, working development software. Field, live field trial. Mobile and Aerial, in development."></a>

SEVRANTH is the platform I am building at Venurize. It comes in four parts that see an operation from the ground, on the move and from above, and bring it together in one place.

| Part | What it does | Where it stands |
| :--- | :--- | :--- |
| **Core** | One record of what was seen and done | Working development software |
| **Field** | Conditions and imagery, where they happen | Live field trial |
| **Mobile** | Awareness that moves with the work | In development |
| **Aerial** | The wider view, joined to the ground | In development |

Today, Core runs as development software and a Field prototype is in a live trial on a working farm, recording real conditions. The code is private; the film and the platform are at [venurize.com/sevranth](https://www.venurize.com/sevranth).

## Cairnline

In a simulated flood, closing North Viaduct changes the fastest medical response from **MED-07 in 9 minutes** to **MED-11 in 14**. Cairnline records the route estimate and the closures in effect at dispatch, and replaying the action log shows what the operator knew at each point in the exercise.

<a href="https://www.venurize.com/demos/cairnline.html"><img src="assets/cairnline.webp" width="100%" alt="Cairnline's operations view for the Harbor Flood exercise: an operational map of Harbor Basin, the incident queue, and MED-07 recommended for the clinic medical transfer at 9 minutes."></a>

An emergency operations simulator for research and training, with a fictional region and synthetic personnel. [Run the exercise in your browser](https://www.venurize.com/demos/cairnline.html).

`Rust` `WebAssembly` `TypeScript` `Python` `SQLite`

## Open source

| Project | What it does | Built with |
| :--- | :--- | :--- |
| [**OpsAtlas**](https://github.com/ReedStel/OpsAtlas) | Fleet health and incident console. Small signed health reports from Windows, Linux and macOS become one picture: topology, resource pressure, alerts and a response trail. | TypeScript, Node.js |
| [**WireAtlas**](https://github.com/ReedStel/WireAtlas) | Reads classic PCAP files offline and turns raw frames into a packet table or deterministic JSON, treating every byte as untrusted. | C++20, no runtime dependencies |
| [**RangeAtlas**](https://github.com/ReedStel/RangeAtlas) | Joins Nmap, TShark, Burp Suite and Metasploit exports from an authorised cyber range into one repeatable report. | Python |
| [**OpsProbe**](https://github.com/ReedStel/opsprobe) | The first minutes of workstation triage: disk, DNS, TCP and verified HTTPS, in a report you read before it goes anywhere. | Python, no runtime dependencies |
| [**ReedLab AD Homelab**](https://github.com/ReedStel/ReedLab-AD-Homelab) | A four-VM Windows domain built as code: least-privilege access, Group Policy, Windows LAPS and checks you can run again. | PowerShell |

## How I build

- **Private by default.** Nothing is sent anywhere you did not set up, and reports can be read before they are shared.
- **The same input gives the same answer.** Reports and exports are deterministic, so a result can be checked and repeated.
- **Synthetic data in public.** Demos, fixtures and exercises use made-up places, people and numbers.
- **Every input is untrusted.** Parsers check what they read before they rely on it.

<a href="https://www.venurize.com"><img src="assets/footer.svg" width="100%" alt="Venurize"></a>
