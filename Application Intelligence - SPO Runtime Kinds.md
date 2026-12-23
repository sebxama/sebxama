# **Application Intelligence** {#application-intelligence}

## Semantic Streams Augmentation {#semantic-streams-augmentation}

2026 Sebastián Samaruga. [https\://sebxama.blogspot.com](https://sebxama.blogspot.com)

This work is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

**Table of contents:**

[Application Intelligence](#application-intelligence)

[Semantic Streams Augmentation](#semantic-streams-augmentation)

[Document conventions](#document-conventions)

[1\. Purpose and scope](#1.-purpose-and-scope)

[1.1 Purpose](#1.1-purpose)

[1.2 Architectural vision](#1.2-architectural-vision)

[1.3 In scope](#1.3-in-scope)

[1.4 Out of scope unless separately specified](#1.4-out-of-scope-unless-separately-specified)

[1.5 Summary](#1.5-summary)

[1.5.1 Infer intra- and inter-application use cases](#1.5.1-infer-intra--and-inter-application-use-cases)

[1.5.2 Features exposing the unified systems facade](#1.5.2-features-exposing-the-unified-systems-facade)

[1.6 Central architectural principle](#1.6-central-architectural-principle)

[1.7 Architectural flow](#1.7-architectural-flow)

[2\. Core concepts and terminology](#2.-core-concepts-and-terminology)

[3\. Foundational SPO semantic model](#3.-foundational-spo-semantic-model)

[3.1 Base entities](#3.1-base-entities)

[3.1.1 Base Object Model N-Triples Serialization and Retrieval](#3.1.1-base-object-model-n-triples-serialization-and-retrieval)

[Base Model RDFS ontology schema](#base-model-rdfs-ontology-schema)

[Employee / Employer instance data](#employee-/-employer-instance-data)

[Serialization and retrieval lifecycle](#serialization-and-retrieval-lifecycle)

[3.2 Statements](#3.2-statements)

[3.2.1 Statements are Hierarchical Resource Occurrences](#3.2.1-statements-are-hierarchical-resource-occurrences)

[3.2.2 Statements as Type Definition Patterns](#3.2.2-statements-as-type-definition-patterns)

[3.2.3 Terminal and nonterminal matching semantics](#3.2.3-terminal-and-nonterminal-matching-semantics)

[3.2.4 Statement reification and runtime roles](#3.2.4-statement-reification-and-runtime-roles)

[3.3 Hierarchical contextual axes and relationship type inference](#3.3-hierarchical-contextual-axes-and-relationship-type-inference)

[3.3.1 Contextual axis hierarchy semantics](#3.3.1-contextual-axis-hierarchy-semantics)

[3.3.2 Relationship type inference](#3.3.2-relationship-type-inference)

[3.3.3 Relationship types and illustrative examples](#3.3.3-relationship-types-and-illustrative-examples)

[3.4 Resource and occurrence semantics](#3.4-resource-and-occurrence-semantics)

[3.5 Runtime Kinds, pattern interpretation, and aggregation](#3.5-runtime-kinds,-pattern-interpretation,-and-aggregation)

[Three positional Kind projections](#three-positional-kind-projections)

[Kinds as extensional functional definitions](#kinds-as-extensional-functional-definitions)

[Root Resources and inferred layer Kinds](#root-resources-and-inferred-layer-kinds)

[Statement pattern interpretation](#statement-pattern-interpretation)

[Runtime Kind aggregation](#runtime-kind-aggregation)

[4\. Application Intelligence: Augmentation pipeline](#4.-application-intelligence:-augmentation-pipeline)

[4.1 Augmentation Orchestrator Agent](#4.1-augmentation-orchestrator-agent)

[4.2 Data Service Agent](#4.2-data-service-agent)

[4.3 Information Service Agent](#4.3-information-service-agent)

[4.4 Knowledge Service Agent](#4.4-knowledge-service-agent)

[4.5 Activation phase and DCI encoding](#4.5-activation-phase-and-dci-encoding)

[4.6 Service Endpoint Component](#4.6-service-endpoint-component)

[4.7 Cross-layer Merge and Occurrence synchronization](#4.7-cross-layer-merge-and-occurrence-synchronization)

[4.8 Shared helper services and State / IO boundary](#4.8-shared-helper-services-and-state-/-io-boundary)

[5\. Messaging and streaming infrastructure](#5.-messaging-and-streaming-infrastructure)

[5.1 Messaging model](#5.1-messaging-model)

[5.2 Stream topics and agents](#5.2-stream-topics-and-agents)

[5.3 Reliability requirements](#5.3-reliability-requirements)

[5.4 Messaging Pipeline](#5.4-messaging-pipeline)

[5.4.1 Base Model Message format and representation](#5.4.1-base-model-message-format-and-representation)

[6\. Merge evidence and inference approaches](#6.-merge-evidence-and-inference-approaches)

[6.1 Statement patterns as declarative merge contracts](#6.1-statement-patterns-as-declarative-merge-contracts)

[6.1.1 Pattern evaluation inputs and outputs](#6.1.1-pattern-evaluation-inputs-and-outputs)

[6.2 FCA component-driven merge evidence](#6.2-fca-component-driven-merge-evidence)

[6.2.1 Inputs and outputs](#6.2.1-inputs-and-outputs)

[6.3 CPPE component-driven merge evidence](#6.3-cppe-component-driven-merge-evidence)

[6.3.1 Inputs and outputs](#6.3.1-inputs-and-outputs)

[6.4 ML component-driven merge evidence](#6.4-ml-component-driven-merge-evidence)

[6.4.1 Inputs and outputs](#6.4.1-inputs-and-outputs)

[6.5 Layer and evidence collaboration](#6.5-layer-and-evidence-collaboration)

[7\. Datasources](#7.-datasources)

[7.1 Datasource adapters](#7.1-datasource-adapters)

[7.1.1 State / IO Functional Monadic Approach](#7.1.1-state-/-io-functional-monadic-approach)

[8\. Unified API facade and agent integration](#8.-unified-api-facade-and-agent-integration)

[8.1 Dynamic DCI Contexts and Interactions API](#8.1-dynamic-dci-contexts-and-interactions-api)

[8.2 Resource representation and navigational state](#8.2-resource-representation-and-navigational-state)

[8.3 MCP binding](#8.3-mcp-binding)

[8.4 Distributed identity and endpoint discovery](#8.4-distributed-identity-and-endpoint-discovery)

[8.5 Dynamic API Endpoints](#8.5-dynamic-api-endpoints)

[8.5.1 Resource Representation and Navigational State](#8.5.1-resource-representation-and-navigational-state)

[8.5.2 State / IO Functional Monadic Approach](#8.5.2-state-/-io-functional-monadic-approach)

[8.6 Dynamic API Endpoints Dynamic Frontend](#8.6-dynamic-api-endpoints-dynamic-frontend)

[9\. Statements as pattern definitions](#9.-statements-as-pattern-definitions)

[9.1 Purpose and scope](#9.1-purpose-and-scope)

[9.2 Type Definition Statement structure](#9.2-type-definition-statement-structure)

[9.3 Nonterminals, terminals, and raw Statements](#9.3-nonterminals,-terminals,-and-raw-statements)

[9.4 Pattern matching and Kind resolution](#9.4-pattern-matching-and-kind-resolution)

[9.5 Hierarchical patterns and parent relationship Kinds](#9.5-hierarchical-patterns-and-parent-relationship-kinds)

[9.6 Statement patterns across the Augmentation phases](#9.6-statement-patterns-across-the-augmentation-phases)

[9.7 Validation, provenance, and truth maintenance](#9.7-validation,-provenance,-and-truth-maintenance)

[9.8 Errors, ambiguity, and incremental recomputation](#9.8-errors,-ambiguity,-and-incremental-recomputation)

[10\. Formal Concept Analysis (FCA) Component](#10.-formal-concept-analysis-\(fca\)-component)

[10.1 Purpose](#10.1-purpose)

[10.2 Complementary formal contexts](#10.2-complementary-formal-contexts)

[10.3 Schema inference workflow](#10.3-schema-inference-workflow)

[10.4 Incremental FCA and safeguards](#10.4-incremental-fca-and-safeguards)

[10.5 Formal context](#10.5-formal-context)

[10.6 Formal concepts](#10.6-formal-concepts)

[10.7 FCA-driven grammar induction](#10.7-fca-driven-grammar-induction)

[10.8 FCA-driven merge](#10.8-fca-driven-merge)

[10.9 Incremental FCA](#10.9-incremental-fca)

[11\. Contextual Prime Product Embeddings (CPPE) Component](#11.-contextual-prime-product-embeddings-\(cppe\)-component)

[11.1 Purpose](#11.1-purpose)

[11.2 Prime identifiers and Resource embeddings](#11.2-prime-identifiers-and-resource-embeddings)

[11.3 Relational Context Vectors and schema archetypes](#11.3-relational-context-vectors-and-schema-archetypes)

[11.4 CPPE operators](#11.4-cppe-operators)

[11.5 Instance checking and subsumption](#11.5-instance-checking-and-subsumption)

[11.6 Property-chain composition](#11.6-property-chain-composition)

[11.7 Graph pipeline algebra and stream actions](#11.7-graph-pipeline-algebra-and-stream-actions)

[11.8 Numerical querying and traversal](#11.8-numerical-querying-and-traversal)

[11.9 Role and constraints](#11.9-role-and-constraints)

[11.10 FCA and CPPE cooperation](#11.10-fca-and-cppe-cooperation)

[12\. Machine Learning (ML) Component](#12.-machine-learning-\(ml\)-component)

[12.1 Purpose](#12.1-purpose)

[12.2 Graph-derived features and training evidence](#12.2-graph-derived-features-and-training-evidence)

[12.3 Layer-specific ML responsibilities](#12.3-layer-specific-ml-responsibilities)

[12.3.1 Aggregation — classification](#12.3.1-aggregation-—-classification)

[12.3.2 Alignment — clustering](#12.3.2-alignment-—-clustering)

[12.3.3 Activation — regression](#12.3.3-activation-—-regression)

[12.4 Runtime and implementation option: Apache Spark](#12.4-runtime-and-implementation-option:-apache-spark)

[12.5 Model governance and semantic materialization](#12.5-model-governance-and-semantic-materialization)

[13\. Eclipse RDF4J triple store, ontology, and retrieval implementation](#13.-eclipse-rdf4j-triple-store,-ontology,-and-retrieval-implementation)

[13.1 Repository topology and ownership](#13.1-repository-topology-and-ownership)

[13.2 Base Model ontology and layer root schemas](#13.2-base-model-ontology-and-layer-root-schemas)

[13.3 SAIL views, SHACL/ShEx validation, and SPARQL access](#13.3-sail-views,-shacl/shex-validation,-and-sparql-access)

[13.4 N-Triples serialization, Statement retrieval, and merge lifecycle](#13.4-n-triples-serialization,-statement-retrieval,-and-merge-lifecycle)

[13.5 Transactions, provenance, and governing invariants](#13.5-transactions,-provenance,-and-governing-invariants)

---

## Document conventions {#document-conventions}

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** express requirement strength.

This specification consolidates the two source documents. Repeated proposals have been unified; compatible concepts have been retained; implementation-dependent proposals are identified as design choices or validation items rather than asserted as proven properties. The framework is an inferred semantic integration and execution layer over existing applications, not a replacement canonical database or a CRUD schema merger.

# 1\. Purpose and scope {#1.-purpose-and-scope}

## 1.1 Purpose {#1.1-purpose}

The framework ingests semantic graph data exported from heterogeneous applications and represents it in one shared **Subject–Predicate–Object (SPO) Base Model**. It progressively derives:

1. runtime positional and domain Kinds over Resource Occurrences;  
2. hierarchical Statement patterns and reusable Type Definition Statement productions;  
3. Information Facts, dimensional Axes, AxisValues, and hierarchical contextual navigation paths;  
4. cross-source correspondences and inferred Relationship / Player / State structures;  
5. DCI Context, Interaction, Role, and Actor projections from accepted Data, Information, and Knowledge evidence;  
6. layer-specific service APIs rendered from activated, Kind-populated Statement objects; and  
7. provenance-linked state changes and authorized datasource commands where an endpoint supports them.

The framework preserves source identity and provenance, distinguishes observed data from inferred results, and exposes the integrated model through a shared service facade. It does not require replacement of the underlying applications or a merged canonical CRUD schema.

## 1.2 Architectural vision {#1.2-architectural-vision}

The architecture is a semantic augmentation system around existing applications. One generic Base Model represents Resources, Occurrences, and reified SPO Statements. Data, Information, and Knowledge are pattern-selected views over that shared model, not separate object models or repositories with independent identity spaces.

The current layer semantics are:

- **Data — `(Instance, Attribute, Value)`:** source-level instances, attributes, values, and CRUD-relevant resource structure.  
- **Information — `(Fact, Axis, AxisValue)`:** dimensional Facts, contextual Axes, AxisValues, cross-source correspondences, and hierarchical navigation paths.  
- **Knowledge — `(Relationship, Player, State)`:** relationships inferred from Data and Information, their participating Players, and their observed or inferred States. Knowledge is not a separate behavior-definition schema and does not specify application behaviors independently of its evidence.

The three Augmentation phases are cross-cutting. `Augmentation::aggregate` computes runtime Kinds; `Augmentation::align` matches and materializes supported correspondences; and `Augmentation::activate` derives DCI-facing Statement objects from accepted Data, Information, and Knowledge evidence. Activation encodes its DCI projection as generic SPO Statements whose Subject, Predicate, and Object Occurrences are Kind-populated as `(Interaction, Role, Actor)`.

A **Service Endpoint Component** consumes those activated Statement objects, renders the layer-specific service APIs, handles service invocations, and translates requests or edits back into generic Base Model Statement objects for Augmentation to validate, aggregate, align, and commit. The component does not maintain a second semantic model and does not bypass the Orchestrator.

## 1.3 In scope {#1.3-in-scope}

- RDF triple ingestion and datasource adaptation using N-Triples at serialization boundaries;  
- the Resource, Occurrence, Statement, and runtime Kind model;  
- SPO projection classes and runtime SubjectKind, PredicateKind, and ObjectKind aggregation;  
- hierarchical Statements, parent Occurrences, and hierarchical contextual Axes / AxisValues;  
- relationship-type inference with explicit evidence, Type Definition Statement patterns, ontology constraints, and provenance;  
- Data, Information, and Knowledge views over a shared Base Model, with Knowledge derived from Data and Information;  
- terminal/nonterminal Type Definition Statement matching and controlled Kind/production-candidate induction;  
- FCA, CPPE, graph operations, and optional ML/LLM assistance as evidence-producing methods;  
- cross-source matching, clustering, dimensional alignment, and accepted semantic materialization;  
- Activation-phase DCI projection as Kind-populated `(Interaction, Role, Actor)` Statements;  
- a Service Endpoint Component for layer rendering, user/service invocations, and translation back to Augmentation-consumed Base Model Statement objects;  
- provenance, truth maintenance, versioning, replay, incremental processing, messaging, and endpoint discovery.

## 1.4 Out of scope unless separately specified {#1.4-out-of-scope-unless-separately-specified}

- replacing source application databases or requiring every datasource to support write-back;  
- treating inferred equivalence, a Kind match, or a hierarchy candidate as permission to merge or overwrite source records;  
- defining application behavior independently in the Knowledge layer;  
- treating an inferred DCI Interaction as an authorized command or proof that an action was executed;  
- inferring authorization, causal semantics, lifecycle ownership, or destructive composition semantics from structural co-occurrence alone;  
- prescribing a specific programming language, broker, FCA library, or ML runtime. Eclipse RDF4J is the specified triple-store implementation in Topic 13\.

## 1.5 Summary {#1.5-summary}

The system has one generic SPO Base Model and three domain views, each anchored by three bootstrap Root Resources encoded in the Base Model schema:

| Layer | SPO root Resources | Runtime Kind roles |
| :---- | :---- | :---- |
| Data | `(bm:Instance, bm:Attribute, bm:Value)` | `InstanceKind`, `AttributeKind`, `ValueKind` |
| Information | `(bm:Fact, bm:Axis, bm:AxisValue)` | `FactKind`, `AxisKind`, `AxisValueKind` |
| Knowledge | `(bm:Relationship, bm:Player, bm:State)` | `RelationshipKind`, `PlayerKind`, `StateKind` |

The root Resources are terminal pattern anchors; their corresponding Kinds are inferred from the Occurrences and Statements in the layer stream. Knowledge is derived from accepted Data and Information structures. It captures inferred relationships, participating players, and states rather than declaring behaviors or maintaining an independent behavior-definition vocabulary.

The Augmentation phases apply across the views. Aggregation classifies Occurrences and Statements with runtime Kinds; Alignment clusters and matches resources, facts, axes, relationships, and states; Activation converts the aligned evidence into DCI-facing output. Activation emits generic Statement objects whose three Occurrences have the DCI projection `(Interaction, Role, Actor)` and whose runtime Kind roles are populated. This projection is not the Knowledge layer's bootstrap root schema.

The Service Endpoint Component renders each layer as a service domain and translates user/service invocations back into Base Model Statement objects. Its layer contracts are Data CRUD-like services with DCI Actors, Information dimensional navigation with DCI Contexts and Roles, and Knowledge Relationship Occurrence services represented through DCI Interactions and Contexts.

### 1.5.1 Infer intra- and inter-application use cases {#1.5.1-infer-intra--and-inter-application-use-cases}

- **Data view:** raw source Statements are hydrated into generic Resources, Occurrences, and Statements. The `(Instance, Attribute, Value)` root selects entity/property/value structure. Repeated records such as `(:developerA, :worksOn, :projectB)` can support runtime Kinds without changing source identities.  
- **Information view:** Facts connect to Axes and AxisValues. Axes and their values may form parent hierarchies such as `Geography → Country → Region → City` or `Calendar → Year → Quarter → Month → Day`. Multiple dimensions are represented by multiple SPO Statements, not by adding another positional slot. These paths support dimensional drill navigation and cross-source comparison.  
- **Knowledge view:** the `(Relationship, Player, State)` root selects relationship structures inferred from Data and Information. For example, price observations in Data combined with temporal and regional axes in Information may support an inferred product-price-trend Relationship, its Player (the product), and its State (for example, rising or stable). Such a result is an inference with provenance, not a declared behavior or an executed action.  
- **DCI projection:** Activation maps accepted Knowledge relationships and their Information context into DCI Interactions, Roles, and Actors. DCI Contexts group relevant Interaction occurrences; Roles describe participation; Actors identify participating Resources or agents. This is a derived interaction representation, not a new Knowledge root schema.  
- **Use-case exposure:** the framework exposes Data services in which Actors participate in CRUD-like workflows; Information services in which Roles navigate dimensional Context paths; and Knowledge services in which DCI Interactions expose inferred Relationship Occurrences within Contexts.  
- **Evidence methods:** FCA and CPPE provide deterministic structural and relational evidence; optional ML/LLM components may rank candidates or estimate state transitions. These methods do not replace explicit pattern matching, validation, provenance, or acceptance policy.

### 1.5.2 Features exposing the unified systems facade {#1.5.2-features-exposing-the-unified-systems-facade}

- **Shared SPO Base Model:** the Orchestrator owns the Resource / Occurrence / Statement identity space and N-Triples serialization boundary. Runtime projections and Kind roles are computed in memory and carried in Base Model Messages.  
- **Layered semantic views:** Data and Information interpret source and dimensional evidence; Knowledge derives Relationship / Player / State Statements from the accepted Data and Information views.  
- **Cross-cutting Augmentation:** Aggregate, Align, and Activate operate over the composite graph, while respecting the root patterns and dependencies of each layer.  
- **Runtime Kind aggregation:** one consolidated Kind aggregation topic carries layer aggregation requests and results for SubjectKind, PredicateKind, and ObjectKind.  
- **Hierarchical axes and relationship inference:** parent chains and evidence-bearing SPO Statements support contextual paths and relationship categories such as containment, composition, taxonomy/type, ordering, dependency, and state transition.  
- **DCI activation:** Activation emits Kind-populated `(Interaction, Role, Actor)` Statement objects, with Contexts derived as application-level grouping/navigation scopes.  
- **Service Endpoint Component:** one component renders the three layer service domains, accepts user/service invocations, and converts them into generic Base Model Statement objects consumed by Augmentation.  
- **API and agent integration:** discoverable REST/HAL-style endpoints and optional MCP bindings expose Resources, dimensional navigation, DCI projections, provenance, and governed service operations.  
- **RDF infrastructure:** Eclipse RDF4J provides N-Triples parsing/writing, repository transactions, SPARQL access, and SAIL composition; RDFS/OWL, SHACL/ShEx, and Statement-pattern matching retain distinct responsibilities.

## 1.6 Central architectural principle {#1.6-central-architectural-principle}

The SPO Base Model is both the semantic substrate being interpreted and the recursive representation of patterns, productions, recognitions, hierarchies, and derivations. Persisted semantics use only Resource, Occurrence, and Statement entities. Subject, Predicate, and Object projection classes and the Kind hierarchy are computed at runtime.

Data and Information provide source and dimensional evidence. Knowledge is a derived view over those accepted results, with `(Relationship, Player, State)` as its root signature. DCI Contexts, Interactions, Roles, and Actors are Activation/API projections; in particular, `(Interaction, Role, Actor)` is the Activation output signature and MUST NOT be mistaken for the Knowledge root schema. A recognized relationship or DCI projection is not itself an authorization or execution result.

## 1.7 Architectural flow {#1.7-architectural-flow}

1. Consume datasource RDF triples through the Orchestrator, retaining source identifiers, source graph identity as provenance, timestamps, and versions.  
2. Parse N-Triples with RDF4J Rio and hydrate the shared generic Base Model of Resources, Occurrences, and Statements.  
3. Publish generic Base Model Message streams to the Data view; Aggregate computes supported Data Kinds and Align resolves accepted entity, attribute, and value correspondences.  
4. Evaluate Information Statements, including dimensional Facts, Axes, AxisValues, and hierarchical contextual paths; Aggregate and Align compute and validate their runtime Kinds and correspondences.  
5. Derive the Knowledge `(Relationship, Player, State)` view from accepted Data and Information evidence. Knowledge Aggregation computes `RelationshipKind`, `PlayerKind`, and `StateKind`; Knowledge does not author an independent behavior specification.  
6. Run Activation over the aggregated/aligned views. Emit generic, Kind-populated DCI Statement objects with the SPO projection `(Interaction, Role, Actor)` and associated Context grouping metadata.  
7. Publish the activated Statement objects to the Service Endpoint Component, which renders the Data, Information, and Knowledge service APIs for UI or machine exposition.  
8. Translate a service invocation or edition request back into generic Base Model Statement objects and publish them to the Augmentation Orchestrator with correlation, provenance, and authorization evidence.  
9. Validate, aggregate, align, and accept or reject the returned Statement objects. Commit accepted changes transactionally and publish dependent Base Model Messages; serialize datasource-facing snapshots/deltas as N-Triples.

The implementation SHOULD favor immutable semantic values, deterministic transformations for fixed inputs and versions, explicit computational state, provenance-preserving inference, and controlled IO effects.

# 2\. Core concepts and terminology {#2.-core-concepts-and-terminology}

| Term | Meaning |
| :---- | :---- |
| Resource | Identifiable semantic entity, normally addressed by a URI. |
| Occurrence | A Resource participating in a Statement through a Subject, Predicate, or Object Occurrence, with an optional parent and runtime Kind role. |
| Statement | A reified semantic occurrence with exactly Subject, Predicate, and Object positions. |
| SPO | The three positional roles: Subject, Predicate, Object. |
| Kind | A runtime classification/generalization over Occurrences and their shared structural attributes and values; also a grammar nonterminal and potential functional resolver. |
| Raw Statement | An ordinary source assertion represented in SPO form. |
| Hierarchical Statement | A Statement that participates in containment, taxonomy, ordering, dependency, state progression, or another parent/child relationship. |
| Contextual Axis | An Information-layer Axis or AxisValue whose Occurrences may participate in a parent hierarchy used to navigate Facts through dimensional paths. |
| Relationship | A Knowledge-layer Subject root Resource whose occurrences identify inferred relationships derived from Data and Information evidence. |
| Player | A Knowledge-layer Predicate root Resource identifying a participating Resource or Occurrence in an inferred Relationship. It is a domain vocabulary term and is distinct from the Base Model `Occurrence.player` property that links any Occurrence to its player Resource. |
| State | A Knowledge-layer Object root Resource identifying an observed or inferred state associated with a Relationship and Player. |
| Production | A reusable Type Definition Statement pattern, represented as a hierarchical Statement, for matching or constraining semantic structures. |
| Production occurrence | A parsed Statement / Occurrence structure matched to a Type Definition Statement production, or a validated structure materialized by an owning Augmentation process. |
| Grammar / Type Definition hierarchy | A versioned hierarchy of reified Type Definition Statements, Kind symbols, constraints, attributes, and resolution semantics. |
| Derivation | A recorded process that produces an interpretation, alignment, inferred Statement, or state transition from input evidence and rules. |
| Layer root / upper Type Definition hierarchy | A layer-specific triplet of bootstrap Root Resources and its hierarchical Type Definition Statements describing a domain view. |
| Domain view | One of the three pattern-selected Base Model views (Data, Information, Knowledge) over the shared Base Model; none has a specialized object model or exclusive processing phase. |
| Augmentation process | One of the cross-cutting operations `aggregate`, `align`, or `activate`, applied across the Data, Information, and Knowledge views. |
| Dimensional fact | An Information-layer Fact associated with one or more Axes and AxisValues through separate SPO Statements. |
| DCI Context | An Activation/API grouping and navigation scope for DCI Interactions and Roles; it is not a Base Model position, layer root Resource, or Kind family. |
| DCI Interaction | An Activation-produced Statement projection of an inferred Relationship; it is not a Knowledge behavior definition or proof of execution. |
| DCI Role / Actor | A Role describes a participation relation in an activated Interaction; an Actor identifies the participating Resource or agent. |
| Service Endpoint Component | The component that renders layer-specific APIs from activated Kind-populated Statements and translates invocations back into generic Base Model Statement objects for Augmentation. |

# 3\. Foundational SPO semantic model {#3.-foundational-spo-semantic-model}

The persisted Base Model entity hierarchy is **Resource → Occurrence → Statement**. These are the only Base Model entity types serialized as RDF instances. A semantic Statement has exactly three positions: **Subject, Predicate, and Object (SPO)**. The Subject, Predicate, and Object names are runtime projection classes over the linked Occurrences; they are not additional persisted entity types.

`Kind` is a runtime classification abstraction. Its three positional families are `SubjectKind`, `PredicateKind`, and `ObjectKind`. Their instances and an Occurrence's `role` binding are computed during a layer's Aggregation phase and are carried in enriched Base Model Messages. Runtime Kind objects and Occurrence role bindings are not serialized as RDF triples.

The Base Model therefore distinguishes:

- Resource identity;  
- Occurrence identity and participation;  
- Statement identity and its three explicit SPO links;  
- runtime Subject/Predicate/Object projections;  
- runtime Kind classification and Occurrence role bindings.

The Data, Information, and Knowledge layers are pattern-selected views over the same Base Model. Their bootstrap roots are Resource instances declared in the Base Model schema, not persisted Kind instances:

| Layer | Subject root Resource | Predicate root Resource | Object root Resource |
| :---- | :---- | :---- | :---- |
| Data | `bm:Instance` | `bm:Attribute` | `bm:Value` |
| Information | `bm:Fact` | `bm:Axis` | `bm:AxisValue` |
| Knowledge | `bm:Relationship` | `bm:Player` | `bm:State` |

The former layer-leading Occurrences that classified Statements are now represented by the layer Statement's **Subject** and its inferred `SubjectKind`. There is no fourth Statement position, Base Model Context projection, or Context classification family. Knowledge root Resources are `bm:Relationship`, `bm:Player`, and `bm:State`; their Kinds are inferred from Data and Information evidence. DCI Contexts remain Activation/API grouping scopes only. The DCI projection `(Interaction, Role, Actor)` is emitted by Activation and is not the Knowledge root signature.

## 3.1 Base entities {#3.1-base-entities}

The Augmentation Pipeline uses publish/subscribe messaging over the common Base Model entities and Statements. **N-Triples is the canonical RDF serialization for datasource interchange, repository export, snapshots, and deltas at the Orchestrator boundary.** Each N-Triples record has exactly the standard form `subject predicate object .`; there is no graph name. Source dataset/graph identity, where supplied by a datasource, MUST be retained as ordinary provenance metadata (for example, a `bm:sourceGraph` link or source-record descriptor), not as an N-Triples graph position.

A serialized semantic Statement is reified as an RDF Resource with `bm:subject`, `bm:predicate`, and `bm:object` links to Occurrences. Each Occurrence identifies the Resource it represents through `bm:player`, may identify the Statement in which it participates through `bm:inStatement`, and may identify an optional hierarchical parent through `bm:parent`. This reification preserves Occurrence identity, hierarchy, and runtime classification inputs while keeping the RDF wire format strictly N-Triples.

The Data, Information, and Knowledge services consume and produce Base Model Messages containing generic reified SPO Statement instances selected by their bootstrap root Resources and descendant Type Definition Statement patterns. Layer views are instance-data selections over the shared Base Model, not specialized object models. The cross-cutting Augmentation phases operate across all views. N-Triples is used at datasource and repository serialization boundaries; internal layer exchanges use Base Model Message encoding.

The persisted Base Object Model consists only of `Resource`, `Occurrence`, and `Statement`. Subject, Predicate, and Object projection classes, Kind classes, and runtime Occurrence role bindings are object-model views populated during Aggregation:

```
class Resource
  + ID : URI
  + primeID : BigInteger
  + occurrences : Occurrence[]       // runtime inverse index of Occurrence.player

class Occurrence extends Resource
  + player : Resource
  + inStatement : Statement?         // statement in which this occurrence participates
  + parent : Occurrence?             // optional hierarchical parent link
  + role : Kind?                     // runtime-only; populated during Aggregation

class Statement extends Occurrence
  + subject : Subject
  + predicate : Predicate
  + object : Object

// Runtime positional projections; not serialized as RDF classes.
class Subject extends Occurrence
class Predicate extends Occurrence
class Object extends Occurrence

abstract class Kind<PlayerType, AttributeType, ValueType>
  + getPlayers() : PlayerType[]
  + getAttributes(player : PlayerType) : AttributeType[]
  + getValues(player : PlayerType, attribute : AttributeType) : ValueType[]
  + getOccurrences() : Occurrence[]

class SubjectKind extends Kind<Subject, Predicate, Object>
class PredicateKind extends Kind<Predicate, Subject, Object>
class ObjectKind extends Kind<Object, Predicate, Subject>

class BaseModelObjectModel
  Map<URI, Resource> resources
  Map<URI, Occurrence> occurrences
  Map<URI, Statement> statements
  RuntimeKindIndex kindIndex             // derived; not serialized
  RuntimeSPOViews spoViews               // derived; not serialized
```

A Resource is identified independently of any one role it plays. Its Occurrences record its participation in Statements. The same Resource MAY be referenced by multiple Occurrences in different Statements, SPO positions, domains, and times. `Resource::occurrences` is reconstructed as an inverse index over `Occurrence.player`; it is not a required serialized property. `Occurrence.role` is a runtime binding to a Kind computed from the relevant layer's pattern and the Occurrence's participation structure.

### 3.1.1 Base Object Model N-Triples Serialization and Retrieval {#3.1.1-base-object-model-n-triples-serialization-and-retrieval}

The Base Model is persisted in an RDF triple store. **The only serialized Base Model entity types are `Resource`, `Occurrence`, and `Statement`.** `Kind`, `SubjectKind`, `PredicateKind`, `ObjectKind`, and the Subject/Predicate/Object projection classes MUST NOT be emitted as independent RDF instances or persisted entity types. The Subject/Predicate/Object projection classes and Kind hierarchy are reconstructed from the persisted Resources, Occurrences, Statements, SPO links, and registered Statement patterns.

**N-Triples is the canonical serialization.** Every record MUST contain exactly three RDF terms followed by a period:

```
<subject> <predicate> <object> .
```

There is no graph-name term or named-graph requirement. RDF4J Rio parses and writes N-Triples; RDF4J Repository / RepositoryConnection provides transactional persistence and SPARQL access; SAIL supplies configured storage and schema-inference behavior. SHACL and optionally ShEx validate graph structure. If an input source is an RDF dataset with named graphs, the adapter MUST preserve source graph identity as explicit provenance Statements or metadata Resources before projecting it into the Base Model's N-Triples serialization.

#### Base Model RDFS ontology schema {#base-model-rdfs-ontology-schema}

The bootstrap ontology declares only the three persisted entity classes and the properties needed to connect them. `Occurrence` is an `rdfs:subClassOf` `Resource`; `Statement` is an `rdfs:subClassOf` `Occurrence`. It does not declare persisted `bm:Kind`, `bm:Subject`, `bm:Predicate`, or `bm:Object` classes. It also does not define a persisted `bm:role` property: an Occurrence's role Kind is a runtime result of layer Aggregation.

The following illustrative N-Triples constitute the minimal RDFS schema and bootstrap root-Resource graph. Full IRIs make each record self-contained:

```
<urn:bm:Resource> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2000/01/rdf-schema#Class> .
<urn:bm:Occurrence> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2000/01/rdf-schema#Class> .
<urn:bm:Occurrence> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <urn:bm:Resource> .
<urn:bm:Statement> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2000/01/rdf-schema#Class> .
<urn:bm:Statement> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <urn:bm:Occurrence> .

<urn:bm:subject> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/1999/02/22-rdf-syntax-ns#Property> .
<urn:bm:subject> <http://www.w3.org/2000/01/rdf-schema#domain> <urn:bm:Statement> .
<urn:bm:subject> <http://www.w3.org/2000/01/rdf-schema#range> <urn:bm:Occurrence> .
<urn:bm:predicate> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/1999/02/22-rdf-syntax-ns#Property> .
<urn:bm:predicate> <http://www.w3.org/2000/01/rdf-schema#domain> <urn:bm:Statement> .
<urn:bm:predicate> <http://www.w3.org/2000/01/rdf-schema#range> <urn:bm:Occurrence> .
<urn:bm:object> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/1999/02/22-rdf-syntax-ns#Property> .
<urn:bm:object> <http://www.w3.org/2000/01/rdf-schema#domain> <urn:bm:Statement> .
<urn:bm:object> <http://www.w3.org/2000/01/rdf-schema#range> <urn:bm:Occurrence> .

<urn:bm:player> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/1999/02/22-rdf-syntax-ns#Property> .
<urn:bm:player> <http://www.w3.org/2000/01/rdf-schema#domain> <urn:bm:Occurrence> .
<urn:bm:player> <http://www.w3.org/2000/01/rdf-schema#range> <urn:bm:Resource> .
<urn:bm:inStatement> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/1999/02/22-rdf-syntax-ns#Property> .
<urn:bm:inStatement> <http://www.w3.org/2000/01/rdf-schema#domain> <urn:bm:Occurrence> .
<urn:bm:inStatement> <http://www.w3.org/2000/01/rdf-schema#range> <urn:bm:Statement> .
<urn:bm:parent> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/1999/02/22-rdf-syntax-ns#Property> .
<urn:bm:parent> <http://www.w3.org/2000/01/rdf-schema#domain> <urn:bm:Occurrence> .
<urn:bm:parent> <http://www.w3.org/2000/01/rdf-schema#range> <urn:bm:Occurrence> .
<urn:bm:primeID> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/1999/02/22-rdf-syntax-ns#Property> .
<urn:bm:primeID> <http://www.w3.org/2000/01/rdf-schema#domain> <urn:bm:Resource> .
<urn:bm:primeID> <http://www.w3.org/2000/01/rdf-schema#range> <http://www.w3.org/2001/XMLSchema#integer> .

<urn:bm:Instance> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .
<urn:bm:Attribute> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .
<urn:bm:Value> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .
<urn:bm:Fact> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .
<urn:bm:Axis> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .
<urn:bm:AxisValue> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .
<urn:bm:Relationship> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .
<urn:bm:Player> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .
<urn:bm:State> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .
<urn:bm:Interaction> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .
<urn:bm:Role> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .
<urn:bm:Actor> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .
```

The `bm:Interaction`, `bm:Role`, and `bm:Actor` entries in this illustrative sample are DCI Activation vocabulary Resources, not Knowledge layer roots. The root IRIs are bootstrap Resources, not schema classes and not Kind entities. Each layer registers its root Resource triplet and derives the applicable SubjectKind, PredicateKind, and ObjectKind from its own stream evidence. Versioned SHACL NodeShapes SHOULD require exactly one `subject`, `predicate`, and `object` link on each complete Statement, validate that the values are Occurrences, validate each Occurrence's `player`, and constrain optional `inStatement`, `parent`, and literal properties. RDFS `domain` and `range` declarations support schema-level typing; they do not enforce cardinality.

`Resource::occurrences` is reconstructed as an inverse index of `Occurrence bm:player Resource`; it need not be emitted as a separate RDF property. `Occurrence.role` is deliberately absent from the serialization schema. Its value is attached to in-memory Occurrence instances by the Aggregation phase and may be included in a Base Model Message as a derived runtime field.

#### Employee / Employer instance data {#employee-/-employer-instance-data}

The following N-Triples represent the semantic assertion **Alice — employer — Acme Ltd**. The three SPO positions point to Occurrences, and each Occurrence points to its player Resource:

```
<urn:resource:employee:alice> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .
<urn:resource:attribute:employer> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .
<urn:resource:employer:acme> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Resource> .

<urn:stmt:employee:alice-employer> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Statement> .
<urn:stmt:employee:alice-employer> <urn:bm:subject> <urn:occ:subject:alice> .
<urn:stmt:employee:alice-employer> <urn:bm:predicate> <urn:occ:predicate:employer> .
<urn:stmt:employee:alice-employer> <urn:bm:object> <urn:occ:object:acme> .

<urn:occ:subject:alice> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Occurrence> .
<urn:occ:subject:alice> <urn:bm:player> <urn:resource:employee:alice> .
<urn:occ:subject:alice> <urn:bm:inStatement> <urn:stmt:employee:alice-employer> .
<urn:occ:predicate:employer> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Occurrence> .
<urn:occ:predicate:employer> <urn:bm:player> <urn:resource:attribute:employer> .
<urn:occ:predicate:employer> <urn:bm:inStatement> <urn:stmt:employee:alice-employer> .
<urn:occ:object:acme> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Occurrence> .
<urn:occ:object:acme> <urn:bm:player> <urn:resource:employer:acme> .
<urn:occ:object:acme> <urn:bm:inStatement> <urn:stmt:employee:alice-employer> .
```

The `bm:subject`, `bm:predicate`, and `bm:object` targets are projected at runtime as `Subject`, `Predicate`, and `Object`. The relevant Kind families are calculated from those projections during layer Aggregation; no projection class or Kind instance is emitted as an RDF triple.

#### Serialization and retrieval lifecycle {#serialization-and-retrieval-lifecycle}

1. Load the versioned Base Model RDFS schema, bootstrap root Resources, and applicable SHACL shapes.  
2. RDF4J Rio parses incoming N-Triples into triple records. The Orchestrator validates the three-term syntax, namespaces, stable identity, and source provenance.  
3. The Repository stores the records transactionally. The deserializer groups records by semantic Statement URI and resolves the linked SPO Occurrences, player Resources, `inStatement` links, parent links, and provenance.  
4. Hydrate generic `Resource`, `Occurrence`, and `Statement` instances. Reconstruct `Resource::occurrences` as an inverse `bm:player` index. Do not hydrate persisted Kind objects because none are serialized.  
5. Construct the runtime Subject/Predicate/Object projections from the Statement's three links. Layer Aggregation computes the three Kind families from the selected root Resources and versioned Statement patterns.  
6. SHACL validates structural constraints; optional ShEx checks exchange conformance. Configured RDFS/OWL reasoning exposes declared schema consequences. SPARQL retrieves Statements, Occurrences, Resources, parent chains, and pattern candidates.  
7. Accepted source or derived changes are represented using only Resource, Occurrence, and Statement entities, serialized through the same N-Triples profile, committed transactionally, and published as versioned Base Model Messages.

A representative retrieval query selects the records describing a known semantic Statement:

```
SELECT ?predicate ?object
WHERE {
  <urn:stmt:employee:alice-employer> ?predicate ?object .
}
```

The result is grouped by semantic Statement URI and hydrated into generic Base Model objects. A layer query selects candidate Statements by their SPO structure, root Resource, child patterns, and Occurrence dependencies; it does not retrieve persisted Kind objects.

## 3.2 Statements {#3.2-statements}

A Statement is a reified semantic occurrence whose **Subject, Predicate, and Object** positions each reference an Occurrence. A Statement is itself an Occurrence and Resource: it has a stable URI, may be the player of an Occurrence or referenced in another Statement, may have a `parent` Occurrence, and may carry a runtime `role : Kind` binding. A Statement may therefore be part of a hierarchy, be about another Resource through its Occurrence `player`, or play a Kind-defined role in another Occurrence's containing Statement. These capabilities are independent: a Statement may participate in more than one of them at once.

The persisted Statement structure is generic across source assertions, layer data, pattern definitions, hierarchical relationships, and accepted derivations. It has exactly three SPO links. DCI Contexts are not represented as an additional Statement position; where DCI Context semantics are required, they are derived during Activation from Knowledge Relationship Statements, Information paths, and the DCI Role/Actor bindings.

**Serialized records, parsed model objects, and runtime projections are distinct levels.** An N-Triples record is one RDF triple. A URI-identified semantic Statement Resource is described by a set of N-Triples records. A parsed Base Model `Statement` is the in-memory object assembled by the deserializer from those records, its linked Occurrences, player Resources, parent/in-Statement links, and provenance. Runtime Subject/Predicate/Object projections and Kind bindings are computed after hydration; they are not read from serialized Kind entities.

### 3.2.1 Statements are Hierarchical Resource Occurrences {#3.2.1-statements-are-hierarchical-resource-occurrences}

Because `Statement` extends `Occurrence` and `Resource`, a Statement may itself be referenced as a Subject, Predicate, or Object Occurrence in another Statement, or participate as a child in a hierarchy. A Statement's SPO links identify the three Occurrences it relates. Each linked Occurrence retains its player Resource, optional `inStatement` link, and optional parent relationship. A hierarchical Statement can describe containment, composition, taxonomic/type membership, Axis parent/child structure, ordering, state progression, dependency, or another declared relation between Statements and/or Resource Occurrences. The category is inferred as a runtime Kind from source predicates, pattern constraints, ontology evidence, and validated structural evidence; it is not persisted as a role-Kind triple.

Multiple Occurrences may reference the same player Resource while preserving distinct identities, positions, parent paths, source systems, and times. Hierarchical matching MUST retain those Occurrence identities and MUST NOT collapse them merely because they share a player Resource.

### 3.2.2 Statements as Type Definition Patterns {#3.2.2-statements-as-type-definition-patterns}

Any Statement MAY be interpreted and registered as a **Type Definition Statement (TDS)**. A TDS is not a separate persisted class: it is an ordinary SPO Statement whose Occurrences describe a reusable signature and constraints for matching other Statements. Type Definition Statements may themselves form a parent/child hierarchy through `Occurrence.parent` and `Occurrence.inStatement` links. Child Statements can constrain cardinality, datatype, required/optional descendants, hierarchy, state, ordering, and permitted mappings.

A Type Definition Statement is represented using the same Resource, Occurrence, and Statement entities as observed instance data. A pattern Occurrence may be a **nonterminal** by carrying a runtime `role` Kind, or a **terminal** by having no Kind assigned and identifying a concrete player Resource. No separate grammar, schema-instance, or Kind entity model is introduced.

### 3.2.3 Terminal and nonterminal matching semantics {#3.2.3-terminal-and-nonterminal-matching-semantics}

For every Subject, Predicate, or Object Occurrence considered during pattern matching, the evaluator MUST apply this precedence:

1. **Terminal priority:** if the candidate pattern Occurrence has no runtime Kind assigned, it is interpreted as a terminal. Its `player` Resource is matched by stable Resource identity or by an explicit, versioned mapping. The evaluator MUST NOT reinterpret that unclassified Occurrence as a nonterminal merely because another candidate Kind is available.  
2. **Nonterminal matching:** if the pattern Occurrence has a runtime Kind assigned, its Kind is interpreted as a nonterminal symbol. The evaluator matches that symbol against the corresponding SubjectKind, PredicateKind, or ObjectKind of the candidate Statement's corresponding SPO Occurrence, honoring declared Kind hierarchy, constraints, and pattern versions.  
3. **Evidence and resolution:** exact, partial, no-match, ambiguous, and invalid results remain distinct. A partial or ambiguous match is retained as candidate evidence and MUST NOT be promoted to an accepted Kind assignment without the owning layer's validation and policy decision.

This rule allows concrete Resource references to anchor a pattern while Kind-bearing Occurrences generalize over families of conforming Statements. It also makes unclassified Occurrences deterministic terminals, preserving exact matching behavior as the default before generalized matching is attempted.

### 3.2.4 Statement reification and runtime roles {#3.2.4-statement-reification-and-runtime-roles}

An RDF4J `org.eclipse.rdf4j.model.Statement` is one decoded RDF triple; it is not the complete semantic Base Model `Statement`. The deserializer groups triples by the URI of the semantic Statement Resource and resolves its three SPO links. A Statement's `Occurrence.role` is runtime-only. It may be present in an enriched Base Model Message after Aggregation, but MUST NOT be written as a persistent `bm:role` triple or a Kind instance. If a Kind definition or classification must be durably explained, its Type Definition Statements, evidence Statements, and provenance are persisted as ordinary generic Base Model entities.

## 3.3 Hierarchical contextual axes and relationship type inference {#3.3-hierarchical-contextual-axes-and-relationship-type-inference}

Information Axes and AxisValues MAY be organized as hierarchies. A contextual path is represented through generic Occurrences, their optional `parent` links, and ordinary SPO Statements that provide explicit relationship evidence. No fourth Statement position is introduced for context. A Fact may participate in several dimensions by being referenced in separate `(Fact, Axis, AxisValue)` Statements.

A Fact's dimensional navigation context is therefore a graph path rather than a field on the Fact Statement. For example, a sales Fact may be associated with a Geography Axis and a City AxisValue, while a second Statement associates the same Fact with a Calendar Axis and a Day AxisValue. The City AxisValue Occurrence may have its parent set to the Region Occurrence, the Region to the Country, and the Country to the broader Geography node. The Calendar hierarchy may similarly connect Day → Month → Quarter → Year. Traversal follows Occurrence identity and parent links; the relationship meaning is inferred from the source predicates, patterns, and constraints.

The following is semantic SPO shorthand for the Information view, not a serialization example. Each displayed triple is a reified Base Model Statement whose three positions reference Occurrences:

```
(:salesFact, :geography, :paris)
(:salesFact, :calendarDay, :day2026_12_23)
(:paris, :subAxisOf, :ileDeFrance)
(:ileDeFrance, :subAxisOf, :france)
(:france, :subAxisOf, :europe)
(:day2026_12_23, :withinMonth, :december2026)
(:december2026, :withinQuarter, :q4_2026)
(:q4_2026, :withinYear, :year2026)
```

The corresponding Occurrence structure retains each distinct occurrence identity and may normalize the path with `parent` links. The explicit `subAxisOf`, `withinMonth`, `withinQuarter`, or equivalent source predicate Statements remain available as evidence. A single Fact can therefore be navigated by Geography and Calendar without conflating their paths or adding a Context slot. Multiple Facts may share an AxisValue Resource while keeping their own Occurrence identities.

A compact object-model illustration is:

```
Occurrence occ:paris
  player = resource:paris
  inStatement = statement:salesFact-geography-paris
  parent = occ:ileDeFrance

Occurrence occ:ileDeFrance
  player = resource:ileDeFrance
  parent = occ:france

Occurrence occ:france
  player = resource:france
  parent = occ:europe
```

The `parent` chain provides navigation structure. The `subAxisOf` evidence Statements and the applicable Information TDS determine whether the chain is an AxisValue hierarchy and whether its direction and level constraints are valid.

### 3.3.1 Contextual axis hierarchy semantics {#3.3.1-contextual-axis-hierarchy-semantics}

A hierarchy MUST distinguish at least the following structures:

- **Axis hierarchy:** a taxonomy of dimensions or navigation axes, such as `Location → Administrative Region` or `Time → Calendar Period`.  
- **AxisValue hierarchy:** parent/child values within an Axis, such as `Europe → France → Île-de-France → Paris`, or `2026 → Q4 → December → Day`.  
- **Fact membership:** an explicit Statement associating a Fact with an Axis and an AxisValue, such as `(SalesFact, GeographyAxis, Paris)`.  
- **Cross-axis navigation:** multiple independent Fact membership Statements connecting a Fact to different Axes, such as Geography and Calendar.  
- **State/time progression:** ordered AxisValues or state values, such as `Previous → Current → Next`, represented by explicit hierarchy/order Statements and validated time or transition evidence.

An AxisValue parent link MUST NOT by itself be treated as a Fact membership, an identity assertion, or a business relationship. Fact membership and axis hierarchy are separate semantic claims. A navigation path is valid only when every traversed Occurrence and Statement resolves, the active Axis pattern accepts the relationship, and the applicable direction/order constraints pass.

### 3.3.2 Relationship type inference {#3.3.2-relationship-type-inference}

A parent link records a hierarchical connection; it does not, by itself, determine what kind of relationship the connection represents. The category is computed as a runtime Kind from explicit source semantics and surrounding Statement evidence. The inference procedure SHOULD apply evidence in the following order:

1. **Explicit source semantics and mappings.** Prefer an explicit source predicate, foreign-key relation, containment path, sequence index, event type, or documented mapping. Preserve the original predicate and source identity. A configured mapping can associate it with candidates such as `Containment`, `Composition`, `TaxonomicSubType`, `AxisParentChild`, `Ordering`, `Dependency`, or `StateTransition`.  
2. **Type Definition Statement matching.** Match the child and parent Occurrences, their player Resources, parent paths, neighboring Statements, and layer Kinds against versioned hierarchical TDS patterns. Patterns MAY constrain direction, expected SubjectKind/PredicateKind/ObjectKind, parent/child types, cardinality, transitivity, acyclicity, temporal order, and required evidence.  
3. **Ontology entailment.** Apply configured RDFS/OWL subclass, subproperty, inverse-property, transitive-property, or property-chain entailments only where the deployed reasoner supports the relevant profile. Entailment supplies evidence; it does not override application-specific validation or policy.  
4. **Structural and dimensional evidence.** Use repeated graph structure, FCA commonality, CPPE signatures, and consistency across related Facts/Axes to propose a candidate relationship Kind. Such evidence is weaker than an explicit mapping or validated TDS match.  
5. **Statistical ranking.** Optional ML may rank unresolved candidates and provide confidence/uncertainty. It MUST NOT silently convert a candidate into an accepted Kind.

The implementation MUST preserve direction. For example, `contains` and `partOf` are inverse views but are not interchangeable without an explicit inverse rule; `precedes` differs from `follows`; and a state transition from `Draft` to `Approved` is not equivalent to a static taxonomy relation. If multiple relationship types remain plausible, the parent link remains structurally available while its runtime relationship Kind remains unresolved or multi-candidate.

### 3.3.3 Relationship types and illustrative examples {#3.3.3-relationship-types-and-illustrative-examples}

| Relationship type | Illustrative structure | Evidence and inference constraints |
| :---- | :---- | :---- |
| **Containment** | A Region contains a City; a Folder contains a Document. | Explicit `contains` / `hasPart` source mapping or TDS; direction and permitted parent/child kinds are checked. Containment MUST NOT automatically imply ownership or deletion semantics. |
| **Composition** | An Order is composed of OrderLines; a Document is composed of Sections. | Requires stronger lifecycle or schema evidence than containment. Shared/reusable children or independent identity may disqualify strong composition. Cascading deletion MUST NOT be inferred from structure alone. |
| **Taxonomic / type hierarchy** | `Mammal` is a subtype of `Animal`; `Dog` is a subtype of `Mammal`. | Uses explicit subclass/type predicates or declared ontology axioms; hierarchy direction, cycles, and disjointness constraints are validated. |
| **Contextual Axis hierarchy** | `Europe → France → Île-de-France → Paris`; `Year → Quarter → Month → Day`. | Must be selected by an Information Axis/AxisValue pattern. The path contextualizes Fact navigation and is not automatically a Knowledge relationship. |
| **Ordering / sequence** | Step 1 precedes Step 2; January precedes February. | Uses explicit sequence predicates, ordinal values, or event timestamps. Ordering constraints and cycles are checked; message arrival order is never evidence. |
| **Dependency / prerequisite** | A Payment depends on an Invoice; Step B requires Step A. | Requires an explicit dependency predicate or validated TDS constraints. Dependency is directional and does not imply containment or composition. |
| **State transition** | A Request moves from `Pending` to `Approved`; a Process moves from `Open` to `Closed`. | Requires event/time evidence, allowed transition patterns, and optional guards. State transition is distinct from taxonomy and from a prediction of a future state. |

For example, a `contains` source predicate plus a matching Region/City TDS can support a `ContainmentKind`; a `subClassOf` predicate and a declared class hierarchy can support a `TaxonomicSubTypeKind`; and a timestamped event plus a `Pending → Approved` transition pattern can support a `StateTransitionKind`. A repeated parent shape without such evidence may justify only a generic `HierarchicalRelationshipCandidate`.

Every accepted relationship classification MUST retain source Statement URIs, child and parent Occurrence URIs, matched TDS paths and versions, ontology/mapping versions, inference method, validation outcome, and derivation ID. Parent chains SHOULD be checked for cycles where the relationship category requires acyclicity. Transitive closure MUST be computed only for relationship types whose semantics declare transitivity. FCA/CPPE/ML evidence remains advisory unless an explicit acceptance policy promotes it.

## 3.4 Resource and occurrence semantics {#3.4-resource-and-occurrence-semantics}

An Occurrence represents a Resource participating in a Statement. It retains its own URI identity, `player` Resource, optional `inStatement` link to the containing Statement, and optional hierarchical `parent` Occurrence. Its SPO projection and any Kind role are computed at runtime from Statement links and pattern evaluation. A Resource-backed Occurrence identifies the participating Resource through `player`.

Occurrence identity is distinct from the identity of its player Resource. Multiple Occurrences may refer to the same Resource while representing different SPO positions, parent paths, DCI roles, or times. The inverse `Resource::occurrences` index is the common join path across those participation records.

A parent relationship is represented by `parent : Occurrence` and, where explicit relationship evidence is needed, a parent-link Occurrence whose `player` identifies the parent Resource and whose own `parent` may continue the hierarchy. Relationship categories such as Containment, Composition, Ordering, TaxonomicType, Dependency, AxisParentChild, and StateTransition are inferred as runtime Kinds. The accepted interpretation MUST retain references to source Statements, rule/mapping versions, inference method, and derivation identifier. Ambiguous relationship candidates remain unresolved.

## 3.5 Runtime Kinds, pattern interpretation, and aggregation {#3.5-runtime-kinds,-pattern-interpretation,-and-aggregation}

A **Kind is a runtime classification abstraction**, not a persisted Base Model entity. It is computed by interpreting Resource Occurrences and their surrounding SPO Statements against registered Type Definition Statement patterns. A Kind has no required RDF class declaration, independent serialized URI, or `rdf:type` assertion. The Base Model MUST NOT serialize Kind instances or an Occurrence-to-Kind `bm:role` link.

### Three positional Kind projections {#three-positional-kind-projections}

Subject, Predicate, and Object are runtime projection classes over the Occurrences referenced by `Statement.subject`, `Statement.predicate`, and `Statement.object`. The corresponding Kind classes and generic parameter order are preserved in the object model:

```
class SubjectKind extends Kind<Subject, Predicate, Object>
class PredicateKind extends Kind<Predicate, Subject, Object>
class ObjectKind extends Kind<Object, Predicate, Subject>
```

Their runtime interpretations are:

| Kind family | Projection being classified | Evidence orientation |
| :---- | :---- | :---- |
| `SubjectKind` (SK) | Subject | Shared Predicate structures and corresponding Object values. |
| `PredicateKind` (PK) | Predicate | Shared Subject and Object participation patterns. |
| `ObjectKind` (OK) | Object | Shared Predicate structures and corresponding Subject values. |

A type Kind groups compatible Occurrences that share structural attributes without fixing every value. A state Kind specializes a type Kind by constraining one or more corresponding values. Kind generalization/specialization MAY be expressed through attribute-set inclusion or explicit TDS hierarchy. The direction of any supertype/subtype relation MUST be defined consistently and exposed explicitly; it MUST NOT be inferred from ambiguous names alone.

### Kinds as extensional functional definitions {#kinds-as-extensional-functional-definitions}

A runtime Kind can be interpreted as an extensional function over player, attribute, and value sets. Those sets are computed from the persisted graph by traversing Statements and their SPO Occurrences. They are runtime indexes or query results, not serialized `players`, `attributes`, or `values` collections on a Kind entity.

Conceptually, for each candidate positional projection, the runtime evaluator computes:

```
KindView = (matching player Occurrences,
            shared attribute projections,
            corresponding value projections)
```

The three functional orientations are:

- SK: `SubjectKind(Subject, Predicate) -> Object`  
- PK: `PredicateKind(Predicate, Subject) -> Object`  
- OK: `ObjectKind(Object, Predicate) -> Subject`

Here each name denotes a runtime projection/classifier, not an RDF entity or persisted class. The functions support lookup, grouping, comparison, and pattern resolution. They are not necessarily total or single-valued; cardinality and ambiguity are governed by the registered Statement patterns and constraints.

The durable inputs to these computations are the player Resource identities, Occurrence identities, Statement CSPO links, parent relationships, source evidence, and versioned pattern Statements. Rebuilding the runtime Kind index from the same Base Model version and pattern versions SHOULD produce equivalent results.

### Root Resources and inferred layer Kinds {#root-resources-and-inferred-layer-kinds}

Each layer begins from three bootstrap Root Resources encoded in the Base Model schema. The root Resources are terminal anchors and root pattern inputs; their corresponding Kind objects are inferred during Aggregation from the layer stream. They are not Root Kinds and they are not serialized Kind instances.

| Layer | SPO root signature | Runtime Kind families inferred |
| :---- | :---- | :---- |
| Data | `(bm:Instance, bm:Attribute, bm:Value)` | `InstanceKind`, `AttributeKind`, `ValueKind` |
| Information | `(bm:Fact, bm:Axis, bm:AxisValue)` | `FactKind`, `AxisKind`, `AxisValueKind` |
| Knowledge | `(bm:Relationship, bm:Player, bm:State)` | `RelationshipKind`, `PlayerKind`, `StateKind` |

The Knowledge root Resource triplet is `(bm:Relationship, bm:Player, bm:State)`. Knowledge classification is derived from Data and Information Statements and their accepted Kinds; it is not a behavior-definition grammar. The SubjectKind, PredicateKind, and ObjectKind inferred for the three positions are represented in the domain vocabulary as RelationshipKind, PlayerKind, and StateKind. The other layers follow the same positional runtime projection rule.

### Statement pattern interpretation {#statement-pattern-interpretation}

Layer root and child patterns are ordinary hierarchical SPO Statements. A Type Definition Statement may reference another pattern Statement through a Kind-bearing Occurrence (nonterminal) or a concrete Resource through an unclassified Occurrence (terminal). The pattern matcher evaluates its three SPO links, Occurrence player Resources, optional parent hierarchy, child Statement patterns, cardinality, datatype, state, and provenance constraints. Pattern definitions are persisted as generic Base Model entities; compiled Kind values and match bindings remain runtime values.

A parent/child link supplies hierarchy. Its semantic category (Containment, Composition, TaxonomicSubType, AxisParentChild, Ordering, Dependency, or StateTransition) is inferred from the link's source predicate, related Statements, registered patterns, ontology evidence, and validation policy. “Meta-Kind” is a runtime term for classifying a pattern or Kind family; it is not a persisted class or instance.

### Runtime Kind aggregation {#runtime-kind-aggregation}

`Augmentation::aggregate` is executed by each Augmentation layer (Data, Information, and Knowledge) over that layer's inbound Base Model Message stream. An input message MUST carry the generic layer-selected Statement instances together with the referenced Occurrences and player Resources populated and resolvable. A message MAY carry an immutable snapshot/delta reference, but the receiver MUST resolve its dependency closure before classifying the stream.

The Aggregation phase MUST perform the following logical steps:

1. **Select and validate the layer stream.** Resolve the layer identifier, Base Model version, root Resource triplet, root/child TDS versions, Statement URIs, SPO Occurrence links, player Resources, `inStatement` links, optional parent hierarchy, and provenance. Reject malformed structures and preserve incomplete or unresolved records as diagnostics rather than silently dropping them.  
2. **Bind the bootstrap roots.** Match the message against the corresponding layer root signature: Data `(Instance, Attribute, Value)`, Information `(Fact, Axis, AxisValue)`, or Knowledge `(Relationship, Player, State)`. Knowledge root matching is evaluated over the derived Knowledge stream whose evidence dependencies resolve to accepted Data and Information Statements. Treat the three root Resources as terminal anchors unless an explicit Kind-bearing pattern Occurrence defines a nonterminal.  
3. **Resolve each SPO Occurrence.** Apply the terminal/nonterminal precedence in Section 3.2.3 independently to Subject, Predicate, and Object. An unclassified pattern Occurrence matches its player Resource as a terminal. A Kind-bearing pattern Occurrence matches the corresponding runtime Kind of the candidate's projection, following accepted Kind hierarchy and declared constraints.  
4. **Aggregate Subject Kinds.** Group compatible Subject Occurrences by their player Resources and recurring Predicate/Object structures; calculate accepted `SubjectKind<Subject, Predicate, Object>` classifications and any supported type/state specializations.  
5. **Aggregate Predicate Kinds.** Group compatible Predicate Occurrences by their player Resources and recurring Subject/Object participation; calculate accepted `PredicateKind<Predicate, Subject, Object>` classifications.  
6. **Aggregate Object Kinds.** Group compatible Object Occurrences by their player Resources and recurring Predicate/Subject structures; calculate accepted `ObjectKind<Object, Predicate, Subject>` classifications.  
7. **Populate runtime occurrence roles and projections.** Attach each accepted Kind to the corresponding in-memory Occurrence's `role` field, populate the runtime Subject/Predicate/Object projection objects, and update the layer's `RuntimeKindIndex`. A role is assigned only when the match and applicable policy support it uniquely; unresolved or ambiguous candidates retain diagnostics and provenance without an arbitrary role assignment.  
8. **Emit enriched Statement messages.** Return the same generic Statement instances, with their SPO Occurrences and player Resources intact and accepted Kind roles populated, in a versioned Base Model Message addressed to the Augmentation model/Orchestrator. Include consumed message IDs, layer/root-pattern versions, Base Model version, matched TDS paths, evidence, diagnostics, derivation IDs, and accepted/candidate status.  
9. **Publish and synchronize.** The Augmentation model applies its validation/commit policy, publishes accepted Kind-enriched Statement instance messages to dependent layer subscribers, and triggers incremental re-aggregation where Resource/Occurrence dependencies changed.

The enriched message carries runtime `Occurrence.role` values and the SubjectKind/PredicateKind/ObjectKind projection classes in memory. Those runtime values are not serialized into N-Triples and MUST be recomputable from the persisted Resources, Occurrences, Statements, and identical pattern versions. Any durable semantic discovery is represented by ordinary Base Model Statements and Occurrences with provenance, not by a Kind instance.

The Kind aggregation output for each layer therefore consists of: (a) the original generic SPO Statement instances; (b) resolved Subject/Predicate/Object projections; (c) accepted SubjectKind, PredicateKind, and ObjectKind Occurrence roles; (d) unresolved/ambiguous candidate diagnostics; and (e) the evidence and version metadata needed for replay. The layer's Aggregation phase does not replace, rewrite, or fork the shared Base Model identity space.

# 4\. Application Intelligence: Augmentation pipeline {#4.-application-intelligence:-augmentation-pipeline}

The augmentation pipeline is organized along four service axes: **Augmentation Orchestrator**, **Data Service Agent**, **Information Service Agent**, and **Knowledge Service Agent**. The Orchestrator owns the canonical Base Model graph and the datasource serialization boundary. Each layer agent consumes and produces streams of generic Base Model `Statement` objects, interpreting those objects through its root and descendant Statement-pattern signatures; the signature's Kind names denote runtime classifiers, not persisted bootstrap entities.

The Data, Information, and Knowledge layers are **domain views over instance data in the shared Base Model**, not specialized object models, separate semantic class hierarchies, or competing canonical graphs. A layer view is the set of Base Model Statements and Occurrences selected by its bootstrap root Resource triplets, together with the matching results, candidate evidence, accepted Kind assignments, and provenance. A layer does not replace `Resource`, `Occurrence`, `Statement`, or `Kind` with layer-specific subclasses.

The lifecycle operations Apply, Fold, and Unfold are deprecated as layer responsibilities. Datasource parsing, graph persistence, and serialization remain Orchestrator IO concerns. A layer's semantic work is its **Merge** over Base Model Statement streams, using the cross-cutting phases `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate`.

## 4.1 Augmentation Orchestrator Agent {#4.1-augmentation-orchestrator-agent}

The Augmentation Orchestrator is the bidirectional coordinator between heterogeneous datasources, the Base Model triple store, and the three layer service agents. It consumes and produces N-Triples at RDF serialization boundaries. Internally, it publishes and listens for **Base Model Messages** whose payloads are URI-identified `Resource`, `Occurrence`, and `Statement` object instances or references to immutable Base Model snapshots/deltas. A stream of semantic work is a stream of generic SPO Statement instances, not a private layer serialization.

The Orchestrator MUST:

1. Consume N-Triples datasets or deltas from datasource adapters, preserving source identifiers, source graph identity as explicit provenance metadata where available, timestamps, source versions, and provenance.  
2. Parse N-Triples through RDF4J Rio, validate the Base Model three-term profile, and store accepted source assertions in the canonical Base Model Repository.  
3. Hydrate or update the generic `BaseModelObjectModel` by grouping RDF triples into semantic Statement Resources and resolving their SPO Occurrences and player Resources. Raw datasource Occurrences MAY have no domain runtime Kind classification assigned.  
4. Publish Base Model Message streams to Data, Information, and Knowledge agents. Each message identifies the target service, relevant Statement URIs or full objects, source and Base Model versions, schema/ontology version, event type, and correlation/causation metadata.  
5. Listen for Base Model Message results from all three agents. Validate that each result references existing source identities and contains explicitly described derived Statements, parent-link Occurrences, runtime Kind evaluation results, and provenance.  
6. Apply accepted changes to the canonical Base Model graph without rewriting source assertions, conflating distinct Resource identities, or promoting unresolved candidates to facts.  
7. Serialize datasource-facing snapshots/deltas back to N-Triples when a configured datasource adapter or export endpoint requires them. Layer agents do not own a second serialization format.  
8. Publish accepted Base Model changes to every dependent layer agent and subscriber, using Resource and Occurrence dependencies to route affected Statement streams.  
9. Maintain graph versions, message IDs, idempotency keys, replay checkpoints, derivation records, and schema/pattern versions; detect duplicate, cyclic, stale, or causally inconsistent publications.  
10. Support transactional commits, retries, dead-letter routing, backpressure, snapshot/replay, and observable delivery outcomes.

The exchange contract is:

| Direction | Payload | Responsibility |
| :---- | :---- | :---- |
| Datasource → Orchestrator | N-Triples dataset/delta | Parse source graph assertions into Base Model objects. |
| Orchestrator → Layer agent | Base Model Message / Statement stream | Publish generic Base Model objects selected by the receiving layer's bootstrap root Resources and descendant patterns. |
| Layer agent → Orchestrator | Enriched Base Model Message / Statement stream | Return accepted runtime Kind roles, derived Statements, parent-link Occurrences, candidate evidence, and derivation metadata. |
| Orchestrator → Datasource/export | N-Triples dataset/delta | Serialize accepted Base Model state through the canonical three-term profile. |
| Orchestrator → subscribed layers | Base Model Message / Statement stream | Propagate accepted changes about shared Resources and dependent Statements. |

A layer result is not committed merely because the Orchestrator received it. The Orchestrator validates its shape, provenance, pattern version, graph-version preconditions, and idempotency before applying and republishing it. All repository mutation and broker publication remain explicit IO effects.

## 4.2 Data Service Agent {#4.2-data-service-agent}

The Data Service Agent interprets Base Model Statement streams through the bootstrap Data root Resources and their descendant Type Definition Statement patterns. Its triple vocabulary is **`(Instance, Attribute, Value)`**. `bm:Instance`, `bm:Attribute`, and `bm:Value` are Resource instances encoded in the Base Model schema; their SubjectKind, PredicateKind, and ObjectKind classifications are inferred at runtime.

**Data root Resource signature:**

```
Data : (bm:Instance, bm:Attribute, bm:Value)
Runtime roles: (InstanceKind, AttributeKind, ValueKind)
```

The Data agent regards a Statement as relevant when its SPO Occurrences and descendants match, or are candidate matches for, the Data root Resources and child patterns. It consumes and emits generic Base Model `Statement` and `Occurrence` instances, including raw Statements with no runtime Kind roles and Statements enriched by prior Aggregation.

**Data example — Product Instance Price.** A product instance with a price value is a Statement whose Subject Occurrence is classified from the `bm:Instance` root, whose Predicate Occurrence is classified from `bm:Attribute`, and whose Object Occurrence is classified from `bm:Value`. The Data view retains the original source Statement and provenance while Aggregation may infer more specific runtime Kinds such as `ProductInstanceKind`, `PriceAttributeKind`, and `CurrencyValueKind`.

**Data Merge phases:**

| Phase | Data responsibility | Inference family |
| :---- | :---- | :---- |
| Aggregation — `Augmentation::aggregate` | Infer Subject, Predicate, and Object Kinds from Instance, Attribute, and Value structures. | Classification of content types. |
| Alignment — `Augmentation::align` | Cluster or match compatible product, attribute, and value representations across sources; distinguish equivalence, compatibility, subsumption, and unresolved matches; materialize only accepted links. | Clustering of representation/state matches. |
| Activation — `Augmentation::activate` | Emit Kind-populated DCI Statements used by the Service Endpoint Component to render CRUD-like services over the aligned Data view. DCI Data uses Actors as participants in create/read/update/delete workflows. | Service rendering and invocation projection. |

**Data Activation output.** Activation emits Kind-populated DCI `(Interaction, Role, Actor)` Statement objects for Data service rendering. The Service Endpoint Component uses the activated Data Statements and their Actor bindings to expose CRUD-like workflows. A proposed edit, validated edit, authorized command, source-system write-back, and committed result remain distinct. Actor participation and write permissions are explicit DCI bindings and policy inputs.

The Data agent MUST preserve observed, inferred, candidate, retracted, and committed status distinctly. Similarity alone MUST NOT merge two product Resources. Every accepted runtime Kind classification or derived Statement retains source Statement URIs, matched pattern paths, the relevant root/child pattern versions, and derivation provenance.

## 4.3 Information Service Agent {#4.3-information-service-agent}

The Information Service Agent interprets Base Model Statement streams through the bootstrap Information root Resources and their descendant Type Definition Statement patterns. Its triple vocabulary is **`(Fact, Axis, AxisValue)`**. `bm:Fact`, `bm:Axis`, and `bm:AxisValue` are Resource instances encoded in the Base Model schema; their SubjectKind, PredicateKind, and ObjectKind classifications are inferred at runtime.

**Information root Resource signature:**

```
Information : (bm:Fact, bm:Axis, bm:AxisValue)
Runtime roles: (FactKind, AxisKind, AxisValueKind)
```

The Information agent regards as relevant each Statement matching the Information root triplet or any descendant signature, including raw source Statements and Statements previously evaluated by Aggregation. A Fact may be associated with more than one dimension or navigation path only through explicit membership Statements; a single SPO Statement is never expanded with a fourth position to represent multiple scopes.

**Information example — Temporal / Regional Product Price Variation.** Product price observations are represented as Facts with Axis Statements such as `date` and `store/region`, and their corresponding AxisValues. Repeated observations preserve the original product and price Resources while dimensional membership Statements make temporal and regional comparison explicit.

**Information Merge phases:**

| Phase | Information responsibility | Inference family |
| :---- | :---- | :---- |
| Aggregation — `Augmentation::aggregate` | Infer Fact, Axis, and AxisValue Kinds and observed state/value groupings. | Classification of content types. |
| Alignment — `Augmentation::align` | Cluster and match corresponding Facts, axes, units, temporal values, and regional representations across sources; retain unresolved alternatives until accepted. | Clustering of representation/state matches. |
| Activation — `Augmentation::activate` | Emit Kind-populated DCI Statements and Context/Role bindings for dimensional drill-navigation services. | Dimensional path rendering and Role/Context projection. |

**Information Activation output.** Activation emits Kind-populated DCI Statements and Context/Role associations from aggregated Facts, Axes, AxisValues, and hierarchical paths. The Service Endpoint Component renders dimensional drill-navigation paths and DCI Context scopes; Roles bind participating Actors or clients to those navigation scopes. These DCI Contexts are application-level constructs, not Base Model positions or bootstrap Resources.

The Information agent MUST distinguish source observations from normalized or inferred Facts, maintain units and conversion provenance, and represent ordering through explicit hierarchy/axis Statements rather than message or N-Triples record order. A cluster is not an identity assertion; a correspondence is materialized only when its evidence and policy permit it.

## 4.4 Knowledge Service Agent {#4.4-knowledge-service-agent}

The Knowledge Service Agent derives a Knowledge view from accepted Data and Information Statements. It does not specify application behaviors, author independent behavior definitions, or treat Interaction/Role/Actor as its bootstrap schema. Its root vocabulary is **`(Relationship, Player, State)`**. `bm:Relationship`, `bm:Player`, and `bm:State` are Resource instances declared in the Base Model schema; their corresponding runtime Kinds are computed during Knowledge Aggregation.

**Knowledge root Resource signature:**

```
Knowledge : (bm:Relationship, bm:Player, bm:State)
Runtime roles: (RelationshipKind, PlayerKind, StateKind)
Derived inputs: accepted Data (Instance, Attribute, Value) and Information (Fact, Axis, AxisValue) Statements
```

The Knowledge agent consumes the Data and Information results, including their linked Resources, Occurrences, hierarchical contextual axes, accepted alignments, and provenance. It derives Relationship Statements that describe how Resources participate and what observed or inferred State applies. It MUST identify the Data and Information evidence from which each Knowledge Statement was inferred. It MAY also consume explicit source relationship assertions when they are present in the datasource, but those assertions remain source evidence and do not convert Knowledge into a behavior-definition layer.

**Knowledge example — Product price tendency.** Data contains repeated product-price observations. Information connects those Facts to temporal and regional Axes and AxisValues. Knowledge may then derive a Relationship whose Player is the product and whose State is `Rising`, `Stable`, or another supported state. The derived result is a versioned inference whose provenance points to the underlying observations and dimensional paths. It is not a declared behavior, an executable command, or proof of a future outcome.

**Knowledge Merge phases:**

| Phase | Knowledge responsibility | Inference family |
| :---- | :---- | :---- |
| Aggregation — `Augmentation::aggregate` | Infer `RelationshipKind`, `PlayerKind`, and `StateKind` from the derived relationship stream and its parent/child evidence. | Classification of relationship, participant, and state structures. |
| Alignment — `Augmentation::align` | Match corresponding relationships, participating Resources, and state representations across Data and Information evidence. | Relational and state correspondence. |
| Activation — `Augmentation::activate` | Project accepted Relationship / Player / State occurrences into DCI `(Interaction, Role, Actor)` Statement objects and associate them with derived Context scopes. | DCI interaction/participation projection, not behavior specification. |

Knowledge MUST be recomputed when a contributing Data or Information Statement, Axis path, alignment, or accepted Kind changes. The resulting Knowledge Statements MUST retain dependency references to the exact Data and Information versions, Statements, Occurrences, root/child pattern versions, and inference evidence. A state estimate remains an inferred state until a subsequent observation or separately governed source event confirms it.

Knowledge does not define an independent catalog of verbs, behavior productions, or executable use cases. DCI Interactions are generated during Activation from inferred Relationship occurrences; they are representation and service-navigation units. An Interaction being rendered or invoked through a service endpoint does not imply that the Knowledge layer specified its implementation or that an external action has been executed.

## 4.5 Activation phase and DCI encoding {#4.5-activation-phase-and-dci-encoding}

`Augmentation::activate` consumes the accepted, aggregated, and aligned Data, Information, and Knowledge Statement objects. It derives a DCI-facing projection for service rendering. The Activation output is a generic Base Model `Statement` object whose three SPO Occurrences are Kind-populated according to the DCI signature **`(Interaction, Role, Actor)`**:

```
Activated Statement:
  Subject Occurrence   : role = InteractionKind
  Predicate Occurrence : role = RoleKind
  Object Occurrence    : role = ActorKind

DCI projection signature: (Interaction, Role, Actor)
```

This signature is an Activation output contract. It is not the Knowledge layer's bootstrap root schema, which remains `(Relationship, Player, State)`. The emitted Statement retains the same generic Resource, Occurrence, Statement, parent, and provenance semantics as all other Base Model objects. Kind assignments are runtime fields carried in the enriched Base Model Message; they are not serialized as RDF Kind triples.

Activation performs the following logical operations:

1. Select accepted Knowledge Relationship Statements and resolve their Player and State Occurrences and contributing Data/Information evidence.  
2. Derive an Interaction projection for each accepted relationship representation. The projection identifies the relation occurrence to be rendered, not an independently authored behavior implementation.  
3. Derive Role projections from the participation structure and the relevant Knowledge/Information pattern constraints.  
4. Bind Actor projections to the participating Resource Occurrences, preserving their distinct occurrence identity and source provenance.  
5. Derive DCI Context scopes from Information dimensional paths and related Relationship groupings. A Context is an application/API grouping scope, not an SPO position or root Resource.  
6. Populate the runtime SubjectKind, PredicateKind, and ObjectKind roles on every emitted DCI Statement Occurrence; preserve unresolved or ambiguous projections as candidates rather than assigning arbitrary roles.  
7. Emit versioned Base Model Messages containing the Kind-populated `(Interaction, Role, Actor)` Statement objects, their dependency closure, Context references, matched pattern paths, provenance, derivation identifiers, and diagnostics.

The Activation phase MUST distinguish an inferred Relationship projection, a rendered DCI Interaction, a user invocation, an accepted Base Model change, and an externally executed operation. Activation itself does not authorize a source-system mutation or claim that an external operation has occurred.

## 4.6 Service Endpoint Component {#4.6-service-endpoint-component}

The Service Endpoint Component is the presentation and invocation boundary between activated semantic Statements and client applications. The Augmentation Orchestrator routes the layer's accepted and activated Statement messages to this component. It renders layer-specific service endpoints for UI or machine exposition, accepts user/service invocations, and translates those invocations back into generic Base Model Statement objects consumed by Augmentation.

The component MUST:

1. Consume activated, Kind-populated Statement objects with their Occurrences, player Resources, parent paths, Context scopes, and provenance resolvable.  
2. Render API resources, navigation links, service descriptions, and available operations from the active layer semantics and current Base Model version.  
3. Accept service invocations or edition requests with correlation identifiers, client/actor identity, authorization evidence, and the version against which the request was made.  
4. Translate each invocation into generic Base Model Resources, Occurrences, and SPO Statement objects. The translated objects MUST preserve resource identity, parent relationships, DCI Role/Actor bindings where applicable, and source/request provenance.  
5. Publish the resulting Base Model Message to the Augmentation Orchestrator. The Orchestrator routes it through the appropriate layer Aggregation/Alignment/Activation processes and applies normal validation and commit policy.  
6. Return invocation status and resulting representation links without claiming success before Augmentation and any required external adapter have reported acceptance or completion.

The three rendered service domains are:

| Layer | Semantic input to the endpoint | Rendered service semantics | DCI projection |
| :---- | :---- | :---- | :---- |
| Data | `(Instance, Attribute, Value)` Statements and their Kinds | CRUD-like resource/workflow services over the Data view. | DCI Data: Actors participate in create/read/update/delete workflows. |
| Information | `(Fact, Axis, AxisValue)` Statements, Axis/AxisValue parent paths, and their Kinds | Dimensional drill-navigation paths, path selection, and Fact exploration. | DCI Context: Roles bind participants to navigation/context scopes. |
| Knowledge | `(Relationship, Player, State)` inferred Statements and their Kinds | Relationship Occurrence discovery and navigation. | DCI Interactions: Contexts group and expose the inferred relationship projections. |

Illustrative endpoint families MAY include:

```
GET  /api/services/data/resources/{resource}
POST /api/services/data/resources/{resource}/workflows/{operation}
GET  /api/services/information/facts/{fact}/paths
GET  /api/services/information/axes/{axis}/values/{value}/children
GET  /api/services/knowledge/relationships/{relationship}/occurrences
GET  /api/services/knowledge/contexts/{context}/interactions
POST /api/services/{layer}/invocations
```

The examples are logical routes, not a mandated wire contract. The Data domain may expose CRUD-like workflows, but read/write authorization and source-system write-back remain explicit. The Information domain exposes navigation over hierarchical Axis and AxisValue Occurrences; it MUST NOT infer semantic order from request order or serialization order. The Knowledge domain exposes inferred Relationship Occurrences as DCI Interactions grouped by Context; it MUST NOT present those projections as independently specified behavior implementations.

**Invocation translation loop:**

```
Augmentation Layer Activation
    -- Kind-populated Statements -->
Service Endpoint Component
    -- rendered APIs --> UI / Client / Agent
UI / Client / Agent
    -- service invocation -->
Service Endpoint Component
    -- generic Base Model Statement Objects -->
Augmentation Orchestrator
    --> Aggregate / Align / Activate / validate / commit
    --> refreshed Base Model Messages --> Service Endpoint Component
```

The Service Endpoint Component MUST NOT write directly to the canonical repository or mutate source applications outside the authorized adapter boundary. It is responsible for rendering and translating services; the Augmentation Orchestrator remains responsible for semantic processing, validation, versioning, and publication.

## 4.7 Cross-layer Merge and Occurrence synchronization {#4.7-cross-layer-merge-and-occurrence-synchronization}

The three Augmentation phases are cross-cutting: each phase operates over the Data, Information, and Knowledge Statement views. Data and Information contribute source and dimensional evidence; Knowledge is derived from their accepted Statements. Activation then emits the DCI projection consumed by the Service Endpoint Component. No agent creates a private copy of a semantic Statement or claims exclusive ownership of a phase.

| Phase | Data | Information | Knowledge |
| :---- | :---- | :---- | :---- |
| **Aggregation — Classification** | Instance / Attribute / Value Kinds | Fact / Axis / AxisValue Kinds, including Axis and AxisValue hierarchy roles | Relationship / Player / State Kinds inferred from Data and Information |
| **Alignment — Clustering** | Product/entity, attribute, value, representation, and state matches | Fact/axis/axis-value, temporal, regional, and hierarchical path correspondence | Relationship, Player, and State correspondence against Data/Information evidence |
| **Activation — DCI projection** | CRUD-like services with DCI Actors | Dimensional navigation with DCI Contexts and Roles | Relationship Occurrences projected as DCI Interactions grouped by Contexts |

A service agent MUST process the Statements matching its root pattern and descendant signatures, including raw Statements and Statements already evaluated by Aggregation. Knowledge processing MUST also retain its upstream Data and Information dependency closure. A phase may return runtime Kind classifications or create a derived generic Statement only with a recorded matching pattern, evidence, validation result, and provenance. Alignment accepts and materializes supported correspondences. Activation produces DCI service representations but does not itself imply an external action.

**Cross-domain synchronization uses Resource identity and Occurrence collections.** `Resource::occurrences : Occurrence[]` joins all occurrences of the same player Resource while preserving their distinct identities. A Data change may update Information Facts and AxisValue paths; an Information path or alignment change may update Knowledge Relationship and State inferences; and a resulting Knowledge change may refresh DCI Activation output. A service invocation translated into Base Model Statements re-enters Augmentation through the Orchestrator and can subsequently affect all dependent views.

Each layer MUST record the Base Model version, root/child pattern version, exact Resource and Occurrence dependencies, upstream view versions, and derivation IDs used for its current results. Recomputing a dependent view MUST be idempotent for the same source and pattern versions. Conflicting or ambiguous results remain unresolved evidence until the owning phase accepts a resolution.

## 4.8 Shared helper services and State / IO boundary {#4.8-shared-helper-services-and-state-/-io-boundary}

The Registry, Naming, and Index services support all three agents and the Service Endpoint Component. The Registry maps stable Resource/Statement/Occurrence identities and optional PrimeIDs; Naming manages URI namespaces and canonical labels; Index maintains reverse Resource-to-Occurrence lookups, Kind membership, hierarchy paths, and optional CPPE signatures. These services index the Base Model but MUST NOT create semantic equivalence solely from a shared label or numerical signature.

Repository reads/writes, N-Triples parsing and serialization, datasource access, broker publication, checkpoints, API rendering, service invocations, external actions, and optional source write-back are explicit IO effects. Semantic matching, classification, clustering, and candidate scoring SHOULD be deterministic for a fixed Base Model snapshot, pattern/schema versions, evidence, and configuration. The implementation MUST separate candidate computation from accepted graph mutation and MUST retain enough provenance to replay or retract derived results.

# 5\. Messaging and streaming infrastructure {#5.-messaging-and-streaming-infrastructure}

## 5.1 Messaging model {#5.1-messaging-model}

The pipeline uses asynchronous publish/subscribe messaging for Base Model events. The Orchestrator is the only boundary that translates between datasource N-Triples datasets and internal Base Model Message exchanges. Datasource adapters provide N-Triples snapshots/deltas; the Orchestrator parses them into generic Base Model Resources, Occurrences, Statements, and Kinds. It then publishes internal Base Model Messages to the Data, Information, and Knowledge service agents.

A Base Model Message carries generic Base Model object instances or URI references to an immutable Base Model snapshot/delta. Its semantic work payload is one or more Statement streams, plus the referenced Resource/Occurrence dependencies and the applicable pattern-version references required to evaluate root and descendant patterns. Runtime Kind bindings may be attached as derived results, never as persisted entities. Layer agents return the same generic object types in Base Model Messages; they do not serialize specialized layer objects or publish a private RDF format.

A message SHOULD include the following envelope metadata, represented in the message schema and/or as linked Base Model resources:

```
messageId                  stable identifier for this message
messageType                snapshot, delta, layer input, layer result, retraction, etc.
eventType                  assertion, update, retraction, pattern change, derivation result, etc.
producer                   datasource, orchestrator, or service agent
consumer / targetLayer     intended recipient: Data, Information, or Knowledge
payloadStatement           one or more semantic Base Model Statement URIs/instances
payloadReference           optional immutable snapshot/delta reference
source / datasource        originating source system, where applicable
sourceVersion              originating source version or event offset
eventTime                  time asserted by the source/event
processingTime             time the event was processed
correlationId               end-to-end operation identifier
causationId                 message/event that caused this message
idempotencyKey              stable deduplication key
baseModelVersion            source or resulting Base Model graph version
viewWatermark               latest Base Model version reflected by this Statement selection
schemaVersion               Base Model Message schema version
ontologyVersion             Base Model ontology version/checksum
rootPatternVersion          Data/Information/Knowledge root pattern version
mappingVersion              semantic mapping and source-adapter version
provenance                  source, derivation, and evidence references
assertionStatus             observed, inferred, candidate, validated, retracted, etc.
```

The transport media type is `application/n-triples` only when the payload is an N-Triples serialization crossing a datasource/export or repository interchange boundary. Internal service-agent traffic MUST identify its Base Model Message media/schema type and MUST NOT be mislabeled as N-Triples merely because the referenced snapshot can be serialized that way. Broker headers MAY duplicate routing and delivery metadata, but replay-relevant semantic metadata MUST be part of the Base Model Message or an immutable referenced Base Model snapshot. N-Triples records always contain only the SPO RDF terms; source graph identity, if required, is carried as explicit provenance data.

## 5.2 Stream topics and agents {#5.2-stream-topics-and-agents}

Logical stream names MAY be mapped to the selected broker. The implementation SHOULD provide distinct channels for:

- source-adapter N-Triples snapshots/deltas entering the Orchestrator;  
- Base Model Message inputs published by the Orchestrator to Data, Information, and Knowledge agents;  
- Base Model Message results returned by each agent;  
- merge-phase requests/outcomes for `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate`, each referencing the relevant Base Model graph version and pattern versions;  
- accepted Base Model changes and dependency notifications published by the Orchestrator;  
- ontology, bootstrap root Resource, child Statement-pattern, source-mapping, and validation-shape lifecycle events; and  
- one consolidated Kind aggregation topic (`augmentation.kind.aggregate`) carrying all layer Kind aggregation requests and outcomes rather than separate topics for SubjectKind, PredicateKind, and ObjectKind.

Each input message MUST identify whether it is a full snapshot, incremental delta, replay event, or explicit reprocessing request. Each result MUST identify consumed message IDs, source Base Model version, pattern/ontology/mapping versions, exact Resource and Occurrence dependencies, proposed or accepted changes, and derivation provenance. A result MAY include diagnostics or a content-addressed reference to the relevant selected Statement set; it MUST NOT introduce a second authoritative layer graph.

The Orchestrator routes updates according to `Resource::occurrences`, Statement dependencies, root-pattern subscriptions, and declared cross-layer dependencies. A changed Resource may affect all three views. Data classifications and updates may change Information Facts and hierarchical Axis paths; Information correspondences and dimensional paths may in turn change derived Knowledge Relationships, Players, and States. Knowledge changes refresh Activation DCI projections and Service Endpoint representations. A user invocation translated by the Service Endpoint Component re-enters the Augmentation Orchestrator as generic Base Model Statements. These notifications preserve distinct Occurrence identities and use shared player Resource URIs to identify related participation.

## 5.3 Reliability requirements {#5.3-reliability-requirements}

The messaging implementation MUST define delivery semantics, retry behavior, idempotency keys, dead-letter handling, ordering guarantees, backpressure, and snapshot/replay behavior. At-least-once delivery MAY be used when consumers are idempotent. Exactly-once effects require explicit transaction or deduplication mechanisms and MUST NOT be assumed from the broker alone.

Message acknowledgement MUST be separated from semantic acceptance. Durable receipt may be acknowledged independently; a candidate merge result is accepted only after pattern/version checks, provenance validation, applicable SHACL/ShEx checks, semantic policy, and Base Model repository commit.

The implementation MUST address:

- **Ordering and partitioning:** preserve ordering where required for a Resource, Statement, source stream, or derivation dependency; do not infer semantic order from broker arrival time or N-Triples line order.  
- **Idempotency:** use message IDs and idempotency keys with the target Base Model version and pattern versions to prevent duplicate application.  
- **Retry and dead letters:** distinguish transient transport failures from malformed N-Triples, invalid Base Model reification, unsupported ontology/pattern versions, invalid references, semantic conflicts, and policy rejection. Non-retryable messages MUST be quarantined with diagnostic provenance.  
- **Backpressure and bounded work:** prevent a slow service agent or repository from causing unbounded buffering; expose consumer lag, retry counts, and rejection metrics.  
- **Snapshots and replay:** rebuild a service's selected Statement view from a Base Model snapshot plus ordered Base Model Messages using the exact ontology, root/child pattern, mapping, and validation versions recorded for replay.  
- **Atomicity and publication:** commit interdependent Base Model changes atomically; publish accepted results only after the repository transaction commits.  
- **Auditability:** preserve the source N-Triples dataset or immutable content hash, Base Model Message envelope, validation diagnostics, matching evidence, and resulting graph version.

An incomplete or unrecognized datasource Statement MUST NOT be silently dropped. It MUST remain represented as an unresolved Base Model object or be reported as an explicit parse/mapping error with the affected Resource/Statement URI and source version.

## 5.4 Messaging Pipeline {#5.4-messaging-pipeline}

The logical endpoint flow is:

```
Datasource Adapter
    -- N-Triples dataset/delta -->
Augmentation Orchestrator / Base Model Repository
    <--> Data Service Agent
         Base Model Message: matching Statement streams / accepted generic Base Model changes
    <--> Information Service Agent
         Base Model Message: matching Statement streams / accepted generic Base Model changes
    <--> Knowledge Service Agent
         Base Model Message: matching Statement streams / accepted generic Base Model changes
Augmentation Orchestrator / Base Model Repository
    -- N-Triples dataset/delta --> Datasource adapters / export endpoints
    -- Base Model Messages --> dependent agents and subscribers
```

The arrows represent logical asynchronous publications, not necessarily synchronous request/response calls. A correlation ID connects each input, processing result, and accepted repository update. The Orchestrator advances the Base Model version and republishes accepted changes. An agent MUST NOT assume its result is accepted merely because delivery was successful.

Datasource adapters, repository Rio readers/writers, and API import/export adapters are IO boundaries. They exchange N-Triples with the Orchestrator when the external contract is RDF dataset serialization. Internal Data/Information/Knowledge communication uses Base Model Message-encoded generic objects and Statement streams.

### 5.4.1 Base Model Message format and representation {#5.4.1-base-model-message-format-and-representation}

A Base Model Message is the internal envelope for exchanging generic Base Model instances. It may embed `Resource`, `Occurrence`, and `Statement` object instances, together with optional derived runtime Kind bindings, or carry stable URI references to an immutable Base Model snapshot/delta plus the dependency closure needed by the receiving agent. It does not define a specialized per-layer object model. A Message can contain a collection or ordered stream of semantic Statement instances; the order is transport metadata only unless an explicit Base Model ordering Statement says otherwise.

N-Triples is used at the datasource and repository serialization boundaries. When an internal message references an N-Triples snapshot, that snapshot is a transport/persistence representation of the shared graph, not a declaration that layer agents exchange N-Triples as their native object-message encoding. RDF4J Rio parses each triple record; the Base Model deserializer groups records by the URI-identified semantic Statement Resource and resolves the associated SPO Occurrences, Resources, parent links, and provenance. Runtime Kind bindings are computed after hydration and are not retrieved as persisted entities. One RDF4J triple record is not, by itself, a complete semantic SPO Statement object.

| Service agent | Bootstrap Root Resource signature | Inferred runtime Kind roles | Pattern-selected Statement stream |
| :---- | :---- | :---- | :---- |
| Data | `(bm:Instance, bm:Attribute, bm:Value)` | `InstanceKind`, `AttributeKind`, `ValueKind` | Source entity, instance, attribute, and value Statements, raw or previously classified. |
| Information | `(bm:Fact, bm:Axis, bm:AxisValue)` | `FactKind`, `AxisKind`, `AxisValueKind` | Dimensional fact, axis, axis-value, temporal, regional, and correspondence Statements. |
| Knowledge | `(bm:Relationship, bm:Player, bm:State)` | `RelationshipKind`, `PlayerKind`, `StateKind` | Relationship, Player, and State Statements inferred from Data and Information. |

Every RDF serialization of a Base Model Statement MUST use N-Triples and contain exactly three RDF terms per record. There is no graph-name term. If message-envelope metadata itself is serialized as RDF, it is reified as ordinary Base Model Statements and follows the same three-term rule. Broker headers may carry non-semantic routing fields such as partition and delivery attempt.

Raw datasource Statements MAY contain Occurrences with no assigned domain runtime Kind classification. A receiving agent can select candidates by SPO position, parent hierarchy, shared Resource references, and descendant dependencies, then let `Augmentation::aggregate` assign only Kinds supported by its patterns and policy. Aggregation-enriched Statements remain generic Base Model objects and may be consumed by any dependent agent.

Base Model Message envelope validation MUST check schema version, ontology/root-pattern versions, message ID, idempotency key, Base Model snapshot/version, referenced URI resolution, provenance, and allowed event type. Semantic acceptance remains a separate decision by the Orchestrator after the owning Augmentation phase has returned its proposed changes.

# 6\. Merge evidence and inference approaches {#6.-merge-evidence-and-inference-approaches}

The Merge phases use declarative Statement patterns as their semantic contracts and may combine FCA, CPPE, and ML evidence. Statement pattern definitions are ordinary Base Model Statements; their layer signatures name runtime Kinds rather than persisted bootstrap Kinds. No separate Statement-pattern matching component owns pattern recognition, model mutation, or repository IO. The owning Data, Information, or Knowledge service evaluates the relevant patterns and controls the phase-specific acceptance policy.

## 6.1 Statement patterns as declarative merge contracts {#6.1-statement-patterns-as-declarative-merge-contracts}

A layer root signature and its hierarchical child Statement patterns define which Base Model Statements are relevant, which SPO positions are expected, and which constraints must hold. Pattern evaluation takes generic `Statement` and `Occurrence` instances, the relevant root/child pattern Statements, and any versioned schema/constraint/evidence references. It returns match bindings, exact/partial/no/ambiguous/invalid status, unsatisfied constraints, candidate Kind assignments, and provenance references.

Pattern evaluation is not a separate object model and does not independently commit a transformation. `Augmentation::aggregate` accepts supported Kind classifications; `Augmentation::align` accepts supported correspondences and missing-link materialization; `Augmentation::activate` emits DCI Interaction / Role / Actor projections from accepted Relationship and dimensional evidence; the Service Endpoint Component applies invocation and authorization policy. RDF parsing and object hydration do not execute patterns as side effects.

### 6.1.1 Pattern evaluation inputs and outputs {#6.1.1-pattern-evaluation-inputs-and-outputs}

Inputs include the Base Model Statement stream, the layer bootstrap Root Resource triplet, descendant Type Definition Statement patterns (whose Kind names are runtime signature symbols), explicit SPO and parent Occurrence links, versioned RDFS/OWL and SHACL/ShEx constraints, process configuration, and any FCA/CPPE/ML evidence. Outputs include exact/partial/no/ambiguous/invalid match status, matched pattern paths, Occurrence-to-Kind bindings, unresolved constraints, candidate parent relationship Kinds, candidate correspondences or Interactions, and provenance. The owning Augmentation phase decides whether a candidate becomes accepted Base Model data.

## 6.2 FCA component-driven merge evidence {#6.2-fca-component-driven-merge-evidence}

FCA constructs incidence contexts from Resource and Occurrence evidence and discovers shared attributes, formal concepts, candidate Kinds, and schema relationships. Its results may support `Augmentation::aggregate` through type/state Kind discovery and `Augmentation::align` through schema correspondence and attribute implications. A formal concept is evidence for proposing a candidate Kind or hierarchical Statement pattern, not an independent assertion of identity or business meaning.

### 6.2.1 Inputs and outputs {#6.2.1-inputs-and-outputs}

Inputs include selected Subject, Predicate, Object projections and Occurrences, Kind role signatures, hierarchical membership, and the selected FCA perspective. Outputs include incidence relations, extents/intents, concept lattices, candidate generalizations/specializations, attribute implications, and provenance back to source Statements. An accepted concept may be represented as a candidate Kind or hierarchical Type Definition Statement after validation and registration.

## 6.3 CPPE component-driven merge evidence {#6.3-cppe-component-driven-merge-evidence}

CPPE assigns deterministic prime identifiers to Resources and calculates contextual signatures for selected Occurrences and hierarchical structures. It is an index and candidate-selection mechanism for containment checks, commonality, contextual similarity, and role/axis comparison. It does not prove semantic equivalence, causation, or correctness.

### 6.3.1 Inputs and outputs {#6.3.1-inputs-and-outputs}

Inputs include stable Resource URIs, Registry/Index prime identifiers, Occurrence runtime Kind classifications, hierarchical Statements, SubjectKinds, and optional FCA incidence projections. Outputs include prime-ID assignments, cached contextual embeddings, candidate containment/intersection results, and comparison evidence. Each result MUST be explainable by references to the underlying Statements and Occurrences and validated by the owning Augmentation phase before it affects accepted model state.

## 6.4 ML component-driven merge evidence {#6.4-ml-component-driven-merge-evidence}

ML estimates classifications, correspondences, and state-flow outcomes from graph-derived features. It complements declared Statement patterns, FCA, and CPPE evidence; it does not replace those mechanisms or make inferred results authoritative.

### 6.4.1 Inputs and outputs {#6.4.1-inputs-and-outputs}

Inputs include SPO runtime Kind classifications, Resource/Occurrence features, hierarchical SubjectKinds and parent links, Kind and state history, dimensional Facts and Axes, FCA concepts, CPPE signatures, and labelled outcomes where available. Outputs include predicted Kind labels, cluster membership, correspondence scores, regression estimates, confidence/calibration metadata, and model/version provenance. Predictions remain candidates until the relevant Statement patterns, validation constraints, and layer policies accept or reject them.

## 6.5 Layer and evidence collaboration {#6.5-layer-and-evidence-collaboration}

| Domain view | Model vocabulary and semantic content | Contribution to Aggregation | Contribution to Alignment | Contribution to Activation | Supporting evidence |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **Data** | Instance / Attribute / Value; source entities, properties, values, and structural Kinds. | Classifies and groups its three positional Kind families and shared attribute/value patterns. | Matches Data patterns and supplies entity, property, and value evidence for accepted correspondences. | Supplies entity, state, and participant evidence for cross-domain DCI Context/Interaction candidates. | Statement patterns, FCA shared attributes, CPPE occurrence indexes, ML classification. |
| **Information** | Fact / Axis / AxisValue; dimensional scopes, cross-source facts, axes, and state networks. | Classifies and groups its three positional Kind families and dimensional patterns. | Matches Information patterns and supplies dimensional, temporal, regional, and cross-source correspondence evidence. | Supplies dimensional, temporal, state-transition, and participant evidence for DCI Context/Interaction candidates. | Statement patterns, FCA schema correspondences, CPPE contextual signatures, ML clustering. |
| **Knowledge** | Relationship / Player / State; inferred relationship occurrences, participants, and observed or inferred states derived from Data and Information. | Classifies the Relationship, Player, and State positional Kind families. | Matches relationship and state representations using accepted Data/Information evidence. | Projects accepted relationships into Kind-populated DCI Interaction / Role / Actor Statements and associates Context scopes. | Hierarchical TDS patterns, FCA relationship concepts, CPPE relational signatures, ML state estimates. |

All three Augmentation phases operate across all domain views. Each uses the same URI-identified Base Model graph evidence; no mechanism may mutate source assertions or invent a new semantic identity merely because a pattern or similarity score matches.

# 7\. Datasources {#7.-datasources}

## 7.1 Datasource adapters {#7.1-datasource-adapters}

Special kind of Augmentation Pipeline Layer (publishes / subscribes).

Raw RDF SPO URI / Statement Message endpoint. Configured to publish datasource-derived Base Model Statements and consume accepted updates for controlled state synchronization.

Adapters ingest graph exports or query endpoints from source applications. They SHOULD support RDF triples, SPARQL endpoints, and other formats through transformation into the Base Model.

Each adapter MUST preserve source identifiers, source dataset/graph identifiers as explicit provenance, timestamps/version information where available, and provenance. Write-back is optional and separately governed.

Example Datasource Adapters backend implementations:  
R2RML / RML  
D2RQ  
Apache Any23  
Apache UIMA

### 7.1.1 State / IO Functional Monadic Approach {#7.1.1-state-/-io-functional-monadic-approach}

Datasource reads, writes, polling, event subscriptions, format conversion, and optional write-back MUST be explicit IO effects. The adapter SHOULD expose pure functions that normalize source records into Base Model Resources, Occurrences, and Statements, plus explicit commands for permitted write-back. Adapter state, checkpoints, source versions, and failure outcomes are retained for replay. A source-system update is never implied by an inferred or unfolded Statement; write-back requires an authorized policy and a source-specific transaction boundary.

# 8\. Unified API facade and agent integration {#8.-unified-api-facade-and-agent-integration}

## 8.1 Dynamic DCI Contexts and Interactions API {#8.1-dynamic-dci-contexts-and-interactions-api}

The unified facade exposes discoverable Resource representations and layer-specific service APIs rendered by the Service Endpoint Component from activated Base Model Statements. The DCI-facing representation is derived during Activation: generic SPO Statements are emitted with Kind-populated `(Interaction, Role, Actor)` Occurrences. DCI Contexts group those Interaction occurrences and connect them to the relevant Information dimensional paths and Knowledge Relationship evidence.

The API SHOULD provide:

- Data Resource lookup and CRUD-like service workflows with DCI Actor participation;  
- Information Fact/Axis/AxisValue lookup and hierarchical dimensional navigation with DCI Context and Role bindings;  
- Knowledge Relationship Occurrence discovery, represented as DCI Interactions grouped by Contexts;  
- provenance, source links, Kind metadata, and derivation inspection;  
- invocation and edition endpoints that translate client requests into generic Base Model Statement objects.

A DCI Interaction in this facade is an Activation projection of an inferred Relationship occurrence. It is not an independently specified Knowledge behavior, and discovery or rendering does not imply authorization or execution. The precise endpoint schema, authentication model, and wire protocol remain deployment decisions and MUST be specified before production.

## 8.2 Resource representation and navigational state {#8.2-resource-representation-and-navigational-state}

Resource views expose integrated semantic state and navigation affordances. Data service representations expose applicable Actor participation and CRUD-like operations. Information representations expose Facts, hierarchical Axes/AxisValues, dimensional paths, Context scopes, and Role bindings. Knowledge representations expose inferred Relationship Occurrences as DCI Interactions grouped under Contexts. Responses SHOULD link to the source Statements, related Resources, parent paths, runtime Kinds, and derivation provenance.

## 8.3 MCP binding {#8.3-mcp-binding}

The framework MAY expose discovered Resources, dimensional navigation, Relationship Occurrence inspection, and governed service invocations through Model Context Protocol (MCP) servers. Tool descriptions MUST communicate input requirements, side effects, authorization boundaries, translation into Base Model Statements, and result semantics. External agents MUST NOT bypass Activation or Service Endpoint policies by invoking internal derivation functions directly.

## 8.4 Distributed identity and endpoint discovery {#8.4-distributed-identity-and-endpoint-discovery}

The framework MAY use W3C Decentralized Identifiers (DIDs) and DID Documents for cross-boundary identity and service endpoint discovery. DID resolution and endpoint trust policies MUST be explicit. DIDs complement, rather than replace, Resource identity and provenance.

## 8.5 Dynamic API Endpoints {#8.5-dynamic-api-endpoints}

The Service Endpoint Component exposes a common layer-addressable rendering endpoint and the layer-specific service domains. An illustrative common route is:

```
GET /api/services/{layer}/render?baseModelVersion={version}
```

The response includes the selected layer, Base Model version, activated Statement URIs, SPO Occurrences, runtime Kind roles, DCI projection references, Context/navigation scopes, unresolved candidates, and provenance. The Service Endpoint Component uses the correct layer root schema for selection and the Activation `(Interaction, Role, Actor)` projection for DCI rendering.

The Knowledge root remains:

```
Knowledge : (bm:Relationship, bm:Player, bm:State)
Runtime Kind roles: (RelationshipKind, PlayerKind, StateKind)
```

Activation separately emits:

```
DCI output : (Interaction, Role, Actor)
Runtime Kind roles: (InteractionKind, RoleKind, ActorKind)
```

Client invocations are parsed and translated into generic Base Model Resources, Occurrences, and SPO Statements. They are published to the Augmentation Orchestrator, which validates the request, runs the applicable layer phases, commits accepted semantic changes, and republishes refreshed activated Statements. API navigation/session state is explicit session state; it is not inferred from request order or silently committed to the Base Model.

The layer service domains are:

| Layer | Service API domain | DCI association |
| :---- | :---- | :---- |
| Data | CRUD-like resource/workflow services | Data Actors participate in operations. |
| Information | Hierarchical dimensional drill-navigation | Contexts scope navigation; Roles describe participation. |
| Knowledge | Relationship Occurrence discovery and navigation | Interactions are grouped by Contexts. |

Illustrative service operations MAY include:

```
GET  /api/services/data/resources/{resource}
POST /api/services/data/resources/{resource}/workflows/{operation}
GET  /api/services/information/facts/{fact}/paths
GET  /api/services/information/axes/{axis}/values/{value}/children
GET  /api/services/knowledge/relationships/{relationship}/occurrences
GET  /api/services/knowledge/contexts/{context}/interactions
POST /api/services/{layer}/invocations
```

The endpoint contract MUST distinguish a rendered representation, submitted invocation, accepted Base Model change, authorized external command, and reported completion. A successful render or pattern match is not, by itself, authorization or execution.

### 8.5.1 Resource Representation and Navigational State {#8.5.1-resource-representation-and-navigational-state}

A rendered API Resource SHOULD carry its stable URI, representation version, current DCI navigation/Context scope, available child/related Resources, relevant activated Interactions/Roles/Actors, and provenance links. Navigation/session state remains explicit and separate from authoritative Base Model state. Submitting an edition or invocation creates generic Base Model Statement objects that are validated and processed by Augmentation.

### 8.5.2 State / IO Functional Monadic Approach {#8.5.2-state-/-io-functional-monadic-approach}

API representation parsing, rendering, and request-to-Statement translation SHOULD be pure transformations. Session/navigation state is carried explicitly; network calls, authentication/authorization, Service Endpoint invocations, Base Model Message publication, repository operations, and datasource write-back remain IO effects. The API MUST return processing status and correlation identifiers and MUST distinguish a candidate Statement from an accepted or externally completed operation.

## 8.6 Dynamic API Endpoints Dynamic Frontend {#8.6-dynamic-api-endpoints-dynamic-frontend}

A dynamic frontend SHOULD discover Data CRUD-like services and Actors, Information dimensional paths and Context/Role scopes, and Knowledge Relationship Occurrences rendered as DCI Interactions grouped by Contexts. The frontend consumes activated generic Base Model Statements and does not depend on an Activation-specific persisted object model.

# 9\. Statements as pattern definitions {#9.-statements-as-pattern-definitions}

The Base Model uses the same reified SPO `Statement` structure for source assertions, schema declarations, Type Definition Statement patterns, layer patterns, hierarchical relationships, and accepted derivations. A Statement is both a semantic Occurrence and, when registered as a Type Definition Statement, a declarative pattern for recognizing other Statements. Pattern semantics reside in the graph and are evaluated by the owning Augmentation service; no separate transformation-engine object model is introduced.

## 9.1 Purpose and scope {#9.1-purpose-and-scope}

Statement patterns provide the common declarative contract for classifying raw datasource Occurrences, interpreting Data, Information, and Knowledge views, discovering runtime Kinds, matching cross-source representations, and recognizing contextual relationship and state structures. Patterns are recursively represented as Base Model Statements, Occurrences, and Resource references, so the grammar is inspectable, versionable, serializable, queryable, and provenance-linked using the same Base Model primitives as instance data.

A pattern definition does not assert that a matching instance exists. It specifies the structures that would qualify; a separate source or derived Statement provides the evidence of an instance. Any Statement MAY be registered as a Type Definition Statement.

## 9.2 Type Definition Statement structure {#9.2-type-definition-statement-structure}

A Type Definition Statement is an ordinary reified Statement with:

- an optional `parent` Occurrence that identifies its place in a root or child pattern hierarchy;  
- three Occurrences linked through `subject`, `predicate`, and `object`;  
- Occurrences that act as terminals when no Kind role is assigned, or as nonterminals when a runtime Kind role is assigned;  
- runtime SubjectKind, PredicateKind, and ObjectKind classifiers computed from the pattern and matching instance;  
- optional child Statements defining required/optional descendants, cardinality, datatype, state, ordering, and constraints;  
- an explicit pattern/version identity, status, and provenance.

The three layer roots are bootstrap Resource triplets encoded in the Base Model schema; their root Kind roles are inferred during Aggregation:

```
Data        : (bm:Instance, bm:Attribute, bm:Value)
Information : (bm:Fact, bm:Axis, bm:AxisValue)
Knowledge   : (bm:Relationship, bm:Player, bm:State)
```

The first item is the Subject root Resource, the second the Predicate root Resource, and the third the Object root Resource. The corresponding SubjectKind, PredicateKind, and ObjectKind are runtime classifications. The Knowledge root Kinds are RelationshipKind, PlayerKind, and StateKind and are inferred from Data and Information. The DCI `(Interaction, Role, Actor)` signature is emitted separately by Activation; it is not a layer root. The root Resources are not Kind instances or layer-specific persisted classes.

## 9.3 Nonterminals, terminals, and raw Statements {#9.3-nonterminals,-terminals,-and-raw-statements}

A pattern Occurrence with no Kind assigned is a terminal and matches its concrete `player` Resource by stable identity or explicit mapping. A pattern Occurrence with a Kind assigned is a nonterminal and matches the corresponding runtime Kind of the candidate Statement's corresponding SPO Occurrence. Terminal matching has priority: the evaluator MUST treat an unclassified pattern Occurrence as a terminal before attempting Kind-based generalization. This allows exact Resource anchors and generalized Kind symbols to coexist in one pattern.

Raw datasource Statements are valid Base Model Statements even though their Occurrences have no runtime Kind roles yet. Their SPO positions are explicit through the Statement links; more specific Data, Information, or Knowledge classifications are computed during Aggregation. The layer agent matches raw Occurrences against its bootstrap root Resources and child patterns, then records supported runtime Kind roles and derivation provenance. Subsequent phases consume the same generic Base Model Statements and Occurrences.

| Item | Meaning | Authoritative status |
| :---- | :---- | :---- |
| Source Statement | A datasource assertion represented as a reified SPO Statement. | Observed, with source provenance. |
| Type Definition Statement | A reusable pattern definition whose Occurrences act as terminals or Kind-bearing nonterminals. | Declared/versioned schema or grammar data. |
| Pattern match | Bindings showing that an observed Statement satisfies all or part of a pattern. | Evidence; not a new source assertion. |
| Derived Statement | An accepted classification, correspondence, hierarchy, or contextual interpretation. | Inferred/accepted with derivation provenance. |

## 9.4 Pattern matching and Kind resolution {#9.4-pattern-matching-and-kind-resolution}

A match evaluates the complete pattern rather than a label or isolated triple. It compares:

1. Subject, Predicate, and Object slot positions and their Occurrence identities;  
2. each Occurrence's player Resource and any runtime Kind role already computed for this Base Model version;  
3. the optional `inStatement` and parent-link hierarchy;  
4. child Statement patterns and required/optional descendants;  
5. declared cardinality, datatype, value, state, and semantic constraints;  
6. source mappings, ontology entailments, and provenance requirements.

For each pattern position, an Occurrence without a Kind is resolved first as a terminal Resource. Only a Kind-bearing Occurrence is resolved as a nonterminal against the corresponding SubjectKind, PredicateKind, or ObjectKind of the candidate. The match result MUST be one of `exact`, `partial`, `no-match`, `ambiguous`, or `invalid`, with bindings and diagnostics. An uncomputed runtime Kind binding is a resolvable gap when the pattern permits classification from raw source evidence. An unresolved or ambiguous match MUST remain visible as candidate evidence.

Kind functional signatures express permitted player/attribute/value relationships, but do not imply totality or single-valuedness unless the pattern and shape constraints explicitly require it. A match may resolve an existing link; it does not create a new link unless the owning phase accepts and materializes that result.

## 9.5 Hierarchical patterns and parent relationship Kinds {#9.5-hierarchical-patterns-and-parent-relationship-kinds}

Pattern hierarchy is represented by parent-link Occurrences and hierarchical Type Definition Statements. The parent-link Occurrence identifies the parent Resource and retains the child Occurrence through the parent hierarchy. The relationship Kind is inferred and held as a runtime interpretation; it is not carried by a serialized role property. Relationship categories may include `Containment`, `Composition`, `TaxonomicSubType`, `Ordering`, `Dependency`, and `StateTransition`; Information view grammars separately classify `AxisParentChild`. Domain grammars may refine these categories and MUST retain their direction and validation constraints.

Pattern matching may infer the appropriate parent relationship Kind from explicit source predicates, declared ontology property mappings, parent/child Statement-pattern signatures, and child Statement patterns. FCA, CPPE, and ML may rank candidate relationship Kinds when evidence is incomplete. Accepted relationship typing requires a unique supported result under the configured policy. Ambiguous candidates are retained with provenance and do not overwrite the parent link or child identity.

Recursive traversal MUST be bounded by the declared pattern hierarchy, maximum depth, cycle policy, and cardinality constraints. Cycles or repeated parent paths are reported as graph conditions, not traversed without limit.

## 9.6 Statement patterns across the Augmentation phases {#9.6-statement-patterns-across-the-augmentation-phases}

The three phases are applied to Data, Information, and Knowledge pattern families. They are cross-cutting operations rather than a one-to-one mapping between phase and domain:

| Phase | Pattern-driven operation | Example result |
| :---- | :---- | :---- |
| Aggregation — Classification | Match raw SPO Statement/Occurrence structures to bootstrap roots and child patterns; group compatible player Resources and compute accepted SubjectKind, PredicateKind, and ObjectKind roles. | A product's observed structure supports `ProductInstanceKind` and `PriceAttributeKind`. |
| Alignment — Clustering | Match state and representation structures across Resources/sources; compare equivalent, compatible, subsumed, or translated patterns; materialize accepted correspondences. | Two differently represented product-price Facts are linked as a validated correspondence. |
| Activation — Layer APIs | Render aggregated/aligned layer messages and expose Data CRUD-like services, Information drill paths, and Knowledge Relationship Occurrence services through DCI Interactions/Contexts. | A UI renders a Data workflow, an Information drill path, or a Knowledge Relationship Occurrence view from a versioned message. |

Each phase records its input Base Model version, matched pattern paths, evidence, result status, and derivation. The phase that owns a result is responsible for its acceptance rules and any graph mutation. Pattern recognition alone does not imply that an external action ran or that a predicted state became authoritative.

## 9.7 Validation, provenance, and truth maintenance {#9.7-validation,-provenance,-and-truth-maintenance}

A candidate match or derivation MUST retain:

- source Statement and Occurrence URIs;  
- the root and child Type Definition Statement URIs and versions;  
- exact SPO and parent-link bindings;  
- schema, mapping, SHACL/ShEx, and reasoner versions where applicable;  
- inference method and evidence references (including FCA/CPPE/ML model versions);  
- assertion status (`observed`, `candidate`, `inferred`, `validated`, `accepted`, `retracted`, or `committed`);  
- timestamp, producer, derivation ID, and Base Model version.

If a source assertion or pattern is retracted or revised, dependent Kind assignments and derived Statements MUST be recomputed or retracted according to their recorded derivation graph. The system MUST retain the distinction between a candidate, a validated inference, an accepted graph update, and an externally committed action.

## 9.8 Errors, ambiguity, and incremental recomputation {#9.8-errors,-ambiguity,-and-incremental-recomputation}

Malformed Base Model structures fail structural validation. Valid structures that match no pattern remain unclassified and available for later grammar evolution. Partial matches identify missing fields or child Statements. Ambiguous matches retain all supported alternatives and the evidence distinguishing them. Invalid matches identify violated constraints. None of these outcomes silently rewrites the source Statement.

Incremental recomputation is driven by changed Resource, Occurrence, Statement, parent-link, pattern or schema dependencies. The service re-evaluates affected pattern paths and publishes changed results through Base Model Messages. Repeated processing of the same graph/pattern versions MUST be idempotent.

# 10\. Formal Concept Analysis (FCA) Component {#10.-formal-concept-analysis-(fca)-component}

## 10.1 Purpose {#10.1-purpose}

FCA is an inference technique for discovering shared attributes, formal concepts, Kinds, and relational schemas from observed Base Model structures. It operates over incidence relations derived from reified Statements.

FCA is integrated into production-candidate discovery and functional merge to discover common semantic structures and generalizations. It operates over generic deserialized Base Model Statement/Occurrence values as well as the Base Model graph: generic Base Model `Statement` objects supply layer-specific SPO Occurrence views without flattening away their Base Model identities or production bindings.

FCA is a supporting inference mechanism, not an independent semantic authority.

## 10.2 Complementary formal contexts {#10.2-complementary-formal-contexts}

The model defines three complementary perspectives:

| FCA perspective | FCA objects | FCA attributes | Interpretation |
| :---- | :---- | :---- | :---- |
| Subject perspective | Statement Predicates | Statement Objects | Relationships and values associated with a Subject. |
| Predicate perspective | Statement Subjects | Statement Objects | Subject/object patterns associated with a Predicate. |
| Object perspective | Statement Subjects | Statement Predicates | Relationships through which an Object participates. |

For a selected context, FCA computes formal concepts consisting of an extent and intent. These concepts can provide evidence for candidate Kinds or relational schema productions.

## 10.3 Schema inference workflow {#10.3-schema-inference-workflow}

1. Select a Resource or predicate-centric perspective.  
2. Construct the formal context from observed Statements.  
3. Compute the concept lattice.  
4. Identify extents/intents and recurring patterns;  
5. map candidate concepts to Kinds or production structures;  
6. validate against existing grammar constraints and source evidence;  
7. materialize accepted schema/Kind Statements with provenance.

For example, repeated `worksOn` Statements may support a candidate `DeveloperWorksOnProject` relational schema with Developer and Project domain/range Kinds. The candidate is not automatically authoritative; it must be validated and versioned.

## 10.4 Incremental FCA and safeguards {#10.4-incremental-fca-and-safeguards}

The implementation SHOULD support incremental lattice updates where practical. It MUST record the input snapshot and algorithm/version used.

FCA identifies formal commonality; it does not independently establish identity, causality, business meaning, or authorization. FCA-derived concepts are evidence for semantic inference, not a substitute for validation.

## 10.5 Formal context {#10.5-formal-context}

An FCA formal context is a triple:

\[ K \= (G, M, I) \]

where:

- (G) is the set of objects;  
- (M) is the set of attributes;  
- (I) is the incidence relation between objects and attributes.

An incidence pair ((g,m)\\in I) records that object (g) exhibits attribute (m). In the Base Model, each incidence may be represented by a reified Statement linking the selected FCA object to the selected FCA attribute. Objects may include Resources, Resource Occurrences, Statements, hierarchical structures, and production occurrences. Attributes may include Kinds, SubjectKinds, dimensions, hierarchical relationships, production participation, and semantic constraints.

For example:

```
AliceWorksOnIncidence:
  subject: Subject(player=:Alice, role=FCAObjectKind)
  predicate: Predicate(player=:hasAttribute, role=IncidencePredicateKind)
  object: Object(player=:worksOn, role=FCAAttributeKind)
  parent: Occurrence(player=:DeveloperProjectFCASet)

BobWorksOnIncidence:
  subject: Subject(player=:Bob, role=FCAObjectKind)
  predicate: Predicate(player=:hasAttribute, role=IncidencePredicateKind)
  object: Object(player=:worksOn, role=FCAAttributeKind)
  parent: Occurrence(player=:DeveloperProjectFCASet)
```

The shared `DeveloperProjectFCASet` Resource anchors the selected perspective through the incidence Statements’ parent hierarchy. Each incidence Statement MUST retain the source Statement and snapshot from which the incidence was derived.

## 10.6 Formal concepts {#10.6-formal-concepts}

A formal concept is a pair:

\[ (A, B) \]

where:

- (A\\subseteq G) is the **extent**, the set of objects sharing the selected attributes;  
- (B\\subseteq M) is the **intent**, the maximal common attribute set for those objects.

The resulting concept lattice can reveal semantic generalizations and specializations, candidate Kinds and productions, attribute implications, structural similarities, and schema correspondences. A concept is evidence for semantic induction, not an authoritative business classification until validated through the relevant Kind definition Statements and Statement-pattern matching Type Definition Statement patterns.

FCA can also support relational schema materialization. For a Predicate-centered FCA perspective such as `:worksOn`, the FCA objects are the observed Statement Subjects and the FCA attributes are the observed Statement Objects. A concept with extent `{dev1, dev2}` and intent `{projA, projB}` can support a candidate schema such as:

```
:DeveloperWorksOnProject a rdfs:Class, :RelationalSchema ;
    :hasDomain :Developer ;
    :hasRange :Project .
```

The result is a candidate upper concept / relational schema; it MUST retain its incidence evidence, source snapshot, FCA algorithm version, and validation status.

## 10.7 FCA-driven grammar induction {#10.7-fca-driven-grammar-induction}

FCA supports:

1. Candidate nonterminal discovery.  
2. Production generalization.  
3. Production specialization.  
4. Attribute discovery.  
5. Schema comparison.  
6. Structural redundancy detection.  
7. Missing constraint discovery.

Inferred productions must be validated before publication. For a layer-specific result, FCA proposes Kind/production candidates from the relevant Base Model Statement and Occurrence incidence structures. An accepted production is represented as a hierarchical Type Definition Statement whose positional Occurrences reference other Statement patterns as nonterminals or concrete Resources as terminals. The accepted production is registered as Base Model instance data, while the FCA concept and its incidence evidence remain linked provenance.

## 10.8 FCA-driven merge {#10.8-fca-driven-merge}

During merge, FCA can:

1. Construct a formal context from existing and incoming structures.  
2. Compute relevant concepts.  
3. Identify common semantic attributes.  
4. Suggest generalizations or specializations.  
5. Supply candidate unifications.  
6. Contribute evidence to semantic derivation.

FCA does not directly overwrite or merge source Statements. It contributes candidate derivations to the Merge stream for the owning Data, Information, or Knowledge service agent. An accepted production or derivation is represented as a hierarchical Base Model Statement, linked to the appropriate root Statement pattern, and validated before publication.

## 10.9 Incremental FCA {#10.9-incremental-fca}

The implementation should update affected incidence relationships and concepts incrementally as new Statements arrive.

# 11\. Contextual Prime Product Embeddings (CPPE) Component {#11.-contextual-prime-product-embeddings-(cppe)-component}

## 11.1 Purpose {#11.1-purpose}

CPPE is a deterministic numerical indexing and comparison proposal based on assigning prime identifiers to Resources and calculating products that encode selected occurrence contexts. It supports candidate filtering and contextual comparison during Kind resolution, grammar recognition, Alignment, and Activation. It is an auxiliary index over the semantic graph, not a replacement for the graph, FCA, or matching against the declared Statement patterns.

Each Resource MAY be assigned a unique prime ID by the Registry / Index services. The embedding profile MUST specify which related Resources, Occurrences, SPO positions, SubjectKinds, and hierarchy axes contribute to each calculation. CPPE indexes may be attached to generic Base Model `Statement` objects records through stable Statement/Occurrence URIs; they MUST NOT replace those typed objects or their inherited Base Model links. Numeric matches remain candidate evidence and MUST be checked against the actual Statements and grammar.

## 11.2 Prime identifiers and Resource embeddings {#11.2-prime-identifiers-and-resource-embeddings}

Let (\\mathbb{P}) be the set of unique prime IDs assigned to Resource URIs. The Registry assigns an identifier function:

\[ \\operatorname{id}: Resource \\rightarrow \\mathbb{P} \]

A Resource's singleton embedding is its prime ID; a contextual embedding accumulates selected related Resource embeddings. For a Resource occurrence whose profile includes attributes and values, the proposal is:

\[ \\operatorname{emb}(r,o) \= \\operatorname{id}(r) \\times \\prod\_{a\\in Attributes(o)}\\operatorname{id}(a) \\times \\prod\_{v\\in Values(o)}\\operatorname{id}(v) \]

For an SPO Statement with Subject (s), Predicate (p), and Object (o), the Prime Product Rule is:

\[ \\operatorname{emb}(s,p,o) \= \\operatorname{emb}(s)\\times\\operatorname{emb}(p)\\times\\operatorname{emb}(o) \]

Because each factor is a prime or a product of primes, the Fundamental Theorem of Arithmetic gives a unique prime factorization for each resulting integer. The selected profile determines which semantic factors are encoded; the product alone does not encode omitted graph structure.

For example, the `:worksFor` relationship may represent the set of Employees associated with an employer:

\[ \\operatorname{CPPE}(Google, worksFor) \= \\operatorname{id}(Alice)\\times\\operatorname{id}(Bob)\\times\\cdots \]

More generally, for a selected scope Resource (r):

\[ CV(x,r) \= (c\_1,c\_2,\\ldots,c\_n) \]

where the components are the selected dimensional or hierarchical features of (x) under that scope Resource. This scope is an embedding parameter, not an additional Statement position. The representation may be symbolic, relational, numerical, sparse, or hybrid, but MUST retain references to the semantic evidence from which it was calculated.

## 11.3 Relational Context Vectors and schema archetypes {#11.3-relational-context-vectors-and-schema-archetypes}

For a reified Statement, the proposed Relational Context Vector (RCV) is:

\[ RCV(statement) \= (S,P,O) \]

Each component is calculated from one of the three complementary FCA perspectives:

\[ \\begin{aligned} S &= calculateCPPE(statement.subject, SubjectPerspective)\\ P &= calculateCPPE(statement.predicate, PredicatePerspective)\\ O &= calculateCPPE(statement.object, ObjectPerspective) \\end{aligned} \]

- **S — Subject Perspective Embedding:** captures the selected predicate/object structure associated with the Subject.  
- **P — Predicate Perspective Embedding:** captures the selected subject/object pairs associated with the Predicate.  
- **O — Object Perspective Embedding:** captures the selected subject/predicate structure associated with the Object.

An implementation MAY cache the three components in a record such as `RCV(BigInteger s, BigInteger p, BigInteger o)`. Each cached value MUST be keyed by the graph snapshot and embedding-profile version.

An **Instance RCV** is calculated for a concrete Instance Definition Statement, such as `stmt_123: (:Alice, :worksOn, :Orion)`. A **Schema RCV (archetype)** summarizes the signatures of the instance Statements recognized by a Type Definition Statement / Kind production. Component-wise least common multiples are proposed:

\[ \\begin{aligned} S\_{schema} &= LCM(S\_1,S\_2,\\ldots,S\_n)\\ P\_{schema} &= LCM(P\_1,P\_2,\\ldots,P\_n)\\ O\_{schema} &= LCM(O\_1,O\_2,\\ldots,O\_n) \\end{aligned} \]

The resulting vector (RCV\_{schema}=(S\_{schema},P\_{schema},O\_{schema})) is the numerical archetype. The Index Service links it to the Type Definition Statement; each instance signature is linked to its matched Statement and the Kind resolutions that justified the match.

## 11.4 CPPE operators {#11.4-cppe-operators}

The original algebra proposes four complementary operators:

**Contains — contextual / subgraph filtering**

\[ x\\in Scope(r)\\iff \\operatorname{emb}(x)\\bmod\\operatorname{id}(r)=0 \]

The test selects candidate Occurrences whose embedding is divisible by the scope Resource identifier. It may be implemented with integer remainder / modulo operations. The actual graph membership MUST still be checked when correctness or authorization depends on it.

**Intersection — Aggregation / commonality**

\[ Type(x,y)=gcd(\\operatorname{emb}(x),\\operatorname{emb}(y)) \]

The GCD extracts common prime factors and can suggest shared FCA attributes, scope identifiers, or candidate type structure. It does not, by itself, prove equivalence or determine a unique semantic Kind.

**Axis Shift — Alignment / reprojection**

\[ Shift(x,A)=\\operatorname{emb}(x)\\times \\frac{\\operatorname{id}(NewScope)}{\\operatorname{id}(OldScope)} \]

The ratio re-projects a candidate embedding from an old scope Resource / axis to a new one. The source and target Scope / Axis Statements and SubjectKinds MUST be retained; the ratio alone does not establish a valid mapping. The implementation MUST define exact integer arithmetic and divisibility conditions for this operation.

**Composition — n-ary / relational combination**

Composition combines selected participant and role signatures by multiplication. The corresponding Composition parent Statement and role Statements remain the authoritative semantic representation; the numeric product is a candidate index only.

## 11.5 Instance checking and subsumption {#11.5-instance-checking-and-subsumption}

The proposal checks whether an Instance RCV divides the corresponding Schema RCV component-wise:

\[ \\begin{aligned} isS &= (S\_{schema}\\bmod S\_{instance})=0\\ isP &= (P\_{schema}\\bmod P\_{instance})=0\\ isO &= (O\_{schema}\\bmod O\_{instance})=0\\ isInstanceOf &= isS\\land isP\\land isO \\end{aligned} \]

Equivalently, the instance components are factors of their corresponding schema components. This is a high-speed candidate check for Type Definition Statement matching; Statement-pattern matching MUST still resolve the production's Kind nonterminals and validate the concrete SPO positions, SubjectKind, constraints, and provenance.

## 11.6 Property-chain composition {#11.6-property-chain-composition}

The source proposal defines a composition operator for a property chain such as:

\[ (:Developer)-\[:worksOn\]-\>(:Project),\\triple (:Project)-\[:usesLanguage\]-\>(:Language) \\Rightarrow (:Developer)-\[:knowsLanguage\]-\>(:Language) \]

For two RCVs, the proposed operator is:

\[ compose(RCV\_1,RCV\_2) \]

with components stated as:

\[ \\begin{aligned} S\_{inferred} &= RCV\_1.s\\times RCV\_2.o\\ O\_{inferred} &= RCV\_1.s\\times RCV\_2.o\\ P\_{inferred} &= RCV\_1.p\\times RCV\_2.p \\end{aligned} \]

The source proposal specifies the same product for (S\_{inferred}) and (O\_{inferred}). It is retained here rather than silently changed; this equality is a design point that MUST be reviewed and validated before implementation.

For the corresponding schema archetypes:

\[ \\begin{aligned} RCV\_{worksOn} &= (S\_{wo},P\_{wo},O\_{wo})\\ RCV\_{usesLanguage} &= (S\_{ul},P\_{ul},O\_{ul})\\ S\_{kl} &= S\_{wo}\\times O\_{ul}\\ P\_{kl} &= P\_{wo}\\times P\_{ul}\\ O\_{kl} &= S\_{wo}\\times O\_{ul}\\ RCV\_{knowsLanguage} &= (S\_{kl},P\_{kl},O\_{kl}) \\end{aligned} \]

At query time, the Index Service retrieves the two source Instance RCVs, calculates `RCV_hypothetical = compose(RCV1, RCV2)`, retrieves `RCV_knowsLanguage_schema`, and applies `isInstanceOf`. A successful numeric test is candidate evidence only; the Statement patterns match both source Type Definition Statement paths and resolve the shared `:Orion` Resource together with runtime Kind / SubjectKind interpretations; any new persisted relationship requires `Augmentation::align` materialization as a generic Statement.

## 11.7 Graph pipeline algebra and stream actions {#11.7-graph-pipeline-algebra-and-stream-actions}

The CPPE proposal uses prime products to support stream filtering and comparison. The operators below express the intended algebra; implementation details MUST preserve the graph evidence and the exact embedding profile.

**Algebraic definitions and Prime Product Rule**

Let (\\mathbb{P}) be the set of unique Prime IDs assigned to Resource URIs. For an OccurrencePoint (x), (id(x)\\in\\mathbb{P}) is its singleton identity and (emb(x)) is its cumulative embedding. For an SPO Statement:

\[ emb(s,p,o)=emb(s)\\times emb(p)\\times emb(o) \]

**A. Contains operator (subgraph filtering)**

To test whether an Occurrence embedding belongs to Scope (r) or possesses Attribute (A):

\[ x\\in Scope(r)\\iff emb(x)\\bmod id(r)=0 \]

A reactive implementation may filter a stream using the equivalent remainder test:

```java
occurrenceStream.filter(occ ->
    occ.getPrimeIDEmbedding().remainder(scopeResourceID).equals(BigInteger.ZERO));
```

**B. Intersection operator (Aggregation)**

\[ Type(x,y)=gcd(emb(x),emb(y)) \]

The GCD of two embeddings represents their shared factors / attributes / scope identifiers. A running GCD over selected SPO signatures may suggest the most specific common supertype; the candidate Kind must be checked against FCA concepts and Kind definition Statements.

**C. Axis Shift operator (Alignment)**

\[ Shift(x,A)=emb(x)\\times\\frac{id(NewScope)}{id(OldScope)} \]

The shift re-projects an Occurrence embedding from an old axis to a new axis. The Information layer must retain both Axis Statements, their SubjectKinds, and the matching evidence.

**Aggregation stage — algebraic type inference**

For all OccurrencePoints (x) sharing an attribute (a), the stream-stage formula calculates a product of the participating player Resource IDs:

\[ P\_a=\\prod\_{x\\in Objects(a)}id(x) \]

The accompanying candidate-membership description also refers to divisibility by the product of the selected attribute Prime IDs. Representing an attribute set (A), that test is:

\[ P\_A=\\prod\_{a\\in A}id(a),\\qtriple emb(x)\\bmod P\_A=0 \]

The implementation MUST specify whether a given calculation is multiplying the IDs of objects sharing an attribute or the IDs of the attributes themselves; those are different products and MUST NOT be conflated. A candidate type membership test is:

\[ emb(x)\\bmod P\_A=0 \]

The original proposal describes this as an (O(1)) modulo lookup instead of an (O(N)) graph search. This is a target for benchmarking, not a guaranteed complexity bound: BigInteger operand size, factor growth, indexing, and updates affect actual cost.

**Alignment stage — vector / prime-space prediction**

For two objects (O\_1) and (O\_2), the proposed prime ratio is:

\[ d=\\frac{emb(O\_1)}{emb(O\_2)} \]

If the same ratio is observed for another pair ((O\_3,O\_4)), that shared ratio may suggest an analogy between their domain scopes (for example, CEO : Company A :: Principal : School B). The system MUST validate the corresponding ontology, Axis Statements, and SubjectKinds before accepting an alignment.

**Activation stage — state-transition product**

The source proposal defines a transition signature as:

\[ Transition=emb(Prev)\\otimes emb(Next) \]

The Occurrence / interaction processing may also combine an actor and role signature:

\[ emb(Actor,Role)=id(Actor)\\times id(Role) \]

A match against a pre-calculated success pattern may trigger an Activation candidate (such as a webhook or UI transition). The meaning of (\\otimes), the success-pattern construction, authorization, and state commit conditions MUST be explicitly defined and validated; a numeric match alone MUST NOT execute a business operation.

## 11.8 Numerical querying and traversal {#11.8-numerical-querying-and-traversal}

Numerical properties may be used to prioritize graph queries:

- **Find by relational role:** find candidate Statements whose instance RCV Subject component divides the Subject component of a Developer schema RCV.  
- **Traversal by numerical similarity:** starting from Statement (A) with RCV (RCV\_A), rank candidate Statement (B) by (gcd(emb(B),emb(A))).

These are retrieval and ranking shortcuts. The returned Statements, their direct parent links, SubjectKinds, and provenance remain the semantic source of truth.

## 11.9 Role and constraints {#11.9-role-and-constraints}

CPPE SHOULD be used as an index and candidate-selection / evidence mechanism alongside explicit graph and pattern validation. Its inputs and results MUST retain references to the relevant Base Model Statements and the exact Occurrence/Kind bindings used to calculate the embedding. It MUST NOT be treated as the sole proof of semantic equivalence or correctness.

Prime products can grow rapidly. Actual cost depends on operand size, factor growth, index strategy, and update frequency; Constant-time lookup claims MUST NOT be assumed. Implementations MUST document bounds, caching, arbitrary-precision arithmetic, snapshot consistency, collision / identifier-migration handling, and profile versioning. The unique factorization property applies only to a stable, injective assignment of distinct primes to Resource identities; changing the Registry mapping invalidates affected embeddings.

Any CPPE inference formula used for property chains, analogy, or state transitions MUST be formally specified and tested before it can materialize authoritative Statements. Each numeric result MUST retain a graph-level explanation, profile version, source snapshot, and the exact input Statement and hierarchy references.

## 11.10 FCA and CPPE cooperation {#11.10-fca-and-cppe-cooperation}

FCA discovers recurring attribute structures and generalizations. CPPE evaluates contextual patterns and relational compatibility. Matching against the declared Statement patterns consumes their candidate evidence together with hierarchical Type Definition Statement patterns and parsed Kind signatures; the owning layer process decides materialization.

Neither FCA nor CPPE independently commits a semantic merge. FCA discovers concept structure from incidence data; CPPE provides deterministic contextual signatures and candidate filtering. A combined result MUST preserve which evidence came from FCA, CPPE, exact graph matching, ontology axioms, or probabilistic models.

**Layer contribution:** Aggregation uses prime identifiers and contextual signatures to index candidate type / state patterns; Alignment uses Contains, Intersection, Axis Shift, and ratio comparison to prioritize ontology and dimensional matches; Activation uses Composition and transition signatures to find candidate role / state-flow patterns. In every case, hierarchical Statements remain the explanation and semantic record, while CPPE remains an auxiliary index.

# 12\. Machine Learning (ML) Component {#12.-machine-learning-(ml)-component}

The ML component provides optional statistical inference for the Data, Information, and Knowledge views. It consumes graph-derived features and produces scored candidate classifications, clusters, correspondences, hierarchy types, and state estimates. Knowledge predictions are derived from Data and Information features; ML does not author a separate behavior model. The component is advisory: Statement-pattern matching, validation, provenance rules, and acceptance policy determine whether a prediction is materialized.

## 12.1 Purpose {#12.1-purpose}

ML complements deterministic Statement patterns, FCA, and CPPE processing where the evidence is incomplete, noisy, probabilistic, or too large for exhaustive rule-based comparison. It MUST expose the model, feature, training-data, and inference versions used for each prediction. An ML result MUST NOT be treated as an observed fact or proof of identity, causality, or authorization.

## 12.2 Graph-derived features and training evidence {#12.2-graph-derived-features-and-training-evidence}

Feature extraction MAY use Resource and Occurrence properties; the typed SPO links of generic Base Model `Statement` objects; their positional runtime Kind classifications; Statement pattern definitions and type/state hierarchies; hierarchical parent links and SubjectKinds; shared parent Statement occurrence collections; explicit ordering and PCN history; dimensional Facts, Axes, and Values; FCA concept memberships; CPPE contextual signatures; source quality and provenance; and previously validated outcomes. Every feature set MUST retain the source Statement URI, domain-view identifier, root/child pattern version, and exact Occurrence/Kind bindings from which it was derived.

Training labels MUST be traceable to an approved source, reviewed outcome, or validated derivation. Predicted values, unverified candidates, and derived data MUST NOT silently become ground-truth labels. Training and evaluation splits SHOULD account for source, entity, and time boundaries to reduce leakage. Sensitive source attributes MUST be governed by the applicable data policy and SHOULD be excluded unless their use is explicitly authorized.

## 12.3 Layer-specific ML responsibilities {#12.3-layer-specific-ml-responsibilities}

### 12.3.1 Aggregation — classification {#12.3.1-aggregation-—-classification}

Classification models propose SubjectKind, PredicateKind, ObjectKind, layer-specific type Kinds, and state Kinds from observed Occurrence patterns, attributes, values, and hierarchy evidence. The Statement patterns match each candidate against the active hierarchical pattern-definition Type Definition Statements; `Augmentation::aggregate` decides whether a supported Kind grouping is accepted. The output may enrich candidate Kind resolution; it does not rewrite the source assertion.

### 12.3.2 Alignment — clustering {#12.3.2-alignment-—-clustering}

Clustering models group candidate-equivalent Resources, Kinds, schemas, and dimensional structures across sources. They may propose ontology matches, links, completion candidates, and dimensional order groupings. Each candidate is evaluated against the relevant Fact and Axis hierarchies: explicit Fact-to-Axis SPO Statements identify dimensional scope, while runtime PredicateKind and ObjectKind roles identify Axis and AxisValue participation. Accepted Information paths then provide evidence for Knowledge Relationship / Player / State alignments. Cluster membership is not identity; identity consolidation requires an explicit resolution policy and supporting evidence.

### 12.3.3 Activation — regression {#12.3.3-activation-—-regression}

Regression models may estimate state values or transition likelihoods from Data observations, Information Axis/AxisValue paths, accepted Knowledge Relationships, and PCN evidence. Any n-ary composition is represented by multiple linked SPO Statements rather than an additional positional slot. Predictions may contribute candidate State classifications or DCI projection evidence, but the Knowledge layer remains an inferred Relationship / Player / State view. An estimate remains a prediction until validated; it MUST NOT be represented as an executed operation or committed state change without execution evidence and authorization.

## 12.4 Runtime and implementation option: Apache Spark {#12.4-runtime-and-implementation-option:-apache-spark}

The ML component SHOULD expose a technology-neutral inference and training interface. **Apache Spark with MLlib is an optional implementation candidate** when data volume, distributed feature preparation, or batch/stream processing warrants a cluster runtime. It is not a Base Model requirement and MUST NOT be imposed on deployments whose workload is adequately served by a local or alternative ML runtime.

A Spark-backed implementation may provide distributed feature extraction, training, model evaluation, batch scoring, and streaming inference. Model artifacts and feature definitions MUST be versioned independently from the semantic grammar; an adapter maps prediction outputs to candidate Base Model evidence without making Spark-specific structures part of the SPO model.

## 12.5 Model governance and semantic materialization {#12.5-model-governance-and-semantic-materialization}

Every prediction MUST retain the model/version, feature schema/version, training-data reference or snapshot, inference time, confidence or uncertainty information, and source Statement / hierarchy references. The system SHOULD monitor drift, calibration, false-positive rates, and layer-specific acceptance outcomes.

The acceptance path is: ML prediction → candidate Base Model Statement or Kind assignment (generic Base Model Statement instances) → Statement-pattern matching Type Definition Statement patterns and positional Kind/SubjectKind validation → owning service-agent view update → layer policy decision → accepted derived Statement, if approved. Rejected and unresolved predictions remain auditable evidence and MUST NOT be silently discarded. ML MUST NOT bypass the Orchestrator's versioning, provenance, idempotency, or commit boundaries.

# 13\. Eclipse RDF4J triple store, ontology, and retrieval implementation {#13.-eclipse-rdf4j-triple-store,-ontology,-and-retrieval-implementation}

The Base Model MUST be persisted in an RDF triple store. The specified implementation is **Eclipse RDF4J**, using Rio for N-Triples parsing/writing, Repository / RepositoryConnection for transactional storage and SPARQL access, and SAIL for storage composition, configured RDFS inference, validation, and logical views. N-Triples is the canonical serialization for datasource snapshots/deltas and Base Model repository exports; internal layer-agent communication uses Base Model Message encoding.

## 13.1 Repository topology and ownership {#13.1-repository-topology-and-ownership}

The runtime MUST expose a canonical Base Model repository and logical query/view endpoints for the three domain layers:

| Repository / view | Schema and pattern data | Responsibility |
| :---- | :---- | :---- |
| `augmentationRepository` | Base Model ontology for Resource/Occurrence/Statement, validation shapes, and Base Model pattern definitions. | Canonical persistence of source and accepted Base Model Statements, Resource/Occurrence identities, and provenance. |
| `dataRepository` | Data bootstrap Root Resources, descendant Type Definition Statement patterns, and Data ontology terms. | Query view of Statements matching the `(Instance, Attribute, Value)` root Resource signature. |
| `informationRepository` | Information bootstrap Root Resources, descendant Type Definition Statement patterns, and Information ontology terms. | Query view of Statements matching the `(Fact, Axis, AxisValue)` root Resource signature. |
| `knowledgeRepository` | Knowledge bootstrap Root Resources, descendant Type Definition Statement patterns, and Knowledge ontology terms. | Query view of inferred Statements matching the `(Relationship, Player, State)` root Resource signature. |

The Data, Information, and Knowledge repositories are logical views over the same Base Model identity space. They MUST NOT define specialized Statement or Occurrence subclasses, independent Resource identities, or competing canonical graphs. A layer view MAY cache matching Statement URIs, pattern bindings, indexes, derivations, or query results, and every persisted semantic entity remains the generic Base Model `Resource`, `Occurrence`, or `Statement`; Kind bindings are runtime-only interpretations. Versioned derived metadata and provenance MUST be represented as ordinary Base Model Resources, Occurrences, and Statements with explicit links to their source and pattern Statements. An implementation MAY use internal repository partitions as a storage detail, but MUST NOT rely on named-graph terms in the canonical N-Triples serialization.

The four logical Repository objects MAY share a common SAIL backing store when the view implementation supports it. Otherwise, layer caches or projections MUST remain provenance-linked and consistent with the canonical Base Model repository. The implementation MUST document its physical topology, namespace and repository-partition ownership, schema bindings, transaction boundaries, and cache invalidation rules. RepositoryConnection objects are acquired per operation/thread and closed deterministically.

A representative setup is:

```java
Repository augmentationRepository = new SailRepository(baseModelSail);
Repository dataRepository        = new SailRepository(new LayerViewSail(baseModelSail, dataPatternBinding));
Repository informationRepository = new SailRepository(new LayerViewSail(baseModelSail, informationPatternBinding));
Repository knowledgeRepository   = new SailRepository(new LayerViewSail(baseModelSail, knowledgePatternBinding));
```

This is an architectural scaffold. Shared backing SAIL initialization and shutdown MUST have one owner; separate backing stores require an explicit synchronized projection of the same Base Model identities.

## 13.2 Base Model ontology and layer root schemas {#13.2-base-model-ontology-and-layer-root-schemas}

The Base Model ontology MUST define only the persisted primitive entity classes `Resource`, `Occurrence`, and `Statement`, with `Occurrence` a subclass of `Resource` and `Statement` a subclass of `Occurrence`. It declares the three SPO properties (`subject`, `predicate`, `object`), Occurrence `player`, optional `inStatement`, optional `parent`, stable identity rules, and provenance/status vocabulary. It MUST NOT declare `Kind`, `SubjectKind`, `PredicateKind`, `ObjectKind`, or the runtime projection classes `Subject`, `Predicate`, and `Object` as persisted Base Model entity classes. It MUST NOT define a persisted `role` property whose range is Kind.

The schema MUST also declare the following bootstrap root Resources. These are `bm:Resource` instances used as the three positional anchors for each layer; they are not `rdfs:Class` declarations and are not Kind instances.

| Layer | Subject root Resource | Predicate root Resource | Object root Resource | Inferred runtime Kind roles |
| :---- | :---- | :---- | :---- | :---- |
| Data | `bm:Instance` | `bm:Attribute` | `bm:Value` | `InstanceKind`, `AttributeKind`, `ValueKind` |
| Information | `bm:Fact` | `bm:Axis` | `bm:AxisValue` | `FactKind`, `AxisKind`, `AxisValueKind` |
| Knowledge | `bm:Relationship` | `bm:Player` | `bm:State` | `RelationshipKind`, `PlayerKind`, `StateKind` |

The root Resources seed Type Definition Statement matching. During Aggregation, the relevant layer computes the SubjectKind, PredicateKind, and ObjectKind classifications over the actual Occurrences in its stream. Knowledge Aggregation consumes accepted Data and Information evidence to infer Relationship / Player / State; it does not define behavior patterns. Activation separately emits DCI `(Interaction, Role, Actor)` Statement objects for service rendering.

RDFS SHOULD express declared class/property hierarchies, domains, ranges, and subproperties. OWL MAY express supported equivalence, disjointness, inverse properties, property chains, restrictions, and other ontology axioms. The implementation MUST state its supported OWL profile, reasoner, and inference configuration. Schema reasoning MAY expose declared ontology consequences, but it MUST NOT be treated as automatic assignment of a layer-specific Kind to a raw Occurrence. Such Kind classification remains an Aggregation result validated against the root Resources and child Statement patterns.

## 13.3 SAIL views, SHACL/ShEx validation, and SPARQL access {#13.3-sail-views,-shacl/shex-validation,-and-sparql-access}

A suitable layer SAIL view delegates to the canonical Base Model SAIL and uses a versioned bootstrap root Resource triplet plus descendant pattern bindings to expose matching Statement URIs and their dependency closure. It does not deserialize records into specialized layer classes and does not materialize missing semantic links merely by being queried.

```java
interface LayerPatternBinding {
  URI layerId();
  String ontologyVersion();
  String rootPatternVersion();
  Model ontologyAndPatternStatements();
  Set<IRI> rootResources();
  Set<IRI> selectMatchingStatementIds(RepositoryConnection connection,
                                     Set<IRI> changedResources);
}

final class LayerViewSail extends AbstractNotifyingSail
                           implements StackableSail {
  Sail baseModelDelegate;
  LayerPatternBinding patternBinding;
}
```

The RDF4J SAIL stack SHOULD separate the following responsibilities:

- **Rio:** syntax parsing and serialization of RDF triples, including N-Triples.  
- **Repository / RepositoryConnection:** triple storage, SPARQL queries, updates, and transactions.  
- **RDFS inferencer:** declared RDFS closure and schema-level class/property entailment.  
- **OWL-capable reasoner:** optional, explicitly configured OWL profile reasoning.  
- **ShaclSail:** normative graph-shape validation before a transaction is accepted.  
- **SPARQL evaluation / CONSTRUCT rules:** deterministic selection, traversal, and versioned inference-candidate generation.  
- **Layer pattern binding:** selects Statement streams matching one of the three bootstrap root Resource triplets and their descendant patterns.

SHACL shapes SHOULD validate complete Statement cardinalities, Occurrence/Resource references, allowed datatypes, `inStatement` and parent-link constraints, provenance fields, and accepted status transitions. ShEx MAY supply an additional compact conformance schema for exchanged datasets or interoperability testing. A deployment MUST version its shape artifacts and MUST NOT allow SHACL and ShEx definitions to disagree without an explicit compatibility rule.

SPARQL `SELECT` queries retrieve the triples needed to reconstruct a semantic Statement and its Occurrences; `ASK` queries evaluate graph predicates; and `CONSTRUCT` queries MAY produce candidate entailment graphs. The candidate graph remains separate from accepted source/derived data until validation and the owning Augmentation phase commit it. Example layer selection is conceptually:

```
SELECT DISTINCT ?statement
WHERE {
  ?statement <urn:bm:subject> ?subjectOccurrence ;
             <urn:bm:predicate> ?predicateOccurrence ;
             <urn:bm:object> ?objectOccurrence .
  ?subjectOccurrence <urn:bm:player> ?subjectResource .
  ?predicateOccurrence <urn:bm:player> ?predicateResource .
  ?objectOccurrence <urn:bm:player> ?objectResource .
}
```

The query is illustrative: root Resource and child-pattern evaluation must inspect all three SPO links, linked player Resources, terminal Resource values, Kind-bearing nonterminals, parent hierarchy, and configured constraints. No role-Kind triples are queried. Raw and previously classified candidates are selected structurally; Aggregation computes supported runtime Kinds.

The implementation MUST distinguish ontology/schema inference, graph-shape validation, Statement-pattern matching, FCA/CPPE/ML evidence, and accepted Augmentation changes. Storing OWL axioms is not equivalent to executing a reasoner; passing SHACL is not proof of domain meaning; and returning a SPARQL query result is not a graph mutation.

## 13.4 N-Triples serialization, Statement retrieval, and merge lifecycle {#13.4-n-triples-serialization,-statement-retrieval,-and-merge-lifecycle}

**Datasource ingress.** RDF4J Rio reads the datasource N-Triples input and returns triple records. The Orchestrator validates the three-term SPO serialization profile, stable URI identity, namespace/version metadata, and source provenance before storing the records transactionally in `augmentationRepository`. Dataset graph identity supplied by an RDF dataset source is preserved as explicit provenance metadata, not as a fourth N-Triples term.

**Base Model hydration and retrieval.** The deserializer groups triple records by URI-identified semantic Statement Resources, resolves SPO Occurrences, player Resources, `inStatement` and parent links, and provenance, and hydrates generic `BaseModelObjectModel` instances. It does not retrieve runtime Kind classifications because none are persisted. Runtime Kind roles are computed later by layer Aggregation; the deserializer MUST NOT guess a domain Kind or create a missing link. Retrieval through SPARQL/RepositoryConnection returns the same generic Base Model objects after the required URI links have been resolved.

**Layer selection and merge.** The Data and Information agents receive generic Statement streams selected by their bootstrap root Resource triplets; the Knowledge agent receives derived Statement streams constructed from accepted Data and Information evidence and selected by the `(Relationship, Player, State)` root triplet. The services may also inspect raw source Statements and Statements previously evaluated by Aggregation. Its semantic processing lifecycle is Merge, where `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` operate over the layer's matching data and shared Resource/Occurrence dependencies. FCA, CPPE, ML, RDFS/OWL entailments, SPARQL rules, and SHACL/ShEx constraints contribute evidence or validation; the phase's acceptance policy determines which result is materialized.

**Accepted serialization and publication.** An accepted change is represented using ordinary Base Model Statements and Occurrences with provenance. Runtime Kind results and Occurrence role bindings are included in enriched internal Base Model Messages but are not serialized as links or entities. The Orchestrator serializes the updated Base Model through the deterministic N-Triples profile, validates the candidate dataset, applies it in a Repository transaction, and publishes versioned Base Model Messages to dependent layer agents and N-Triples deltas to datasource/export adapters. Layers do not own N-Triples serialization or a second object model.

Round-trip equivalence requires stable semantic Statement, Resource, and Occurrence URIs; preserved literal datatypes; preserved parent/`inStatement` hierarchy links; and preserved status/provenance. Runtime Kind classifications are recomputed from the persisted graph and the same pattern versions. Record ordering MUST NOT encode semantics. A layer root triplet (`Data`, `Information`, or `Knowledge`) MUST NOT replace the Base Model SPO projections; its bootstrap Resources and pattern Statements remain linked semantic data within the common graph.

## 13.5 Transactions, provenance, and governing invariants {#13.5-transactions,-provenance,-and-governing-invariants}

All RDF4J repository writes MUST use explicit transaction boundaries for multi-statement updates. A failed parse, shape validation, ontology/pattern version check, merge, or serialization MUST roll back the authoritative transaction or leave a clearly marked uncommitted candidate delta. Repository connections are scoped to the operation/thread and closed deterministically. Source ingestion, pattern registration, inference-candidate storage, accepted derived Statement publication, and downstream message delivery MUST be idempotent with respect to stable Statement URIs and source/message identifiers.

The implementation MUST preserve:

- one canonical Base Model identity space containing only persisted Resource / Occurrence / Statement entities, with runtime Kind and SPO projections derived from it;  
- Data, Information, and Knowledge as pattern-selected instance-data views, not specialized semantic object models;  
- layer root and child Type Definition Statements as versioned Base Model data, with Kind names serving only as runtime signature labels;  
- N-Triples serialization semantics: exactly three RDF terms per record and no graph-name term; source graph identity, if needed, is explicit provenance metadata;  
- no serialized role-Kind bindings; runtime Kind classifications remain absent, ambiguous, or computed according to the evidence available;  
- same-player Resource identity across multiple independent Occurrences and layer views;  
- explicit parent-link Occurrences for hierarchy, with relationship categories computed as runtime Kinds;  
- separation of source, pattern-definition, inferred, candidate, accepted, retracted, and committed Statements;  
- RDFS/OWL schema inference, SHACL/ShEx validation, SPARQL retrieval, Statement-pattern matching, and Augmentation merge as distinct responsibilities;  
- transactional updates, provenance, pattern/ontology versions, derivation links, and replayable message delivery;  
- datasource N-Triples serialization at the Orchestrator boundary and Base Model Message streams between the Orchestrator and layer agents.

RDF4J implementation references: [Repository API](https://rdf4j.org/documentation/programming/repository/), [SAIL API](https://rdf4j.org/documentation/reference/sail/), [Repository and SAIL configuration](https://rdf4j.org/documentation/reference/configuration/), and [Rio parsing/writing](https://rdf4j.org/documentation/programming/rio/).