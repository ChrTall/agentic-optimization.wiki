# Model Selection

This page describes the model-selection options and constraints documented for the form-based workflow. For complete example inputs and expected results, see [Demo use cases](Demo-use-cases).

German interface labels are retained so they can be matched directly to the application.

## Selecting a Model Family

The first form is used to select a suitable model family. The following sections describe the selections for the documented models.

The documented workflow assumes **a single product**, so the number of products is not requested in this form.

### Newsvendor

| German interface field | Selection | Meaning |
| --- | --- | --- |
| Entscheidung | Bestellmenge | Order quantity |
| Ziel | Gewinn maximieren | Maximize profit |
| Nachfrage | Unsicher / saisonal | Uncertain / seasonal demand |
| Planungszeitraum | Für eine einmalige Entscheidung | A one-time decision |

For a single planning period, the inventory review method is not requested. After analysis, this combination leads to the Newsvendor model’s input form.

#### Supported Constraints

- Minimum order quantity
- Maximum order quantity
- Budget limit
- Storage capacity

### Q–R Policy

| German interface field | Selection | Meaning |
| --- | --- | --- |
| Entscheidung | Bestellmenge | Order quantity |
| Ziel | Kosten minimieren | Minimize costs |
| Nachfrage | Unsicher / saisonal | Uncertain / seasonal demand |
| Planungszeitraum | Für mehrere aufeinanderfolgende Zeiträume | Multiple consecutive periods |
| Bestandsüberprüfung | Kontinuierlich – Bestand laufend überwachen | Continuous inventory review |

After analysis, this combination leads to the Q–R policy’s input form.

#### Supported Constraints

- Minimum order quantity $Q$
- Maximum order quantity $Q$
- Minimum reorder point $R$
- Maximum reorder point $R$
- Storage capacity expressed as the conservative limit $Q + R \leq C$

A budget limit is currently not supported for the Q–R policy because the model does not use a purchase price per unit. The capacity constraint $Q + R \leq C$ is a conservative limit on inventory position, rather than the expected maximum physical inventory.

The recommended order quantity, reorder point, and reported safety stock are expressed in whole product units. The documented search procedure considers feasible integer order quantities $Q$ and checks neighboring integer reorder points $R$ around the continuous optimum. It recommends the combination with the lowest expected cost rather than consistently rounding up or down. Statistical inputs and expected costs may still contain decimal values.

## Handling Unsupported Constraints

Unsupported constraints, or constraints that cannot be mapped unambiguously, are displayed as notices under **Angaben zur Berechnung** (“Calculation Inputs”). They do not prevent the calculation:

- Supported constraints enabled by the user are still passed to the solver.
- Unsupported requirements are not passed to the solver and therefore do not affect the result.
- Ignored requirements remain visible during review and alongside the result.
- If an ignored requirement is mandatory, the user should return to the problem description and should not use the solver result as a basis for decision-making.

Statements that merely describe the model structure should not be extracted as constraints. For example, in the Newsvendor model, “Während der Saison kann nicht nachbestellt werden” (“Replenishment is not possible during the season”) describes the `single_period` planning horizon rather than an additional solver constraint.

## Related Pages

- [Demo use cases](Demo-use-cases)
- [Optimization models and theory](Optimization-models-and-theory)