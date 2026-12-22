# Hey, I’m Ines

I’m based in Kigali, and I have a habit of turning “wait, what if…” into a Python project.

I like building things you can play with. I also like figuring out why a perfectly reasonable SQL join just tripled my row count.

## Got a minute? Make it rain in Kigali.

[**Open Shiftcast**](https://ines-cod.github.io/shiftcast/) · [Peek at the code](https://github.com/Ines-cod/shiftcast)

Pick a Friday in the city centre. Switch the weather from dry to heavy rain and see how many ride requests spill over capacity.

Then try to set off the alert in **Model monitor**. How far do you have to move the slider?

*The city is real. The trips and weather are simulated.*

## A few questions I’ve been chasing

- **[What ends up in the same shopping basket?](https://github.com/Ines-cod/ecommerce-analytics-pipeline)** I used PySpark to trace abandoned carts and count product pairs. [A separate grocery analysis](https://github.com/Ines-cod/market-basket-analysis) asks which pairings are more common than chance would suggest.
- **[What happens when 1,000 meters start talking?](https://github.com/Ines-cod/smart-energy-grid-monitoring-system)** Follow simulated electricity readings from an MQTT message to a dashboard.
- **[Who does a model miss?](https://github.com/Ines-cod/rwanda-poverty-classification)** An experiment with household survey data from Rwanda and the trade-offs behind a classification threshold.
- **[Can two cars share a number plate?](https://github.com/Ines-cod/fleet-hub-demo)** Yes, if you ask on different days. A tiny SQLite mystery with seven tests.

Explore the notebooks in [Statistical learning](https://github.com/Ines-cod/statistical-learning-lab) · [Regression modelling](https://github.com/Ines-cod/regression-modelling)

<details>
<summary>One more thing about that SQL join…</summary>

Before you reach for `DISTINCT`, check the keys on both sides. Three matches might be three perfectly good rows.

</details>
