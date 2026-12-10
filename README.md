# OCBC ONE — AI Financial Co-pilot

An interactive financial planning prototype that brings banking, insurance and investments together into a continuously evolving financial plan. OCBC ONE combines proactive life-event detection, deep clustering and explainable decision rules with customer-controlled permissions and human oversight.

Developed by **Team Tralalelo** from Singapore Polytechnic for the **PolyFinTech100 API Hackathon 2026**, reaching the finals of the Intelligent Banking category sponsored by OCBC.

## The concept

Financial decisions are interconnected: a new salary can change savings priorities, a holiday can create protection needs, and a first-home goal can affect investment readiness. OCBC ONE demonstrates how a financial co-pilot could coordinate these decisions instead of treating each financial product in isolation.

The prototype follows a simulated customer's financial journey and explains why a next step is suggested, what data informs it and who has the authority to approve it.

## Key features

- **Living financial plan:** banking, protection and investment views that respond to changing financial circumstances.
- **Proactive planning:** life-event scenarios that trigger relevant calculations and proposed next steps.
- **AI financial profiling:** autoencoder-based dimensionality reduction and K-means clustering to identify planning states.
- **Explainable decisions:** inspectable calculations, recommendations and decision authority.
- **Customer consent:** configurable data permissions and limits on automated actions.
- **Trust Ladder:** tiered autonomy, explicit customer confirmation and escalation to a human adviser.
- **Interactive simulation:** investment readiness checks, a ten-year simulator, actions and a financial calendar.

## Trust Ladder

AI identifies the financial context, but does not independently authorise financial actions. Deterministic planning rules and customer permissions determine how a proposed action can proceed.

| Tier | Authority | Behaviour |
| --- | --- | --- |
| 1 | ONE acts | Acts only within a saved, capped and reversible instruction. |
| 2 | You confirm | Prepares and explains the next step for customer approval. |
| 3 | A human steps in | Escalates high-impact, unfamiliar or out-of-boundary decisions to a human. |

The interface communicates these levels through decision badges, confirmation states and customer authority settings.

## AI state engine

A reproducible deep-clustering layer uses a `6 → 8 → 2 → 8 → 6` autoencoder trained on 720 seeded synthetic financial snapshots. The encoder compresses six financial features into a two-dimensional financial fingerprint, which K-means groups into three planning states:

| Planning state | Purpose |
| --- | --- |
| Buffer Building | Establish emergency liquidity first. |
| Protection Gap | Review a meaningful uncovered risk. |
| Growth Ready | Proceed to an investment suitability review. |

The exported encoder and cluster centroids run directly in the browser. As the demo customer's data changes, nearest-centroid inference updates the planning state without requiring a separate Python inference server.

### Decision architecture

```mermaid
flowchart TD
    A[Simulated financial data and life events] --> B[Customer data permissions]
    B --> C[Autoencoder]
    C --> D[Two-dimensional financial fingerprint]
    D --> E[K-means planning state]
    E --> F[Deterministic financial planning rules]
    B --> F
    F --> G[Trust Ladder and customer authority]
    G --> H[Tier 1: Within saved limits]
    G --> I[Tier 2: Customer confirmation]
    G --> J[Tier 3: Human adviser]
```

The planning state prioritises financial context; it does not itself approve a transfer, insurance purchase or investment.

## Technology stack

| Area | Technologies |
| --- | --- |
| Frontend | HTML, CSS, vanilla JavaScript |
| Local server | Node.js |
| Model training | Python, NumPy, scikit-learn |
| Financial profiling | Autoencoder, K-means clustering |
| Browser inference | Exported JSON model and JavaScript |
| Verification | Node.js syntax checks, Python compilation, demo integration test |

## Getting started

The web prototype has no external npm dependencies. Install Node.js, clone the repository and start the local server:

```bash
git clone https://github.com/jackie-lim/ocbc-one-financial-copilot.git
cd ocbc-one-financial-copilot
npm start
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173) in your browser. The trained model is included in the repository, so Python is not required to run the demo.

## Recommended demo flow

1. On first use, save the data-consent choices.
2. Open **Demo scenarios**.
3. Run **First full-time salary**, open the calculation behind the Tier 1 transfer, then choose **View AI state** to show **Buffer Building**.
4. Run **Trip to Dubai** and open **View AI state** to show the transition to **Protection Gap**. Compare Essential and Plus cover, choose Great Eastern or the other-provider route, then confirm.
5. Open **Protection** to inspect the cover decision, or **Actions & dates** to show the action beside the live month calendar.
6. Run **Planning a first home**, then open the state engine from **Investments** to show **Growth Ready** before inspecting the prepared brief and booking a dated advisor review.

The **Investments** page includes a readiness gate, preliminary planning questions and a ten-year simulator. Saving a planning amount does not move money or place an order.

## Reproduce the model training

The committed model is ready to use; Python is not required to run the web app. To reproduce it:

```bash
python -m pip install -r requirements-ai.txt
npm run ai:train
```

The fixed seed makes the generated dataset, encoder and clusters deterministic.

## Reset

Use **Reset Tom's journey** in Demo scenarios to restore the financial starting point while keeping data and Trust choices.

Use **Reset app and consent** under Trust controls to restore the complete first-use state.

## Verification

Run `npm run check`, `npm run ai:check` and `npm run test:demo`.

The integration check verifies the served app structure, trained model artifact, live browser inference states and exact financial transitions through all three stages.


## Repository structure

| File or directory | Purpose |
| --- | --- |
| `index.html`, `styles.css` | Responsive prototype interface |
| `app.js` | Application state, browser inference and simulated financial workflows |
| `server.mjs` | Local web server |
| `ai/train_deep_kmeans.py` | Reproducible model training |
| `ai/deep-kmeans-model.json` | Exported encoder and cluster centroids |
| `smoke-test.mjs` | Demo integration verification |
| `OCBC_ONE_Demo_Script.md` | Presentation walkthrough |
| `OCBC_ONE_QA_Cheat_Sheet.md` | Presentation reference |

## Project context and limitations

OCBC ONE is a student hackathon prototype, not an official OCBC product or a production banking service. It uses synthetic financial data and simulated financial actions. It does not execute real transactions, purchase insurance, place investment orders or provide regulated financial advice. The clustering demonstration is not evidence of real-world financial suitability or predictive performance.

**Team:** Tralalelo, Singapore Polytechnic  
**Competition:** PolyFinTech100 API Hackathon 2026 — Intelligent Banking category finalist
