<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Azure Network Cheatscodes</title>
<meta name="claude:search" content="A searchable reference manual for Azure networking: hub and spoke, Virtual WAN, subnet sizing, routing, gateways, firewall, DNS and limits. Pick a topic in the sidebar or search across all of them.">
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono&family=IBM+Plex+Sans:wght@400;600&family=IBM+Plex+Sans+Condensed:wght@600&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#f5f7fa;--bg-card:#fff;--bg-card-hover:#eaf1fb;--border:#d5dce6;--text:#152033;--text-muted:#556277;--azure-blue:#0a5fc2;--azure-light:#0a57b0;--green:#3d6b10;--yellow:#875b00;--red:#b3242f;--orange:#a14d00;--purple:#5b3fbf;--cyan:#006d75;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#101826;--bg-card:#172235;--bg-card-hover:#1f2d46;--border:#2d3c57;--text:#e8eef8;--text-muted:#a3b1c8;--azure-blue:#4c9be8;--azure-light:#80bdf5;--green:#a3d466;--yellow:#f4c04e;--red:#ff8b94;--orange:#ffa152;--purple:#c0b0ff;--cyan:#4fd3dc}}
*{box-sizing:border-box;margin:0;padding:0}
body{background:var(--bg);color:var(--text);font:15px/1.6 "IBM Plex Sans",system-ui,sans-serif;display:grid;grid-template-columns:250px minmax(0,1fr)}
a{color:var(--azure-light)}
aside{position:sticky;top:env(safe-area-inset-top,0px);height:100vh;overflow:auto;padding:20px 16px 40px;border-right:1px solid var(--border);background:var(--bg-card)}
h1{font:600 22px/1.2 "IBM Plex Sans Condensed",sans-serif;margin-bottom:14px}
input{width:100%;padding:9px 11px;border:1px solid var(--border);border-radius:6px;background:var(--bg);color:var(--text);font:inherit}
input:focus-visible,a:focus-visible{outline:2px solid var(--azure-blue);outline-offset:2px}
#count{color:var(--text-muted);font-size:13px;min-height:20px}
nav p{font-weight:600;margin:14px 0 4px}
nav a{display:block;padding:4px 10px;text-decoration:none;color:var(--text-muted);border-left:2px solid var(--border)}
nav a[aria-current]{color:var(--text);border-color:var(--azure-blue);background:var(--bg-card-hover)}
main{padding:32px clamp(14px,4vw,48px);max-width:1150px;width:100%}
.intro{color:var(--text-muted);margin-bottom:28px}
.section{margin-bottom:48px}
.section-header{border-bottom:3px solid var(--text);padding-bottom:10px;margin-bottom:20px}
h2{font:600 30px/1.2 "IBM Plex Sans Condensed",sans-serif}
.section-desc{color:var(--text-muted)}
h3{margin:28px 0 10px!important;color:var(--text)!important;font-size:18px!important}
.table-wrap{overflow-x:auto;background:var(--bg-card);border:1px solid var(--border);border-radius:6px;margin-bottom:20px}
table{width:100%;border-collapse:collapse;font-size:13.5px}
th,td{text-align:left;vertical-align:top;padding:9px 12px;border-bottom:1px solid var(--border)}
th{border-bottom:2px solid var(--text-muted)}
td{min-width:80px}
tbody tr:hover{background:var(--bg-card-hover)}
.tag{font-weight:600}.tag-yes{color:var(--green)}.tag-no{color:var(--red)}.tag-partial{color:var(--yellow)}.tag-info{color:var(--azure-light)}.tag-purple{color:var(--purple)}.tag-orange{color:var(--orange)}.tag-cyan{color:var(--cyan)}
.tips-grid{margin-bottom:20px;border-top:1px solid var(--border)}
.tip-card{display:grid;grid-template-columns:200px minmax(0,1fr);gap:0 24px;padding:16px 0;border-bottom:1px solid var(--border)}
.tip-card h4{grid-row:1/span 8;font-size:15px}
.tip-card>:not(h4){grid-column:2}
.tip-card ul{padding-left:18px}
.doc-link,.doc{font-size:12.5px}
.callout{border-left:4px solid var(--azure-blue);padding:8px 16px;margin:0 0 16px;font-size:14px}
.callout-warn{border-color:var(--yellow);background:var(--bg-card)}
code{font:.9em "IBM Plex Mono",monospace;overflow-wrap:anywhere}
.hub-diagram{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:10px;margin-bottom:16px}
.hub-subnet{background:var(--bg-card);border:1px solid var(--border);border-top:4px solid;border-left-width:1px!important;border-top-color:var(--azure-blue);padding:10px 12px;overflow-wrap:anywhere}
.name{font-weight:600}.cidr{color:var(--azure-light);font-size:20px}.usable{color:var(--text-muted);font-size:13px}
footer{color:var(--text-muted);font-size:13px;border-top:1px solid var(--border);padding-top:16px}
[hidden]{display:none!important}
@media(max-width:760px){body{display:block}aside{position:static;height:auto;border-right:0;border-bottom:1px solid var(--border)}nav{display:flex;flex-wrap:wrap;gap:4px}nav p{width:100%;margin:8px 0 0}.tip-card{display:block}h2{font-size:25px}}
</style></head><body>
<aside><h1>Azure Network Cheatsheet</h1><input id="q" type="search" aria-label="Search all topics" placeholder="Search services, SKUs, limits"><div id="count" aria-live="polite"></div><nav><p>Architecture</p><a href="#hub-layout">Hub and spoke</a><a href="#vwan">Virtual WAN</a><a href="#choose-model">Hub vs vWAN</a><p>Subnets and routing</p><a href="#subnet-sizing">Subnet sizing</a><a href="#delegation">Delegations</a><a href="#nsg-udr">NSG and UDR</a><a href="#routing">Routing</a><p>Connectivity</p><a href="#vpn-gateway">VPN Gateway</a><a href="#expressroute">ExpressRoute</a><a href="#private-endpoint">Private Endpoint</a><a href="#outbound">Outbound internet</a><a href="#dns">DNS</a><p>Security and delivery</p><a href="#firewall">Azure Firewall</a><a href="#appgw">Application Gateway</a><a href="#frontdoor-ddos">Front Door and DDoS</a><p>Run it</p><a href="#ops">Operations</a><a href="#limits">Limits and quotas</a><a href="#best-practices">Best practices</a></nav></aside>
<main><p class="intro">Azure networking requirements, best practices, limits and SKU comparisons in one place.</p>
<section class="section" id="hub-layout">
        <div class="section-header">
            <h2>Hub & Spoke Layout — Best Practice</h2>
            <span class="section-desc">Hub for networking only, shared services in a dedicated Spoke</span>
        </div>

        <div class="callout callout-info">
            <div><strong>Recommended layout for this cheatsheet, not an Azure requirement:</strong> keep the Hub focused on networking infrastructure (Gateway, Firewall, Bastion, Route Server), with shared workloads in a dedicated Spoke. DNS Resolver can live in the Hub or a dedicated DNS Spoke. Prefer application-specific Private Endpoints alongside their workload; shared or centralized Private Endpoints are also valid when DNS, ownership, and inspection requirements justify them. Use workload and trust boundaries to define Spokes.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke" target="_blank">Docs: Hub-spoke topology</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/plan-for-ip-addressing" target="_blank">Docs: Plan IP addressing</a></div>
        </div>

        <h3 style="margin: 1rem 0 0.8rem; font-size: 1rem; color: var(--azure-light);">Hub VNet (example /21 allocation — size for your services)</h3>
        <div class="hub-diagram">
            <div class="hub-subnet" style="border-left-color: var(--azure-blue)">
                <div class="name">🔗 GatewaySubnet</div>
                <div class="cidr">/27</div>
                <div class="usable">27 IPs — VPN + ExpressRoute GW</div>
            </div>
            <div class="hub-subnet" style="border-left-color: var(--red)">
                <div class="name">🔥 AzureFirewallSubnet</div>
                <div class="cidr">/26</div>
                <div class="usable">59 IPs — Centralized firewall</div>
            </div>
            <div class="hub-subnet" style="border-left-color: var(--orange)">
                <div class="name">🔥 AzureFirewallManagementSubnet</div>
                <div class="cidr">/26</div>
                <div class="usable">59 IPs — Basic SKU or management NIC / forced tunneling</div>
            </div>
            <div class="hub-subnet" style="border-left-color: var(--green)">
                <div class="name">🖥️ AzureBastionSubnet</div>
                <div class="cidr">/26</div>
                <div class="usable">59 IPs — Secure RDP/SSH access</div>
            </div>
            <div class="hub-subnet" style="border-left-color: var(--purple)">
                <div class="name">🔄 RouteServerSubnet</div>
                <div class="cidr">/27</div>
                <div class="usable">27 IPs — BGP route exchange</div>
            </div>
        </div>

        <h3 style="margin: 1.5rem 0 0.8rem; font-size: 1rem; color: var(--yellow);">Dedicated Spoke VNets (peered to Hub)</h3>
        <div class="hub-diagram">
            <div class="hub-subnet" style="border-left-color: var(--cyan)">
                <div class="name">🌐 Spoke: DNS Resolver</div>
                <div class="cidr">/26</div>
                <div class="usable">2 subnets /28 (inbound + outbound). Delegation required on each</div>
            </div>
            <div class="hub-subnet" style="border-left-color: var(--text-muted)">
                <div class="name">🛠️ Spoke: Shared Services</div>
                <div class="cidr">/24</div>
                <div class="usable">Jump boxes, monitoring, DevOps runners + PEs for central services (Key Vault, monitoring…)</div>
            </div>
            <div class="hub-subnet" style="border-left-color: var(--green)">
                <div class="name">📦 Spoke: App A</div>
                <div class="cidr">/24</div>
                <div class="usable">App VMs/containers + app-specific PEs (SQL, Storage…) colocated</div>
            </div>
            <div class="hub-subnet" style="border-left-color: var(--purple)">
                <div class="name">📦 Spoke: App B</div>
                <div class="cidr">/24</div>
                <div class="usable">Another workload — one Spoke per service/usage aids segmentation</div>
            </div>
        </div>

        <div class="callout callout-info" style="margin-top: 1rem;">
            <div><strong>Private Endpoints placement:</strong> workload-local PEs simplify ownership and segmentation; centralized PEs can serve multiple connected networks. Choose deliberately and coordinate private DNS zone links and records, especially when several endpoints target the same service.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/private-link-and-dns-integration-at-scale" target="_blank">Docs: Private Link and DNS integration at scale</a></div>
        </div>

        <div class="callout callout-warn" style="margin-top: 1rem;">
            <div><strong>Private Endpoint network policies are disabled by default.</strong> Enable NSGs, route tables, or both on the PE subnet only when you need filtering or traffic inspection; the setting affects every PE in that subnet. A <code>0.0.0.0/0</code> UDR cannot override a PE route: use a prefix at least as specific as the VNet address space. With current AzureRM providers, set <code>private_endpoint_network_policies = "Enabled"</code> in Terraform or enable both policies via Azure CLI (replace placeholders):
            <br><code>az network vnet subnet update --resource-group &lt;rg&gt; --vnet-name &lt;vnet&gt; --name &lt;subnet&gt; --disable-private-endpoint-network-policies false</code>
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/private-link/disable-private-endpoint-network-policy" target="_blank">Docs: Manage network policies for Private Endpoints</a></div>
        </div>
    </section>
