# Professionalising Statistical Production through Domain-Led Development

Software lifecycles, quality maturity levels and a progressive approach to re-engineering

## Executive summary

Statistical production systems should not be understood solely as monolithic applications to be replaced. They comprise several distinct lifecycles: data, software assets, execution and infrastructure. Each can mature at its own pace. Confusing them risks responding to problems in code quality with infrastructure changes, or treating governance difficulties as purely technical matters.

Domain-led development is not necessarily a collection of isolated scripts or a temporary substitute for an application. Where it is supported by shared software assets, common development practices and appropriate governance, it can provide a sustainable way to develop statistical processes. The people writing the code are also those designing the statistical methods, carrying out checks and interpreting the outputs.

Re-engineering can therefore be viewed as a gradual maturity trajectory rather than a one-off replacement. Software quality is developed through successive capabilities, from exploratory code to shared, reproducible, testable and observable production assets. A production platform complements these assets by providing reliable operating conditions; it cannot compensate for poorly maintained statistical code.

## 1. Why reconsider the paradigm?

### Reframing the question

It is often unhelpful to set domain-led development against the idea of a dedicated application. A more useful question is: which elements of a statistical production system call for gradual improvement of the software assets, and which are more naturally the responsibility of a production platform? These approaches address different needs. Software assets embody statistical methods and business rules; the platform provides the conditions for their reliable operation.

### A gradual maturity trajectory

Re-engineering can be understood as the progressive improvement of existing software assets, drawing on shared development practices, code governance and increasing quality requirements. This does not undermine the case for a production platform. Rather, it prepares the ground for one by establishing robust and maintainable software that can be operated under more demanding conditions.

## 2. Decomposing a statistical production system

### A statistical production system is not a single object

Discussions about re-engineering often assume that a statistical production system is one system to be modernised as a whole. In practice, it consists of distinct systems, each governed by its own logic, specialist skills and requirements. Without this distinction, a code-quality problem may be addressed through infrastructure changes, or a governance problem through a new technical tool.

### The data lifecycle

The first lifecycle concerns data: the transformations undergone from collection to dissemination and archiving, including validation, processing and statistical analysis. Its central question is: how do data change throughout their existence? It describes the data journey, but does not directly assess the quality of the software processing those data or the conditions under which it runs.

### The software asset lifecycle

The second concerns software assets: how statistical processing code is developed, shared, maintained and improved over time. This encompasses structure, documentation, version control, testing and maintainability. Its central question is: how do the processing routines evolve over time? It concerns the code itself, independently of the operational conditions of its execution.

### The execution lifecycle

The third concerns execution: how production runs are started, monitored, diagnosed and, where necessary, restarted. Its central question is: how does the production system operate from day to day? This lifecycle does not determine the statistical methods or development choices. Its purpose is to make processing reliable, repeatable and manageable in operation.

### The infrastructure lifecycle

The fourth concerns infrastructure: computing capacity, storage, security, environments and the technical services needed to operate production. Its central question is: under what conditions is the system run? Infrastructure determines performance, resilience and security, but not the intrinsic statistical quality of the processing logic.

### A modular approach to re-engineering

Each lifecycle can develop at its own pace. Software assets can be professionalised without immediately replacing production infrastructure. Conversely, infrastructure modernisation does not, in itself, improve code quality. This modular view helps target interventions, clarify responsibilities and establish a coherent, realistic progression. The maturity of the software assets is therefore a separate undertaking, complementary to improvements in data, execution and infrastructure.

## 3. A maturity trajectory for software assets

### Quality is a trajectory, not a state

Professionalising software assets is a gradual process. Each stage adds capabilities and reduces certain risks. The progression is cumulative rather than a series of disruptive replacements. It is not a uniform standard to be imposed on all code: exploratory work, a methodological prototype and a recurring production process do not require identical levels of structure, documentation or assurance.

Quality requirements should evolve with use. The aim is not to adopt every good practice from the outset, but to introduce those that become relevant as the role of the software changes. The practical questions are where an asset stands, which maturity level is appropriate next and what is needed to reach it.

### Level 1 — Disposable code

This level covers exploration, prototyping and experimentation. The aim is to answer a question or test an idea quickly, not to build a lasting system. Speed takes precedence over robustness; documentation is minimal, processing is often linear and reuse is not a priority.

