# Demo Use Cases

This page provides example inputs and expected results for demonstrating the application. For model-selection options and constraint handling, see [Model selection](Model-selection).

The explanations are in English. Copyable prompts and interface labels remain in German to match the application.

## Preparing a Demonstration

The **Problembeschreibung** (“Problem Description”) form provides the natural-language source for the problem definition. A complete example should include:

- The business situation and model structure.
- The required model parameters.
- Any optional operational constraints.

The generated input form is then used to review and correct the extracted values.

> **Note on prefilled values:** Both optional constraint values and model parameters defined in `REQUIRED_FIELDS` are extracted from the free text as unconfirmed candidates. Under **Angaben zur Berechnung**, review all extracted values and confirm them using **Eingaben prüfen**. Missing or ambiguous values remain blank and can be entered manually.

The Newsvendor example below, including salvage value and a maximum order quantity, is suitable for a complete end-to-end demonstration.

## Newsvendor: Christmas Trees

### Enter in the Chatbot

> Wir verkaufen Weihnachtsbäume in einer einzigen Saison und bestellen sie einmal vor Saisonbeginn. Während der Saison können wir nicht nachbestellen. Die Nachfrage ist unsicher. Ein Baum wird für 25 € verkauft und kostet im Einkauf 10 €. Nicht verkaufte Bäume können nach der Saison noch für 3 € pro Baum verwertet werden. Wir möchten die Bestellmenge finden, mit der wir voraussichtlich den höchsten Gewinn erzielen. Zusätzlich dürfen höchstens 250 Weihnachtsbäume bestellt werden.

If clarification is requested, confirm that:

- One order is placed before the season.
- Replenishment is not possible during the season.

### Form Values

| German field label | Meaning | Input |
| --- | --- | ---: |
| Erwartete Nachfrage | Expected demand | 276 |
| Nachfragequantile | Demand quantiles | `0.1: 150; 0.5: 300; 0.9: 350` |
| Prognosezeitraum | Forecast horizon | 55 days |
| Verkaufspreis pro Baum | Selling price per tree | €25 |
| Einkaufskosten pro Baum | Purchase cost per tree | €10 |
| Restwert pro unverkauftem Baum | Salvage value per unsold tree | €3 |
| Höchstbestellmenge | Maximum order quantity | 250 trees |

### Review Before Calculating

Check that the model includes:

- Sales revenue.
- Purchase costs.
- **Salvage revenue**.
- The **maximum order quantity of 250 trees**.

### Expected Result

From the three quantiles, the application constructs a piecewise-linear demand distribution with 100 equally likely scenarios and a mean of approximately 268.75.

Without the maximum order quantity, the optimal order quantity would be approximately 323 trees. The critical ratio is:

$$
\frac{25 - 10}{25 - 3} \approx 0.68
$$

The maximum order quantity of 250 is therefore binding:

- **Recommended order quantity:** 250 trees
- **Expected profit:** €3,195.46

The entered expected demand of 276 is compared with the mean of the quantile-based distribution, and both are displayed in the result. If they differ by more than 25%, validation flags the inputs as inconsistent.

## EOQ: E-Bikes at Bike-World

### Enter in the Chatbot

> Die Bike-World GmbH verkauft ein E-Bike-Modell dauerhaft und bestellt es regelmäßig nach. Für die kommenden 365 Tage erwarten wir einen Bedarf von 1.200 E-Bikes, ungefähr gleichmäßig über die Zeit. Es gibt keine Mengenrabatte und wir planen keine Fehlbestände. Jede Bestellung verursacht feste Bestellkosten von 150 €. Die Lagerhaltung kostet 25 € pro E-Bike und Jahr. Wir möchten die Bestellmenge bestimmen, bei der die jährlichen Bestell- und Lagerhaltungskosten zusammen am geringsten sind.

If clarification is requested, confirm **regular replenishment**. Before calculating, confirm each model assumption individually on the review page.

### Form Values

| German field label | Meaning | Input |
| --- | --- | ---: |
| Erwartete Nachfrage | Expected demand | 1,200 e-bikes |
| Prognosezeitraum | Forecast horizon | 365 days |
| Bestellkosten pro Bestellung | Ordering cost per order | €150 |
| Lagerhaltungskosten pro E-Bike und Jahr | Annual holding cost per e-bike | €25 |

### Expected Result

- **Core model:** Wirtschaftliche Bestellmenge (EOQ)—Economic Order Quantity
- **Recommended order quantity:** 120 e-bikes per order
- **Annual ordering costs:** €1,500
- **Annual holding costs:** €1,500
- **Total relevant annual costs:** €3,000

## Q–R Policy: T-Shirts

### Enter in the Chatbot

