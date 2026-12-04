# Qendrim Beka

Product engineer. I ship products people use, and I measure the systems underneath them, including when the answer is no.

Final year of Computing Science at the University of Alberta. Edmonton.

[qendrimbeka.com](https://www.qendrimbeka.com) · [Résumé](https://www.qendrimbeka.com/resume/Qendrim_Beka_Resume.pdf) · [LinkedIn](https://linkedin.com/in/qendrimbeka) · [X](https://x.com/bekaqendrim)

### Products

| Product | What it is | Numbers |
|---|---|---|
| **[Koba](https://kobamoney.com)** | AI money assistant in iMessage. Co-founder and CEO. | 400 beta users across 97 groups, $50K+ tracked, 3,000 on the waitlist |
| **[Philo](https://getphiloapp.com)** | iOS thinking journal. Built alone. | 65,000 downloads, 18,000+ monthly users, 58% day-7 retention, $34K revenue with $0 on ads |
| **[Jev](https://github.com/qbeka/jev-job-search)** | Finds internships, fills the forms, sends only what you approve. | 350 applications in one day, 3 interviews that week, 1 offer |

### Questions I tested

Each project froze its test plan before the numbers came in.

| Question | Answer |
|---|---|
| Can a webhook engine take crashes without losing or doubling a delivery? <br><sub>[durable-webhook-delivery](https://github.com/qbeka/durable-webhook-delivery) · Go, PostgreSQL, TLA+</sub> | **Yes.** 0 lost or duplicated effects across 185,200 deliveries, 75 injected crashes and 5 failovers. Model checked across 9.4M states. |
| Can an adaptive controller beat the best fixed draft length in speculative decoding? <br><sub>[speculative-decoding](https://github.com/qbeka/speculative-decoding) · Python, Metal</sub> | **No.** It ran at 0.92x of the best fixed length. The engine still hit 2.27x the large model alone. |
| Can a small neural network beat the fastest numerical method on a whole portfolio? <br><sub>[neural-pricing-risk](https://github.com/qbeka/neural-pricing-risk) · PyTorch, QuantLib</sub> | **No.** A cubic grid repriced 21,000 Asian options in 11 ms, 311x faster than tuned simulation. |
| Can a learned index beat binary search without a single wrong answer? <br><sub>[adaptive-learned-index](https://github.com/qbeka/adaptive-learned-index) · C++20</sub> | **Yes.** Up to 3.1x faster at 0.021 bytes per key, 0 wrong answers across 2.03 billion fuzzed operations. |
| How fast can an order book replay in C, and still match Python exactly? <br><sub>[market-replay](https://github.com/qbeka/market-replay) · C, Python</sub> | **9.5M events/s**, 7.8x the Python reference, 0 divergences across 100,000 sanitizer fuzz cases. |

### Tools for interfaces

- **[Frame](https://github.com/qbeka/frame-studio)**: a motion editor for what happens when someone changes their mind mid-transition. [Demo](https://www.qendrimbeka.com/projects/frame/)
- **[Reel](https://github.com/qbeka/reel-studio)**: product demos a viewer can pause, take over and use. [Demo](https://www.qendrimbeka.com/projects/reel/)
- **[Contour](https://github.com/qbeka/contour-studio)**: shape a field and export a small SVG with a measured error. [Demo](https://www.qendrimbeka.com/projects/contour/index.html)
- **[Trace](https://github.com/qbeka/trace-interactions)**: replays the same actions on two builds and shrinks a failure to the few that cause it. [Demo](https://www.qendrimbeka.com/projects/trace/index.html)
- **[qendrim-ui](https://github.com/qbeka/qendrim-ui)**: React components for panels that keep working when you change your mind.
- **[Q-Fill](https://github.com/qbeka/Q-Fill-For-Gmail)** and **[skills](https://github.com/qbeka/skills)**: small tools I use every day.

### Before

Software engineer intern at BC Housing. 1st place ($4,000) at natHACKS 2024, top 3 in 23 hackathons and case competitions. YC AI Startup School 2026.