Capability gained: explore rapidly while accepting a degree of imperfection.

### Level 2 — Useful script

The code proves useful and its author reuses it. The objective is no longer a one-off result but the ability to repeat the processing when required. Functions are separated from the main script and named to reflect their statistical purpose, improving comprehension and limiting errors on reuse.

Capability gained: reuse an existing, previously tried solution.

### Level 3 — Production script

The processing becomes a regular part of statistical production. Producing the correct result once is no longer sufficient: it must be produced reliably at every scheduled run. Errors and exceptional cases must be anticipated, dependencies controlled and excessive manual intervention avoided.

Capability gained: produce regularly with a level of reliability consistent with operational requirements.

### Level 4 — Shared code

The software no longer depends on one individual. It becomes a collective asset that several developers can understand, maintain and extend without relying on tacit knowledge. Version control, code review, shared conventions, project documentation and traceable changes become essential. Documentation becomes part of the asset itself.

Capability gained: transfer knowledge and make the code accessible to others.

### Level 5 — Reproducible code

The asset becomes less dependent on its original environment. Another person can rerun it elsewhere without relying on an idiosyncratic local configuration. Reproducibility requires control of software dependencies, data paths and execution parameters, not merely preservation of the source code.

Capability gained: rerun the same processing and obtain the same results under controlled conditions.

### Level 6 — Verifiable code

When an asset becomes critical, confidence cannot rest solely on developers’ experience. Unit tests, assertions and statistical or domain-specific checks complement human review. The purpose is not to eliminate every error but to identify abnormal behaviour early and limit its consequences.

Capability gained: establish confidence through explicit verification mechanisms.

### Level 7 — Observable code

Quality depends not only on final outputs but also on understanding what happened during a run, particularly when something fails. Dependencies between processing stages are explicit, and each run produces usable evidence. Orchestration, structured logging and execution reports help locate, investigate and correct incidents.

Capability gained: understand how the production system actually behaves.

### Level 8 — Mature software assets

The software constitutes a genuine production asset: shared, reproducible, verifiable, observable, documented and transferable. Changes can be made without unnecessarily jeopardising production, because checks and monitoring help anticipate their effects. The central task becomes sustained evolution while maintaining quality.

Capability gained: combine long-term stability with adaptability.

### A guide, not a universal target

This trajectory does not imply that every piece of exploratory code should become a fully mature production component. Each process should be assessed according to its role, its risks and its actual use. The objective is the appropriate level of maturity, not automatic progression to the final level. Each stage requires additional practices, skills and, where justified, tools. Professionalisation is therefore a coherent accumulation of capabilities rather than a wholesale break with existing work.

## 4. What domain-led development can achieve

### A different development model

Domain-led development is often associated with locally written scripts intended to meet immediate needs. This describes some historical practices but not the full range of possibilities. With shared assets, common rules and suitable governance, it is not an inferior form of application development. Its defining feature is that the people implementing the processes also design the statistical methods, carry out the checks and use the results.

### A short feedback loop

Users and developers are often the same people. Problems can be detected as processes are used; methodological changes can be incorporated without lengthy handovers; and lessons from production directly inform further development. This creates a short, practical feedback loop that supports continuous improvement.

### Statistical expertise embedded in the code

Much of the value in statistical production resides in domain rules: checks, specialist treatments, imputation methods and the correction of anomalies. When domain teams develop the software, this knowledge is embedded directly in the code. The code becomes an extension of statistical methods rather than merely a technical translation of a formal specification.

### Continuous evolution

Domain-led development allows incremental improvements without abrupt disruption: simplifying processing, improving readability, adding controls, building analytical tools and updating documentation. Introduced gradually, these changes preserve accumulated knowledge and continuity of existing processes.

### Innovation close to production

Teams closest to production encounter operational difficulties first and are well placed to devise appropriate solutions. Tools designed to support the inspection and validation of time series illustrate how software assets can improve not only statistical processing but also the conditions under which outputs are analysed and checked.

### Autonomy within a framework

Autonomy does not mean an absence of standards. It operates within a structured environment of development practices, software governance and operational capabilities. Domain-led development is not a substitute for a production platform: it provides a natural development model for statistical processing, while the platform supplies the assurances needed for deployment and sustained operation.

