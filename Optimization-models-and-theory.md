# Optimization Models and Theory

## Scope and terminology

TODO: Define model cores, objective components, constraints,
forecast inputs, and decision variables.

## Economic Order Quantity (EOQ)

### Theoretical foundation

The Economic Order Quantity (EOQ) model determines an order quantity for replenishment situations in which demand is known and remains constant over time (Muckstadt and Sapra, 2010, p. 17).

The classical formulation assumes a fixed cost per order, a constant unit purchase price, and a constant annual holding cost per unit. Lead time is known and deterministic, all parameters remain unchanged over an infinite planning horizon, and all demand must be satisfied on time (Muckstadt and Sapra, 2010, pp. 18–19).

The aim is to determine the order quantity that minimizes the sum of annual purchasing, ordering, and inventory holding costs. The corresponding cost function is expressed as follows (Muckstadt and Sapra, 2010, p. 19, Eq. 2.1):

$$
\min_{Q>0} Z(Q) = C\lambda + \frac{K\lambda}{Q} + \frac{ICQ}{2}
$$

where $Q$ denotes the order quantity, $\lambda$ annual demand, $C$ the unit purchase price, $K$ the fixed ordering cost, and $I$ the annual holding-cost rate per monetary unit invested in inventory. Consequently, $IC$ represents the annual holding cost per unit.

Purchasing costs are independent of the order quantity $Q$ and therefore do not affect its optimal value. For positive demand, ordering costs, and holding costs, differentiating the cost function with respect to $Q$ and setting the derivative equal to zero yields the optimal order quantity (Muckstadt and Sapra, 2010, p. 19, Eq. 2.2):

$$
Q^*=\sqrt{\frac{2K\lambda}{IC}}
$$

Order quantity influences ordering and holding costs in opposing directions. Larger quantities require fewer orders per year, reducing annual ordering costs. At the same time, they increase average inventory and therefore annual holding costs. The optimal order quantity balances these effects to minimize their combined annual cost (Muckstadt and Sapra, 2010, p. 21).

### Implementation in the prototype

The EOQ implementation requires the expected demand for a specified forecast horizon, the fixed cost per order, and the annual holding cost per unit. Demand is converted into an annual rate using the following formula:

$$
D=d_H\frac{365}{H}
$$

where $D$ denotes annual demand and $d_H$ the expected demand over a forecast horizon of $H$ days. In the implementation, $D$ corresponds to $\lambda$, while the annual holding cost per unit $h$ corresponds to $IC$ in the theoretical formulation.

This conversion assumes that the demand rate during the forecast period is representative of demand throughout the year. Although $d_H$ is labelled as expected demand, the EOQ calculation treats it as a deterministic value and does not account for demand uncertainty. The implementation is therefore intended for relatively stable demand. Strong seasonality or changes in demand may make the annualization inappropriate.

In the application, the unconstrained order quantity is first calculated using the classical EOQ formula. Optional constraints, namely minimum and maximum order quantities and order multiples, are then taken into account. The recommended order quantity is restricted to whole units. Instead of simply rounding the continuous solution, feasible quantities near the optimum and relevant boundary values are compared. The quantity with the lowest combined annual ordering and holding costs is selected.

The results include the recommended order quantity, average inventory, number of orders per year, cycle length, and annual ordering and holding costs. The reported annual costs include ordering and holding costs but exclude purchasing costs.

The implementation described in this section is provided in the project's [EOQ module](https://github.com/ChrTall/agentic-optimization/blob/717cf6de14c12bffb5c3013cc35c943bcb404900/agentic_optimization/models/eoq/core.py).

## Single-period Newsvendor

TODO: Document uncertain demand, revenues and costs, the classical
formulation, and the implemented scenario-based formulation.

TODO: Explain forecast quantile processing and its approximations.

TODO: Add literature supporting the formulation.

## Continuous-review (Q,R)

TODO: Document inventory position, order quantity, reorder point,
lead-time demand, costs, and numerical solution procedure.

TODO: Explain approximations and the interpretation of capacity limits.

TODO: Add literature supporting the formulation.

## Relationship between theory and implementation

TODO: For each model, distinguish the textbook formulation from
implementation choices, discretization, rounding, and search procedures.

## References

Muckstadt, J. A. and Sapra, A. (2010). EOQ Model. In: *Principles of Inventory Management*. Springer Series in Operations Research and Financial Engineering. Springer, New York, NY, pp. 17–45. https://doi.org/10.1007/978-0-387-68948-7_2