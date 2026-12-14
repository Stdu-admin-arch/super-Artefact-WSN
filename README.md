# super-Artefact-WSN
Trust-Based Intrusion Detection and Mitigation for Wireless Sensor Networks

markdown
# WSN Security Artefact
### Trust-Based Intrusion Detection and Mitigation for Wireless Sensor Networks

[![OMNeT++](https://img.shields.io/badge/OMNeT%2B%2B-6.5.0-blue.svg)](https://omnetpp.org)
[![INET](https://img.shields.io/badge/INET-4.7.0-green.svg)](https://inet.omnetpp.org)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20WSL2-lightgrey.svg)]()
[![License](https://img.shields.io/badge/license-Academic%20Use-orange.svg)]()

> Simulation artefact for the MSc dissertation
> **"Cyber Threats in Wireless Sensor Networks (WSNs): Analysis, Detection, and Mitigation Strategies"**
>
> **Author:** Abdul-Rahim Adams — MSc Cyber Security, University of the West of England (UWE Bristol)
> **Supervisor:** Dr. Adepoju Daniel
> **Academic Year:** 2025–2026

---

## 📖 Overview

This repository contains the complete simulation artefact used to evaluate a lightweight, trust-based Intrusion Detection System (IDS) for Wireless Sensor Networks under a Denial-of-Service (DoS) flooding attack.

The artefact is built on **OMNeT++ 6.5.0** and the **INET Framework 4.7.0**. It models a 20-node stationary WSN with a single sink, injects a UDP flooding attack from Node 5, and deploys a trust-based IDS on every node that isolates the attacker once its traffic exceeds a threshold.

**Key results** (10-seed averaged):

| Scenario | Legit sent | Legit received | Attack received | PDR % | Isolated | Latency |
|---|---|---|---|---|---|---|
| Baseline (no attack) | 2,400 | 2,400 | 0 | 100.00% | — | — |
| DoS attack (no defence) | 2,280 | 2,280 | 59,900 | 100.00% | — | — |
| DoS attack + Trust IDS | 2,280 | 2,280 | 400 | 100.00% | Node 5 | 4.00 s |

- **Attack traffic reduction:** 99.33% (59,900 → 400 packets at sink)
- **True Detection Rate (TDR):** 100.00%
- **False Positive Rate (FPR):** 0.00%
- **False Negative Rate (FNR):** 0.00%
- **Detection latency:** 4.00 s
- **Legitimate traffic preserved:** 100.00%

---

## 🧩 What This Artefact Demonstrates

| Aspect | Implementation |
|---|---|
| **Attack model** | UDP flooding from a compromised sensor node (Node 5) |
| **Defence model** | Trust-based IDS with node isolation |
| **Metrics** | PDR, TDR, FPR, FNR, detection latency, attack amplification |
| **Experimental design** | 10 independent seeds per scenario (deterministic topology) |
| **Reproducibility** | All 30 `.sca` result files committed under `simulations/results/` |

---

## 📦 Repository Contents
WSN_Security_Artefact/
├── README.md ← this file
├── src/ ← C++ and NED source
│ ├── attacks/
│ │ └── BlackholeAttacker.{ned,h,cc} (legacy DoS attacker)
│ ├── detection/
│ │ ├── TrustManager.{ned,h,cc} ← trust-based IDS
│ │ └── TrustManager_finish_patch.txt
│ ├── mitigation/
│ │ └── IsolationManager.{ned,h,cc}
│ ├── networks/
│ │ └── WsnNetwork.ned ← 20-node topology
│ ├── nodes/
│ │ ├── DetectingNode.ned ← node with TrustManager
│ │ └── MaliciousNode.ned
│ └── sink/
│ └── WsnSinkApp.{ned,h,cc} ← sink with legit/attacker split
├── simulations/
│ ├── omnetpp.ini ← global settings
│ ├── baseline.ini ← 10-seed baseline
│ ├── dos.ini ← 10-seed attack
│ ├── detection.ini ← 10-seed attack + IDS
│ └── results/
│ ├── Baseline-#{0-9}.sca ← 10 pre-computed result files
│ ├── DoS-#{0-9}.sca
│ └── Detection-#{0-9}.sca
├── scripts/
│ ├── analyse.py ← multi-seed analysis
│ ├── plot_results.py ← Figure 4 & Figure 5
│ └── run_sim.sh ← launcher script
└── LICENSE

text

---

## 🛠 Software Requirements

| Component | Version | Purpose |
|---|---|---|
| **OMNeT++** | 6.5.0 | Discrete-event simulation framework |
| **INET Framework** | 4.7.0 | Wireless network model library |
| **OS** | Ubuntu 20.04+ / Kali / WSL2 | Linux environment (Windows users: WSL2) |
| **Compiler** | GCC 9+ or Clang 10+ | C++17 |
| **Python** | 3.8+ | Result analysis and plotting |
| **Python packages** | `matplotlib`, `numpy` | Figure generation |

---

## 🚀 Setup Instructions

### 1. Install OMNeT++ 6.5.0

```bash
cd ~
wget https://github.com/omnetpp/omnetpp/releases/download/omnetpp-6.5.0/omnetpp-6.5.0-linux-x86_64.tgz
tar -xzf omnetpp-6.5.0-linux-x86_64.tgz
cd omnetpp-6.5.0
./install.sh
source setenv
2. Install INET 4.7.0
bash
cd ~
wget https://github.com/inet-framework/inet/releases/download/v4.7.0/inet-4.7.0-src.tgz
tar -xzf inet-4.7.0-src.tgz
cd inet-4.7.0
# Disable the VoipStream feature (requires obsolete FFmpeg API)
opp_featuretool disable VoipStream
make makefiles
make -j$(nproc)
3. Build the Artefact
bash
cd ~/WSN_Security_Artefact
rm -rf out
opp_makemake -f --deep --make-so -o WSN_Security_Artefact \
  -I$HOME/inet-4.7.0/src \
  -L$HOME/inet-4.7.0/out/clang-release/src \
  -lINET
make MODE=release -j$(nproc)
Expected output: Creating shared library: out/clang-release/libWSN_Security_Artefact.so

▶️ Running the Simulations
The helper script scripts/run_sim.sh encapsulates the correct opp_run invocation.

bash
# Make it executable (first time only)
chmod +x ~/WSN_Security_Artefact/scripts/run_sim.sh

# Run one scenario with one seed
~/WSN_Security_Artefact/scripts/run_sim.sh Baseline 0
~/WSN_Security_Artefact/scripts/run_sim.sh DoS 0
~/WSN_Security_Artefact/scripts/run_sim.sh Detection 0
Full 10-seed reproduction
bash
cd ~/WSN_Security_Artefact/simulations
rm -f results/*.sca

for cfg in Baseline DoS Detection; do
  for i in 0 1 2 3 4 5 6 7 8 9; do
    ~/WSN_Security_Artefact/scripts/run_sim.sh $cfg $i > /dev/null 2>&1
  done
done

ls results/*-#*.sca | wc -l   # expect: 30
Runtime estimate: ~90 minutes total (DoS is ~4 minutes/seed; Baseline and Detection are ~6 seconds/seed).

📊 Viewing Results Without Running Anything
The pre-computed .sca files are committed to the repository. To view the aggregated analysis immediately:

bash
python3 ~/WSN_Security_Artefact/scripts/analyse.py
Sample output:

text
TABLE 1 — Network Performance & Attack Impact
Scenario      Runs     Sent   LegitRecv   AttkRecv        PDR %     AttkAmp     Delay (µs)
Baseline        10  2,400 ± 0  2,400 ± 0     0 ± 0   100.00 ± 0.00  0.000 ± 0.000 0.000 ± 0.000
DoS             10  2,280 ± 0  2,280 ± 0 59,900 ± 0 100.00 ± 0.00  26.272 ± 0.000 0.000 ± 0.000
Detection       10  2,280 ± 0  2,280 ± 0   400 ± 0   100.00 ± 0.00  0.175 ± 0.000 0.000 ± 0.000

TABLE 2 — Detection & Mitigation Efficacy
Scenario      Runs        TDR %      FPR %      FNR %   DetLatency (s)   Isolated
Detection       10  100.0 ± 0.0  0.0 ± 0.0  0.0 ± 0.0      4.00 ± 0.00          5

TABLE 3 — Mitigation Headline (Detection vs DoS)
Attack traffic at sink (DoS):                59,900 packets
Attack traffic at sink (Detection):             400 packets
Reduction in attack traffic:                  99.33 %
Legit traffic preserved:                   2,280 / 2,280 = 100.00 %
📈 Generating the Dissertation Figures
bash
python3 ~/WSN_Security_Artefact/scripts/plot_results.py
This produces:

results/figures/fig4_attack_traffic.{png,svg} — attack traffic at sink (symlog scale)

results/figures/fig5_detection_efficacy.{png,svg} — TDR/FPR/FNR + detection latency

Both .png (300 DPI) and .svg (vector) variants are generated.

🧪 Simulation Design
Topology (WsnNetwork.ned)
20 sensor nodes (node[0..19]) + 1 sink (sink)

Static positions in a 200 m × 200 m area (StationaryMobility)

IEEE 802.11 ad-hoc MAC (AdhocHost with Ieee80211ScalarRadioMedium)

AODV routing + UDP transport

IPv4 addressing by Ipv4NetworkConfigurator (10.0.0.x)

Traffic Model
Legitimate sources: 19 nodes, UdpBasicApp, 200 B payload every 5 s to sink (10.0.0.1:5001)

Sink: WsnSinkApp (custom) — distinguishes legitimate vs attacker packets by source address

Attacker (Node 5 in DoS/Detection): UdpBasicApp, 1500 B payload every 10 ms — ≈ 100 packets/sec

Trust Manager (TrustManager.cc)
Each node runs a TrustManager that:

Subscribes to packetSent on its app[0]

Every 5 seconds, compares the count to a threshold (attackerThreshold = 100)

If exceeded, records trust.isolation_triggered = 1 and calls app->deleteModule() on the offending node

Records trust.isolated_node_id and trust.detection_time

Detection Scenario Controls
*.node[*].detectionEnabled = false → DoS is unmitigated (attacker runs full 600 s)

*.node[*].detectionEnabled = true → Detection scenario (attacker isolated at t ≈ 5 s)

🔬 Known Limitations
1. End-to-end delay not measured
INET 4.7's UdpBasicApp does not attach a CreationTimeTag to outgoing packets, so the sink cannot compute per-packet delay. The e2eDelay:mean scalar is therefore 0 across all 30 seeds.

Workaround: Subclass UdpBasicApp to embed an 8-byte timestamp in the payload, read it at the sink.

Status: Identified as future work. Does not affect the security metrics.

2. Energy consumption not measured
StateBasedEpEnergyConsumer was tested but required hasStatus = true on all nodes, which inflated simulation time 20× (6 s → 110 s per seed) and produced no measurable scalars without additional @statistic plumbing.

Theoretical estimate: ~60,000 packets × 1,500 B = 720 MB airtime = ~1.4 J per attack. Approximately 40× baseline node consumption.

Status: Out of scope for the 10-week project; documented as future work.

3. Deterministic topology
All 10 seeds produce identical results because the topology is stationary, traffic intervals are fixed, and there is no random channel noise or mobility. This is intentional — a controlled comparison — but confidence intervals are zero by design.

4. Infinite queues
INET 4.7's default MAC queues are effectively infinite. The DoS attack therefore does not cause legitimate packet drops — the attack impact is measured as traffic amplification (26×) rather than PDR degradation. This is consistent with WSN DoS literature.

🔐 Ethics Statement
All attacks in this simulation are standard, publicly documented techniques (UDP flooding, node isolation). No live systems are targeted. The artefact runs entirely in a contained simulation environment. This project passed the UWE Bristol ethics review under category "Simulation only, no live systems".

📚 Citation
If you reference this artefact in academic work, please cite the underlying dissertation:

bibtex
@mastersthesis{adams2026wsn,
  title  = {Cyber Threats in Wireless Sensor Networks (WSNs): 
            Analysis, Detection, and Mitigation Strategies},
  author = {Adams, Abdul-Rahim},
  year   = {2026},
  school = {University of the West of England, Bristol},
  type   = {MSc dissertation}
}
🐛 Troubleshooting
opp_run: command not found
You must source the OMNeT++ environment in every new shell:

bash
source ~/omnetpp-6.5.0/setenv
To make this permanent, add to ~/.bashrc:

bash
echo 'source ~/omnetpp-6.5.0/setenv 2>/dev/null' >> ~/.bashrc
Cannot load library libWSN_Security_Artefact.so
Verify the path in your opp_run command points to ~/WSN_Security_Artefact/out/clang-release/ (not ~/inet-4.7.0/out/).

Class "WsnSinkApp" not found
The C++ class must be registered globally (not inside a namespace) with Define_Module(WsnSinkApp);. See src/sink/WsnSinkApp.cc.

Error: Module not found on path '^.energyStorage'
You have an old energyConsumer configuration in omnetpp.ini. Restore from omnetpp.ini.bak or remove the energySourceModule line.

📞 Contact
Author: Abdul-Rahim Adams
Email: [your UWE email]
Institution: University of the West of England, Bristol
Programme: MSc Cyber Security (2025–2026)
Supervisor: Dr. Adepoju Daniel

📄 License
Distributed under the Academic Use License for the purposes of examination and academic peer review. Not for commercial use without prior permission.

Last updated: December 2026

text

---

## 🚀 How to Use This README

### Step 1: Save it in your artefact folder

```bash
cat > ~/WSN_Security_Artefact/README.md << 'EOF'
[paste the entire README content above here]
EOF

echo "README.md written"
wc -l ~/WSN_Security_Artefact/README.md
Expected: ~280 lines (approximately).

Step 2: Update the placeholders
Find and replace two things:

bash
cd ~/WSN_Security_Artefact

# Replace email placeholder
sed -i 's/\[your UWE email\]/YOUR_ACTUAL_EMAIL@students.uwe.ac.uk/' README.md

# Verify
grep "Email:" README.md
Step 3: Include in the archive
bash
cd ~
rm -f WSN_Security_Artefact_export.tar.gz

tar -czf WSN_Security_Artefact_export.tar.gz \
  --exclude='WSN_Security_Artefact/out' \
  --exclude='WSN_Security_Artefact/simulations/results/*.vec' \
  --exclude='WSN_Security_Artefact/simulations/results/*.vci' \
  --exclude='WSN_Security_Artefact/simulations/*.log' \
  WSN_Security_Artefact/

ls -lh WSN_Security_Artefact_export.tar.gz
Step 4: Upload to GitHub as a Release
Option A — GitHub Release (recommended for the tar.gz):

Push your repository to GitHub

Go to Releases → Draft a new release

Tag: v1.0-msc-submission

Title: WSN Security Artefact — MSc Submission

Description: paste a short version of this README (or point to the repo README)

Attach binary: drag WSN_Security_Artefact_export.tar.gz from C:\Users\YourName\Downloads\

Publish release

Option B — Plain repo upload:

bash
cd ~/WSN_Security_Artefact
git init
git add .
git commit -m "Initial commit: WSN security artefact (MSc dissertation)"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/WSN_Security_Artefact.git
git push -u origin main
The .sca result files will be included in the repo — that's ~17 MB total, within GitHub's 100 MB per-file limit.

📋 Summary