## 5. The next levels of maturity

### Incremental refactoring rather than wholesale rewriting

A sound first step in improving a legacy component is to document its inputs, transformations, statistical rules, outputs and interactions with other processes. Such a functional map has value even before any technical changes are made. Processing can then be refactored incrementally, prioritising critical functions and comparing each replacement rigorously with existing behaviour to preserve statistical continuity. This limits the risks of a complete rewrite.

### Strengthening verification

Unit tests, assertions and automated statistical checks can be introduced progressively, particularly for sensitive processing. Their purpose is to reduce silent errors and protect production when changes are made.

### Making dependencies explicit

Clear descriptions of dependencies between processes make the system easier to understand, maintain and selectively rerun. The sequence of operations ceases to depend on undocumented knowledge.

### Improving observability

Structured logs, execution reports and diagnostic tools help explain how results were obtained and identify the origins of incidents more quickly. These improvements form a continuous maturity trajectory, not a collection of unrelated technical objectives.

## 6. Conditions for success

### Capabilities within domain teams

Software assets remain first and foremost domain assets. Statistical teams should retain responsibility for the rules, methods and treatments they understand and use. Their proximity to production is an advantage, provided they have the skills and time needed to maintain the assets collectively.

### Specialist support

Some changes require additional technical or methodological expertise, for instance in software architecture, code organisation or quality assurance. External or central support should strengthen the domain teams’ capabilities rather than replace them. Its value lies in transferring methods, providing an independent perspective and removing obstacles while leaving ownership with those responsible for statistical production.

### Time for maintenance

Refactoring, code review, documentation, knowledge transfer and preventive maintenance may be less visible than new features, but they are essential. If repeatedly deferred, technical debt accumulates and constrains future change. Continuous improvement must therefore be treated as part of normal production work.

### Operational capabilities

Some requirements concern the conditions of execution rather than statistical logic. These may need shared infrastructure, operational expertise and responsibilities distinct from those of the domain teams. The allocation of responsibilities can evolve as the system matures.

## 7. The role of a production platform

### Continuity rather than an alternative

A distinction is needed between the minimum execution environment required for routine production and an advanced production platform. A platform should not be expected to repair fragile or poorly structured software. It offers reliable operating conditions for software assets whose statistical logic and maintenance are already under control.

### Two complementary responsibilities

Software assets answer: how do we produce the correct statistical result? A production platform answers: how do we ensure that this production operates reliably, securely and sustainably? Neither replaces the other. Good infrastructure does not compensate for unmaintainable code, and good code alone cannot guarantee dependable operations.

### Platform capabilities

Dedicated infrastructure may provide scheduling and orchestration, execution monitoring, identity and access management, security, resource management and recovery mechanisms. These capabilities concern the conditions of routine operation, rather than the statistical logic itself.

### A clear division of responsibilities

Domain teams retain responsibility for statistical processing, domain rules, code quality and statistical controls. Platform teams take responsibility for the shared operational services and technical guarantees. This division allows each to concentrate on its expertise and avoids unnecessary dependencies.

### A progressive transition

A production platform need not be the starting point. It can be introduced as a later step, when sufficiently mature software assets and operational needs make its additional capabilities worthwhile. The platform is then an extension of professionalisation, not a replacement for it.

## 8. An open-ended approach

A maturity roadmap should be treated as a reference framework, not a fixed programme. Each stage should provide tangible benefits while preparing the next. Priorities should reflect actual risks, production constraints and available capabilities. Incremental progress reduces the risk of disruptive changes and preserves the ability to adapt the approach over time.

## Conclusion

Professionalising statistical production cannot be reduced to introducing a new application or infrastructure. It also means treating statistical code as a collective, maintainable asset, improving its quality through successive capabilities and separating software development from the conditions of execution.

Domain-led development can be a durable model rather than a provisional arrangement pending a dedicated application, provided it is embedded in suitable practices and governance. A production platform remains valuable, but its role is to operate and secure the software assets, not to replace the statistical expertise they embody.

Re-engineering is therefore best understood as continuous improvement rather than a one-off transition from an old system to a fixed target. Each improvement in the software assets strengthens statistical production and makes further development possible.
