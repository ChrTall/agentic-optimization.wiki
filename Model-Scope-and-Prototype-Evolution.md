## Scope and model choice

In consultation with our supervisors, we focused on two inventory decisions: how much to order and when to trigger replenishment. We selected three models to cover different combinations of one-time versus recurring orders and relatively stable versus uncertain demand. The selection is intended to illustrate these distinct settings, not to cover every inventory problem.

**Economic Order Quantity (EOQ).** We included EOQ to cover recurring purchases for products with relatively stable demand (Muckstadt and Sapra, 2010, pp. 17–18). Muckstadt and Sapra (2010, pp. 17–18) note that the model can give good results when demand is relatively stable and describe applications in the automotive, pharmaceutical, and retail sectors.

**Newsvendor.** We included the newsvendor model to cover situations in which the order quantity must be decided before the selling period and stock cannot be replenished during that period (Schweitzer and Cachon, 2000). Schweitzer and Cachon (2000) illustrate the model's relevance with examples from seasonal apparel retail, capacity planning for new products with short lifecycles, and special promotions. Chen and Chen (2010) also identify milk, flowers, and Christmas trees as examples of products that may have substantially lower value after the selling period. The newsvendor model can help determine how much of these products to order.

**Continuous-review (Q,r).** We included the (Q,r) model to cover recurring replenishment under uncertain demand when both the order quantity and the reorder point must be determined (Federgruen and Zheng, 1992). Bendadou et al. (2025) describe continuous-review (Q,r) as a widely used replenishment policy. For example, Singha et al. (2017) identify retail distribution centers with limited storage space as a potential application. Anggaraini et al. (2022) examine how a small snack manufacturer could use continuous review to determine when and how much raw material to order.

**Why we limited the model scope.** Discussions with our supervisors clarified that the goal was not to support as many inventory models and use cases as possible. Instead, the prototype should be understandable and easy to use while still handling several distinct business situations. We chose three complementary models to demonstrate this approach. Given the available development time, we prioritized the user experience and a working end-to-end process over adding further model families. The prototype is therefore not limited to one hard-coded use case, but it does not claim to handle every inventory problem.

The theoretical assumptions and literature for each model are described in [Optimization models and theory](Optimization-models-and-theory).

## Prototype evolution

**Initial approach.** The first prototype combined structured questions with a free-text description. The LLM was mainly used to extract model-specific numerical values from that description and prefill the input form. A registry organized the available model families and variants; at that stage, one variant was implemented for each of the three families. Model selection relied largely on fixed combinations of questionnaire answers. Once a variant was selected, its economic structure was mostly predefined. For example, the single-product newsvendor variant always included the salvage value of unsold products in its profit calculation. Users could add certain predefined constraints, such as a maximum order quantity, but could not freely add or remove terms of the objective function. The registry was designed to accommodate additional variants. This gave each supported case a clearly defined calculation and provided a way to extend the prototype. However, a different combination of costs, revenues or constraints would often have required changes to model-specific code or an additional variant.

**Feedback and revised requirements.** A meeting with our supervisors on 1 September 2026 marked a turning point. We discussed the need to make the prototype less template-like, more flexible and more interactive for users. We also agreed that the application could assume users already had a demand forecast containing expected demand, demand quantiles and a forecast horizon.

**Architectural response.** After discussing the feedback within the team, we decided to redesign the model-building workflow around registered core models and reusable components. This required substantial changes to the existing prototype. EOQ, newsvendor and (Q,r) remained as core models, providing the essential mathematical structure and assumptions. Where supported, compatible components could then add objective terms or constraints without requiring a separate variant for every combination. The application still validates which components can be used with each core model; it is not a system for combining arbitrary mathematical elements.

**Why we use predefined components instead of letting the LLM generate optimization models from scratch.**

In the prototype, the LLM helps identify suitable core models, such as EOQ, newsvendor, and continuous-review (Q,r), and suggests relevant components. Each core model defines the mathematical structure of the optimization problem, and each component has a predefined mathematical meaning and a registered implementation. Depending on the core model, confirmed compatible components can add constraints or terms to the objective function. For example, a shared purchasing budget or a maximum inventory position can be added as a constraint. In the newsvendor model, salvage revenue or additional shortage costs can be added to the objective function. The application uses these registered implementations to build and solve the selected model.