> Wir verkaufen ein T-Shirt-Modell dauerhaft und bestellen regelmäßig nach. Der Lagerbestand wird laufend überwacht. Die Lieferzeit beträgt konstant drei Tage. Die Nachfrage ist unsicher: Für diese drei Tage erwarten wir 60 verkaufte T-Shirts; die Nachfragequantile sind Q10 = 51,12, Q50 = 60 und Q90 = 68,88. Wir möchten die Bestellmenge und den Meldebestand bestimmen und die jährlichen Bestell-, Lagerhaltungs- und Fehlmengenkosten minimieren. Jede Bestellung kostet 250 €, die Lagerhaltung 50 € je T-Shirt und Jahr und jede fehlende Einheit 10 €.

If clarification is requested, confirm:

- Regular replenishment.
- Continuous inventory review.

Explicitly confirm the constant lead time on the review page.

### Detailed Problem Description with Constraints

For the **Problembeschreibung** form, copy the following text in full:

> Ein Campusladen überwacht den Bestand eines T-Shirt-Modells laufend und möchte seine jährlichen Bestell-, Lagerhaltungs- und Fehlmengenkosten minimieren. Sobald die Bestandsposition den Meldebestand erreicht, wird eine feste Menge nachbestellt. Die Lieferzeit beträgt drei Tage. Für diese drei Tage erwarten wir eine Nachfrage von 60 T-Shirts; die Nachfrageprognose bezieht sich also auf einen Zeitraum von drei Tagen. Für denselben Zeitraum liegen folgende Nachfragequantile vor: 0,1 mit 51,12; 0,5 mit 60; 0,9 mit 68,88 T-Shirts. Jede Bestellung kostet 250 Euro, die Lagerhaltung 50 Euro je T-Shirt und Jahr und eine Fehlmenge 10 Euro je T-Shirt. Der Lieferant akzeptiert Bestellmengen von mindestens 250 und höchstens 300 T-Shirts. Der Meldebestand soll zwischen 60 und 80 T-Shirts liegen. Im Lager darf die konservativ gerechnete Bestandsposition aus Bestellmenge und Meldebestand zusammen höchstens 400 T-Shirts betragen.

Together with the Q–R selections described in [Model selection](Model-selection), the application should recognize the **Q–R Policy** and proceed to **Angaben zur Berechnung**.

The required fields should be prefilled from the text with the values below. All five constraints should also be preselected and populated with their numerical values. Review and confirm all extracted inputs before calculating.

### Forecast Interpretation

The source example specifies daily demand with a mean of 20 and a standard deviation of 4, together with a lead time of three days. Assuming independent daily demands:

$$
\mu_L = 3 \cdot 20 = 60
$$

$$
\sigma_L = \sqrt{3} \cdot 4 \approx 6.928
$$

For the web UI, the source’s dollar amounts are treated as consistent euro-denominated demo values without currency conversion.

The application expects demand as a forecast comprising an expected value, quantiles, and a forecast horizon. The quantiles cover the same period as the expected value—in this case, the three-day lead time.

The application derives annual demand and the lead-time demand standard deviation from these inputs:

$$
D = 60 \cdot \frac{365}{3} = 7300
$$

$$
\sigma_L \approx 6.929
$$

### Form Values

| German field label | Meaning | Input |
| --- | --- | ---: |
| Erwartete Nachfrage | Expected demand | 60 |
| Nachfragequantile | Demand quantiles | `0.1: 51.12; 0.5: 60; 0.9: 68.88` |
| Prognosezeitraum | Forecast horizon | 3 days |
| Lieferzeit | Lead time | 3 days |
| Fixe Bestellkosten | Fixed ordering cost | 250 |
| Jährliche Lagerhaltungskosten | Annual holding cost | 50 |
| Fehlmengenkosten | Shortage cost | 10 |
| Betriebliche Rahmenbedingungen berücksichtigen? | Include operational constraints? | Ja |
| Mindestbestellmenge Q | Minimum order quantity Q | 250 |
| Höchstbestellmenge Q | Maximum order quantity Q | 300 |
| Mindestmeldebestand R | Minimum reorder point R | 60 |
| Höchstmeldebestand R | Maximum reorder point R | 80 |
| Maximale Bestandsposition Q + R | Maximum inventory position Q + R | 400 |

The expected core model is **Kontinuierliche Bestandsüberprüfung (Q,R)**—Continuous Inventory Review (Q,R)—which recommends both an order quantity and a reorder point.

### Expected Result

Before integer rounding, the Cornell worked example yields approximately:

$$
Q = 274.012, \qquad R = 66.142
$$

With all five nonbinding demo constraints, the web UI produces:

- **Recommended order quantity Q:** 274 units
- **Reorder point R:** 66 units
- **Safety stock:** 6 units
- **Expected annual costs:** €14,007.86
- **Solver status:** Optimal

Like the Cornell worked example, the solver uses:

$$
F(R) = 1 - \frac{hQ}{pD}
$$

The same approximation is also given in the [LINDO chapter on the Q–R model](https://www.lindo.com/downloads/LINGO_text/Chapter17.pdf).

Because the integer search directly compares the costs for $R = 66$ and $R = 67$, its result is slightly lower than simply rounding up to $R = 67$, which yields €14,011.42.

## Related Pages

- [Model selection](Model-selection)
- [Optimization models and theory](Optimization-models-and-theory)