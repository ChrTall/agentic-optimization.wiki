# Optimization Models and Theory

## Scope and terminology

This page describes the three inventory models implemented in the prototype. The Economic Order Quantity (EOQ) model determines an order quantity for recurring replenishment under constant demand (Muckstadt and Sapra, 2010, pp. 17–19). The single-period newsvendor model determines an order quantity for one selling period under uncertain demand (Schweitzer and Cachon, 2000). The continuous-review (Q,r) model determines a fixed order quantity and a reorder point for recurring replenishment under uncertain demand (Federgruen and Zheng, 1992).

Each model section first presents the theoretical formulation and then explains how it is implemented in the prototype, including how forecast inputs are used and how constraints are handled. For example inputs and expected results, see [Demo use cases](Demo-use-cases).

## Economic Order Quantity (EOQ)

### Theoretical foundation

The Economic Order Quantity (EOQ) model determines an order quantity for replenishment situations in which demand is known and remains constant over time (Muckstadt and Sapra, 2010, p. 17).

The classical formulation assumes a fixed cost per order, a constant unit purchase price, and a constant annual holding cost per unit. Lead time is known and deterministic, all parameters remain unchanged over an infinite planning horizon, and all demand must be satisfied on time (Muckstadt and Sapra, 2010, pp. 18–19).

The aim is to determine the order quantity that minimizes the sum of annual purchasing, ordering, and inventory holding costs. The corresponding cost function is expressed as follows (Muckstadt and Sapra, 2010, p. 19):

$$
\min_{Q>0} Z(Q) = C\lambda + \frac{K\lambda}{Q} + \frac{ICQ}{2}
$$

where $Q$ denotes the order quantity, $\lambda$ annual demand, $C$ the unit purchase price, $K$ the fixed ordering cost, and $I$ the annual holding-cost rate per monetary unit invested in inventory. The term $ICQ/2$ represents the annual inventory holding cost.

Purchasing costs are independent of the order quantity $Q$ and therefore do not affect its optimal value. Differentiating the cost function with respect to $Q$ and setting the derivative equal to zero yields the optimal order quantity (Muckstadt and Sapra, 2010, p. 19):

$$
Q^*=\sqrt{\frac{2K\lambda}{IC}}
$$

Order quantity influences ordering and holding costs in opposing directions. Larger quantities require fewer orders per year, reducing annual ordering costs. At the same time, they increase average inventory and therefore annual holding costs. The optimal order quantity balances these effects to minimize their combined annual cost (Muckstadt and Sapra, 2010, p. 21).

### Implementation in the prototype

The EOQ implementation requires the expected demand for a specified forecast horizon, the fixed cost per order, and the annual holding cost per unit. The demand is converted into an annual rate using the following formula:

$$
D=d_H\frac{365}{H}
$$

where $D$ denotes annual demand and $d_H$ the expected demand over a forecast horizon of $H$ days. In the implementation, $D$ corresponds to $\lambda$, while the annual holding cost per unit $h$ corresponds to $IC$ in the formulation presented by Muckstadt and Sapra (2010, p. 19).

This conversion assumes that the demand rate during the forecast period is representative of demand throughout the year. Although $d_H$ is labelled as expected demand, the EOQ calculation treats it as a deterministic value and does not account for demand uncertainty. The implementation is therefore intended for relatively stable demand. Strong seasonality or changes in demand may make the annualization inappropriate.

In the application, the unconstrained order quantity is first calculated using the classical EOQ formula. Optional constraints, namely minimum and maximum order quantities and order multiples, are then taken into account. The recommended order quantity is restricted to whole units. Instead of simply rounding the continuous solution, feasible quantities near the optimum and relevant boundary values are compared. The quantity with the lowest combined annual ordering and holding costs is selected.

The results include the recommended order quantity, average inventory, number of orders per year, cycle length, and annual ordering and holding costs. The reported annual costs include ordering and holding costs but exclude purchasing costs.