However, the LLM does not generate new mathematical expressions for objective functions or constraints, nor does it generate solver code.

Prior work illustrates why we chose to restrict the LLM's role:

Kumar et al. (2025) found that GPT-4o did not yield a reasonable solution in their continuous newsvendor benchmark. Duan et al. (2025) illustrate LLM hallucination with an inventory example in which the model suggested setting the reorder point at 89 units, above the stated capacity of 80 units. Lian et al. (2026) show that LLM-generated optimization code can run and return a feasible solution for the generated model even when that model misrepresents the original problem. They call this a *silent failure*.

Limiting the LLM’s role in model construction is therefore a design choice to avoid errors introduced by generating new formulas or solver code for each case. With registered implementations, we can test supported model and component combinations and build the same mathematical formulation from the same confirmed inputs and selections.

**Interaction through the chat assistant.** To make the prototype more interactive, we replaced the separate free-text description field with a chat assistant. Users can describe their situation in several messages instead of preparing one complete problem statement. The assistant can ask follow-up questions, explain the current step and help enter values into the forms. The forms remain available so users can review and correct the information.

**Forecast inputs.** The initial newsvendor implementation accepted demand scenarios and their probabilities directly. Following the agreement that we could assume users had access to a demand forecast, we changed the input interface to expected demand and a forecast horizon, together with demand quantiles where uncertainty matters. The prototype uses these inputs to approximate the demand information required by the selected model. This approximation is also a limitation when comparing results with studies that use a complete demand distribution. For examples of these forecast inputs, see [Demo use cases](Demo-use-cases).

**Model selection.** Initially, fixed combinations of questionnaire answers led to a model variant. Now an LLM proposes plausible registered core models from the user's description. The application checks these proposals against known requirements and asks about unresolved assumptions.

**Component-based model preparation.** The revised architecture combines a registered core model with compatible components for costs, revenues and operational constraints. Information from the chat can help identify relevant components, while users can review the inputs and add supported optional components in the input form. Before calculation, the application checks the resulting model and its required inputs. This provides more flexibility without allowing arbitrary combinations.

**Deferred document upload.** We also experimented with uploading documents to extract information such as supplier terms or forecast data. After the substantial redesign of the modeling system, we prioritized a reliable core workflow within the available development time. We therefore left document upload out of the final prototype. It remains a possible future extension.


## Discussion

The prototype focuses on three distinct ordering situations. It supports recurring orders under relatively stable demand, one-time orders under uncertain demand, and ongoing replenishment under uncertain demand. The [Demo use cases](Demo-use-cases) show how the prototype handles these different situations.

As discussed in the model scope section, we prioritized a working end-to-end workflow for these three situations, from the initial problem description through input review to a calculated recommendation.

If new inventory models or extensions to existing models are needed, the prototype can be extended as described in [Extending the application](Extending-the-application). Other types of inventory models can be covered by adding new core models. Existing models can also be adapted to further business requirements by adding compatible terms to the objective function or introducing additional constraints.

Limiting the LLM’s role in model construction allows us to test supported combinations of core models and components with fixed inputs. Given the same confirmed model, components, and input values, the prototype builds the same mathematical formulation. As discussed above, relying on an LLM to formulate or solve optimization problems directly can lead to hallucinations, such as recommending an infeasible reorder point, or to silent failures, where generated code runs successfully but solves a misformulated problem. We see a possible implication for user experience. If hallucinations or silent failures lead to inconsistent recommendations for the same inputs, users might lose trust in the system, which could affect their satisfaction and willingness to use it.

As mentioned above, we designed the prototype on the assumption that users would already have a demand forecast with an expected demand value and a forecast horizon, as well as demand quantiles where required by the selected model. This makes forecast availability a prerequisite for using the prototype. Where demand quantiles are required, the prototype uses them to approximate demand uncertainty. This can contribute to differences from published examples that use a full demand distribution. For examples of these differences, see [Demo use cases](Demo-use-cases).

