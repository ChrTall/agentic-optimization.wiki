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

## Multi-product Newsvendor with a Shared Purchasing Budget (Adapted from Chen and Chen, 2010)

Chen and Chen (2010) present a single-period inventory problem with four products and normally distributed demand. The objective is to maximize total expected profit subject to a shared budget constraint of $350,000. Table 1 of the article provides the product parameters, and Table 4 reports the results for the budget-constrained case.

For the prototype, the numerical monetary values are retained and interpreted in euros. The 10th, 50th, and 90th percentiles of each demand distribution are calculated from the means and standard deviations in the article. A forecast horizon of 30 days is assumed for the entire selling period.

**Initial chat input**

> „Wir verkaufen in dieser Saison vier verschiedene Produkte und wissen noch nicht, wie gut sich jedes davon verkaufen wird. Unsere Lieferanten brauchen lange für die Lieferung und haben nur begrenzte Mengen verfügbar. Deshalb müssen wir vor Saisonbeginn bestellen. Während der Saison können wir nicht nachbestellen. Für den Einkauf aller vier Produkte stehen uns insgesamt höchstens 350.000 Euro zur Verfügung. Wie viele Stück sollten wir von jedem Produkt bestellen, um insgesamt möglichst viel Gewinn zu erzielen?“

If the chat assistant asks for confirmation or additional information, confirm or complete the following business settings:

| Geschäftliche Angabe | Zu bestätigende Einstellung |
|---|---|
| Gesuchte Empfehlung | Bestellmenge bestimmen |
| Produktumfang | Für mehrere Produkte |
| Ziel | Erwarteten Gesamtgewinn maximieren |
| Beschaffung | Einmal vor dem Verkaufszeitraum |
| Nachbestellungen während des Verkaufszeitraums | Ausgeschlossen |

**Numerical inputs (“3 Modellinput”)**

Under **Angaben zur Berechnung**, enter one row per product. Use the columns in the order shown below, then click **Angaben prüfen**.

| Produkt | Erwartete Nachfrage | Nachfragequantile | Prognosezeitraum | Verkaufspreis | Einkaufskosten |
|---|---:|---|---:|---:|---:|
| Produkt 1 | 8.000 | `0.1: 4155.35; 0.5: 8000; 0.9: 11844.65` | 30 Tage | 9 € | 3 € |
| Produkt 2 | 10.000 | `0.1: 6924.28; 0.5: 10000; 0.9: 13075.72` | 30 Tage | 12 € | 8 € |
| Produkt 3 | 13.000 | `0.1: 10436.90; 0.5: 13000; 0.9: 15563.10` | 30 Tage | 20 € | 15 € |
| Produkt 4 | 5.000 | `0.1: 3718.45; 0.5: 5000; 0.9: 6281.55` | 30 Tage | 36,50 € | 12 € |

**Additional inputs after clicking “Angaben prüfen”**

1. Under **Zusätzliche Bausteine**, select **Restwerterlös** (salvage value). Enter the following values.

   | Produkt | Restwert pro unverkauftem Stück |
   |---|---:|
   | Produkt 1 | 2 € |
   | Produkt 2 | 1 € |
   | Produkt 3 | 5 € |
   | Produkt 4 | 1 € |

2. Under **Zusätzliche Bausteine**, select **Fehlmengenkosten** (additional shortage costs). Enter the following values.

   | Produkt | Zusätzliche Fehlmengenkosten pro unbedientem Stück |
   |---|---:|
   | Produkt 1 | 10 € |
   | Produkt 2 | 12 € |
   | Produkt 3 | 22 € |
   | Produkt 4 | 25 € |

3. Check that the shared purchasing budget is set to **€350 000** for all four products combined. If the budget component is missing, select **Gemeinsames Beschaffungsbudget** (shared purchasing budget) under **Zusätzliche Bausteine**. If the amount is missing or incorrect, set it to **€350,000**.

**Expected prototype results**

