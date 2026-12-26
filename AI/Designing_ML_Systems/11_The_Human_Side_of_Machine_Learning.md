**Chapter 11: The human side of machine learning**
-
1. User Experience
* ML Systems are probabilistic instead of deterministic.
* If you run the same software on the same input twice at different times, you can expect the same result.
* If you run the same ML system twice at difference times on the exact same input,  you might get different results.
* ML systems prediction are mostly correct, and the hard part is we usually don't know for what inputs the system will be correct!
* ML systems can also be large and might take an unexpectedly long time to produce a prediction

2. Ensuring User Experience Consistency
* When using an app or a website, users expect a certain level of consistency.
* ML predictions are probabilistic and inconsistent, which means that predictions generated for one user today might be different from what will be generated for the same user the next day, depending on the context of the predictions.
* Creating a rule to specify the conditions in which the system must return the same flter recommendations and the conditions in which the system can return new recommendations.
* The consistency-accuracy trade-off, since the recommendations deemed most accurate by the system might not be the recommendations that can provide user consistency.

3. Combatting "Mostly Correct" Prediction
* These LLM model drawback is that the predictions are not alway correct, and it's very expensive to fine-tune them on task-specific data to improve their predictions.
* ML systems can produce mostly correct responses and the human operators can quickly edit those response. This can speed up the response compared to having to write the response from scatch.
* Showing users multiple resulting predictions for the same input to increase the chance of at least one of them being correct.
* "Human-in-the-loop-AI" = as it involves humans to pick the best predictions or to improve on the machine-generated predictions.

4. Smooth Failing
* Normally fast models might still take time with certain queries. This can happen especially with models that deal with sequential data like language models or time-series models. The model takes longer to process long series than shorter series.
* You might have a rule that specific: if the main model takes longer than X milliseconds to generate predictions, use the backup model instead. This added model might also add extra inference latency to your system.
* A model might have worse perforamnce than another model but can do inderence much faster. This less-optimal but fast model might give users worse predictions but might still be preferred in situations where latency is crucial.

5. Team Structure

5.1 Cross-Functional Teams Collaborations
* ML systems would not work with out subject matter expertise. They are not only users but also developer of ML systems.
* As training models becomes an ongoing process in production, labeling and relabeling might also become an ongoing process spanning the entire project lifecycle.
* It's important to involve SMEs early on in the project planning phase and empower them to make contributions without having to burden engieerns to give them access.
* Be able to explain technical terms for a stakeholders is also important parts. but the best practice? just involves them.

5.2 End-To-End Data scientist
* ML production is not just an ML or math problem. It's also an infrastructure problem.

5.2.1: Have a separate team to manage production.
* The data science/ML team develops models in the dev environment.
* The Ops/platform/ML engineering team, production-size the models in production.
* Making hiring easier as it's easier to hire people with one set of skills instead of people with multiple sets of skills.
* It might also make life easier for each person involved, as they only have to focus on one concern
* Communication and coordination overhead = "What 1 programmer can do in one month, 2 programmers can do in 2 months."
* Debugging Challenges = You need coorperation from multuple teams to figure out what's wrong
* Finger-Pointing = Each team might think it's another team's responsibility to fix it.
* Narrow Context = No one has visibility into the entire process to optimize/improve it.

5.2.2: Data scientists own the entire process.
* "The power of the full-stack data science generalist and the perils of division of labor through funtion"
* Infrastructure requires a very different set of skills from data sciece.
* We need tools that "abstract the data scientists from the complexities of contrainerization, distributed processing, automatic failover, and other advanced computer science concepts.
* First, create tools that automate their parts. Data scientist can leverage these tools to own their proejcts end-to-end.

**Responsible AI**
-
* The question of how to make intelligent systems responsible is relevant not only to ML systems but also general artificial intelligence systems. AI is a broader term that includes ML.
* Responsible AI is the practice of designing, developing, and deploying AI systems with good intention and sufficient awareness to empower users, to engender trust, and to ensure fair and positive impact to society. It consist of areas like fairness, privacy, transparenct, and accountability.
* This is becomes serieos considerations for both policy makers and everyday practitioners. Given ML is being deployed into almost every aspect of our lives, failing to make out ML systems fair and ehical can lead to catastrophic consequence.
* Help all stakeholders better realize their responsibilities toward the users by concretely implementing ethics, safety, and inclusivity into your ML systems.

**Irrespnsible AI: CASE Studies**
-
* 