Document upload and extraction remain possible extensions. They could reduce manual data entry by letting users bring in information from existing forecasts or supplier documents. During development, we prioritized the end-to-end workflow, from describing the problem and entering model inputs to reviewing the inputs and receiving a calculated recommendation.

## Conclusion

The project produced a prototype that guides users from a natural-language description of an inventory problem to a calculated recommendation. It supports EOQ, newsvendor, and continuous-review (Q,r) models, which cover three distinct ordering situations. Within these model families, compatible components let users incorporate additional costs, revenues, or operational constraints.

The chat assistant supports users throughout the workflow. Users describe their inventory problem in natural language, and the assistant helps clarify the problem, enter the required information, and understand the result. Once a suitable model has been identified, users can enter missing values and add compatible components in the model input form. In the review step, they can check and confirm the selected model, components, and input values. The application then calculates and displays the recommendation based on the confirmed inputs.

## References

Anggaraini, M., Nazaruddin, Rizky, M. and Lubis, F. S. (2022). Proposed Improvements to The Chip Raw Material Control System Using the Continuous Review System and Periodic Review System Methods. In: *Proceedings of the 3rd South American International Industrial Engineering and Operations Management Conference*. IEOM Society.

Bendadou, A., Rekik, Y., Kalaï, R. and Jemai, Z. (2025). A guaranteed service model with continuous review (r,Q) policy. *Annals of Operations Research*, 351, pp. 883–901. [https://doi.org/10.1007/s10479-025-06550-7](https://doi.org/10.1007/s10479-025-06550-7)

Chen, L.-H. and Chen, Y.-C. (2010). A multiple-item budget-constraint newsboy problem with a reservation policy. *Omega*, 38(6), pp. 431–439. [https://doi.org/10.1016/j.omega.2009.10.007](https://doi.org/10.1016/j.omega.2009.10.007)

Duan, Y., Hu, Y. and Jiang, J. (2025). Ask, Clarify, Optimize: Human-LLM Agent Collaboration for Smarter Inventory Control. *arXiv preprint arXiv:2601.00121*. [https://arxiv.org/abs/2601.00121](https://arxiv.org/abs/2601.00121)

Federgruen, A. and Zheng, Y.-S. (1992). An efficient algorithm for computing an optimal (r, Q) policy in continuous review stochastic inventory systems. *Operations Research*, 40(4), pp. 808–813.

Kumar, A., Peng, T., Wu, Y. and Zeevi, A. (2025). Performance of LLMs on Stochastic Modeling Operations Research Problems: From Theory to Practice. In: *2025 Winter Simulation Conference (WSC)*. IEEE, pp. 2392–2403. [Conference paper](https://www.informs-sim.org/wsc25papers/con281.pdf)

Lian, J. J., Sun, Y., Chen, H., Zhang, C., Qin, H. and Teo, C.-P. (2026). ReLoop: Structured Modeling and Behavioral Verification for Reliable LLM-Based Optimization. *arXiv preprint arXiv:2602.15983*. [https://arxiv.org/abs/2602.15983v6](https://arxiv.org/abs/2602.15983v6)

Muckstadt, J. A. and Sapra, A. (2010). *Principles of Inventory Management: When You Are Down to Four, Order More*. Springer Series in Operations Research and Financial Engineering. Springer, New York, NY. [https://doi.org/10.1007/978-0-387-68948-7](https://doi.org/10.1007/978-0-387-68948-7)

Schweitzer, M. E. and Cachon, G. P. (2000). Decision bias in the newsvendor problem with a known demand distribution: Experimental evidence. *Management Science*, 46(3), pp. 404–420.

Singha, K., Buddhakulsomsiri, J. and Parthanadee, P. (2017). Mathematical model of (R, Q) inventory policy under limited storage space for continuous and periodic review policies with backlog and lost sales. *Mathematical Problems in Engineering*, 2017, Article 4391970. [https://doi.org/10.1155/2017/4391970](https://doi.org/10.1155/2017/4391970)