| Ergebnis | Erwarteter Wert |
|---|---:|
| Grundmodell | Einperiodiges Newsvendor-Modell |
| Berechnungsmethode | Lineare Optimierung |
| Erwarteter Gesamtgewinn | 182.759,39 € |

**Comparison with the published results**

| Produkt | Bestellmenge im Prototyp | Bestellmenge laut Chen and Chen |
|---|---:|---:|
| 1 | 10.643,16 | 10.220 |
| 2 | 8.977,14 | 9.133 |
| 3 | 12.070,88 | 12.160 |
| 4 | 5.432,52 | 5.322 |

Chen and Chen (2010) report a total expected profit of $180,723.52. They calculate expected profit using the full normal demand distributions. The prototype takes the expected demand, demand quantiles, and forecast horizon as inputs. It uses the three supplied quantiles per product to construct a discrete approximation with 100 demand values. This approximation helps explain why the prototype returns different order quantities and an expected total profit of €182,759.39.


## EOQ example based on Muckstadt and Sapra (2010, pp. 19–20)

Muckstadt and Sapra (2010, pp. 19–20) present an example of an office supplies store with a constant demand of 10 boxes of pencils per week. Each box costs $5 to purchase, each order incurs a fixed cost of $10, and the annual holding-cost rate is 20%. Assuming 52 weeks per year, annual demand is 520 boxes.

The example is adapted to the prototype by retaining the numerical monetary values and interpreting them in euros. The holding-cost rate is converted into an annual holding cost of €1 per box, calculated as €5 × 0.20. We assume that a forecast provides an expected demand of 520 boxes over a forecast horizon of 365 days.

**Initial chat input**

> „Wir betreiben einen Bürobedarfsladen und verkaufen Bleistiftschachteln. Bisher bestellen wir nach Gefühl. Jetzt möchten wir herausfinden, wie viele Schachteln wir jeweils bestellen sollten, damit unsere jährlichen Bestell- und Lagerhaltungskosten möglichst niedrig sind.“

**Business settings to confirm**

If the chat assistant asks for confirmation or additional information, confirm or complete the following business settings:

| **Geschäftliche Angabe** | **Zu bestätigende Einstellung** |
|---|---|
| Gesuchte Empfehlung | Bestellmenge bestimmen |
| Produktumfang | Für ein Produkt |
| Ziel | Gesamtkosten reduzieren |
| Beschaffung | Regelmäßig nachbestellt |

**Numerical inputs (“3 Modellinput”)**

**Enter the following values in the chat or in the numerical input form.**

| **Eingabe** | **Wert** |
|---|---:|
| Erwartete Nachfrage (expected demand) | 520 Schachteln |
| Prognosezeitraum (forecast horizon) | 365 Tage |
| Bestellkosten pro Bestellung (fixed ordering cost per order) | 10 € |
| Lagerhaltungskosten pro Einheit und Jahr (annual holding cost per box) | 1 € |

| **Ergebnis** | **Erwarteter Wert** |
|---|---|
| Grundmodell | Wirtschaftliche Bestellmenge (EOQ) |
| Bestellmenge | 102 Schachteln |
| Jährliche Bestell- und Lagerkosten | ca. 101,98 € |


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

## References
Chen, L.-H. and Chen, Y.-C. (2010). A multiple-item budget-constraint newsboy problem with a reservation policy. *Omega*, 38(6), pp. 431–439. [https://doi.org/10.1016/j.omega.2009.10.007](https://doi.org/10.1016/j.omega.2009.10.007)

Muckstadt, J. A. and Sapra, A. (2010). *Principles of Inventory Management: When You Are Down to Four, Order More*. Springer Series in Operations Research and Financial Engineering. Springer. [https://doi.org/10.1007/978-0-387-68948-7](https://doi.org/10.1007/978-0-387-68948-7)

## Related Pages

- [Model selection](Model-selection)
- [Optimization models and theory](Optimization-models-and-theory)