<section class="section" id="vwan">
        <div class="section-header">
            <h2>Azure Virtual WAN</h2>
            <span class="section-desc">Microsoft-managed global network backbone</span>
        </div>

        <h3 style="margin: 0 0 1rem; font-size: 1.1rem;">Components</h3>
        <div class="tips-grid">
            <div class="tip-card">
                <h4>Virtual WAN Resource</h4>
                <p>The top-level container that holds all virtual hubs. One vWAN resource per organization is typical, with <strong>multiple hubs deployed across regions</strong> for global connectivity.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-about" target="_blank">Docs: What is Azure Virtual WAN?</a>
            </div>
            <div class="tip-card">
                <h4>Virtual Hub</h4>
                <p>A Microsoft-managed VNet in a region. Its router starts at <strong>2 routing infrastructure units (RIUs)</strong>: 3 Gbps aggregate and 2,000 connected VM workloads. Configure the minimum capacity up to <strong>50 RIUs / 50 Gbps</strong>; gateway scale units are separate.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-wan/hub-settings" target="_blank">Docs: Virtual hub settings</a>
            </div>
            <div class="tip-card">
                <h4>Connections</h4>
                <p>VNets, VPN sites, ExpressRoute circuits, and P2S users connect to the hub via <strong>connections</strong>. VNet connections replace traditional peering — no manual peering needed.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-site-to-site-portal" target="_blank">Docs: Configure site-to-site connection</a>
            </div>
            <div class="tip-card">
                <h4>Hub Routing</h4>
                <p>Automated <strong>any-to-any transit</strong> between all connections (VNets, branches, users). Supports custom route tables for segmentation and isolation (e.g. isolating dev from prod).</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-wan/about-virtual-hub-routing" target="_blank">Docs: About virtual hub routing</a>
            </div>
        </div>

        <h3 style="margin: 2rem 0 1rem; font-size: 1.1rem;">Basic vs Standard Hub</h3>
        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Feature</th>
                        <th>Basic</th>
                        <th>Standard</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td><strong>Site-to-Site VPN</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Point-to-Site VPN (User VPN)</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>ExpressRoute</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Inter-hub transit</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span> (global any-to-any)</td></tr>
                    <tr><td><strong>VNet-to-VNet transit</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Azure Firewall / NVA</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Custom route tables</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Hub router</strong></td><td>Not available</td><td>3 Gbps at default 2 RIUs; up to 50 Gbps</td></tr>
                    <tr><td><strong>VNet connections (without Routing Intent)</strong></td><td>Not supported</td><td>500 minus the number of hubs in the vWAN</td></tr>
                    <tr><td><strong>VNet address spaces (private Routing Intent)</strong></td><td>Not supported</td><td>600 across directly connected VNets per hub; plan another hub before exceeding 540 (90%)</td></tr>
                    <tr><td><strong>S2S VPN per hub</strong></td><td>Basic does not support increasing gateway scale units</td><td>Up to 1,000 connections / 2,000 IPsec tunnels; 20 Gbps gateway aggregate</td></tr>
                    <tr><td><strong>Upgrade</strong></td><td colspan="2">Basic → Standard (one-way, <strong>cannot downgrade</strong>)</td></tr>
                    <tr><td><strong>Use Case</strong></td><td>Simple S2S VPN only</td><td>Enterprise, multi-region, hybrid</td></tr>
                </tbody>
            </table>
        </div>

        <div style="text-align: right; margin-top: -1rem; margin-bottom: 1rem;">
            <a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-wan/upgrade-virtual-wan" target="_blank">Docs: Upgrade Basic to Standard</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-wan/gateway-settings" target="_blank">Docs: Gateway settings</a>
        </div>

        <div class="callout callout-info">
            <div><strong>Virtual WAN vs Hub-and-Spoke:</strong> vWAN is Microsoft-managed and provides automatic transit routing, global hub-to-hub connectivity, and integrated gateways. A custom hub-and-spoke gives you full control over the Hub VNet (NVAs, custom routing, third-party firewalls). Choose vWAN for <strong>large scale, multi-region, many branches</strong>. Choose custom hub-and-spoke for <strong>full control and customization</strong>.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-about#transit-er" target="_blank">Docs: Virtual WAN transit connectivity</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke" target="_blank">Docs: Hub-spoke architecture</a></div>
        </div>

        <div class="callout callout-warn">
            <div>When deploying <strong>Azure Firewall in a vWAN hub</strong>, allocate at least a <strong>/22 address space</strong> for the hub to allow the firewall to scale to maximum throughput.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-faq" target="_blank">Docs: Virtual WAN FAQ</a></div>
        </div>

        <h3 style="margin: 2rem 0 1rem; font-size: 1.1rem;">Routing Intent — Managed Traffic Steering</h3>

        <div class="callout callout-info">
            <div><strong>Routing Intent</strong> manages hub route associations and propagation to steer Internet and private traffic through a supported security solution. It is optional, but it is the only Virtual WAN mechanism for inspecting inter-hub traffic through security appliances; enable it on every participating hub to preserve symmetric routing.</div>
        </div>

        <div class="tips-grid">
            <div class="tip-card">
                <h4>What is Routing Intent?</h4>
                <p>A declarative way to tell the vWAN hub: "send Internet traffic and/or private traffic through my security solution". The hub programs policy routes and manages connection associations and propagation. Validate spoke UDRs, effective routes, and firewall policy separately.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-wan/how-to-routing-policies" target="_blank">Docs: Configure routing policies</a>
            </div>
            <div class="tip-card">
                <h4>Two Routing Policies</h4>
                <p>
                    <strong>Internet Traffic Policy</strong> — The hub advertises <code>0.0.0.0/0</code> to connections where <em>Propagate default route</em> or <em>Enable internet security</em> is enabled. The default route does not propagate between hubs.<br><br>
                    <strong>Private Traffic Policy</strong> — Branch and VNet traffic entering or leaving the hub, including inter-hub traffic, flows through the selected security solution.
                </p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-wan/about-virtual-hub-routing#-hub-routing-intent-and-policies" target="_blank">Docs: About routing intent</a>
            </div>
            <div class="tip-card">
                <h4>Why use it?</h4>
                <p>
                    • <strong>Simple</strong> — The hub manages route associations and propagation for supported connections<br>
                    • <strong>Consistent</strong> — Policy routes steer covered prefixes to one next hop per traffic category<br>
                    • <strong>Extensible</strong> — Works with Azure Firewall, eligible NGFW NVAs, and supported SaaS solutions<br>
                    • <strong>Multi-hub</strong> — Enables inter-hub inspection when configured symmetrically on all participating hubs
                </p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-wan/about-virtual-hub-routing" target="_blank">Docs: Virtual hub routing</a>
            </div>
        </div>

        <div class="table-wrap" style="margin-top: 1rem;">
            <table>
                <thead>
                    <tr>
                        <th>Routing Policy</th>
                        <th>What it does</th>
                        <th>Route advertised</th>
                        <th>Security solution</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td><strong>Internet Traffic</strong></td>
                        <td>Internet egress from opted-in VNet and branch connections goes through the hub's security solution</td>
                        <td><code>0.0.0.0/0</code> (per-connection flag required)</td>
                        <td>Azure Firewall, NVA, or SaaS</td>
                    </tr>
                    <tr>
                        <td><strong>Private Traffic</strong></td>
                        <td>Covered VNet↔VNet, branch↔VNet, and hub↔hub traffic goes through the hub's security solution</td>
                        <td>RFC1918 aggregates + configured private prefixes</td>
                        <td>Azure Firewall, NVA, or SaaS</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <div class="callout callout-warn" style="margin-top: 1rem;">
            <div><strong>Prerequisites and caveats:</strong> One Internet policy and one Private policy per hub, each with one next hop. Routing Intent requires a hub with no custom route tables and no <code>defaultRouteTable</code> static route targeting a VNet connection; configuration fails until they are removed. It changes policy routes irreversibly, and removing Routing Intent does not restore the previous configuration, so save it first. Add non-RFC1918 ranges as private prefixes on every participating hub. For on-premises traffic to Private Endpoints, enable route-table network policies on PE subnets to avoid the default bypass and asymmetric routing.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-wan/how-to-routing-policies#knownlimitations" target="_blank">Docs: Routing intent known limitations</a></div>
        </div>
    </section>
<section class="section" id="choose-model">
        <div class="section-header">
            <h2>When to Choose Hub & Spoke vs Virtual WAN</h2>
            <span class="section-desc">Decision matrix for architecture selection</span>
        </div>

        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Decision Area</th>
                        <th>Prefer Hub & Spoke</th>
                        <th>Prefer Virtual WAN (Standard)</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td><strong>Scale</strong></td>
                        <td>Single region or limited number of VNets/branches.</td>
                        <td>Many VNets, many branches/users.</td>
                    </tr>
                    <tr>
                        <td><strong>Multi-Region</strong></td>
                        <td>Requires manual peering, transit VNets, or VPN mesh between regional hubs — complex to build and maintain.</td>
                        <td><strong>Native global hub-to-hub transit</strong> with automatic any-to-any routing. Useful when managed transit across many regions or branches outweighs cost and routing constraints.</td>
                    </tr>
                    <tr>
                        <td><strong>Network Control</strong></td>
                        <td>Maximum control over UDR, BGP propagation, peering flags, and custom NVA insertion.</td>
                        <td>Prefer Microsoft-managed connectivity and routing abstractions.</td>
                    </tr>
                    <tr>
                        <td><strong>Routing Model</strong></td>
                        <td>Need granular custom routes and per-subnet exceptions.</td>
                        <td>Want a simplified model using hub route tables and <strong>Routing Intent</strong>.</td>
                    </tr>
                    <tr>
                        <td><strong>Branch Connectivity</strong></td>
                        <td>Few branches or existing central gateway/NVA design.</td>
                        <td>Large branch footprint (S2S/P2S/ER) with global transit requirements.</td>
                    </tr>
                    <tr>
                        <td><strong>Operations Effort</strong></td>
                        <td>Team can operate custom hub networking at day-2 (routing, policy drift, troubleshooting).</td>
                        <td>Team wants faster rollout and lower operational overhead.</td>
                    </tr>
                    <tr>
                        <td><strong>Typical Fit</strong></td>
                        <td>Custom landing zones with strict bespoke design constraints.</td>
                        <td>Enterprise scale, repeatable global architecture, standardized operations.</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <div style="text-align: right; margin-top: -1rem; margin-bottom: 1rem;">
            <a class="doc" href="https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke" target="_blank">Docs: Hub-spoke topology</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-about" target="_blank">Docs: Virtual WAN overview</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-wan/about-virtual-hub-routing#-hub-routing-intent-and-policies" target="_blank">Docs: Routing Intent</a>
        </div>

        <div class="callout callout-info">
            <div><strong>Practical recommendation:</strong> Hub & Spoke gives maximum control for bespoke routing/security requirements, including multi-region designs. Consider <strong>vWAN Standard</strong> for managed global transit and many branches; add <strong>Routing Intent</strong> when centralized inspection fits its constraints. Compare gateway, hub, data-processing, and security costs before choosing — multi-region alone does not mandate vWAN.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-global-transit-network-architecture" target="_blank">Docs: Global transit network architecture</a></div>
        </div>

        <div class="callout callout-warn">
            <div><strong>Migration note:</strong> moving from custom hub-and-spoke to vWAN often requires route/security redesign and phased cutover by region. Validate asymmetric routing risks and inspect effective routes before each migration wave.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-wan/migrate-from-hub-spoke-topology" target="_blank">Docs: Migrate from hub-and-spoke to Virtual WAN</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/network-watcher/next-hop-overview" target="_blank">Docs: Next Hop diagnostic</a></div>
        </div>
    </section>