The implementation described in this section is provided in the project's [EOQ module](https://github.com/ChrTall/agentic-optimization/blob/717cf6de14c12bffb5c3013cc35c943bcb404900/agentic_optimization/models/eoq/core.py).

## Single-period Newsvendor

The objective of the newsvendor model is to determine the optimal order quantity that maximizes expected profit or minimizes expected loss (Mu et al., 2019). The newsvendor problem describes a situation in which a product is sold during a short selling season and demand is uncertain. The order quantity is set before the season begins, with no opportunity to replenish stock during the season. Ordering too much leaves unsold units whose salvage value is lower than their purchase cost, while ordering too little means missing out on potential profit. The order decision therefore involves balancing the cost of excess stock and the profit lost when demand cannot be met (Schweitzer and Cachon, 2000).

Schweitzer and Cachon (2000) formulate the decision in terms of expected profit. Let $q$ denote the order quantity and $D$ the demand during the selling period. Each unit costs $c$ to purchase, sells for $p$, and has a salvage value of $s$ ($s<c$) if it remains unsold. Schweitzer and Cachon (2000) express realized profit $\pi(q,D)$ as follows:

$$
\pi(q,D)=(p-s)\min(q,D)-(c-s)q.
$$

The profit function in Schweitzer and Cachon (2000) can be rewritten as

$$
\pi(q,D)=p\min(q,D)+s\max(q-D,0)-cq.
$$

Here, $p\min(q,D)$ is the revenue from units sold, $s\max(q-D,0)$ is the revenue recovered from unsold units, and $cq$ is the total purchase cost.

Let $q_n$ be the order quantity that maximizes expected profit (Schweitzer and Cachon, 2000).

$$
q_n=\arg\max \mathbb{E}[\pi(q,D)]
$$

Following Schweitzer and Cachon (2000), let $F$ be the distribution function of demand, which is assumed to be continuous, differentiable, and strictly increasing. The optimal order quantity $q_n$ satisfies the following equation (Schweitzer and Cachon, 2000).

$$
F(q_n)=\frac{p-c}{p-s}
$$

Schweitzer and Cachon (2000) refer to $(p-c)/(p-s)$ as the *critical fractile*.

In this formulation, the overage cost per unit is $c-s$, the purchase cost minus the salvage value. The underage cost per unit is $p-c$, the selling price minus the purchase cost. The critical fractile is therefore the underage cost divided by the sum of the underage and overage costs **(Surti et al., 2020)**.

In the multi-product newsvendor model, an order quantity $q_i$ is chosen for each product $i$ before the selling period begins. Each product has its own uncertain demand, and the objective is to maximize the sum of the expected profits across all products (Turken et al., 2012, pp. 3–4). It follows that if each product’s expected profit depends only on its own order quantity and there are no shared constraints, the order quantities can be determined separately.

With a shared purchasing budget, the quantities obtained this way may cost more than the available budget. In that case, the order quantities must be chosen together so that total spending stays within the budget (Turken et al., 2012, pp. 7–8).

### Implementation in the prototype

The prototype assumes that users have a demand forecast for each product, including expected demand and demand quantiles for the same forecast horizon. These inputs may come from a forecasting tool such as Q-Foundry.

The prototype uses the supplied quantiles to construct a discrete approximation of the demand distribution based on 100 equally weighted demand values. The average demand across these values may differ from the expected demand supplied by the user.

When demand is represented by a finite set of scenarios, the expected cost of an order quantity can be calculated by weighting the cost in each scenario by its probability and adding the results (Shapiro et al., 2009, pp. 3–4).

For each product, the prototype evaluates possible order quantities using that product’s demand scenarios. For a given order quantity, each scenario determines how many units are sold, how many remain unsold, and how much profit is earned. Expected profit is the sum of these scenario profits weighted by their probabilities. The solver determines an order quantity for each product to maximize total expected profit while satisfying the model constraints.

The results view shows the recommended order quantity for each product and the total expected profit. It also reports expected sales, leftover inventory, and unmet demand for each product. These three quantities are calculated for the recommended order quantity by averaging the corresponding values across demand scenarios, weighted by each scenario’s probability.

