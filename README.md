# MPLS L3VPN Inter-AS Option A

## Project Overview
Implementation of an MPLS Layer 3 VPN architecture across two autonomous systems using Huawei eNSP and Huawei VRP. The project demonstrates VPN traffic isolation, MP-BGP VPNv4, and Inter-AS Option A.

## Architecture
- **Expresso (AS 3500):** OSPF Area 0
- **Sonatel (AS 4500):** IS-IS Level 2
- **Inter-AS:** Option A using 802.1Q subinterfaces and IP connectivity between ASBR routers
- **MPLS backbone:** LDP label distribution
- **VPN routing:** VRFs, Route Distinguishers (RDs), Route Targets (RTs), and MP-BGP VPNv4

## Customer VPNs
- **UADB / ESN:** Bambey and Dakar sites
- **UGB / SNT:** Saint-Louis and Dakar sites
Each VPN uses separate routing instances to isolate customer traffic.

## Technologies
Huawei eNSP, Huawei VRP, MPLS, LDP, MP-BGP VPNv4, VRF, OSPF, IS-IS, BGP, VLAN, 802.1Q, Wireshark.

## Validation
- Successful connectivity between sites belonging to the same VPN.
- Verification of traffic isolation between different VPNs.
- Wireshark analysis of stacked MPLS labels in the provider backbone.

## Project Report
The complete report is available in French: [Project-Report-French.pdf](Project-Report-French.pdf).

## Academic Information
- **Institution:** Université Alioune Diop de Bambey (UADB)
- **Program:** Master 1 – Systèmes et Réseaux
- **Authors:** Bocar NIASSE and Mouhamadou Lamine COLY
- **Supervisor:** Mr DIEYE
- **Lab environment:** Huawei eNSP