<section class="section" id="subnet-sizing">
        <div class="section-header">
            <h2>Subnet Sizing by Service</h2>
            <span class="section-desc">Distinguish deployment minimums from production sizing</span>
        </div>

        <div class="callout callout-warn">
            <div>Azure reserves <strong>5 IPs per IPv4 VNet subnet</strong> (first 4 addresses and last address of the range). A /28 = 16 IPs, only <strong>11 usable</strong>. A /26 = 64 IPs → <strong>59 usable</strong>. Services can reserve additional addresses. Plan headroom: resizing is constrained while resources are attached, and some managed services don't support changing their subnet range after deployment.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq#are-there-any-restrictions-on-using-ip-addresses-within-these-subnets" target="_blank">Docs: Reserved IPs</a></div>
        </div>

        <div class="table-wrap">
            <table id="subnetTable">
                <thead>
                    <tr>
                        <th>Service</th>
                        <th>Subnet Name</th>
                        <th>Min CIDR</th>
                        <th>Usable IPs</th>
                        <th>Recommended</th>
                        <th>Notes</th>
                        <th>Docs</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td>Azure VMware Solution</td><td>Management block</td><td><span class="tag tag-orange">/22</span></td><td>Service-managed</td><td>/22</td><td>Dedicated non-overlapping management address block, not a single VNet subnet</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-vmware/plan-private-cloud-deployment#define-the-ip-address-segment-for-private-cloud-management" target="_blank">Docs</a></td></tr>
                    <tr><td>App Service Environment v3</td><td>—</td><td><span class="tag tag-purple">/27</span></td><td>27 before service reservations</td><td>/24; /23 near max scale</td><td>Delegation required; infrastructure consumes another 7–27 IPs. Include upgrade and scaling headroom</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/app-service/environment/networking" target="_blank">Docs</a></td></tr>
                    <tr><td>App Service (regional VNet integration)</td><td>—</td><td><span class="tag tag-cyan">/28 existing subnet</span></td><td>11</td><td>/26+</td><td>/27 when created in the integration portal. Multi-plan subnet join needs /26+; reserve scale/upgrade capacity. Outbound only</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration#subnet-requirements" target="_blank">Docs</a></td></tr>
                    <tr><td>Functions (Flex Consumption)</td><td>—</td><td><span class="tag tag-purple">/27</span></td><td>27</td><td>/27 single app; /26 multiple apps</td><td>Delegation Microsoft.App/environments. Outbound gateways share subnet capacity; don't share with Container Apps</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Kubernetes Service (Azure CNI)</td><td>—</td><td><span class="tag tag-orange">Capacity-based</span></td><td>—</td><td>Model-specific</td><td>Overlay uses VNet IPs for nodes; flat networking uses VNet IPs for nodes and pods. Include scale-out and max surge</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/aks/concepts-network-ip-address-planning" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Firewall</td><td><code>AzureFirewallSubnet</code></td><td><span class="tag tag-info">/26</span></td><td>59</td><td>/26</td><td>Name mandatory. One per VNet</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/firewall/firewall-faq#why-does-azure-firewall-need-a--26-subnet-size" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Firewall Management</td><td><code>AzureFirewallManagementSubnet</code></td><td><span class="tag tag-info">/26</span></td><td>59</td><td>/26</td><td>Required for Basic SKU and when using the management NIC, including forced tunneling</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/firewall/forced-tunneling" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Bastion (dedicated SKUs)</td><td><code>AzureBastionSubnet</code></td><td><span class="tag tag-info">/26</span></td><td>59</td><td>/26</td><td>Basic/Standard/Premium. Developer uses shared infrastructure and needs no dedicated subnet</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/bastion/configuration-settings#subnet" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Databricks</td><td>public + private</td><td><span class="tag tag-cyan">/28</span> × 2</td><td>11 × 2</td><td>/26+ × 2</td><td>Two subnets for classic VNet injection; /28 is possible but not recommended. Each node consumes one IP in each subnet</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject#address-space-guidance" target="_blank">Docs</a></td></tr>
                    <tr><td>VPN Gateway</td><td><code>GatewaySubnet</code></td><td><span class="tag tag-purple">/29 (Basic)</span></td><td>3</td><td>/27+</td><td>Name mandatory. /29 is Basic-only; VpnGw1AZ-5AZ require /27+. NSGs unsupported. Can share with ExpressRoute GW</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings#gwsub" target="_blank">Docs</a></td></tr>
                    <tr><td>ExpressRoute Gateway</td><td><code>GatewaySubnet</code></td><td><span class="tag tag-purple">/27</span></td><td>27</td><td>/27+</td><td>Use /26+ for 16 circuits. Can share with VPN Gateway; size for coexistence and future changes</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/expressroute/expressroute-about-virtual-network-gateways#gateway-subnet" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Route Server</td><td><code>RouteServerSubnet</code></td><td><span class="tag tag-purple">/27</span></td><td>27</td><td>/27</td><td>Name mandatory. BGP route exchange</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/route-server/overview#how-azure-route-server-works" target="_blank">Docs</a></td></tr>
                    <tr><td>SQL Managed Instance</td><td>—</td><td><span class="tag tag-purple">/27</span></td><td>27</td><td>/26</td><td>Delegation required. Dedicated subnet</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/vnet-subnet-determine-size" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Cache for Redis (Premium VNet injection)</td><td>—</td><td><span class="tag tag-purple">Capacity-based</span></td><td>—</td><td>/27+</td><td>Dedicated subnet; 2 IPs/shard + replicas + 1 LB. Retires Sep 30, 2028; migrate to Managed Redis</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-premium-vnet" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Managed Redis (Private Link)</td><td>—</td><td><span class="tag tag-yes">—</span></td><td>—</td><td>PE subnet</td><td>No dedicated service subnet; private access uses a Private Endpoint</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/redis/private-link" target="_blank">Docs</a></td></tr>
                    <tr><td>API Management (classic injection)</td><td>—</td><td><span class="tag tag-purple">/29</span></td><td>3</td><td>/27+</td><td>Developer/Premium; 1–2 IPs per unit + 1 for an internal LB; subnet must not be delegated</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/api-management/virtual-network-injection-resources#subnet-size" target="_blank">Docs</a></td></tr>
                    <tr><td>API Management (v2 VNet)</td><td>—</td><td><span class="tag tag-purple">/27</span></td><td>27 before service reservations</td><td>/24</td><td>Standard/Premium v2 integration or Premium v2 injection; dedicated delegated subnet</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/api-management/virtual-network-concepts" target="_blank">Docs</a></td></tr>
                    <tr><td>Application Gateway v2</td><td>—</td><td><span class="tag tag-orange">Capacity-based</span></td><td>Depends on CIDR</td><td>/24</td><td>/24 is recommended, not a deployment minimum. Dedicated subnet; size for all gateway instances, private frontend IPs, and upgrades</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/application-gateway/configuration-infrastructure#size-of-the-subnet" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure NetApp Files</td><td>—</td><td><span class="tag tag-cyan">/28</span></td><td>11</td><td>/26+ based on scale</td><td>Delegation Microsoft.NetApp/volumes; one delegated subnet per VNet. Elastic zone-redundant storage uses Microsoft.NetApp/elasticVolumes with separate sizing</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-netapp-files/azure-netapp-files-delegate-subnet" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Spring Apps (Standard/Enterprise)</td><td>—</td><td><span class="tag tag-cyan">/28 × 2</span></td><td>11 × 2 before service reservations</td><td>Scale-based</td><td>Dedicated runtime + app subnets. Existing customers only; service retires Mar 31, 2028</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/spring-apps/basic-standard/how-to-deploy-in-azure-virtual-network" target="_blank">Docs</a></td></tr>
                    <tr><td>Entra Domain Services</td><td>—</td><td><span class="tag tag-cyan">Capacity-based</span></td><td>Needs 3–5 IPs</td><td>/28+ for headroom</td><td>Dedicated managed-domain subnet; preserve required NSG rules and management connectivity</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/entra/identity/domain-services/network-considerations" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Dedicated HSM</td><td>—</td><td><span class="tag tag-cyan">Capacity-based</span></td><td>1 IP per HSM</td><td>Device-count-based</td><td>Dedicated delegated subnet; NSG and UDR unsupported on the HSM subnet</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/dedicated-hsm/networking" target="_blank">Docs</a></td></tr>
                    <tr><td>Private DNS Resolver (inbound)</td><td>—</td><td><span class="tag tag-cyan">/28</span></td><td>11</td><td>/28</td><td>Dedicated delegated subnet; supported range /28 to /24</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview#subnet-restrictions" target="_blank">Docs</a></td></tr>
                    <tr><td>Private DNS Resolver (outbound)</td><td>—</td><td><span class="tag tag-cyan">/28</span></td><td>11</td><td>/28</td><td>Separate dedicated delegated subnet; supported range /28 to /24</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview#subnet-restrictions" target="_blank">Docs</a></td></tr>
                    <tr><td>Container Apps (workload profiles)</td><td>—</td><td><span class="tag tag-purple">/27</span></td><td>18 for ACA</td><td>Scale-based</td><td>Dedicated delegated subnet; account for revision updates and node/replica scale</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/container-apps/custom-virtual-networks#subnet" target="_blank">Docs</a></td></tr>
                    <tr><td>Container Apps (Consumption-only)</td><td>—</td><td><span class="tag tag-orange">/23</span></td><td>Varies</td><td>/23+</td><td>Dedicated subnet; must not be delegated. Runtime reserves 60–256 IPs</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/container-apps/custom-virtual-networks#subnet" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Container Instances</td><td>—</td><td><span class="tag tag-orange">See sizing guidance</span></td><td>251 at /24</td><td>/24+</td><td>Dedicated delegated subnet. Current guidance recommends at least /24 to avoid IP-reuse failures; VNet egress requires NAT Gateway</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/container-instances/container-instances-vnet" target="_blank">Docs</a></td></tr>
                    <tr><td>NAT Gateway</td><td>—</td><td><span class="tag tag-yes">/29</span></td><td>3</td><td>—</td><td>Attaches to an existing subnet, no dedicated subnet needed</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview" target="_blank">Docs</a></td></tr>
                    <tr><td>Private Endpoint</td><td>—</td><td><span class="tag tag-yes">/29</span></td><td>3</td><td>Service/count-based</td><td>One or more IPs per endpoint depending on the service; include subresources and regional endpoints</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview" target="_blank">Docs</a></td></tr>
                    <tr><td>PostgreSQL Flexible Server (VNet integration)</td><td>—</td><td><span class="tag tag-cyan">/28</span></td><td>11</td><td>Scale/HA-based</td><td>Dedicated delegated subnet; one HA server uses 4 addresses. Distinct from Private Link networking</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/postgresql/network/concepts-networking-private" target="_blank">Docs</a></td></tr>
                    <tr><td>MySQL Flexible Server (VNet integration)</td><td>—</td><td><span class="tag tag-yes">/29</span></td><td>3</td><td>Scale/HA-based</td><td>Dedicated delegated subnet; reserve at least 2 IPs per server for HA</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-networking-vnet" target="_blank">Docs</a></td></tr>
                </tbody>
            </table>
        </div>

        <div class="callout callout-warn">
            <div><strong>Plan migrations for retiring services:</strong> Azure Cache for Redis Enterprise/Enterprise Flash retires on <strong>March 31, 2027</strong>; Basic, Standard, and Premium retire on <strong>September 30, 2028</strong>. Azure Spring Apps retires on <strong>March 31, 2028</strong>. Prefer Azure Managed Redis and Azure Container Apps or AKS for new designs.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/retirement-faq" target="_blank">Docs: Azure Cache for Redis retirement</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/spring-apps/basic-standard/retirement-announcement" target="_blank">Docs: Azure Spring Apps retirement</a></div>
        </div>
    </section>
<section class="section" id="delegation">
        <div class="section-header">
            <h2>Subnet Delegation</h2>
            <span class="section-desc">Services that require a delegated subnet</span>
        </div>

        <div class="callout callout-warn">
            <div>Delegation grants a service explicit permissions on a subnet and can restrict which resources may coexist there. <strong>Sharing rules are service-specific</strong>; verify them before reusing a delegated subnet.<br>
            List available delegations: <code>az network vnet subnet list-available-delegations --location westeurope</code>
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-network/subnet-delegation-overview" target="_blank">Docs: Subnet delegation overview</a></div>
        </div>

        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Service</th>
                        <th>Delegation Name</th>
                        <th>Sharing scope</th>
                        <th>Docs</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td>App Service / Functions Premium &amp; Dedicated (VNet integration)</td><td><code>Microsoft.Web/serverFarms</code></td><td>Apps/plans only; MPSJ needs /26+</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration" target="_blank">Docs</a></td></tr>
                    <tr><td>Functions Flex Consumption</td><td><code>Microsoft.App/environments</code></td><td>Flex apps only; not Container Apps</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options" target="_blank">Docs</a></td></tr>
                    <tr><td>App Service Environment v3</td><td><code>Microsoft.Web/hostingEnvironments</code></td><td><span class="tag tag-no">No</span></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/app-service/environment/networking" target="_blank">Docs</a></td></tr>
                    <tr><td>SQL Managed Instance</td><td><code>Microsoft.Sql/managedInstances</code></td><td>Multiple managed instances; no other services</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/connectivity-architecture-overview" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Container Instances</td><td><code>Microsoft.ContainerInstance/containerGroups</code></td><td>Container groups only</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/container-instances/container-instances-vnet" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure NetApp Files</td><td><code>Microsoft.NetApp/volumes</code></td><td>ANF volumes only</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-netapp-files/azure-netapp-files-delegate-subnet" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure NetApp Files (Elastic zone-redundant)</td><td><code>Microsoft.NetApp/elasticVolumes</code></td><td>Dedicated subnet</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-netapp-files/azure-netapp-files-delegate-subnet" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Dedicated HSM</td><td><code>Microsoft.HardwareSecurityModules/dedicatedHSMs</code></td><td>HSM devices only</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/dedicated-hsm/networking" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Databricks</td><td><code>Microsoft.Databricks/workspaces</code></td><td><span class="tag tag-no">No</span></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject" target="_blank">Docs</a></td></tr>
                    <tr><td>API Management v2 outbound integration</td><td><code>Microsoft.Web/serverFarms</code></td><td><span class="tag tag-no">No</span></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/api-management/integrate-vnet-outbound" target="_blank">Docs</a></td></tr>
                    <tr><td>API Management Premium v2 injection</td><td><code>Microsoft.Web/hostingEnvironments</code></td><td><span class="tag tag-no">No</span></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/api-management/inject-vnet-v2" target="_blank">Docs</a></td></tr>
                    <tr><td>AKS API server VNet integration</td><td><code>Microsoft.ContainerService/managedClusters</code></td><td><span class="tag tag-partial">AKS only</span></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/aks/api-server-vnet-integration" target="_blank">Docs</a></td></tr>
                    <tr><td>Container Apps workload profiles</td><td><code>Microsoft.App/environments</code></td><td><span class="tag tag-no">No</span></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/container-apps/vnet-custom" target="_blank">Docs</a></td></tr>
                    <tr><td>PostgreSQL Flexible Server (VNet integration)</td><td><code>Microsoft.DBforPostgreSQL/flexibleServers</code></td><td>PostgreSQL Flexible Servers only</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/postgresql/network/concepts-networking-private" target="_blank">Docs</a></td></tr>
                    <tr><td>MySQL Flexible Server (VNet integration)</td><td><code>Microsoft.DBforMySQL/flexibleServers</code></td><td>MySQL Flexible Servers only</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-networking-vnet" target="_blank">Docs</a></td></tr>
                    <tr><td>Private DNS Resolver (inbound)</td><td><code>Microsoft.Network/dnsResolvers</code></td><td><span class="tag tag-no">No</span></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview" target="_blank">Docs</a></td></tr>
                    <tr><td>Private DNS Resolver (outbound)</td><td><code>Microsoft.Network/dnsResolvers</code></td><td><span class="tag tag-no">No</span></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview" target="_blank">Docs</a></td></tr>
                </tbody>
            </table>
        </div>
        <div class="callout callout-info">
            <div><strong>Private Link and service endpoints are not subnet delegation.</strong> A Cosmos DB service endpoint, a Batch pool in a VNet, or an Azure Machine Learning managed network does not imply the delegations listed for unrelated service types. Follow the specific deployment mode's prerequisites.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/batch/batch-virtual-network" target="_blank">Docs: Batch VNet requirements</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/machine-learning/how-to-managed-network" target="_blank">Docs: Machine Learning managed network</a></div>
        </div>
    </section>
