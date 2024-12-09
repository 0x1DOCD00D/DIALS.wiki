[[Images/Dials_LOGO.jpg]]

# DIstributed Agent-based Language for Simulations (DIALS)

1. <a href="#what">What Is DIALS?</a>
1. <a href="#mcs">Monte-Carlo Simulations</a>
1. <a href="#purpose">What Problems Does DIALS Solve?</a>
1. <a href="#principles">What Design Principles Underlie DIALS?</a>
1. <a href="#how">How to Create Monte-Carlo Simulations Using DIALS?</a>
1. <a href="#what">What Simulations Engineers Can Create Using DIALS?</a>

<a name="what"></a>

## What Is DIALS?

_DIstributed Agent-based Language for Simulations (DIALS)_ is a platform for creating and deploying large-scale parallelized distributed simulations using an underlying actor-based platform. With DIALS users can create complex simulations in [low-code](https://en.wikipedia.org/wiki/Low-code_development_platform) without writing complex code using underlying programming framework _Application Programming Interfaces (APIs)_ to enable parallel execution of simulation threads in a distributed setting, e.g., a cloud computing environment. Unlike many existing simulation platforms where actions of simulated entities are represented by sleep duration, in DIALS agents that represent modeled entities can be given complex behavior, i.e., they can create other entities, store and retrieve data items, and perform nontrivial interactions with other agents. DIALS is an open environment and it can be customized by injecting third-party components, e.g., web services into the simulation workflow.

[Low-code](https://www.techradar.com/news/low-code-could-replace-traditional-coding-within-months) is a popular software engineering approach to enable layman software users to create software applications from pre-built software components with minimal coding. [Low-code platforms are widely used in software projects](https://www.gartner.com/en/newsroom/press-releases/2021-02-15-gartner-forecasts-worldwide-low-code-development-technologies-market-to-grow-23-percent-in-2021), with four in 10 businesses now using low-code for mission-critical solutions in their business operations, and it is estimated that by 2025, 70% of enterprise applications will be built with [low-code technologies](https://economicmatter.com/wp-content/uploads/2022/02/The-Forrester-Wave-Low-Code-Development-Platforms.pdf). [OutSystems](https://www.outsystems.com/) and [Microsoft's Power Apps](https://www.microsoft.com/en-us/power-platform/products/power-apps/) are just two examples of the sophisticated [low-code development platforms](https://en.wikipedia.org/wiki/Low-code_development_platform) widely used in industry to create software applications without hiring experienced and expensive professional software engineers.

In DIALS, the low-code abstraction is combined with the concept of _managed data_ that is a two-level approach to data abstraction in which programmers first define data description and manipulation mechanisms, and then use these mechanisms to create a design of an application as a low-code program. That is, layman software users can specify the organization of a distributed simulation as a graph where nodes represent actors and edges represent message communications between these actors. The graph specification is created and then processed to generate actors at runtime with computational simulation payloads.

<a name="mcs"></a>

## Monte-Carlo Simulations
_Monte-Carlo Simulations (MCS)_ encompass a broad class of computational algorithms that rely on randomization to solve problems. In MCS, all events are driven by probability distributions, which are statistical functions that describe possible values with the probabilities of their occurrences, and the inputs are defined by values of some probability distribution functions. For example, the evacuee arrival rate to the evacuation gathering location can be modeled using the Poisson distribution that is frequently used to model arrivals, $\frac{\lambda^k e^{-\lambda}}{k!}$, where $\lambda$ is the expected number of occurrences in some time interval or the arrival rate and $k$ is the number of events. Thus, by specifying the Poisson distribution with the values for its two parameters, the generated simulator will produce applications objects at the designated rate. This is the essence of MCS where randomness is used to model the real-world processes and the parameters of the probability distributions are derived from experimental data that these probability distributions approximate.

_Agent-based Modelling and Simulation (ABMS)_ uses computational models for defining dynamic actions, reactions, environmental constraints and intercommunication protocols among autonomous objects or entities called agents to evaluate their design and performance and derive insights on their emerging behaviour and properties. In ABMS agents' behavior is modeled using _if-then_ rules, which define the responses of these agents to messages from other agents and their environments. Simulating the emergency evacuation situation using ABMS is based on defining the agents that represent transportation units (e.g., buses and cars), evacuees, buildings and geographical units connected with a transportation network. Whereas ABMS MCS tools can explore many different scenarios and provide causal explanations for the possible outcomes, they are difficult to create, they are computationally expensive and they require significant programming expertise that public assistance professional do not have.


<a name="purpose"></a>

## What Problems Does DIALS Solve?
Currently, research and development in various areas is heavily based on simulations to evaluate processes and algorithms that govern various aspects of the specific problem domain. The closer the simulated model represents the actual system and its behavior, the more convincing the simulation results become. The ability to avoid a significant expense of running large-scale experiments in the actual organization while exploring and understanding the behavior of customized systems has been a Holy Grail in many areas of research and industry development. For example, to simulate large-scale cloud deployments a few dozen cloud computing simulators have been build over the past decade, however, there are no records of detailed simulations that allow researchers and educators to experiment with millions of servers in multiple datacenters and various networking devices and finely modeled applications. 

Moreover, using multithreading with synchronization mechanisms to protect concurrent accesses to shared objects in simulation programs resulted in bottlenecks and inability to scale to very large simulations, which unfortunately, are extremely demanding in resources including but not limited to processor's speed and the memory size in addition to data transfer rates among these resources. More importantly, various simulators e.g., CloudSim offer rigid design frameworks that are difficult to learn and use, and the created simulations cannot be easily transferred among different simulation frameworks, making their reproducibility, reuse and scaling very difficult.

Simulating real-world systems often requires realistic workload models. In cloud computing these models result from running millions of applications that read and write distributed objects. Although specific requirements for these applications differ, they can be represented as collections of jobs that, in turn, consist of various tasks that perform read and write operations. For example, a map/reduce application consists of mapping and reducing jobs that perform various tasks on key/value pairs, and these tasks read input pairs and write output ones. Depending on specific properties of these applications, which can be modeled as probabilistic distributions of read and write operations, distributed algorithms for load balancing and resource allocation may perform differently depending not only on the underlying network infrastructure topology, but also on what hardware is used to perform these operations and host distributed objects on which these operations are performed. 

Unfortunately, no existing cloud simulators allow researchers to plug different characteristics of the underlying hardware with respect to their effect on the read and write operations, let alone to plug their simulators into the actual cloud to collect this information from the cloud dynamically in a self-correcting optimizing feedback loop. Doing so would enable system researchers to quickly test their ideas and improve them based on highly relevant feedback from such a cloud simulator.

To summarize, problems with all existing simulators can be described across three interlocking dimensions: performance, efficiency and code engineering. To improve performance of  simulators, they should be able to avoid creating internal bottlenecks (e.g., using synchronization mechanisms) while scaling by running on multiple computing nodes without having to redesign the code. In fact, simulations and cloud computing are tightly connected: simulators are designed to run in the cloud to gain performance by exploiting its parallelism and elasticity whereas cloud simulators simulate cloud computing. Efficiency can be achieved by aggressively reducing the sizes of all internal objects created and used as part of the simulation, which is difficult to achieve when objects are required to inherit their functionalities from fat classes located in the underlying simulation framework. Finally, the biggest problem is to create maintainable and reusable simulations quickly and without having to learn special programming languages and sprawling fat object-oriented frameworks. Creating new cloud simulators is often a difficult code engineering problem which requires significant human resources and time to go through the entire software engineering lifecycle to create working simulators. DIALS addresses all these challenges.

<a name="principles"></a>

## What Design Principles Underlie DIALS?
ddd
![DIALS_Diagram.jpg](Images/DIALS_Diagram.jpg)

<a name="how"></a>

## How to Create Monte-Carlo Simulations Using DIALS?
xxx

<a name="what"></a>

## What Simulations Can Adepts Create Using DIALS?
We call a user of DIALS an _Analyst with Domain Expertise and Predictive Technologies (Adept)_ whose job is to create a model of a specific domain and translate this model without writing any code into a simulation that can cover a wide range of scenarios in a shorter period time and with fewer required computing resources. DIALS is designed to address the following goals.

- **Generality**: using DIALS is not specific to a certain domain - Adepts can input a model of their systems into DIALS without using some specific programming framework designed for the domain of this model. The generality of DIALS enables Adepts to integrate previously created simulators into a DIALS simulation as agents that perform computations and collaborate with other agents as part of a larger simulation.

- **Efficiency**: DIALS performs the analysis of the computing environment to determine how much the existing computing resources will support the scale of the required simulation. Based on this analysis DIALS will recommend the distribution of the simulation across multiple hosts, if available, and it will optimize the use of the available resources to produce results within the available budget.

- **Performance**: DIALS delivers high performance across the following estimators: short response time for queries related to the status of the running simulations, high throughput for concurrently running components of a simulation, scalable utilization of computing resources to maintain the desired performance of the simulation, fast data processing, and high data processing bandwidth.

- **Extensibility**: DIALS can be easily extended with complex custom third-party components. For examples, many models require optimization algorithms that are crafted and sold by third-party or created and deployed in-house. Integration of these components into a simulation workflow in DIALS should not take any programming effort -- Adept should provide the address of the component and mappings between the inputs and outputs.

- **Ease of use**: Adepts create models that are based, among other things, on specific terminology, domain-specific concepts and constraints that designate quantitative and qualitative dependencies between concepts. Understanding the semantics of terms, concepts and the constraints differ among Adepts and it is often a subject of heated scientific and technological debates. Requiring Adepts to use a programming framework to create simulators where all key concepts, term and constraints are already defined and encoded in the source code that is often not available to Adepts. As a result, Adepts are required to learn the programming documentation for a chosen simulator and determine how to map the concepts, terms and constraints from the simulator to the system that the Adept is going to model and simulate. Doing so creates a significant entry barrier for Adepts and reduces the flexibility of the simulation platform to model systems that belong to different domains.

Learn more about [[How It Works]] and [[How To Use]].