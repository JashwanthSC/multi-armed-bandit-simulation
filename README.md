# Multi-Armed Bandit Simulation for Online Ad Selection

An interactive, educational, and high-performance React web application that simulates and visualizes the **Multi-Armed Bandit (MAB)** problem in the context of online advertising. 

The application compares four selection strategies in real-time, demonstrating how reinforcement learning algorithms solve the classic **exploration-exploitation dilemma** to maximize click-through rates (CTR) and minimize advertising regret.

## 🚀 Live Demo & How to Run Local Dev Server
Ensure you have [Node.js](https://nodejs.org/) installed.

1. Clone or download the project files.
2. Open your terminal in the project directory.
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the local development server:
   ```bash
   npm run dev
   ```
5. Open your browser and navigate to: **http://localhost:5173/**

---

## 🧠 Algorithms Implemented

1. **Random Selection (A/B Control)**
   * *Strategy:* Uniformly draws ads at random.
   * *Tradeoff:* 100% exploration. Serving as a benchmark, it shows what happens when you do not optimize based on historical performance. Its cumulative regret grows linearly.
   * *Formula:* $P(a_t = i) = \frac{1}{K}$

2. **Epsilon-Greedy ($\epsilon$-Greedy)**
   * *Strategy:* With probability $\epsilon$, chooses a random ad (explores). With probability $1-\epsilon$, chooses the best performing ad so far (exploits).
   * *Tradeoff:* Controlled by the $\epsilon$ parameter. Unpulled ads are optimistically initialized to encourage exploration.
   * *Formula:* 
     $$a_t = \begin{cases} \text{random ad} & \text{with probability } \epsilon \\ \arg\max_{a} \hat{Q}_t(a) & \text{with probability } 1 - \epsilon \end{cases}$$

3. **UCB1 (Upper Confidence Bound)**
   * *Strategy:* Employs "optimism in the face of uncertainty." Selects the ad that maximizes the empirical CTR plus an uncertainty bound that shrinks as the ad receives more impressions.
   * *Tradeoff:* Automatically reduces exploration as more observations are collected.
   * *Formula:* 
     $$\text{UCB}_i = \hat{\mu}_i + c \sqrt{\frac{\ln t}{N_i(t)}}$$

4. **Thompson Sampling (Posterior Sampling)**
   * *Strategy:* A Bayesian method that models each ad's CTR as a Beta distribution. Samples from each distribution and selects the ad with the highest sample. Updates Beta parameters ($\alpha$ for clicks, $\beta$ for non-clicks) after feedback.
   * *Tradeoff:* Adapts exploration naturally on an ad-by-ad basis based on individual CTR uncertainty.
   * *Formula:* 
     $$\theta_i \sim \text{Beta}(\alpha_i, \beta_i) \quad \text{where} \quad \alpha_i = \text{clicks}_i + 1, \ \beta_i = \text{impressions}_i - \text{clicks}_i + 1$$

---

## 🎨 Application Features

* **Real-time Simulation Player:** Play, pause, step-by-step iterate, and adjust playback speed dynamically (from 20ms to 1000ms per step).
* **Fast-Forward:** Instantly run the simulation to completion (up to 5,000 steps) using a non-blocking loop.
* **Interactive Analytics (Recharts):**
  * *Cumulative Regret Line Chart:* Visualizes the efficiency of each algorithm (flatter logarithmic curves indicate convergence to the optimal choice).
  * *Accumulated Clicks Line Chart:* Tracks click volume over time.
  * *CTR Estimation Accuracy Bar Chart:* Compares live estimations against true underlying CTRs.
  * *Optimal Ad Selection Area Chart:* Tracks how frequently the algorithms pull the highest-paying ad.
* **Detailed Leaderboard Table:** Tracks overall metrics per algorithm, expanding to show individual ad stats (e.g., live Thompson Beta distribution parameters $\text{Beta}(\alpha, \beta)$ and UCB indexes).
* **Ad Sandbox Configurer:** Users can modify the ground-truth CTR (from 1.0% to 30.0%) of five distinct ad card designs when the simulation is reset.
* **CSV Export:** Download the step-by-step simulation data as a `.csv` file.
* **Responsive Dark/Light Mode:** Full styling support with a modern Vercel/Stripe-like UI.

---

## 🛠️ Technology Stack
* **Framework:** React + Vite (JavaScript)
* **Styling:** Tailwind CSS v4
* **Charts:** Recharts
* **Icons:** Lucide React