The prototype constructs demand scenarios in the [forecast adapter](https://github.com/ChrTall/agentic-optimization/blob/717cf6de14c12bffb5c3013cc35c943bcb404900/agentic_optimization/models/forecast_adapter.py) and solves the resulting optimization problem in the [Newsvendor module](https://github.com/ChrTall/agentic-optimization/blob/717cf6de14c12bffb5c3013cc35c943bcb404900/agentic_optimization/models/newsvendor/single_period.py).

## Continuous-review (Q,R)

A $(Q,r)$ inventory policy, also known as a reorder point/order quantity policy, specifies when to place a replenishment order and how many units to order. The inventory position is monitored continuously. It is calculated by adding the units on order to the units on hand and subtracting any backorders. When the inventory position falls to the reorder point $r$, a replenishment order for a fixed quantity of $Q$ units is placed (Federgruen and Zheng, 1992).

Once the inventory position reaches the reorder point $r$, the number of units backordered in that cycle depends on demand before the replenishment order arrives. Let $x$ denote demand during this lead time. Under the model assumptions, backorders occur only if $x>r$, in which case $x-r$ units are backordered (Muckstadt and Sapra, 2010, p. 241).

Let $f(x)$ denote the probability density of demand during the lead time. Since backorders occur only when $x>r$, the expected number of units backordered per cycle is given by the following integral (Muckstadt and Sapra, 2010, pp. 240–241).

$$
\int_r^\infty (x-r)f(x)\,dx
$$

Let $\lambda$ denote the average annual demand rate. Dividing $\lambda$ by the order quantity $Q$ gives the average number of orders placed per year. Multiplying the expected number of units backordered per cycle by $\lambda/Q$ and by the cost per backordered unit $\pi$ gives the expected annual shortage cost. Multiplying the average number of orders per year by the fixed cost $K$ per order gives the average annual ordering cost $K\lambda/Q$ (Muckstadt and Sapra, 2010, p. 241).

To calculate holding costs, Muckstadt and Sapra (2010, pp. 241–242) approximate the average on-hand inventory by the average net inventory. Let $\mu$ denote mean lead-time demand and $h$ the annual holding cost per unit. The resulting approximation for average on-hand inventory is $Q/2+r-\mu$, which gives an approximate annual holding cost of $h(Q/2+r-\mu)$ (Muckstadt and Sapra, 2010, pp. 239–242).

The average annual variable cost $C(Q,r)$ is the sum of the ordering, holding, and shortage costs described above (Muckstadt and Sapra, 2010, p. 242).

$$
C(Q,r)=\frac{\lambda}{Q}K+h\left[\frac{Q}{2}+r-\mu\right]+\frac{\pi\lambda}{Q}\int_r^\infty (x-r)f(x)\,dx
$$

The optimal policy is obtained by choosing the order quantity $Q$ and the reorder point $r$ that minimize the average annual variable cost $C(Q,r)$ (Muckstadt and Sapra, 2010, pp. 239, 242).

In order to find the optimal order quantity $`Q^*`$ and reorder point $`r^*`$, Muckstadt and Sapra (2010, pp. 242–244) derive two conditions and use an iterative procedure to solve them. The procedure starts with the economic order quantity, determines a reorder point for the current order quantity, and then updates the order quantity using that reorder point.

When lead-time demand is normally distributed, the expected number of backordered units per cycle can be calculated from the mean and standard deviation of lead-time demand and the reorder point $r$ (Muckstadt and Sapra, 2010, pp. 246–247).

### Implementation in the prototype

Like the procedure described by Muckstadt and Sapra (2010, p. 243), the prototype uses the economic order quantity to obtain an initial candidate. The prototype uses the annual cost of this candidate to set an upper bound for the search over feasible integer order quantities.

For each order quantity considered, the prototype first finds the reorder point that minimizes cost when fractional values are allowed. It then evaluates the feasible integer values obtained by rounding down and up, along with any relevant bounds. It compares the resulting policies based on their annual ordering, holding, and shortage costs. When the search range contains more than 20,000 candidate order quantities, the prototype first searches at larger intervals and then evaluates the neighborhood of the best candidate more closely. The prototype selects the policy with the lowest annual cost among the candidates evaluated.

The prototype can apply lower and upper bounds to the order quantity and the reorder point. It can also restrict the order quantity to multiples of a specified batch size. If a maximum inventory position $C$ is specified, the prototype enforces $Q+r\leq C$. Here, $Q+r$ represents the inventory position immediately after an order is placed at the reorder point $r$.

As in the newsvendor model, the prototype assumes that users already have a demand forecast from an external forecasting system such as Q-Foundry. The forecast includes the forecast horizon, expected demand over that horizon, and demand quantiles for the same horizon. In the $(Q,r)$ model, the supplied quantiles are used to estimate demand variability. The prototype uses the estimated mean and standard deviation of lead-time demand to calculate the expected number of backordered units per cycle for each candidate reorder point $r$.

The prototype also converts expected demand over the forecast horizon into annual demand by multiplying it by 365 and dividing it by the length of the forecast horizon in days. The prototype uses the annual demand to calculate the expected number of orders per year, $\lambda/Q$.

The results view shows both the recommended order quantity $Q$ and reorder point $r$, along with the corresponding estimated annual cost, which includes ordering, holding, and shortage costs.

The prototype prepares demand forecasts in the [forecast adapter](https://github.com/ChrTall/agentic-optimization/blob/717cf6de14c12bffb5c3013cc35c943bcb404900/agentic_optimization/models/forecast_adapter.py) and computes the recommended policy in the [(Q,r) model module](https://github.com/ChrTall/agentic-optimization/blob/717cf6de14c12bffb5c3013cc35c943bcb404900/agentic_optimization/models/reorder_point/core.py).


## References
Federgruen, A. and Zheng, Y.-S. (1992). An efficient algorithm for computing an optimal (r, Q) policy in continuous review stochastic inventory systems. *Operations Research*, 40(4), pp. 808–813.

Mu, M., Chen, J., Yang, Y. and Guo, J. (2019). The multi-product newsvendor problem: Review and extensions. In: *2019 6th International Conference on Behavioral, Economic and Socio-Cultural Computing (BESC)*. IEEE, pp. 1–4.

Muckstadt, J. A. and Sapra, A. (2010). *Principles of Inventory Management: When You Are Down to Four, Order More*. Springer Series in Operations Research and Financial Engineering. Springer, New York, NY. [https://doi.org/10.1007/978-0-387-68948-7](https://doi.org/10.1007/978-0-387-68948-7)

Schweitzer, M. E. and Cachon, G. P. (2000). Decision bias in the newsvendor problem with a known demand distribution: Experimental evidence. *Management Science*, 46(3), pp. 404–420.

Shapiro, A., Dentcheva, D. and Ruszczyński, A. (2009). *Lectures on Stochastic Programming: Modeling and Theory*. SIAM. [https://doi.org/10.1137/1.9780898718751](https://doi.org/10.1137/1.9780898718751)

Surti, C., Celani, A. and Gajpal, Y. (2020). The newsvendor problem: The role of prospect theory and feedback. *European Journal of Operational Research*, 287(1), pp. 251–261. [https://doi.org/10.1016/j.ejor.2020.05.013](https://doi.org/10.1016/j.ejor.2020.05.013)

Turken, N., Tan, Y., Vakharia, A. J., Wang, L., Wang, R. and Yenipazarli, A. (2012). The multi-product newsvendor problem: Review, extensions, and directions for future research. In: Choi, T.-M. (ed.), *Handbook of Newsvendor Problems: Models, Extensions and Applications*. Springer, New York, NY, pp. 3–39. [https://doi.org/10.1007/978-1-4614-3600-3_1](https://doi.org/10.1007/978-1-4614-3600-3_1)