<section class="section" id="nsg-udr">
        <div class="section-header">
            <h2>NSG & UDR Compatibility by Service</h2>
            <span class="section-desc">Which services support NSGs and custom routes</span>
        </div>

        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Service / Subnet</th>
                        <th>NSG</th>
                        <th>UDR</th>
                        <th>Notes</th>
                        <th>Docs</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td><code>GatewaySubnet</code></td><td><span class="tag tag-no">✗ Unsupported</span></td><td><span class="tag tag-partial">⚠ Limited</span></td><td>Keep BGP propagation enabled. No <strong>0.0.0.0/0 UDR</strong>; avoid routes overlapping the GatewaySubnet or gateway public IP ranges</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings#gwsub" target="_blank">Docs</a></td></tr>
                    <tr><td><code>AzureFirewallSubnet</code></td><td><span class="tag tag-no">✗ Unsupported</span></td><td><span class="tag tag-yes">✓</span></td><td>UDRs control data-plane routing, including forced tunneling; management NIC traffic uses a separate subnet</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/firewall/firewall-faq#are-network-security-groups--nsgs--supported-on-the-azurefirewallsubnet" target="_blank">Docs</a></td></tr>
                    <tr><td><code>AzureBastionSubnet</code></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-no">✗ Unsupported</span></td><td>If an NSG is attached, allow all required Bastion rules. Forced tunneling is unsupported</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/bastion/bastion-faq" target="_blank">Docs</a></td></tr>
                    <tr><td><code>RouteServerSubnet</code></td><td><span class="tag tag-no">✗ Forbidden</span></td><td><span class="tag tag-no">✗ Forbidden</span></td><td>No customization allowed</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/route-server/overview" target="_blank">Docs</a></td></tr>
                    <tr><td>Application Gateway v2</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-partial">⚠ Deployment-specific</span></td><td>Without Network Isolation: allow GatewayManager and preserve Internet egress. With Network Isolation: relaxed NSGs and 0.0.0.0/0 → NVA supported</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/application-gateway/configuration-infrastructure#network-security-groups" target="_blank">Docs</a></td></tr>
                    <tr><td>API Management (classic VNet injection)</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td><td>Allow required NSG rules, including management on 3443. Forced tunneling needs service-dependency and symmetric-return exceptions; v2 requirements differ</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/api-management/api-management-using-with-vnet" target="_blank">Docs</a></td></tr>
                    <tr><td>AKS (Azure CNI)</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td><td>UDR to force egress traffic through a firewall</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/aks/limit-egress-traffic" target="_blank">Docs</a></td></tr>
                    <tr><td>SQL Managed Instance</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td><td>Service-aided subnet configuration maintains required NSG/route rules via network intent policy; preserve them</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/connectivity-architecture-overview" target="_blank">Docs</a></td></tr>
                    <tr><td>Private Endpoints</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td><td>Optional for PE traffic; enable NSG, UDR, or both on the subnet when enforcement is required</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/private-link/disable-private-endpoint-network-policy" target="_blank">Docs</a></td></tr>
                    <tr><td>App Service (VNet Integration)</td><td><span class="tag tag-yes">✓ Outbound</span></td><td><span class="tag tag-yes">✓</span></td><td>Private/service-endpoint traffic uses the subnet; enable all-traffic routing for Internet egress. Integration doesn't provide private inbound access</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure NetApp Files</td><td><span class="tag tag-yes">✓ Standard features</span></td><td><span class="tag tag-yes">✓ Standard features</span></td><td>Legacy Basic network features don't support NSG/UDR. Since July 2026, new/modified volumes use Standard network features</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-netapp-files/azure-netapp-files-network-topologies" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Dedicated HSM subnet</td><td><span class="tag tag-no">✗ Unsupported</span></td><td><span class="tag tag-no">✗ Unsupported</span></td><td>Enforce access controls on client subnets or supported proxy/firewall paths instead</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/dedicated-hsm/networking" target="_blank">Docs</a></td></tr>
                </tbody>
            </table>
        </div>
        <div class="callout callout-info">
            <div><strong>NSGs are stateful, not deny-all by default.</strong> Default rules allow VirtualNetwork traffic and outbound Internet traffic; define higher-priority rules for the segmentation you need while preserving service dependencies. Rule changes apply to new connections, so test a new session rather than relying on an already-established connection.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview" target="_blank">Docs: NSG rules, defaults, and connection state</a></div>
        </div>
    </section>
<section class="section" id="routing">
        <div class="section-header">
            <h2>Routing in Hub & Spoke with NVA</h2>
            <span class="section-desc">UDR patterns, gateway route propagation, and exceptions</span>
        </div>

        <h3 style="margin: 0 0 1rem; font-size: 1.1rem;">Inspection Pattern — Explicit routes through the NVA</h3>

        <div class="callout callout-info">
            <div>In a hub-and-spoke with centralized inspection, route the <strong>intended Internet, inter-Spoke, and hybrid flows</strong> through the NVA in both directions. A default route alone does not capture all private traffic: more-specific VNet, peering, service endpoint, Private Endpoint, or system discard routes can win.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke" target="_blank">Docs: Hub-spoke routing</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview" target="_blank">Docs: UDR overview</a></div>
        </div>

        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Route Table</th>
                        <th>Applied to</th>
                        <th>Routes</th>
                        <th>GW Route Propagation</th>
                        <th>Purpose</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td><strong>rt-spoke</strong></td>
                        <td>Workload Spoke subnets that support these UDRs</td>
                        <td><code>0.0.0.0/0</code> → NVA private IP<br>Inspected Spoke and on-premises prefixes → NVA private IP</td>
                        <td><span class="tag tag-no">Disabled</span></td>
                        <td>Explicit private prefixes override competing routes; size them at least as specifically as the routes being replaced</td>
                    </tr>
                    <tr>
                        <td><strong>rt-gateway</strong></td>
                        <td>GatewaySubnet (Hub)</td>
                        <td>Spoke CIDRs → NVA private IP</td>
                        <td><span class="tag tag-yes">Enabled</span></td>
                        <td>Return traffic from on-prem to Spokes goes through the NVA</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <div class="tips-grid">
            <div class="tip-card">
                <h4>Control Gateway Route Propagation</h4>
                <p>Gateway transit can expose BGP-learned on-premises routes to Spokes. More-specific BGP routes can bypass a default route to the NVA. For this explicit-UDR pattern, set <code>disable_bgp_route_propagation = true</code> on workload route tables and provide the required private-prefix routes. Keep propagation enabled on GatewaySubnet. Other designs may retain BGP with explicit inspection routes.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#border-gateway-protocol" target="_blank">Docs: BGP route propagation</a>
            </div>
            <div class="tip-card">
                <h4>NVA must have IP Forwarding enabled</h4>
                <p>The NVA's NIC(s) must have <strong>IP forwarding enabled</strong> in Azure (NIC setting) and in the OS (kernel). Without this, Azure drops packets not destined for the NVA's own IP. For Azure Firewall, this is handled automatically.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#user-defined-routes" target="_blank">Docs: NVA next hops and IP forwarding</a>
            </div>
            <div class="tip-card">
                <h4>Peering: Transit and Forwarded Traffic</h4>
                <p>For gateway transit, enable <code>use_remote_gateways = true</code> on Spoke-to-Hub peering and <code>allow_gateway_transit = true</code> on Hub-to-Spoke peering. Enable <code>allow_forwarded_traffic</code> on peerings receiving NVA-forwarded traffic. Peering is non-transitive: flags alone don't create inter-Spoke routes. Check both forward and return paths.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview#gateways-and-on-premises-connectivity" target="_blank">Docs: Gateway transit</a>
            </div>
            <div class="tip-card">
                <h4>Route Selection Before Inspection</h4>
                <p>Azure normally uses the <strong>longest matching prefix</strong>; at equal prefix length, UDR wins over BGP, then system routes. Service endpoint routes have special precedence and cannot be overridden. Private Endpoint inspection requires enabling route-table network policies and a sufficiently specific UDR. Check effective routes rather than assuming a default route captures the flow.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#how-azure-selects-a-route" target="_blank">Docs: Route selection</a>
            </div>
        </div>

        <h3 style="margin: 2rem 0 1rem; font-size: 1.1rem;">Exceptions — Control-plane dependencies and symmetric return paths</h3>

        <div class="callout callout-warn">
            <div>Some services require <strong>direct control-plane connectivity or specific return routes</strong>. Requirements depend on SKU and deployment mode. Use split routing only where supported; a public frontend does not by itself prohibit a firewall. Bastion does not support UDRs and must not use the example route table below.</div>
        </div>

        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Route Table</th>
                        <th>Applied to</th>
                        <th>Routes</th>
                        <th>GW Route Propagation</th>
                        <th>Purpose</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td><strong>rt-spoke-internet</strong></td>
                        <td>Subnets whose service requirements permit split routing</td>
                        <td>
                            <code>0.0.0.0/0</code> → <strong>Internet</strong><br>
                            Inspected destination prefixes → NVA private IP<br>
                            Use exact VNet/subnet prefixes when aggregates would lose to more-specific routes
                        </td>
                        <td><span class="tag tag-no">Disabled</span></td>
                        <td>Keep required direct paths while inspecting selected private destinations; validate service-specific UDR support and return routes</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <div class="tips-grid">
            <div class="tip-card">
                <h4>Check the Deployment Mode</h4>
                <p>
                    • <strong>Application Gateway v2</strong> — without Network Isolation, keep required management connectivity and don't force-tunnel to an NVA; Network Isolation relaxes these restrictions<br>
                    • <strong>API Management classic</strong> — forced tunneling needs an <code>ApiManagement → Internet</code> service-tag route for management responses, dependency access, and public-client return paths<br>
                    • <strong>AKS</strong> — firewall egress is supported with <code>outboundType: userDefinedRouting</code> and required endpoints allowed<br>
                    • <strong>Azure Bastion</strong> — no UDR support; avoid learned default routes that force-tunnel its traffic
                </p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-private-deployment" target="_blank">Docs: AppGW Network Isolation</a>
                · <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/api-management/api-management-using-with-vnet" target="_blank">Docs: APIM force tunneling</a>
                · <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/aks/egress-udr" target="_blank">Docs: AKS UDR egress</a>
                · <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/bastion/bastion-faq" target="_blank">Docs: Bastion routing restrictions</a>
            </div>
            <div class="tip-card">
                <h4>Why RFC1918 Aggregates Are Not Enough</h4>
                <p>Routes for <code>10.0.0.0/8</code>, <code>172.16.0.0/12</code>, and <code>192.168.0.0/16</code> cover RFC1918, but more-specific VNet/peering routes still win. Add explicit prefixes for inspected destinations, including any non-RFC1918 ranges. An <code>Internet</code> next hop selects a route; it does <strong>not</strong> provide SNAT — workloads still need a supported explicit outbound method.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#default-route" target="_blank">Docs: Default routes</a>
            </div>
        </div>

        <div class="callout callout-info" style="margin-top: 1rem;">
            <div><strong>Summary:</strong> For centralized inspection, combine the intended default route with explicit destination prefixes, supported subnet policies, peering flags, and symmetric return paths. GatewaySubnet can use inspected Spoke CIDRs → NVA with propagation enabled; never apply the workload default route there. Test effective routes and connectivity for each flow.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/firewall/tutorial-firewall-deploy-portal#create-a-default-route" target="_blank">Docs: Create a default route (Firewall tutorial)</a></div>
        </div>
    </section>
<section class="section" id="vpn-gateway">
        <div class="section-header">
            <h2>VPN Gateway — SKU Comparison</h2>
            <span class="section-desc">VpnGw1-5 non-AZ SKUs unavailable for new gateways since Nov 1, 2025</span>
        </div>

        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>SKU</th>
                        <th>Generation</th>
                        <th>Aggregate Throughput Benchmark</th>
                        <th>S2S / VNet-to-VNet Tunnels</th>
                        <th>P2S (IKEv2 / OpenVPN)</th>
                        <th>BGP</th>
                        <th>AZ-Supported</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td><strong>VpnGw1AZ</strong></td><td>Gen1</td><td>650 Mbps</td><td>30</td><td>250</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>VpnGw2AZ</strong></td><td>Gen1 / Gen2</td><td>1 Gbps / 1.25 Gbps</td><td>30</td><td>500</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>VpnGw3AZ</strong></td><td>Gen1 / Gen2</td><td>1.25 Gbps / 2.5 Gbps</td><td>30</td><td>1,000</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>VpnGw4AZ</strong></td><td>Gen2</td><td>5 Gbps</td><td>100</td><td>5,000</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>VpnGw5AZ</strong></td><td>Gen2</td><td>10 Gbps</td><td>100</td><td>10,000</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                </tbody>
            </table>
        </div>

        <div class="callout callout-info">
            <div>Values are aggregate benchmarks across S2S and P2S connections, not guaranteed per tunnel. Beyond <strong>100 S2S tunnels</strong>, use <strong>Azure Virtual WAN</strong>. Existing VpnGw1-5 non-AZ gateways are scheduled for deprecation after September 2026; Microsoft recommends upgrading manually to the corresponding AZ-supported SKU.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/vpn-gateway/about-gateway-skus" target="_blank">Docs: VPN Gateway SKUs</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/vpn-gateway/gateway-sku-consolidation" target="_blank">Docs: SKU consolidation (AZ migration)</a></div>
        </div>

        <div class="callout callout-info">
            <div><strong>P2S authentication:</strong> Microsoft Entra ID authentication (including Conditional Access/MFA) requires <strong>OpenVPN and the Azure VPN Client</strong>; it is not available with IKEv2 or SSTP. The table lists production AZ-supported SKUs, not the limited Basic dev/test SKU. AZ support is a capability: select a zone-redundant deployment where available.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-about#authentication" target="_blank">Docs: P2S protocols and authentication</a></div>
        </div>
    </section>
<section class="section" id="expressroute">
        <div class="section-header">
            <h2>ExpressRoute — Components & SKUs</h2>
            <span class="section-desc">Private connectivity from on-premises to Azure</span>
        </div>

        <h3 style="margin: 0 0 1rem; font-size: 1.1rem;">The 3 Building Blocks</h3>
        <div class="tips-grid">
            <div class="tip-card">
                <h4>1️⃣ ExpressRoute Circuit</h4>
                <p>A logical connection between your on-premises network and Microsoft's edge, provisioned through a <strong>connectivity provider</strong> at a peering location. Defined by a bandwidth tier (50 Mbps to 100 Gbps with ExpressRoute Direct) and a SKU (Local, Standard, Premium).</p>
                <p style="margin-top: 0.5rem;"><strong>Peering types:</strong></p>
                <ul style="margin: 0.3rem 0 0 1.2rem;">
                    <li><strong>Private Peering</strong> — access to Azure VNets (IaaS/PaaS via private IPs)</li>
                    <li><strong>Microsoft Peering</strong> — access to Microsoft 365, Azure PaaS public endpoints</li>
                </ul>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/expressroute/expressroute-circuit-peerings" target="_blank">Docs: Circuits and peering</a>
            </div>
            <div class="tip-card">
                <h4>2️⃣ ExpressRoute Gateway</h4>
                <p>A virtual network gateway deployed in the <strong>GatewaySubnet</strong> of your Hub VNet. It terminates the ExpressRoute connection on the Azure side. Can coexist with a VPN Gateway in the same GatewaySubnet for redundancy.</p>
                <p style="margin-top: 0.5rem;">Gateway SKU determines throughput, number of circuits, and VM connections (see table below).</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/expressroute/expressroute-about-virtual-network-gateways" target="_blank">Docs: ExpressRoute virtual network gateways</a>
            </div>
            <div class="tip-card">
                <h4>3️⃣ Connection</h4>
                <p>The <strong>link between the Gateway and the Circuit</strong>. A single circuit can be connected to gateways in multiple VNets (up to the SKU limit). A single gateway can connect to multiple circuits. Each connection represents one logical link.</p>
                <p style="margin-top: 0.5rem;">In Terraform: <code>azurerm_express_route_circuit</code> → <code>azurerm_virtual_network_gateway_connection</code> → <code>azurerm_virtual_network_gateway</code></p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/expressroute/expressroute-howto-linkvnet-arm" target="_blank">Docs: Link a VNet to an ExpressRoute circuit</a>
            </div>
        </div>

        <h3 style="margin: 2rem 0 1rem; font-size: 1.1rem;">Circuit SKUs</h3>
        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Circuit SKU</th>
                        <th>Region Scope</th>
                        <th>Global Reach</th>
                        <th>Data Plan</th>
                        <th>Routes (Private Peering)</th>
                        <th>VNet Links</th>
                        <th>Use Case</th>
                        <th>Docs</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td><strong>Local</strong></td><td>Designated one or two Azure regions near the peering location</td><td><span class="tag tag-no">✗</span></td><td>Unlimited (included)</td><td>4,000</td><td>10</td><td>Nearby regions, data-heavy</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/expressroute/expressroute-faqs#expressroute-local" target="_blank">Docs</a></td></tr>
                    <tr><td><strong>Standard</strong></td><td>Same geopolitical region</td><td><span class="tag tag-yes">✓</span> within that geography, at supported locations</td><td>Metered or Unlimited</td><td>4,000</td><td>10</td><td>Multi-region, same geography</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/expressroute/expressroute-introduction" target="_blank">Docs</a></td></tr>
                    <tr><td><strong>Premium</strong></td><td>Global within the same Azure cloud</td><td><span class="tag tag-yes">✓</span> across geographies, at supported locations</td><td>Metered or Unlimited</td><td>10,000</td><td>20–100 (bandwidth-dependent)</td><td>Global enterprise, cross-geo</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/expressroute/expressroute-faqs#expressroute-premium" target="_blank">Docs</a></td></tr>
                </tbody>
            </table>
        </div>

        <div class="callout callout-info">
            <div><strong>Premium connection limits depend on circuit bandwidth:</strong> 50 Mbps → 20; 100/200 Mbps → 25; 500 Mbps → 40; 1 Gbps → 50; 2 Gbps → 60; 5 Gbps → 75; 10/40/100 Gbps → 100. <strong>Global Reach connections share this quota with VNet connections.</strong> Global Reach connects on-premises networks through circuits; crossing geopolitical regions requires Premium on both circuits.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/expressroute/expressroute-faqs" target="_blank">Docs: Connection limits and Global Reach FAQ</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/expressroute/expressroute-global-reach" target="_blank">Docs: Global Reach locations</a></div>
        </div>

        <h3 style="margin: 1.5rem 0 1rem; font-size: 1.1rem;">Gateway SKUs</h3>
        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Gateway SKU</th>
                        <th>Estimated Max Throughput</th>
                        <th>Max Circuits</th>
                        <th>Supported Workloads</th>
                        <th>FastPath</th>
                        <th>Zone-Redundant</th>
                        <th>Use Case</th>
                        <th>Docs</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td><strong>ErGw1Az</strong></td><td>1 Gbps</td><td>4</td><td>2,000</td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td><td>Dev/test, small workloads</td>
                        <td rowspan="4"><a class="doc" href="https://learn.microsoft.com/en-us/azure/expressroute/expressroute-about-virtual-network-gateways#gateway-skus" target="_blank">Docs</a></td></tr>
                    <tr><td><strong>ErGw2Az</strong></td><td>2 Gbps</td><td>8</td><td>4,500</td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td><td>Moderate workloads</td></tr>
                    <tr><td><strong>ErGw3Az</strong></td><td>10 Gbps</td><td>16</td><td>11,000</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td><td>Production, enterprise</td></tr>
                    <tr><td><strong>ErGwScale</strong></td><td>1–40 Gbps</td><td>4–16</td><td>Up to 50,000</td><td><span class="tag tag-yes">✓ (minimum ≥10 units)</span></td><td><span class="tag tag-yes">✓</span></td><td>Large scale, auto-scaling</td></tr>
                </tbody>
            </table>
        </div>

        <div class="callout callout-info">
            <div>
                <strong>FastPath</strong> bypasses the gateway for supported data-plane traffic, sending it directly to VMs for lower latency. Available on ErGw3Az and ErGwScale (configured minimum ≥10 scale units); the gateway is still required for route exchange and unsupported FastPath flows.
                <strong>ErGwScale</strong> supports fixed capacity from 1 to 40 units, or autoscaling with a minimum of 2 units and a maximum up to 40. Scaling can take up to 30 minutes. The workload count includes VMs, private endpoints, NVAs, and VNet-injected PaaS backends that communicate through the gateway.
                <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/expressroute/about-fastpath" target="_blank">Docs: FastPath</a>
                · <a class="doc" href="https://learn.microsoft.com/en-us/azure/expressroute/scalable-gateway" target="_blank">Docs: Scalable Gateway</a>
            </div>
        </div>

        <div class="callout callout-warn">
            <div>
                <strong>Circuit bandwidth ≠ Gateway throughput.</strong> A 10 Gbps circuit does not give an ErGw1Az gateway 10 Gbps of capacity: its estimated throughput is 1 Gbps. Size the gateway for the aggregate traffic that actually traverses it; FastPath traffic bypasses its data plane. Benchmark values depend on traffic patterns.
                <br>ExpressRoute circuits are <strong>billed independently</strong> from the gateway — you pay for both the circuit (provider + Microsoft port fee) and the gateway compute.
                <br><strong>Private does not mean encrypted:</strong> ExpressRoute traffic is not encrypted by default. Use application TLS or IPsec for end-to-end encryption; MACsec protects the physical ExpressRoute Direct links, not the complete application path.
                <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/expressroute/plan-manage-cost" target="_blank">Docs: Plan and manage ExpressRoute costs</a>
                · <a class="doc" href="https://learn.microsoft.com/en-us/azure/expressroute/expressroute-about-encryption" target="_blank">Docs: ExpressRoute encryption</a>
            </div>
        </div>

    </section>
<section class="section" id="private-endpoint">
        <div class="section-header">
            <h2>Private Endpoint vs Service Endpoint</h2>
            <span class="section-desc">When to use which</span>
        </div>

        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Criteria</th>
                        <th>Service Endpoint</th>
                        <th>Private Endpoint</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td><strong>IP Type</strong></td><td>Public IP of the service</td><td>One or more private IPs in your VNet, depending on the service and configuration</td></tr>
                    <tr><td><strong>Granularity</strong></td><td>Subnet level</td><td>Resource level (NIC)</td></tr>
                    <tr><td><strong>Isolation</strong></td><td>Service firewall restricts allowed subnets</td><td>Private path; disable public network access separately</td></tr>
                    <tr><td><strong>DNS</strong></td><td>Public DNS resolves the service endpoint</td><td>FQDN must resolve to the PE IP via Private DNS Zone or custom DNS</td></tr>
                    <tr><td><strong>On-Premises Access</strong></td><td><span class="tag tag-no">No</span></td><td><span class="tag tag-yes">Yes</span> (via VPN/ExpressRoute)</td></tr>
                    <tr><td><strong>Cross-Region</strong></td><td>Service-dependent; Storage supports <code>Microsoft.Storage.Global</code>, while SQL service endpoints are regional</td><td><span class="tag tag-yes">Yes</span> (the PE is in the VNet's region; the target service can be elsewhere)</td></tr>
                    <tr><td><strong>NSG / UDR enforcement</strong></td><td>Subnet NSGs apply; service endpoint routes take precedence over matching UDR/BGP routes</td><td>Enable private endpoint network policies on the hosting subnet for NSGs and/or UDRs</td></tr>
                    <tr><td><strong>Cost</strong></td><td><span class="tag tag-yes">Free</span></td><td><span class="tag tag-orange">Endpoint hours + processed data</span></td></tr>
                    <tr><td><strong>Complexity</strong></td><td>Simple</td><td>Medium (DNS, approval, access controls)</td></tr>
                    <tr><td><strong>Recommendation</strong></td><td>Subnet-based service firewall access without private IPs or extra endpoint cost</td><td><strong>Private IP access, hybrid connectivity, and resource-level isolation</strong></td></tr>
                </tbody>
            </table>
        </div>

        <div style="text-align: right; margin: -1rem 0 1rem;">
            <a class="doc" href="https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview" target="_blank">Private Endpoint overview</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview" target="_blank">Service Endpoint overview</a>
        </div>

        <h3 style="margin: 1.5rem 0 1rem; font-size: 1.1rem;">Per-Service Support</h3>
        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Azure Service</th>
                        <th>Service Endpoint</th>
                        <th>Private Endpoint</th>
                        <th>Example Private DNS Zone (public Azure)</th>
                        <th>Docs</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td>Azure Storage (Blob/File/Queue/Table)</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td><td><code>privatelink.blob.core.windows.net</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/storage/common/storage-private-endpoints" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure SQL Database</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td><td><code>privatelink.database.windows.net</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-sql/database/private-endpoint-overview" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Cosmos DB (DNS example: NoSQL API)</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td><td><code>privatelink.documents.azure.com</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-configure-private-endpoints" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Key Vault</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td><td><code>privatelink.vaultcore.azure.net</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/key-vault/general/private-link-service" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Container Registry (Premium)</td><td><span class="tag tag-partial">Preview</span></td><td><span class="tag tag-yes">✓</span></td><td><code>privatelink.azurecr.io</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/container-registry/container-registry-private-endpoints" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Event Hubs (not Basic)</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td><td><code>privatelink.servicebus.windows.net</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/event-hubs/private-link-service" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Service Bus (Premium)</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td><td><code>privatelink.servicebus.windows.net</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/service-bus-messaging/private-link-service" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure App Service</td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td><td><code>privatelink.azurewebsites.net</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/app-service/overview-private-endpoint" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Database for PostgreSQL Flexible Server</td><td><span class="tag tag-no">✗</span> (VNet integration is a different mode)</td><td><span class="tag tag-yes">✓</span> (eligible public-access servers)</td><td><code>privatelink.postgres.database.azure.com</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/postgresql/network/concepts-networking-private-link" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Database for MySQL Flexible Server</td><td><span class="tag tag-no">✗</span> (VNet integration is a different mode)</td><td><span class="tag tag-yes">✓</span> (public-access mode)</td><td><code>privatelink.mysql.database.azure.com</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-networking-private-link" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Synapse Analytics</td><td><span class="tag tag-yes">✓</span> dedicated SQL pools</td><td><span class="tag tag-yes">✓</span></td><td><code>privatelink.sql.azuresynapse.net</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/synapse-analytics/security/how-to-connect-to-workspace-from-restricted-network" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Monitor (Log Analytics)</td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td><td><code>privatelink.monitor.azure.com</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/private-link-security" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Machine Learning</td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td><td><code>privatelink.api.azureml.ms</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/machine-learning/how-to-configure-private-link" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Data Factory</td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td><td><code>privatelink.datafactory.azure.net</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure OpenAI / Foundry Tools (Cognitive Services)</td><td><span class="tag tag-yes">✓</span> <code>Microsoft.CognitiveServices</code></td><td><span class="tag tag-yes">✓</span></td><td><code>privatelink.openai.azure.com</code><br><code>privatelink.cognitiveservices.azure.com</code><br><code>privatelink.services.ai.azure.com</code> (endpoint-dependent)</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-virtual-networks#use-private-endpoints" target="_blank">Docs</a></td></tr>
                    <tr><td>Azure Backup</td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td><td><code>privatelink.{region}.backup.windowsazure.com</code></td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/backup/private-endpoints" target="_blank">Docs</a></td></tr>
                </tbody>
            </table>
        </div>

        <div style="text-align: right; margin-top: -1rem;">
            <a class="doc" href="https://learn.microsoft.com/en-us/azure/private-link/availability" target="_blank">Full list: Private Link availability by service</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns" target="_blank">Complete DNS zones by service/subresource</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/container-registry/container-registry-vnet" target="_blank">ACR service endpoint limitations</a>
        </div>

        <div class="tips-grid" style="margin-top: 1rem;">
            <div class="tip-card">
                <h4>Explicit PE network policies</h4>
                <p>Private endpoint network policies are disabled by default. Enable NSG support, route-table support, or both on the PE subnet; the setting affects every private endpoint in that subnet. To override a PE's <code>/32</code> route, enable route-table policies and use a matching UDR prefix at least as specific as the containing VNet address space. A <code>0.0.0.0/0</code> route alone does not override it.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/private-link/disable-private-endpoint-network-policy" target="_blank">Docs: PE network policies and routing</a>
            </div>
            <div class="tip-card">
                <h4>DNS is part of the private path</h4>
                <p>The table gives examples, not complete zone lists. Storage uses separate endpoints/zones for Blob, File, Queue, Table, and DFS; ADLS Gen2 commonly needs both Blob and DFS. Other services (including Monitor and Machine Learning) need multiple zones. Link the required zones to client/resolver VNets. For on-premises clients, conditionally forward the service's <strong>public DNS zone</strong> (for example, <code>database.windows.net</code>) to an Azure DNS Private Resolver inbound endpoint or DNS forwarder, not just its <code>privatelink</code> zone.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns-integration" target="_blank">Docs: Private endpoint DNS integration</a>
            </div>
        </div>
    </section>
<section class="section" id="outbound">
        <div class="section-header">
            <h2>Outbound Internet — NAT Gateway & Options</h2>
            <span class="section-desc">How VMs and services reach the internet, and how to control it</span>
        </div>

        <h3 style="margin: 0 0 1rem; font-size: 1.1rem;">Outbound Methods Comparison</h3>
        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Method</th>
                        <th>Predictable IP</th>
                        <th>Scale (SNAT ports)</th>
                        <th>Cost</th>
                        <th>Use Case</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td><strong>NAT Gateway</strong></td>
                        <td><span class="tag tag-yes">✓</span> static IPs/prefixes</td>
                        <td><span class="tag tag-yes">64,512 per IP</span> (&gt;1M total)</td>
                        <td>Hourly + processed data</td>
                        <td><strong>Recommended for most VM subnets;</strong> StandardV2 adds zone redundancy and IPv6</td>
                    </tr>
                    <tr>
                        <td><strong>Azure Firewall (routed egress)</strong></td>
                        <td><span class="tag tag-yes">✓</span> Firewall PIP(s)</td>
                        <td><span class="tag tag-yes">2,496 per PIP per backend instance</span> (minimum two instances)</td>
                        <td>Deployment + processed data; SKU/region-dependent</td>
                        <td>Centralized egress with L3-L7 filtering + FQDN rules</td>
                    </tr>
                    <tr>
                        <td><strong>Load Balancer outbound rules</strong></td>
                        <td><span class="tag tag-yes">✓</span> LB frontend IPs</td>
                        <td><span class="tag tag-partial">Configurable per rule</span></td>
                        <td>LB cost</td>
                        <td>When LB is already deployed and simple egress is sufficient</td>
                    </tr>
                    <tr>
                        <td><strong>Instance-level Public IP</strong></td>
                        <td><span class="tag tag-yes">✓</span> per VM</td>
                        <td><span class="tag tag-partial">64k per VM</span></td>
                        <td>PIP cost per VM</td>
                        <td>Individual VMs needing a dedicated outbound identity</td>
                    </tr>
                    <tr>
                        <td><strong>Default outbound access</strong></td>
                        <td><span class="tag tag-no">✗</span> Random IP</td>
                        <td><span class="tag tag-no">Limited</span></td>
                        <td>Free</td>
                        <td><strong>Implicit and non-deterministic.</strong> New VNets are private by default with post-March 31, 2026 APIs</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <div style="text-align: right; margin-top: -1rem; margin-bottom: 1rem;">
            <a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access" target="_blank">Docs: Default outbound access</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview" target="_blank">Docs: NAT Gateway overview</a>
        </div>

        <h3 style="margin: 2rem 0 1rem; font-size: 1.1rem;">NAT Gateway — Key Facts</h3>
        <div class="tips-grid">
            <div class="tip-card">
                <h4>Subnet-level association</h4>
                <p>NAT Gateway is assigned per subnet and takes precedence over Load Balancer outbound rules, instance-level public IPs, and default outbound access for new internet-bound connections from that subnet. On <code>AzureFirewallSubnet</code>, it also provides SNAT instead of the Firewall's public IPs. It does not bypass routing: a <code>0.0.0.0/0</code> UDR to an NVA or virtual network gateway overrides direct NAT Gateway egress.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-resource" target="_blank">Docs: NAT Gateway resource</a>
            </div>
            <div class="tip-card">
                <h4>Shared SNAT inventory</h4>
                <p>Each public IP provides <strong>64,512 SNAT ports</strong>. Standard supports up to 16 IPv4 addresses; StandardV2 supports up to 16 IPv4 and 16 IPv6 addresses. The inventory is shared by every attached subnet and scales beyond one million ports per IP family.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-resource#snat-ports" target="_blank">Docs: NAT Gateway SNAT ports</a>
            </div>
            <div class="tip-card">
                <h4>Lower SNAT exhaustion risk</h4>
                <p>Dynamic, on-demand allocation avoids per-VM preallocation but does not make exhaustion impossible. Both SKUs support 50,000 concurrent connections to the same destination per public IP and two million active connections per gateway.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-resource#performance" target="_blank">Docs: NAT Gateway connection limits</a>
            </div>
            <div class="tip-card">
                <h4>StandardV2</h4>
                <p>StandardV2 is zone-redundant and supports IPv4, IPv6, NAT64, flow logs, up to <strong>100 Gbps</strong>, and 10 million packets per second. It requires StandardV2 public IPs/prefixes and can't be upgraded in place from Standard. <strong>NAT64 requires a separately deployed DNS64 solution</strong>; check current regional availability before deployment.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview#standardv2-sku" target="_blank">Docs: StandardV2 SKU</a>
            </div>
            <div class="tip-card">
                <h4>Outbound-only</h4>
                <p>NAT Gateway provides <strong>outbound and return traffic only</strong>. It does not allow unsolicited inbound connections. For inbound, use Load Balancer, Application Gateway, or instance-level PIPs.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview" target="_blank">Docs: NAT Gateway overview</a>
            </div>
        </div>

        <div class="callout callout-info">
            <div><strong>Recommended pattern in hub-and-spoke:</strong> With a workload route <code>0.0.0.0/0 → NVA/Firewall</code>, internet traffic goes through the Firewall for centralized filtering and logging. For internet egress directly from Azure, use <strong>NAT Gateway on AzureFirewallSubnet</strong> or the Firewall's own PIPs. Use <strong>StandardV2 NAT Gateway with a zone-redundant firewall</strong> to avoid a single-zone outbound dependency. This differs from Azure Firewall's forced-tunneling mode, which routes internet traffic onward to an upstream/on-premises gateway. For spokes with <code>0.0.0.0/0 → Internet</code>, attach NAT Gateway directly to the workload subnet.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/firewall/integrate-with-nat-gateway" target="_blank">Docs: NAT Gateway with Azure Firewall</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/firewall/forced-tunneling" target="_blank">Docs: Firewall forced tunneling</a></div>
        </div>

        <div class="callout callout-warn">
            <div><strong>New VNets are private by default with API versions released after March 31, 2026.</strong> Their VM subnets need an explicit outbound method to reach public endpoints. Existing VNets are unchanged, and older API versions can still create nonprivate subnets, but implicit default outbound access should not be relied on. Set <code>defaultOutboundAccess = false</code> explicitly and use NAT Gateway, Load Balancer outbound rules, a public IP, or a routed firewall/NVA. Stop/deallocate and restart existing VMs to remove their assigned default outbound IPs after making a subnet private; explicit egress alone does not remove that assignment.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access" target="_blank">Docs: Default outbound access</a></div>
        </div>
    </section>
<section class="section" id="dns">
        <div class="section-header">
            <h2>DNS — Best Practices</h2>
        </div>

        <div class="tips-grid">
            <div class="tip-card">
                <h4>Centralized Private DNS Zones</h4>
                <p>For a shared namespace, centralize Private DNS Zones in the <strong>Hub/Connectivity subscription</strong> and link the VNets that need resolution. Avoid duplicate same-name zones within that resolution architecture; isolated environments can intentionally use separate zones.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/private-link-and-dns-integration-at-scale" target="_blank">Docs: Private Link and DNS integration at scale</a>
            </div>
            <div class="tip-card">
                <h4>Conditional Forwarders</h4>
                <p>Use <strong>Azure Private DNS Resolver</strong> to resolve Azure names from on-premises, and on-premises names from Azure. No more custom DNS VMs needed.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview" target="_blank">Docs: Private DNS Resolver overview</a>
            </div>
            <div class="tip-card">
                <h4>DNS Private Resolver — Architecture</h4>
                <p>Deploy the Resolver in the hub/connectivity VNet or a shared-services VNet. Each inbound or outbound endpoint needs its own dedicated, <code>Microsoft.Network/dnsResolvers</code>-delegated subnet sized /28 to /24. Link the inbound endpoint's VNet to Private DNS Zones that it must resolve.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview" target="_blank">Docs: Private DNS Resolver overview</a>
            </div>
            <div class="tip-card">
                <h4>Distributed vs Centralized DNS</h4>
                <p><strong>Distributed:</strong> spokes keep Azure-provided DNS and link to a forwarding ruleset. <strong>Centralized:</strong> spokes use the hub inbound endpoint as custom DNS, while zones and the optional ruleset link to the hub. Never link a ruleset back to the resolver VNet when one of its rules targets that VNet's inbound endpoint; this creates a loop.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/dns/private-resolver-architecture" target="_blank">Docs: Resolver architecture</a>
            </div>
            <div class="tip-card">
                <h4>Naming Convention</h4>
                <p>Use the <strong>service-specific zone names</strong> from the Private Endpoint DNS table; many use <code>privatelink</code>, but the exact name varies by service, region, and cloud. Use private DNS zone groups to manage endpoint records.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns" target="_blank">Docs: Private Endpoint DNS configuration</a>
            </div>
            <div class="tip-card">
                <h4>Auto-registration</h4>
                <p>DNS auto-registration only works for VMs. A VNet can only have auto-registration enabled for <strong>one</strong> Private DNS Zone (but a zone supports up to 100 VNets with auto-registration). Use it in the Shared Services Spoke for shared VMs.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/dns/private-dns-autoregistration" target="_blank">Docs: Auto-registration feature</a>
            </div>
            <div class="tip-card">
                <h4>Split-Brain DNS</h4>
                <p>Creating a Private Endpoint does <strong>not</strong> disable the service's public network access. Disable it or restrict the service firewall separately. A linked Private DNS Zone steers matching FQDNs to the PE; other clients can still resolve the public endpoint when it remains enabled.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns-integration#on-premises-workloads-using-a-dns-forwarder" target="_blank">Docs: DNS for on-premises workloads</a>
            </div>
            <div class="tip-card">
                <h4>NXDOMAIN Fallback</h4>
                <p>A linked Private Link zone is authoritative: a missing record returns <code>NXDOMAIN</code> instead of resolving publicly. When public fallback is intended, enable <code>NxDomainRedirect</code> on the zone's VNet link. DNS fallback does not bypass the service's public-access controls.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/dns/private-dns-fallback" target="_blank">Docs: Fallback to internet</a>
            </div>
            <div class="tip-card">
                <h4>Resolver forwarding failover</h4>
                <p>A forwarding rule tries its next DNS server when the first does not respond; it is not a fallback for a valid negative answer. Do not use <code>168.63.129.16</code> as a rule destination. Forward on-premises Azure service queries to a reachable inbound endpoint, using the service's public DNS namespace.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/dns/private-resolver-endpoints-rulesets" target="_blank">Docs: Resolver endpoints and rulesets</a>
            </div>
            <div class="tip-card">
                <h4>Public DNS integrity</h4>
                <p>Azure Public DNS supports <strong>DNSSEC zone signing</strong>. Publish the delegation signer (DS) record in the parent zone to establish the chain of trust; signing alone is not enough for validating resolvers to trust the zone.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/dns/dnssec" target="_blank">Docs: DNSSEC overview</a>
            </div>
            <div class="tip-card">
                <h4>DNS resolver policy</h4>
                <p>Filter and log public/private DNS queries with <strong>Allow, Alert, or Block</strong> rules and domain lists, including Microsoft's managed Threat Intelligence feed. Link one policy per VNet, in the same region; send DNS logs to Storage, Log Analytics, or Event Hubs. Test broad blocking rules to avoid disrupting required services.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/dns/dns-security-policy" target="_blank">Docs: DNS resolver policy</a>
            </div>
            <div class="tip-card">
                <h4>Key Zones to Know</h4>
                <p><code>privatelink.blob.core.windows.net</code><br>
                <code>privatelink.database.windows.net</code><br>
                <code>privatelink.vaultcore.azure.net</code><br>
                <code>privatelink.azurewebsites.net</code><br>
                <code>privatelink.azurecr.io</code></p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns#azure-services-dns-zone-configuration" target="_blank">Docs: Full DNS zone list</a>
            </div>
        </div>
    </section>
<section class="section" id="firewall">
        <div class="section-header">
            <h2>Azure Firewall — SKU Comparison</h2>
        </div>

        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Feature</th>
                        <th>Basic</th>
                        <th>Standard</th>
                        <th>Premium</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td><strong>Max aggregate throughput</strong></td><td>250 Mbps</td><td>30 Gbps</td><td>100 Gbps</td></tr>
                    <tr><td><strong>Max single TCP connection</strong></td><td>Up to 250 Mbps</td><td>1.5 Gbps</td><td>9 Gbps; 600 Mbps with IDPS in Alert and Deny</td></tr>
                    <tr><td><strong>Autoscaling</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Threat Intelligence</strong></td><td><span class="tag tag-partial">Alert</span></td><td><span class="tag tag-yes">Alert/Deny</span></td><td><span class="tag tag-yes">Alert/Deny</span></td></tr>
                    <tr><td><strong>FQDN Filtering (L7)</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>DNS Proxy</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Web Categories</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>TLS/SSL Inspection</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>IDPS</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓ (67k+ sigs)</span></td></tr>
                    <tr><td><strong>URL Filtering (full path)</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Availability Zones</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Use Case</strong></td><td>SMB, dev/test</td><td>Production, enterprise</td><td>Compliance (PCI, HIPAA)</td></tr>
                </tbody>
            </table>
        </div>

        <div class="callout callout-warn">
            <div>These are benchmark ceilings, not guarantees. On Premium, TLS inspection with IDPS in <strong>Alert only</strong> can reach 100 Gbps aggregate; IDPS in <strong>Alert and Deny</strong> reduces the aggregate ceiling to 22 Gbps and a single TCP connection to 600 Mbps. Standard and Premium autoscaling takes about 5–7 minutes, so performance tests should run for at least 10–15 minutes and open new connections.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/firewall/firewall-performance" target="_blank">Docs: Firewall performance</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/firewall/choose-firewall-sku" target="_blank">Docs: Choose the right SKU</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/firewall/features-by-sku" target="_blank">Docs: Features by SKU</a></div>
        </div>

        <div class="callout callout-info">
            <div><strong>Rule processing matters:</strong> Azure Firewall evaluates <strong>DNAT → network → application</strong> rules, regardless of rule collection group priorities across these rule types. Rules terminate on a match: a broad network allow can prevent the intended application-rule filtering from being evaluated. Unmatched traffic is denied.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/firewall/rule-processing" target="_blank">Docs: Firewall rule processing</a></div>
        </div>
    </section>
<section class="section" id="appgw">
        <div class="section-header">
            <h2>Application Gateway — Overview & SKUs</h2>
            <span class="section-desc">Layer 7 load balancer with optional WAF</span>
        </div>

        <div class="callout callout-warn">
            <div><strong>Application Gateway v1 SKUs retired on April 28, 2026.</strong> Migrate remaining v1 gateways to Standard_v2 or WAF_v2.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/application-gateway/v1-retirement" target="_blank">Docs: v1 retirement</a></div>
        </div>

        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Feature</th>
                        <th>Standard_v2</th>
                        <th>WAF_v2</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td><strong>Layer 7 Load Balancing</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>URL/Path-based Routing</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>SSL/TLS Termination</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Autoscaling</strong></td><td><span class="tag tag-yes">✓</span> (0–125 instances)</td><td><span class="tag tag-yes">✓</span> (0–125 instances)</td></tr>
                    <tr><td><strong>Zone Redundancy</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Static VIP</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Key Vault Integration</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Header Rewrite</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>WebSocket / HTTP/2</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Private-only (no public IP)</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Web Application Firewall</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span> (Microsoft DRS / OWASP CRS)</td></tr>
                    <tr><td><strong>Bot Protection</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Custom WAF Rules</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Use Case</strong></td><td>Internal apps, APIs, microservices</td><td>Public-facing apps, compliance</td></tr>
                </tbody>
            </table>
        </div>

        <div style="text-align: right; margin-top: -1rem; margin-bottom: 1rem;">
            <a class="doc" href="https://learn.microsoft.com/en-us/azure/application-gateway/overview-v2" target="_blank">Docs: Application Gateway v2 overview</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/application-gateway/features" target="_blank">Docs: Features</a>
        </div>

        <h3 style="margin: 1rem 0 0.8rem; font-size: 1.1rem;">Networking Requirements</h3>
        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Requirement</th>
                        <th>Details</th>
                        <th>Docs</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td><strong>Dedicated subnet</strong></td><td>Only Application Gateway resources are allowed; multiple v2 gateways can share it. A /24 is recommended for autoscaling and maintenance upgrades</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/application-gateway/configuration-infrastructure#size-of-the-subnet" target="_blank">Docs</a></td></tr>
                    <tr><td><strong>NSG</strong></td><td>Allow listener traffic and AzureLoadBalancer probes. Without network isolation, also allow GatewayManager TCP 65200–65535 and outbound Internet access; network-isolated deployments remove those management-plane requirements</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/application-gateway/configuration-infrastructure#network-security-groups" target="_blank">Docs</a></td></tr>
                    <tr><td><strong>UDR / network isolation</strong></td><td>A 0.0.0.0/0 → NVA route is supported after enabling the private deployment / network isolation feature. Without it, forced tunneling is unsupported and can break management connectivity. Private deployments require subnet delegation to Microsoft.Network/applicationGateways</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-private-deployment" target="_blank">Docs</a></td></tr>
                    <tr><td><strong>Autoscaling</strong></td><td>Minimum instances: 0–100; maximum: up to 125 (default 10). Minimum 0 means no reserved capacity, not an unavailable gateway. Size reserved capacity for demand and allow time for scale-out</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-autoscaling-zone-redundant" target="_blank">Docs</a></td></tr>
                    <tr><td><strong>Private Link</strong></td><td>Expose a gateway frontend through private endpoints in other VNets or subscriptions. This is separate from deploying a private-only frontend with network isolation</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/application-gateway/private-link" target="_blank">Docs</a></td></tr>
                </tbody>
            </table>
        </div>

        <h3 style="margin: 1rem 0 0.8rem; font-size: 1.1rem;">Key Limits (v2 SKU)</h3>
        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Resource</th>
                        <th>Limit</th>
                        <th>Notes</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td><strong>Instances (autoscaling)</strong></td><td>125</td><td>Minimum setting 0–100; maximum defaults to 10 if omitted</td></tr>
                    <tr><td><strong>HTTP Listeners</strong></td><td>200</td><td>100 active; WAF with CRS 3.1 or older is limited to 40 listeners</td></tr>
                    <tr><td><strong>Routing Rules</strong></td><td>400</td><td>Request routing rules per gateway</td></tr>
                    <tr><td><strong>Backend Pools</strong></td><td>100</td><td>Up to 1,200 backend targets per pool</td></tr>
                    <tr><td><strong>Backend HTTP Settings</strong></td><td>100</td><td>Reusable backend connection settings</td></tr>
                    <tr><td><strong>Frontend Ports</strong></td><td>100</td><td>Per gateway</td></tr>
                    <tr><td><strong>Frontend IP Configs</strong></td><td>4</td><td>1 public + 1 private (IPv4), 1 public + 1 private (IPv6)</td></tr>
                    <tr><td><strong>SSL Certificates</strong></td><td>100</td><td>One per HTTPS listener</td></tr>
                    <tr><td><strong>Rewrite Rule Sets</strong></td><td>400</td><td>Header and URL rewrite rule sets</td></tr>
                    <tr><td><strong>URL Path Map rules</strong></td><td>100</td><td>Path-based rules per URL map</td></tr>
                    <tr><td><strong>Max file upload (WAF_v2)</strong></td><td>4 GB</td><td>CRS 3.2 or DRS; configure via WAF policy (default 100 MB). Not the request-body inspection limit</td></tr>
                    <tr><td><strong>Max request body / inspection (WAF_v2)</strong></td><td>2 MB</td><td>CRS 3.2 or DRS; separate configurable size-enforcement and inspection limits, each defaulting to 128 KB. The request-size limit here excludes file uploads</td></tr>
                    <tr><td><strong>Max request size (Standard_v2)</strong></td><td>4 GB</td><td>Without WAF; do not confuse with WAF inspection capacity</td></tr>
                </tbody>
            </table>
        </div>

        <p>These resource counts apply to Standard_v2 and WAF_v2 with CRS 3.2 or DRS. WAF policies using CRS 3.1 or older also reduce several limits (including ports, routing rules, HTTP settings, and certificates) to 40; check the limits table footnotes.</p>

        <h3 style="margin: 1rem 0 0.8rem; font-size: 1.1rem;">Capacity Units (v2 SKU) — Billing, Not Hard Throughput Ceilings</h3>
        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Metric</th>
                        <th>Per Capacity Unit</th>
                        <th>Meaning</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td><strong>Persistent connections</strong></td><td>2,500</td><td>One of three dimensions used to calculate CU consumption</td></tr>
                    <tr><td><strong>Throughput</strong></td><td>1 GB/hour ≈ 2.22 Mbps</td><td>Megabits per second, not megabytes per second</td></tr>
                    <tr><td><strong>Compute</strong></td><td>1 compute unit</td><td>Depends on TLS, request size, rewrites, and WAF processing; benchmark your workload</td></tr>
                </tbody>
            </table>
        </div>

        <div style="text-align: right; margin-top: -1rem; margin-bottom: 1rem;">
            <a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-application-gateway-limits" target="_blank">Docs: Application Gateway limits</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/application-gateway/understanding-pricing" target="_blank">Docs: Capacity units and pricing</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-waf-request-size-limits" target="_blank">Docs: WAF request limits</a>
        </div>

        <p>Consumed capacity units use the <strong>highest</strong> of the three dimensions, not their sum. Each provisioned instance reserves at least 10 CU; actual utilization can exceed that. Multiplying 10 CU by 125 instances does not establish a maximum gateway throughput.</p>

        <div class="callout callout-info">
            <div><strong>Application Gateway vs Azure Firewall:</strong> AppGW is a Layer 7 reverse proxy/load balancer (HTTP/HTTPS routing, WAF, SSL offload). Azure Firewall is a Layer 3-7 stateful firewall (egress filtering, DNAT, network rules). In a hub-spoke architecture, they are <strong>complementary</strong>: Firewall for egress control in the Hub, Application Gateway for ingress in each Spoke or in a shared DMZ Spoke.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/architecture/example-scenario/gateway/firewall-application-gateway" target="_blank">Docs: Firewall and Application Gateway for virtual networks</a></div>
        </div>
    </section>
<section class="section" id="frontdoor-ddos">
        <div class="section-header">
            <h2>Azure Front Door & DDoS Protection</h2>
            <span class="section-desc">Global edge services for performance and protection</span>
        </div>

        <h3 style="margin: 0 0 1rem; font-size: 1.1rem;">Azure Front Door</h3>
        <div class="callout callout-warn">
            <div><strong>Classic migration deadlines:</strong> Azure Front Door (classic) retires on <strong>March 31, 2027</strong>; Azure CDN Standard from Microsoft (classic) retires on <strong>September 30, 2027</strong>. Classic managed certificates are no longer supported; previously renewed certificates were valid only until April 14, 2026. Use Standard/Premium or maintain your own certificate while migrating.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/frontdoor/front-door-cdn-comparison" target="_blank">Docs: Tiers and retirement dates</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/frontdoor/tier-migration" target="_blank">Docs: Migration guidance</a></div>
        </div>
        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Feature</th>
                        <th>Standard</th>
                        <th>Premium</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td><strong>Global HTTP/HTTPS Load Balancing</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>SSL Offload</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Custom Domains</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>URL Redirect / Rewrite</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Caching (CDN)</strong></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>WAF</strong></td><td><span class="tag tag-yes">✓</span> (custom rules)</td><td><span class="tag tag-yes">✓</span> (managed + custom + bot)</td></tr>
                    <tr><td><strong>Private Link origins</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Use Case</strong></td><td>Public web apps, CDN, simple WAF</td><td>Enterprise, Private Link backends, advanced WAF</td></tr>
                </tbody>
            </table>
        </div>

        <div class="callout callout-info">
            <div><strong>Front Door vs Application Gateway:</strong> Front Door operates at the <strong>global edge</strong> (anycast, multi-region routing, CDN). Application Gateway operates <strong>within a region</strong> (L7 LB, SSL, WAF for a single VNet). For global apps, use Front Door in front and Application Gateway (or backends) per region.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/frontdoor/front-door-overview" target="_blank">Docs: Front Door overview</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/architecture/guide/networking/global-web-applications/mission-critical-global-http-ingress" target="_blank">Docs: Global HTTP ingress architecture</a></div>
        </div>

        <h3 style="margin: 2rem 0 1rem; font-size: 1.1rem;">Azure DDoS Protection</h3>
        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Feature</th>
                        <th>Infrastructure (default)</th>
                        <th>IP Protection</th>
                        <th>Network Protection</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td><strong>Layer 3/4 protection</strong></td><td><span class="tag tag-yes">✓</span> (generic)</td><td><span class="tag tag-yes">✓</span> (adaptive)</td><td><span class="tag tag-yes">✓</span> (adaptive)</td></tr>
                    <tr><td><strong>Adaptive tuning</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Metrics & alerts</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Mitigation flow logs</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Attack analytics / reports</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>DDoS Rapid Response (DRR)</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Cost protection (credit)</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>WAF discount</strong></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-no">✗</span></td><td><span class="tag tag-yes">✓</span></td></tr>
                    <tr><td><strong>Scope</strong></td><td>Azure public services (automatic)</td><td>Eligible Standard public IP</td><td>Eligible public IPs in protected VNets</td></tr>
                    <tr><td><strong>Billing model</strong></td><td><span class="tag tag-yes">Included</span></td><td>Per protected public IP</td><td>Plan includes 100 public IPs; additional IPs billed separately</td></tr>
                    <tr><td><strong>Best for</strong></td><td>Platform baseline</td><td>Small public-IP estates without plan-level extras</td><td>Shared protection plan, DRR, cost protection</td></tr>
                </tbody>
            </table>
        </div>

        <div class="callout callout-info">
            <div><strong>IP Protection vs Network Protection:</strong> Compare current regional pricing and the number of eligible public IPs rather than relying on a fixed break-even count. A Network Protection plan can cover VNets across subscriptions in the same Microsoft Entra tenant and adds <strong>DDoS Rapid Response</strong>, <strong>cost protection</strong>, and eligible <strong>Application Gateway WAF discounts</strong>. These are L3/L4 protections; use WAF for application-layer attacks.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-protection-sku-comparison" target="_blank">Docs: Tier comparison</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-protection-overview" target="_blank">Docs: DDoS Protection overview</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-pricing-guide" target="_blank">Docs: Pricing guide</a></div>
        </div>
        <div class="callout callout-info">
            <div><strong>Prevent origin bypass:</strong> For public Front Door origins, combine the <code>AzureFrontDoor.Backend</code> service tag with validation of your profile's <code>X-Azure-FDID</code> header. The service tag alone allows traffic from other Front Door profiles. With Premium, consider Private Link to supported origins and restrict their public access.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/frontdoor/origin-security" target="_blank">Docs: Secure Front Door origins</a></div>
        </div>
    </section>
<section class="section" id="ops">
        <div class="section-header">
            <h2>Ops — Day-2 Network Operations</h2>
            <span class="section-desc">Monitoring, alerting, troubleshooting, and governance baseline</span>
        </div>

        <div class="tips-grid">
            <div class="tip-card">
                <h4>Centralize diagnostics</h4>
                <p>Enable Diagnostic Settings on all critical network resources (Firewall, VPN/ER gateways, Application Gateway, Front Door, Bastion, DDoS) and send logs/metrics to Log Analytics.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/azure-monitor/platform/diagnostic-settings" target="_blank">Docs: Diagnostic settings</a>
            </div>
            <div class="tip-card">
                <h4>Keep flow visibility</h4>
                <p>Use <strong>Virtual Network Flow Logs</strong> for traffic visibility. New NSG flow logs can no longer be created, and existing NSG flow logs retire on <strong>September 30, 2027</strong>. Disable overlapping NSG flow logs when migrating to avoid duplicate records and costs; retained Storage logs are not deleted by retirement.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/network-watcher/nsg-flow-logs-migrate" target="_blank">Docs: Migrate to VNet Flow Logs</a>
            </div>
            <div class="tip-card">
                <h4>Build an alert baseline</h4>
                <p>Create alerts for tunnel down events, gateway connection failures, firewall health degradation, App Gateway unhealthy backends, and DDoS mitigation activation.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview" target="_blank">Docs: Azure Monitor alerts</a>
            </div>
            <div class="tip-card">
                <h4>Use Network Watcher tools</h4>
                <p>Standardize troubleshooting with Effective Routes, Next Hop, IP Flow Verify, Connection Troubleshoot, and Packet Capture before escalating incidents.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-overview" target="_blank">Docs: Network Watcher tools</a>
            </div>
            <div class="tip-card">
                <h4>Govern with Azure Policy</h4>
                <p>Use policy to enforce baseline controls (for example: approved regions/SKUs, mandatory diagnostic settings, restricted public exposure). Track compliance drift continuously.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/governance/policy/overview" target="_blank">Docs: Azure Policy overview</a>
            </div>
            <div class="tip-card">
                <h4>Bastion for administration</h4>
                <p>Use Bastion for VM RDP/SSH without public IPs on the VMs. Dedicated deployments need <code>AzureBastionSubnet</code> sized /26 or larger. Standard adds native-client access and host scaling; Premium adds session recording and private-only deployment.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/bastion/bastion-overview" target="_blank">Docs: Bastion overview and SKUs</a>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/bastion/configuration-settings" target="_blank">Docs: Bastion subnet requirements</a>
            </div>
            <div class="tip-card">
                <h4>Regional Layer 4 load balancing</h4>
                <p>Use <strong>Standard Load Balancer</strong> for public or internal TCP/UDP load balancing, not HTTP routing or WAF. Basic Load Balancer retired on September 30, 2025. Configure health probes, NSG rules, and an explicit outbound method separately.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview" target="_blank">Docs: Load Balancer overview</a>
            </div>
            <div class="tip-card">
                <h4>Operate with runbooks</h4>
                <p>Maintain runbooks for recurring scenarios: route leaks/asymmetry, DNS resolution failures, Private Endpoint outages, VPN/ER failover, and emergency egress controls.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/" target="_blank">Docs: Operational Excellence</a>
            </div>
        </div>

        <div class="callout callout-info">
            <div><strong>Minimum operating baseline:</strong> central logging, actionable alerts, monthly route/security review, and tested incident runbooks. Without these, even a good architecture becomes hard to operate at scale.
            <br><a class="doc" href="https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-overview" target="_blank">Docs: Network Watcher monitoring overview</a>
            · <a class="doc" href="https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/observability" target="_blank">Docs: Observability recommendations</a></div>
        </div>
    </section>
<section class="section" id="limits">
        <div class="section-header">
            <h2>Azure Network Limits & Quotas</h2>
            <span class="section-desc">The ceilings you need to know before hitting them in production</span>
        </div>

        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Resource</th>
                        <th>Default Limit</th>
                        <th>Max Limit</th>
                        <th>Scope</th>
                        <th>Docs</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td>VNets per subscription</td><td>1,000</td><td>1,000</td><td>Per region</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-resource-manager-virtual-networking-limits" target="_blank">Docs</a></td></tr>
                    <tr><td>Subnets per VNet</td><td>3,000</td><td>3,000</td><td>Per VNet</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-resource-manager-virtual-networking-limits" target="_blank">Docs</a></td></tr>
                    <tr><td>Peerings per VNet</td><td>500</td><td>1,000 (with AVNM)</td><td>Per VNet</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview" target="_blank">Docs</a></td></tr>
                    <tr><td>Private IPs per VNet</td><td>65,536</td><td>65,536</td><td>Per VNet</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-resource-manager-virtual-networking-limits" target="_blank">Docs</a></td></tr>
                    <tr><td>Public IPs (Standard) per sub</td><td>Varies by offer</td><td>Contact support</td><td>Per region</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#publicip-address" target="_blank">Docs</a></td></tr>
                    <tr><td>NSGs per subscription</td><td>5,000</td><td>5,000</td><td>Per region</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-resource-manager-virtual-networking-limits" target="_blank">Docs</a></td></tr>
                    <tr><td>Rules per NSG</td><td>2,000</td><td>2,000</td><td>Per NSG</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-resource-manager-virtual-networking-limits" target="_blank">Docs</a></td></tr>
                    <tr><td>Routes per Route Table</td><td>1,000</td><td>1,000</td><td>Per table</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-resource-manager-virtual-networking-limits" target="_blank">Docs</a></td></tr>
                    <tr><td>Route Tables per subscription</td><td>600</td><td>600</td><td>Per region</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-resource-manager-virtual-networking-limits" target="_blank">Docs</a></td></tr>
                    <tr><td>Routes advertised to Route Server</td><td>4,000</td><td>4,000</td><td>Per BGP peer</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/route-server/route-server-faq#how-is-the-4000-route-limit-calculated-on-a-bgp-peering-session-between-an-nva-and-azure-route-server" target="_blank">Docs</a></td></tr>
                    <tr><td>Private Endpoints per subscription</td><td>64,000</td><td>64,000</td><td>Per subscription</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-private-link-limits" target="_blank">Docs</a></td></tr>
                    <tr><td>Private DNS Zones per sub</td><td>1,000</td><td>1,000</td><td>Per subscription</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/dns/private-dns-privatednszone#limits" target="_blank">Docs</a></td></tr>
                    <tr><td>VNet Links per Private DNS Zone</td><td>1,000</td><td>1,000</td><td>Per zone</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/dns/private-dns-privatednszone#limits" target="_blank">Docs</a></td></tr>
                    <tr><td>DNS record sets per Private DNS Zone</td><td>25,000</td><td>25,000</td><td>Per zone (20 records per record set)</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-dns-limits" target="_blank">Docs</a></td></tr>
                    <tr><td>DNS Private Resolver queries/sec</td><td>10,000</td><td>10,000</td><td>Per endpoint</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview" target="_blank">Docs</a></td></tr>
                    <tr><td>NICs per VM</td><td>Depends on VM size</td><td>Depends on VM size</td><td>Per VM</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface-vm" target="_blank">Docs</a></td></tr>
                    <tr><td>NAT Gateway — same-destination flows</td><td>50,000</td><td>50,000</td><td>Per public IP and destination endpoint</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-resource#snat-ports" target="_blank">Docs</a></td></tr>
                    <tr><td>Standard Load Balancer rules</td><td>1,500</td><td>1,500</td><td>LB + inbound NAT rules per resource</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#standard-load-balancer" target="_blank">Docs</a></td></tr>
                    <tr><td>Application Security Groups</td><td>3,000</td><td>3,000</td><td>Per subscription, per region</td>
                        <td><a class="doc" href="https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-resource-manager-virtual-networking-limits" target="_blank">Docs</a></td></tr>
                </tbody>
            </table>
        </div>
    </section>
<section class="section" id="best-practices">
        <div class="section-header">
            <h2>Best Practices — Azure Network Architecture</h2>
        </div>

        <div class="tips-grid">
            <div class="tip-card">
                <h4>Hub-and-Spoke as Foundation</h4>
                <p>Centralize connectivity services such as Firewall, gateways, DNS, and Bastion in the hub. Put application workloads in spokes; shared services can use the hub or a dedicated spoke according to isolation and ownership needs. Segment spokes by workload, environment, and trust boundary.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke" target="_blank">Docs: Hub-spoke network topology</a>
            </div>
            <div class="tip-card">
                <h4>Size Large from Day One</h4>
                <p>Reserve non-overlapping VNet blocks with room for growth. A subnet can expand only into free contiguous address space, and attached managed services can restrict resizing. Account for service minimum sizes, autoscaling, upgrades, and Azure's reserved addresses.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/plan-for-ip-addressing" target="_blank">Docs: Plan for IP addressing</a>
            </div>
            <div class="tip-card">
                <h4>No CIDR Overlap</h4>
                <p>Plan your address space <strong>before</strong> creating the first VNet. Consider on-premises and other clouds. Overlapping CIDRs prevent direct VNet peering and create routing ambiguity.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq#can-i-peer-two-virtual-networks-that-have-matching-or-overlapping-address-ranges" target="_blank">Docs: VNet FAQ (overlapping)</a>
            </div>
            <div class="tip-card">
                <h4>NSGs for workload segmentation</h4>
                <p>Apply NSGs to workload subnets even when using a firewall. Respect managed-service requirements: NSGs are unsupported on <code>GatewaySubnet</code> and <code>AzureFirewallSubnet</code>. Check management-subnet restrictions and keep required service rules for Application Gateway and Bastion. Use Application Security Groups where supported.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview" target="_blank">Docs: NSG overview</a>
            </div>
            <div class="tip-card">
                <h4>Accelerated Networking</h4>
                <p>Enable Accelerated Networking on supported VM sizes and operating systems to reduce latency, jitter, and CPU overhead. Check the size's capability and guest-driver requirements; support and performance are not determined by vCPU count alone.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-network/accelerated-networking-overview" target="_blank">Docs: Accelerated Networking</a>
            </div>
            <div class="tip-card">
                <h4>NAT Gateway for Egress</h4>
                <p>For direct internet egress, consider NAT Gateway for predictable source IPs and dynamic SNAT allocation. Monitor connection limits: exhaustion is still possible. A 0.0.0.0/0 route to a firewall/NVA takes precedence over a NAT Gateway attached to the workload subnet.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview" target="_blank">Docs: NAT Gateway overview</a>
            </div>
            <div class="tip-card">
                <h4>Enable Network Watcher</h4>
                <p>Enable Network Watcher in every used region. Send VNet Flow Logs to Azure Storage; optionally enable <strong>Traffic Analytics</strong> for processed insights in Log Analytics. Check supported workloads and avoid overlapping NSG and VNet flow logging.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-overview" target="_blank">Docs: VNet flow logs</a>
            </div>
            <div class="tip-card">
                <h4>Naming Convention</h4>
                <p>Follow the CAF: <code>vnet-{workload}-{region}-{env}</code>, <code>snet-{purpose}</code>, <code>nsg-{subnet}</code>, <code>rt-{subnet}</code>. Consistent naming prevents production mistakes.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming" target="_blank">Docs: Naming conventions</a>
            </div>
            <div class="tip-card">
                <h4>MTU & Fragmentation</h4>
                <p>Azure MTU is <strong>1,500 bytes</strong> for inter-VNet/peering traffic. Don't rely on jumbo frames cross-VNet. Ensure firewalls don't block ICMP "Fragmentation Needed" messages.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/virtual-network/how-to-virtual-machine-mtu" target="_blank">Docs: VM MTU configuration</a>
            </div>
            <div class="tip-card">
                <h4>Availability Zones for networking</h4>
                <p>Use supported zone-redundant configurations for gateways, Firewall, Application Gateway, and Load Balancer. Verify regional and SKU support, distribute backends across zones, and test failover. Zone redundancy improves resilience but does not guarantee uninterrupted sessions or protect against a regional outage.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview" target="_blank">Docs: Availability Zones overview</a>
            </div>
            <div class="tip-card">
                <h4>Use Azure Firewall Manager</h4>
                <p>For multi-hub or multi-region deployments, centralize firewall policy management with <strong>Azure Firewall Manager</strong>. One policy, multiple firewalls. Works with both custom hubs and Virtual WAN secured hubs.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/firewall-manager/overview" target="_blank">Docs: Firewall Manager overview</a>
            </div>
            <div class="tip-card">
                <h4>Document your IP plan</h4>
                <p>Maintain a <strong>living IP address plan</strong> that covers all VNets, subnets, on-premises ranges, and reserved ranges. Review it before every new VNet or peering. Use a spreadsheet, IPAM tool, or <a href="https://learn.microsoft.com/en-us/azure/virtual-network-manager/concept-ip-address-management" target="_blank">Azure IPAM</a>.</p>
                <a class="doc-link" href="https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/plan-for-ip-addressing" target="_blank">Docs: Plan for IP addressing</a>
            </div>
        </div>
    </section>
<footer>
    <p>Azure Network Cheatsheet — cloud63.fr</p>
    <p style="margin-top: 0.5rem;">Documentation reviewed on September 21, 2026. Recommendations are not deployment requirements; limits, regional availability, and preview status can change. Check the linked <a href="https://learn.microsoft.com/en-us/azure/networking/" target="_blank">official Azure documentation</a> before deploying.</p>
    <p style="margin-top: 0.5rem; font-size: 0.75rem;">
        <a href="https://github.com/sairamvooturi06" target="_blank">GitHub</a>
        · <a href="https://www.linkedin.com/in/sairam-vooturi-89a9a478//" target="_blank">LinkedIn</a>
    </p>
</footer></main>
<script>
const q=document.getElementById('q'),count=document.getElementById('count'),secs=[...document.querySelectorAll('.section')],links=[...document.querySelectorAll('nav a')];
const items='tbody tr,.tip-card,.callout,.hub-subnet';
function show(){
 const t=q.value.toLowerCase().trim(),h=location.hash.slice(1),cur=secs.some(s=>s.id===h)?h:secs[0].id;let n=0;
 secs.forEach(s=>{let m=0;const head=s.querySelector('.section-header').textContent.toLowerCase().includes(t);
  s.querySelectorAll(items).forEach(e=>{const ok=!t||head||e.textContent.toLowerCase().includes(t);e.hidden=!ok;if(ok)m++});
  s.hidden=t?!(m||s.textContent.toLowerCase().includes(t)):s.id!==cur;if(t&&!s.hidden)n++});
 links.forEach(a=>!t&&a.hash==='#'+cur?a.setAttribute('aria-current','page'):a.removeAttribute('aria-current'));
 count.textContent=t?(n?n+(n>1?' topics match':' topic matches'):'No matches. Try a shorter term.'):'';
}
q.addEventListener('input',show);
addEventListener('hashchange',()=>{q.value='';show();const m=document.querySelector('main');scrollTo(0,innerWidth>760?0:m.offsetTop)});
show();
</script></body></html>
