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

[1.5.1 Infer Intra and Inter Application Use Cases](#1.5.1-infer-intra-and-inter-application-use-cases)

[1.5.2 Features Exposing the Unified Systems Facade](#1.5.2-features-exposing-the-unified-systems-facade)

[1.6 Central architectural principle](#1.6-central-architectural-principle)

[1.7 Architectural flow](#1.7-architectural-flow)

[2\. Core concepts and terminology](#2.-core-concepts-and-terminology)

[3\. Foundational CSPO semantic model](#3.-foundational-cspo-semantic-model)

[3.1 Base entities](#3.1-base-entities)

[3.1.1 Base Object Model N-Quads Serialization and Retrieval](#3.1.1-base-object-model-n-quads-serialization-and-retrieval)

[3.1.2 Resources](#3.1.2-resources)

[3.1.3 Occurrences](#3.1.3-occurrences)

[3.1.3.1 Hierarchical Relationship Typing Kind Inference](#3.1.3.1-hierarchical-relationship-typing-kind-inference)

[3.1.4 Context, Subject, Predicate, Object Resources](#3.1.4-context,-subject,-predicate,-object-resources)

[3.1.4.1 Context](#3.1.4.1-context)

[3.1.4.2 Subject](#3.1.4.2-subject)

[3.1.4.3 Predicate](#3.1.4.3-predicate)

[3.1.4.4 Object](#3.1.4.4-object)

[3.2 Statements](#3.2-statements)

[3.2.1 Statements are Hierarchical Kinded Resource Occurrences](#3.2.1-statements-are-hierarchical-kinded-resource-occurrences)

[3.2.2 Statements as Type Definition Patterns](#3.2.2-statements-as-type-definition-patterns)

[3.2.3 Statements Reification](#3.2.3-statements-reification)

[3.3 Resource and occurrence semantics](#3.3-resource-and-occurrence-semantics)

[3.4 Kinds](#3.4-kinds)

[3.4.1 Kind type and state](#3.4.1-kind-type-and-state)

[3.5 Kinds as extensional functional definitions](#3.5-kinds-as-extensional-functional-definitions)

[3.6 Kinds Statements Reification](#3.6-kinds-statements-reification)

[3.6.1 Kind Definition Statement Patterns](#3.6.1-kind-definition-statement-patterns)

[3.6.2 Meta-Kinds and Grammar Hierarchies](#3.6.2-meta-kinds-and-grammar-hierarchies)

[3.7 Kinds Aggregation](#3.7-kinds-aggregation)

[3.7.1 Context Kind](#3.7.1-context-kind)

[3.7.2 Subject Kind](#3.7.2-subject-kind)

[3.7.3 Predicate Kind](#3.7.3-predicate-kind)

[3.7.4 Object Kind](#3.7.4-object-kind)

[5\. Application Intelligence: Augmentation pipeline](#5.-application-intelligence:-augmentation-pipeline)

[5.1 Augmentation Orchestrator Agent](#5.1-augmentation-orchestrator-agent)

[5.2 Data Service Agent](#5.2-data-service-agent)

[5.3 Information Service Agent](#5.3-information-service-agent)

[5.4 Knowledge Service Agent](#5.4-knowledge-service-agent)

[5.5 Cross-layer Merge and Occurrence synchronization](#5.5-cross-layer-merge-and-occurrence-synchronization)

[5.6 Shared helper services and State / IO boundary](#5.6-shared-helper-services-and-state-/-io-boundary)

[6\. Messaging and streaming infrastructure](#6.-messaging-and-streaming-infrastructure)

[6.1 Messaging model](#6.1-messaging-model)

[6.2 Stream topics and agents](#6.2-stream-topics-and-agents)

[6.3 Reliability requirements](#6.3-reliability-requirements)

[6.4 Messaging Pipeline](#6.4-messaging-pipeline)

[6.4.1 Base Model Message format and representation](#6.4.1-base-model-message-format-and-representation)

[7\. Merge evidence and inference approaches](#7.-merge-evidence-and-inference-approaches)

[7.1 Statement patterns as declarative merge contracts](#7.1-statement-patterns-as-declarative-merge-contracts)

[7.1.1 Pattern evaluation inputs and outputs](#7.1.1-pattern-evaluation-inputs-and-outputs)

[7.2 FCA component-driven merge evidence](#7.2-fca-component-driven-merge-evidence)

[7.2.1 Inputs and outputs](#7.2.1-inputs-and-outputs)

[7.3 CPPE component-driven merge evidence](#7.3-cppe-component-driven-merge-evidence)

[7.3.1 Inputs and outputs](#7.3.1-inputs-and-outputs)

[7.4 ML component-driven merge evidence](#7.4-ml-component-driven-merge-evidence)

[7.4.1 Inputs and outputs](#7.4.1-inputs-and-outputs)

[7.5 Layer and evidence collaboration](#7.5-layer-and-evidence-collaboration)

[8\. Datasources](#8.-datasources)

[8.1 Datasource adapters](#8.1-datasource-adapters)

[8.1.1 State / IO Functional Monadic Approach](#8.1.1-state-/-io-functional-monadic-approach)

[9\. Unified API facade and agent integration](#9.-unified-api-facade-and-agent-integration)

[9.1 Dynamic Contexts and Interactions API](#9.1-dynamic-contexts-and-interactions-api)

[9.2 Resource representation and navigational state](#9.2-resource-representation-and-navigational-state)

[9.3 MCP binding](#9.3-mcp-binding)

[9.4 Distributed identity and endpoint discovery](#9.4-distributed-identity-and-endpoint-discovery)

[9.5 Dynamic API Endpoints](#9.5-dynamic-api-endpoints)

[9.5.1 Resource Representation and Navigational State](#9.5.1-resource-representation-and-navigational-state)

[9.5.2 State / IO Functional Monadic Approach](#9.5.2-state-/-io-functional-monadic-approach)

[9.6 Dynamic API Endpoints Dynamic Frontend](#9.6-dynamic-api-endpoints-dynamic-frontend)

[10\. Statements as pattern definitions](#10.-statements-as-pattern-definitions)

[10.1 Purpose and scope](#10.1-purpose-and-scope)

[10.2 Type Definition Statement structure](#10.2-type-definition-statement-structure)

[10.3 Nonterminals, terminals, and raw Statements](#10.3-nonterminals,-terminals,-and-raw-statements)

[10.4 Pattern matching and Kind resolution](#10.4-pattern-matching-and-kind-resolution)

[10.5 Hierarchical patterns and parent relationship Kinds](#10.5-hierarchical-patterns-and-parent-relationship-kinds)

[10.6 Statement patterns across the Augmentation phases](#10.6-statement-patterns-across-the-augmentation-phases)

[10.7 Validation, provenance, and truth maintenance](#10.7-validation,-provenance,-and-truth-maintenance)

[10.8 Errors, ambiguity, and incremental recomputation](#10.8-errors,-ambiguity,-and-incremental-recomputation)

[11\. Formal Concept Analysis (FCA) Component](#11.-formal-concept-analysis-\(fca\)-component)

[11.1 Purpose](#11.1-purpose)

[11.2 Complementary formal contexts](#11.2-complementary-formal-contexts)

[11.3 Schema inference workflow](#11.3-schema-inference-workflow)

[11.4 Incremental FCA and safeguards](#11.4-incremental-fca-and-safeguards)

[11.5 Formal context](#11.5-formal-context)

[11.6 Formal concepts](#11.6-formal-concepts)

[11.7 FCA-driven grammar induction](#11.7-fca-driven-grammar-induction)

[11.8 FCA-driven merge](#11.8-fca-driven-merge)

[11.9 Incremental FCA](#11.9-incremental-fca)

[12\. Contextual Prime Product Embeddings (CPPE) Component](#12.-contextual-prime-product-embeddings-\(cppe\)-component)

[12.1 Purpose](#12.1-purpose)

[12.2 Prime identifiers and Resource embeddings](#12.2-prime-identifiers-and-resource-embeddings)

[12.3 Relational Context Vectors and schema archetypes](#12.3-relational-context-vectors-and-schema-archetypes)

[12.4 CPPE operators](#12.4-cppe-operators)

[12.5 Instance checking and subsumption](#12.5-instance-checking-and-subsumption)

[12.6 Property-chain composition](#12.6-property-chain-composition)

[12.7 Graph pipeline algebra and stream actions](#12.7-graph-pipeline-algebra-and-stream-actions)

[12.8 Numerical querying and traversal](#12.8-numerical-querying-and-traversal)

[12.9 Role and constraints](#12.9-role-and-constraints)

[12.10 FCA and CPPE cooperation](#12.10-fca-and-cppe-cooperation)

[13\. Machine Learning (ML) Component](#13.-machine-learning-\(ml\)-component)

[13.1 Purpose](#13.1-purpose)

[13.2 Graph-derived features and training evidence](#13.2-graph-derived-features-and-training-evidence)

[13.3 Layer-specific ML responsibilities](#13.3-layer-specific-ml-responsibilities)

[13.3.1 Aggregation — classification](#13.3.1-aggregation-—-classification)

[13.3.2 Alignment — clustering](#13.3.2-alignment-—-clustering)

[13.3.3 Activation — regression](#13.3.3-activation-—-regression)

[13.4 Runtime and implementation option: Apache Spark](#13.4-runtime-and-implementation-option:-apache-spark)

[13.5 Model governance and semantic materialization](#13.5-model-governance-and-semantic-materialization)

[14\. Eclipse RDF4J triple store, ontology, and retrieval implementation](#14.-eclipse-rdf4j-triple-store,-ontology,-and-retrieval-implementation)

[14.1 Repository topology and ownership](#14.1-repository-topology-and-ownership)

[14.2 Base Model ontology and layer root schemas](#14.2-base-model-ontology-and-layer-root-schemas)

[14.3 SAIL views, SHACL/ShEx validation, and SPARQL access](#14.3-sail-views,-shacl/shex-validation,-and-sparql-access)

[14.4 N-Quads serialization, Statement retrieval, and merge lifecycle](#14.4-n-quads-serialization,-statement-retrieval,-and-merge-lifecycle)

[14.5 Transactions, provenance, and governing invariants](#14.5-transactions,-provenance,-and-governing-invariants)

---

## Document conventions {#document-conventions}

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** express requirement strength.

This specification consolidates the two source documents. Repeated proposals have been unified; compatible concepts have been retained; implementation-dependent proposals are identified as design choices or validation items rather than asserted as proven properties. The framework is an inferred semantic integration and execution layer over existing applications, not a replacement canonical database or a CRUD schema merger.

# 1\. Purpose and scope {#1.-purpose-and-scope}

## 1.1 Purpose {#1.1-purpose}

The framework ingests semantic graph data exported from heterogeneous application backends, represents it in a common Context–Subject–Predicate–Object (CSPO) model, and progressively derives:

1. Resource and occurrence classifications;  
2. reusable structural and semantic Kinds;  
3. dimensional and cross-source correspondences;  
4. hierarchical semantic productions and grammars;  
5. unified resource views and application relationships;  
6. contextual roles, actors, interactions, and behavior definitions;  
7. executable interaction boundaries and materialized state transitions.

The framework exposes the resulting integrated model through discoverable APIs and agent-facing interfaces while preserving links to source data, provenance, rules, and derivations.

## 1.2 Architectural vision {#1.2-architectural-vision}

The framework is a semantic augmentation layer operating alongside existing applications. It reverse-engineers relevant parts of their data and behavior into an executable semantic model. It can expose intra-application and inter-application use cases without requiring the underlying applications to be replaced.

The unified facade is semantic rather than CRUD-oriented:

- **Resource views** expose integrated read models;  
- **Contexts and Interactions** expose contextual operations and state transitions;  
- **Roles and Actors** describe participation in interactions;  
- **Derivations and provenance** connect inferred results to source Statements, grammar versions, rules, and application resources.

## 1.3 In scope {#1.3-in-scope}

- RDF triple/quad ingestion and datasource adaptation;  
- the Resource, Occurrence, Statement, and Kind base model;  
- CSPO role typing and reification;  
- hierarchical Statements and contextual axes;  
- Kind discovery, retrieval, classification, and functional resolution;  
- hierarchical Type Definition Statement patterns, controlled Kind/production-candidate induction, and pattern matching over generic Base Model Statements and Occurrences;  
- Data, Information, and Knowledge pattern-selected instance-data views over the shared Base Model;  
- dimensional facts and state-transition networks;  
- Formal Concept Analysis (FCA), CPPE, set operations, and optional ML/LLM assistance;  
- Type Definition Statement-driven functional merge, ontology matching, and semantic translation;  
- behavioral productions and state-transition materialization;  
- provenance, truth maintenance, versioning, replay, and incremental processing;  
- dynamic APIs, messaging, registries, indexing, and MCP integration.

## 1.4 Out of scope unless separately specified {#1.4-out-of-scope-unless-separately-specified}

- Replacing source application databases;  
- assuming every datasource supports transactional write-back;  
- treating inferred equivalence as permission to merge or overwrite source records;  
- authorizing business operations merely because a grammar recognizes them;  
- claiming causal relationships from structural co-occurrence alone;  
- prescribing a specific programming language, stream broker, FCA library, or ML runtime; Eclipse RDF4J is the mandated triple-store implementation in Topic 14\.

## 1.5 Summary {#1.5-summary}

This document describes a semantic RDF-based data integration and intelligence framework with three **domain views** over one shared CSPO Base Model: **Data** (`Class`, `Instance`, `Attribute`, `Value`), **Information** (`Dimension`, `Fact`, `Axis`, `AxisValue`), and **Knowledge** (`Context`, `Interaction`, `Role`, `Actor`). Each view is instance data selected by versioned bootstrap root Kinds and descendant Statement-pattern signatures; none is a specialized object model or a separate canonical graph. Three **cross-cutting Augmentation phases** operate across all views: `Augmentation::aggregate` classifies and aggregates Kinds; `Augmentation::align` clusters, matches, and materializes accepted correspondences; and `Augmentation::activate` derives contextual Interactions, tendencies, and available actions from evidence across the graph. Aggregation, Alignment, and Activation name these phases, not layer-specific object models or repositories.

From raw source graph data in the form of RDF Statements, from any backend / datasource capable of being exported into an (RDF) graph, obtain an executable representation of the underlying models: integrated applications backends / datasources graph representations. Intra and inter integrated applications Use Cases will be discovered and exposed through an unified Contexts and Interactions API Facade.

The underlying integrated applications backends / datasources are kept in sync with this framework inferences and Context(s) Interaction(s) data and state flows and transforms. The integrated applications keep working, reflecting changes made via these integration mechanisms, while this framework behaves as an interaction integration “agent”, capable of viewing and exposing an unified integration view of all the underlying integrated applications for further development of inter / intra application integration use cases.

A unified integration facade is generated from the semantic Contexts and Interactions inferred over the integrated datasource graph. Resource views expose the resulting integrated state; Interaction endpoints expose executable Contexts and state transitions; and each facade operation remains connected to the underlying Statements, Rules and application resources from which it was inferred.

The integrated facade is not a canonical CRUD API generated from a merged database schema. It is a semantic interaction facade generated from inferred Resources, Kinds, Relationships, Contexts, Roles, Actors and Interactions. Resource views provide unified read access, while Activation provides contextual operations whose execution may span multiple underlying applications.

This can be regarded as “reverse engineering” of business applications rendering them in an executable semantic model, which can run in parallel with original business applications, thus providing means for outlining potential inter-applications integration use cases.

### 1.5.1 Infer Intra and Inter Application Use Cases {#1.5.1-infer-intra-and-inter-application-use-cases}

* **Data domain view**: Raw RDF graph Statements are deserialized once into generic Base Model Resources, Occurrences, and Statements. The Data root Kind pattern selects Statements whose `Class`, `Instance`, `Attribute`, and `Value` positions describe source-level entities, structures, properties, and values. For example, repeated `(:dev1, :worksOn, :projA)` patterns may support a DeveloperWorksOnProject Kind pattern.  
    
* **Information domain view**: `Dimension`, `Fact`, `Axis`, and `AxisValue` organize dimensional facts, cross-source relationships, and Previous / Current / Next (PCN) state networks. This view contributes dimensional and correspondence evidence to all three Augmentation processes.  
    
* **Knowledge domain view**: `Context`, `Interaction`, `Role`, and `Actor` represent DCI contexts, behavior definitions, possible/current interactions, participants, and execution evidence. This view contributes behavioral and participation evidence to all three Augmentation processes while preserving the distinction between a possible Interaction and an authorized or executed one.  
    
* **Cross-cutting process application**: `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` each traverse the generic Base Model Statements selected by the Data, Information, and Knowledge patterns. Their responsibilities are process-based, not a one-to-one mapping to the three domain views. `aggregate` performs Kinds classification/aggregation; `align` performs matching, clustering, completion, and accepted materialization; and `activate` derives Contexts, current/possible Interactions, tendencies, and available actions.  
    
* The framework infers Use Case types by modeling them as Contexts and Roles.  
    
* The framework infers Use Case executions by modeling them as Interactions and Actors.  
    
* By utilizing FCA / CPPE (deterministic), Machine Learning and LLMs, the system can estimate or infer state transitions and interaction outcomes directly from contextual information.  
    
* Using Information layer Dimensional Features, the framework infers types and instances of state transition networks (Previous, Current, Next) based on events, enabling the system to recognize structural hierarchies and contextual behaviors.  
    
* Through FCA (Formal Concept Analysis)  and CPPE, the framework infers relational schemas and upper-level ontology structures from observed statement patterns, providing the semantic vocabulary for roles and interactions.

### 1.5.2 Features Exposing the Unified Systems Facade {#1.5.2-features-exposing-the-unified-systems-facade}

* **Augmentation and domain views**: The Orchestrator owns the shared Base Model graph. Data, Information, and Knowledge agents select Statement streams from the same generic Base Model objects using their respective bootstrap root Kind patterns and descendant signatures. A shared Merge coordinator applies `aggregate`, `align`, and `activate` across the composite graph and returns accepted Base Model changes to the Orchestrator.  
* **Dynamic Contexts and Interactions API**: A HAL-like / REST-discoverable API renders user interfaces and execution boundaries from Knowledge patterns over Context, Interaction, Role, and Actor Statements. It exposes system state (entities and properties) and role behaviors (verbs) while keeping declared, possible, invoked, and executed Interactions distinct.  
* **Reactive Stream Augmentation Pipeline**: The Orchestrator consumes datasource N-Quads and publishes Base Model Message streams to the three service agents. Agents consume, process, and emit generic Base Model Statements matching their root Kinds and child patterns. Accepted changes are validated, persisted, serialized to N-Quads at datasource/repository boundaries, and redistributed as Base Model Messages.  
* **Model Context Protocol (MCP) Binding**: The interface exposes discovered Resources, Knowledge Contexts, and executable DCI Interactions as context-aware tool endpoints for external AI agents and LLMs. Tool interfaces describe input requirements, side effects, authorization boundaries, and result semantics.  
* **Distributed DID Registry and Endpoint Discovery**: A W3C Decentralized Identifier (DID) and DID Document registry MAY manage cross-boundary Resource identities, provenance references, and service endpoint discovery. DIDs complement rather than replace Base Model Resource identity.  
* **CPPE Numerical Index and Query Engine**: Contextual Prime Product Embeddings may prioritize candidate subgraphs through prime divisibility, common-factor comparison, and type-pattern screening. These operations do not establish identity, type subsumption, authorization, or execution without graph-pattern and policy validation.  
* **Statements as pattern definitions**: Layer roots and descendant productions are ordinary hierarchical Base Model Statements composed by their bootstrap Kind instances. Pattern matching inspects generic Statement and Occurrence structures; the owning Augmentation phase controls whether a match is accepted as a Kind assignment, correspondence, contextual tendency, or Interaction candidate. No separate transformation-engine object model or parser is introduced.  
* **RDF infrastructure and validation**: Eclipse RDF4J provides the canonical Base Model Repository, Rio N-Quads parsing/writing, Repository transactions, SPARQL access, and SAIL composition. RDFS/OWL provide configured schema inference; SHACL/ShEx validate graph shapes; SPARQL retrieves and selects Statement streams and may generate explicitly versioned inference candidates. Data, Information, and Knowledge remain pattern-selected instance-data views over the shared graph.

Intra- and inter-application use cases emerge from the combined Data, Information, and Knowledge domain views over the shared Base Model. None of the three Augmentation phases belongs exclusively to one view.

The architecture separates **domain structure** from **operations**:

| Domain view | Four-position vocabulary | What the view represents |
| :---- | :---- | :---- |
| Data | `Class`, `Instance`, `Attribute`, `Value` | Source entities, structural types, properties, values, and their Kind definitions. |
| Information | `Dimension`, `Fact`, `Axis`, `AxisValue` | Dimensional facts, contextual axes, cross-source correspondences, and state networks. |
| Knowledge | `Context`, `Interaction`, `Role`, `Actor` | DCI contexts, behavioral definitions and occurrences, participation, and execution state. |

The same three Augmentation phases are applied to the complete set of these domain views:

| Augmentation process | Applied to Data | Applied to Information | Applied to Knowledge |
| :---- | :---- | :---- | :---- |
| `Augmentation::aggregate` | Aggregate the Data view's positional Kinds. | Aggregate the Information view's positional Kinds. | Aggregate the Knowledge view's positional Kinds. |
| `Augmentation::align` | Match, complete, and materialize supported Data-view links. | Match, complete, and materialize supported Information-view links. | Match, complete, and materialize supported Knowledge-view links. |
| `Augmentation::activate` | Contribute Data-view context, state, and participant evidence to Context / Interaction aggregation. | Contribute Information-view facts, axes, state, and participant evidence to Context / Interaction aggregation. | Aggregate Knowledge-view Contexts and current / possible Interactions, Roles, and Actors. |

`Augmentation::aggregate` is Kinds Aggregation across all three domain views; `Augmentation::align` is matching, completion, and accepted materialization across all three domain views; `Augmentation::activate` is Context and current / possible Interaction aggregation across all three domain views. The owning service agent matches generic Base Model Statements and Occurrences against its root and descendant Statement patterns, resolving existing Resource, Occurrence, and Kind links without introducing a separate object model.

**Merge:** The shared coordinator applies `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` to the same Base Model graph, each phase traversing the relevant Data, Information, and Knowledge Statement selections. Aggregation classifies and aggregates Kinds; Alignment clusters and matches representations and materializes accepted correspondences; Activation derives Contexts, Interactions, tendencies, and available actions under execution policy.

**Serialization and persistence:** N-Quads parsing, serialization, and repository IO remain Orchestrator responsibilities. Layer agents return Base Model Message instances containing accepted generic Base Model changes; the Orchestrator validates, commits, serializes, and republishes them.

### 1.6 Central architectural principle {#1.6-central-architectural-principle}

The CSPO Base Model is both:

1. The semantic substrate being interpreted.  
2. The recursive representation of grammars, productions, recognitions, and derivations used to interpret it.

Each domain view supplies bootstrap root Kind instances and a root Type Definition Statement with explicit hierarchical descendants. These pattern definitions are instance data in the Base Model. Each Augmentation phase traverses the generic Statements and Occurrences selected by all three root hierarchies; patterns govern matching, Kind-signature resolution, validation, and candidate planning without assigning a phase to only one domain view.

### 1.7 Architectural flow {#1.7-architectural-flow}

The overall flow is:

1. Consume datasource RDF/N-Quads through the Orchestrator and retain source provenance.  
2. Parse N-Quads with RDF4J Rio and hydrate one generic Base Model graph of Resources, Occurrences, Statements, and Kinds.  
3. Preserve raw datasource Occurrences with unassigned role Kinds where classification has not yet occurred.  
4. Publish Base Model Message Statement streams to the Data, Information, and Knowledge agents.  
5. Select and match Statements against each service's bootstrap root Kinds and hierarchical child pattern Statements.  
6. Run `Augmentation::aggregate` to classify and aggregate supported Kinds across the three views.  
7. Run `Augmentation::align` to cluster, match, validate, and materialize accepted correspondences and links.  
8. Run `Augmentation::activate` to derive Contexts, possible/current Interactions, tendencies, and available actions, subject to authorization and execution policy.  
9. Return accepted generic Base Model changes as Base Model Messages; the Orchestrator validates and commits them.  
10. Serialize datasource-facing snapshots/deltas as N-Quads and publish downstream Base Model Messages with provenance, versions, diagnostics, and replay metadata.

The implementation should favor immutable semantic values, pure transformations, explicit computational state, and controlled effects.

# 2\. Core concepts and terminology {#2.-core-concepts-and-terminology}

| Term | Meaning |
| :---- | :---- |
| Resource | Identifiable semantic entity, normally addressed by a URI. |
| Occurrence | A Resource participating in a particular Statement context and role. |
| Statement | A reified semantic occurrence with Context, Subject, Predicate, and Object positions. |
| CSPO | The four positional roles: Context, Subject, Predicate, Object. |
| Kind | A classification/generalization over occurrences and their shared structural attributes and values; also a grammar nonterminal and potential functional resolver. |
| Raw Statement | An ordinary source assertion represented in CSPO form. |
| Hierarchical Statement | A Statement that represents or participates in containment, ordering, dependency, or another structural relation between Statements. |
| Production | A reusable Type Definition Statement pattern, represented as a hierarchical Statement, for matching, constraining, or planning a semantic transformation. |
| Production occurrence | A parsed Statement / Occurrence structure matched to a Type Definition Statement production, or a validated structure materialized by an owning Augmentation process. |
| Grammar / Type Definition hierarchy | A versioned hierarchy of reified Type Definition Statements, Kind symbols, constraints, attributes, and resolution semantics. |
| Derivation | A recorded process that produces an interpretation, alignment, inferred Statement, or state transition from input evidence and rules. |
| Layer root / upper Type Definition hierarchy | A layer-specific root Type Definition Statement and its hierarchical descendants describing the structures and constraints of a domain-view model. |
| Domain view | One of the three pattern-selected Base Model views (Data, Information, Knowledge) over the shared Base Model; it defines domain vocabulary, not a specialized object model or exclusive processing operation. |
| Augmentation process | One of the cross-cutting operations `aggregate`, `align`, or `activate`, each applied to the composite set of Data, Information, and Knowledge views. |
| Dimensional fact | An Information-layer representation of related Dimensions, Facts, Axes, AxisValues, and contextual facts. |
| Context | Both a CSPO position and, in the Knowledge pattern view, a semantic boundary within which roles and interactions are interpreted. |
| Interaction | A declared, possible, invoked, or observed behavior in a Knowledge Context. |
| Role / Actor | A Role describes a participant's function in a Knowledge Context; an Actor is a participant occurrence bound to that Role in a Knowledge Interaction. |

# 3\. Foundational CSPO semantic model {#3.-foundational-cspo-semantic-model}

The original Resource → Occurrence → Statement → Kind conceptual hierarchy remains foundational.

The Base Model distinguishes:

- Resource identity.  
- Resource Occurrence.  
- Statement identity and assertion.  
- Kind classification and semantic interpretation.

Resource Occurrences are important entry points from which candidate Kinds can be retrieved.

Kinds remain representable within the Base Model rather than existing exclusively as engine-specific or in-memory symbols.

## 3.1 Base entities {#3.1-base-entities}

The Augmentation Pipeline is responsible for a publish/subscribe event mechanism over the common Base Model entities and Statements. The Base Model is a semantic RDF dataset. **N-Quads is the canonical datasource interchange, persistence-export, snapshot, and delta representation at the Orchestrator boundary; internal exchanges between the Orchestrator and service agents use Base Model Message encoding.** Each N-Quads record has the standard RDF term order `subject predicate object graph .`; the graph term is optional in general N-Quads syntax but REQUIRED by this CSPO profile. In the Base Model reification profile, the RDF subject is the URI of the semantic Statement resource, the predicate identifies a Base Model property (such as `bm:subject` or `bm:role`), and the object identifies the linked Occurrence, Resource, Kind, or literal. The fourth (graph-name) term identifies **C: the concrete Context-position Occurrence Resource** referenced by `Statement.context`. Thus the four RDF quad terms do not map positionally to CSPO C/S/P/O; CSPO positions are represented by the reified Statement's `bm:context`, `bm:subject`, `bm:predicate`, and `bm:object` links. The graph term MUST be the URI of the concrete Occurrence referenced by `Statement.context`, not its role Kind. For a layer Statement, the graph name is the URI of the particular Occurrence instance occupying the layer pattern's Context position (a `Class`, `Dimension`, or `Context` Occurrence, as applicable), never the corresponding `ClassKind`, `DimensionKind`, or `ContextKind`. All quads describing the same reified Statement MUST use the same Context-occurrence URI as their graph name. A complete published Statement MUST have a resolvable Context Occurrence Resource; an incomplete model hydration MAY retain an unresolved Context internally but MUST NOT emit a canonical N-Quads quad without the graph-name term. Record order, line layout, and iteration order MUST NOT be treated as semantic identity or ordering.

The Data, Information, and Knowledge services consume and produce Base Model Messages containing generic reified CSPO Statement instances selected by their root Kind patterns. Layer views are instance-data selections over the shared Base Model, not specialized object models. The three cross-cutting Augmentation phases operate across all views; there is no one-process-per-layer assignment. N-Quads is used at datasource and repository serialization boundaries, while internal layer exchanges carry Base Model Message-encoded objects and Statement streams.

The Base Model is the shared semantic integration representation. Layer graphs are accumulated domain views over it, not competing canonical models. Each layer MUST retain references to the Base Model Resources, Occurrences, Statements, and provenance from which a domain-view structure was derived.

The Base Object Model consists of the following classes:

```
class Resource
+ ID : URI
+ primeID : BigInteger
+ occurrences : Occurrence[]

class Occurrence extends Resource
+ player : Resource
+ occurrenceContext : Occurrence
+ role : Kind? // Unassigned for raw datasource Occurrences until classified
+ parent : Occurrence

class Statement extends Occurrence
+ context : Occurrence
+ subject : Occurrence
+ predicate : Occurrence
+ object : Occurrence

// Holds all a Resource’s (URI) Context Occurrences
class Context extends Resource

// Holds all a Resource’s (URI) Subject Occurrences
class Subject extends Resource

// Holds all a Resource’s (URI) Predicate Occurrences
class Predicate extends Resource

// Holds all a Resource’s (URI) Object Occurrences
class Object extends Resource

abstract class Kind<PlayerType extends Resource,
          AttributeType extends Resource,
          ValueType extends Resource> extends Occurrence
  List<PlayerType> players
  Map<PlayerType, List<AttributeType>> attributes
  Map<Pair<PlayerType, AttributeType>, List<ValueType>> values
+ getPlayers : PlayerType[]
+ getAttributes(player : PlayerType) : AttributeType[]
+ getValues(player : PlayerType, attribute : AttributeType) : ValueType[]
+ getOccurrences() : Occurrence[] // Kind player Resource Occurrences. Statements if this Kind instance is a top level Statement Occurrence, Resource Occurrences (this Kind is role) otherwise.

class ContextKind
    extends Kind<SubjectKind, PredicateKind, ObjectKind>

class SubjectKind
    extends Kind<Subject, Predicate, Object>

class PredicateKind
    extends Kind<Predicate, Subject, Object>

class ObjectKind
    extends Kind<Object, Predicate, Subject>

abstract class ObjectModel
  Map<URI, Statement> statements
  List<Statement> toStatements()
  Iterable<String> toNQuads()

class BaseModelObjectModel extends ObjectModel
  Map<URI, Resource> resources
  Map<URI, Occurrence> occurrences
  Map<URI, Kind> kinds
```

A Resource is identified independently of any one role it plays. Its Occurrences record its participation in Statements. The same Resource MAY occur in different CSPO positions and therefore participate through different role Kinds.

The Context, Subject, Predicate, and Object abstractions are positional views over Resource occurrences; they are not necessarily four disjoint kinds of underlying entity.

### 3.1.1 Base Object Model N-Quads Serialization and Retrieval {#3.1.1-base-object-model-n-quads-serialization-and-retrieval}

The Base Object Model is the canonical semantic graph and is persisted in an RDF triple/quad store. **N-Quads is the canonical datasource interchange, repository-export, snapshot, and delta serialization at the Orchestrator boundary. Internal exchanges with service agents use Base Model Message encoding.** Eclipse RDF4J Rio parses and writes N-Quads; RDF4J Repository / RepositoryConnection provides transactional storage and SPARQL query access; SAIL supplies the configured storage, schema-inference, and validation stack.

The CSPO N-Quads profile is deliberately precise. A record has the standard form:

```
<subject> <predicate> <object> <graph> .
```

For a reified Base Model Statement, the RDF subject is the URI of the serialized semantic `Statement` resource. The predicates identify its CSPO links or other Base Model properties. The object identifies the linked Occurrence, Resource, Kind, or literal. The graph term is **C: the URI of the concrete Context-position Occurrence** referenced by `Statement.context`. It is not a `ContextKind`, layer identifier, generic dataset name, or extra CSPO predicate. All records that describe one reified Statement use that same Context-occurrence URI as the graph term. A complete published Statement MUST have a resolvable Context Occurrence; an incomplete in-memory candidate MUST NOT be published as a canonical quad until its context is resolved.

The semantic Statement resource is distinct from an RDF4J `org.eclipse.rdf4j.model.Statement`, which represents one decoded quad record. Several RDF4J records normally describe one Base Model `Statement` object. Deserialization groups records by the URI-identified semantic Statement resource, resolves its Occurrence and Resource references, and hydrates the generic `BaseModelObjectModel`.

**Base Model ontology and bootstrap vocabulary.** The following IRIs are reserved bootstrap Resources. Their declarations and the corresponding Kind instances MUST be available before normal deserialization; an implementation MAY ship them as a versioned ontology graph and load them as the first repository transaction.

```
Resource       urn:bm:Resource
Occurrence     urn:bm:Occurrence
Statement      urn:bm:Statement
Kind           urn:bm:Kind
Context        urn:bm:Context
Subject        urn:bm:Subject
Predicate      urn:bm:Predicate
Object         urn:bm:Object
ContextKind    urn:bm:ContextKind
SubjectKind    urn:bm:SubjectKind
PredicateKind  urn:bm:PredicateKind
ObjectKind     urn:bm:ObjectKind
```

The ontology MUST declare `Occurrence` as a subclass of `Resource`, `Statement` and `Kind` as subclasses of `Occurrence`, and the positional projections `Context`, `Subject`, `Predicate`, and `Object` as Resource/Occurrence-compatible classes according to the implementation's chosen ontology profile. The CSPO properties have `Statement` as their domain and `Occurrence` as their range. The occurrence properties include `player` (range `Resource`), `occurrenceContext` (range `Occurrence`), `role` (range `Kind`), and `parent` (range `Occurrence`). Resource identity and occurrence identity remain separate: the same player Resource MAY be referenced by many Occurrences.

A representative property/type vocabulary is:

| Property | Domain | Range / value | Semantics |
| :---- | :---- | :---- | :---- |
| `bm:context` | `bm:Statement` | `bm:Occurrence` | Context-position Occurrence. |
| `bm:subject` | `bm:Statement` | `bm:Occurrence` | Subject-position Occurrence. |
| `bm:predicate` | `bm:Statement` | `bm:Occurrence` | Predicate-position Occurrence. |
| `bm:object` | `bm:Statement` | `bm:Occurrence` | Object-position Occurrence. |
| `bm:player` | `bm:Occurrence` | `bm:Resource` | Resource represented by the Occurrence. |
| `bm:occurrenceContext` | `bm:Occurrence` | `bm:Occurrence` | Statement/context in which the Occurrence participates. |
| `bm:role` | `bm:Occurrence` | `bm:Kind` | Occurrence's assigned role Kind; absent for an unclassified raw occurrence. |
| `bm:parent` | `bm:Occurrence` | `bm:Occurrence` | Hierarchical parent-link Occurrence. |
| `bm:primeID` | `bm:Resource` | `xsd:integer` | Optional deterministic CPPE index identifier. |

The `Resource::occurrences` collection MAY be materialized as an inverse property for efficient traversal; it MUST remain consistent with `Occurrence.player`. Implementations MUST define URI generation, namespace/version policy, literal datatype handling, and whether inverse links are stored or derived. N-Quads record order MUST NOT be treated as identity, ordering, or hierarchy.

**Serialization profile.** For each semantic Statement, the serializer emits one stable URI and its `rdf:type bm:Statement` assertion, the four CSPO links, and any additional provenance or status metadata. It emits the linked Occurrence resources with their explicit type, player Resource, occurrence context, optional role Kind, optional parent link, and their own provenance. Every quad describing this Statement and its linked Occurrence projection uses the applicable concrete Context-occurrence graph URI under the Base Model profile. If an Occurrence's own context differs, its own description is serialized in the graph associated with that Occurrence's context. The serializer MUST preserve URI identity and MUST NOT mint new Resource identities when a layer view is serialized.

A compact illustrative CSPO reification is:

```
<urn:stmt:price:001> <urn:bm:context>   <urn:occ:context:product> <urn:occ:context:product> .
<urn:stmt:price:001> <urn:bm:subject>   <urn:occ:subject:product-123> <urn:occ:context:product> .
<urn:stmt:price:001> <urn:bm:predicate> <urn:occ:predicate:price> <urn:occ:context:product> .
<urn:stmt:price:001> <urn:bm:object>    <urn:occ:object:value-100> <urn:occ:context:product> .
<urn:stmt:price:001> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <urn:bm:Statement> <urn:occ:context:product> .
<urn:occ:subject:product-123> <urn:bm:player> <urn:resource:product-123> <urn:occ:context:product> .
<urn:occ:subject:product-123> <urn:bm:occurrenceContext> <urn:stmt:price:001> <urn:occ:context:product> .
```

This example shows the semantic linkage; a complete dataset also serializes the type and role metadata for each Occurrence, plus provenance and any parent-link Occurrences. A raw datasource Occurrence MAY omit `bm:role` until a domain Kind has been assigned. The CSPO link still identifies which slot the Occurrence fills in this Statement; that positional fact does not, by itself, assign a domain-specific Kind.

**RDFS, OWL, SHACL, ShEx, and SPARQL responsibilities.** These technologies have distinct roles and MUST NOT be conflated:

- **RDFS** declares the Base Model class/property hierarchy, `rdfs:subClassOf`, `rdfs:subPropertyOf`, domain, range, and vocabulary-level entailments. It supports schema typing; it does not discover an application-specific Data, Information, or Knowledge Kind from an arbitrary raw Statement.  
- **OWL** MAY express declared equivalence, disjointness, inverse properties, property chains, restrictions, and other ontology axioms. The deployment MUST name the supported OWL profile and reasoner. OWL triples stored without an enabled reasoner do not imply that those axioms have been applied. OWL schema entailment is distinct from a layer's application-level Kind assignment.  
- **SHACL** validates graph structure and cardinality. Versioned NodeShapes SHOULD require exactly one CSPO link for a complete Statement, validate that each link targets an Occurrence, constrain `player`, `role`, and `parent`, check datatypes for literals such as `primeID`, and validate required provenance on derived Statements. A failed validation report MUST block authoritative publication or leave the candidate explicitly uncommitted.  
- **ShEx** MAY provide a compact, portable structural-shape definition for exchange validation or conformance testing. A deployment SHOULD designate SHACL as its normative repository gate and use ShEx as a compatible secondary profile where useful; divergent shape definitions MUST be versioned and reconciled.  
- **SPARQL** retrieves Base Model statements, traverses their CSPO and hierarchy links, selects Statements matching a layer's root Kind signature, inspects provenance, and runs explicitly versioned `ASK`, `SELECT`, `CONSTRUCT`, or update operations. A `CONSTRUCT` rule may produce an inference candidate graph, but candidate triples are not authoritative until validated and accepted by the owning Augmentation process.

**Serialization and retrieval lifecycle.**

1. RDF4J Rio parses incoming N-Quads into quad records. The Orchestrator validates syntax, graph-name C semantics, namespace/version metadata, and message provenance.  
2. The Orchestrator stores the records in the Base Model Repository in a transaction. Bootstrap ontology and shape artifacts are loaded/versioned separately from source assertions.  
3. The deserializer groups records by semantic Statement URI, resolves all referenced Occurrences, Resources, Kinds, and parent links, and hydrates generic `Resource`, `Occurrence`, `Statement`, and `Kind` instances. A missing role Kind is retained as unassigned rather than guessed.  
4. Configured RDFS/OWL schema reasoning exposes only the declared entailments. SHACL (and optional ShEx) validates structural constraints. Reports and inference provenance are retained.  
5. SPARQL queries and layer pattern signatures select the Statement streams relevant to Data, Information, or Knowledge agents. Pattern matching and merge phases may assign or aggregate application Kinds; parsing and schema hydration do not.  
6. Accepted changes are serialized from the same generic Base Model objects using the same N-Quads profile, written transactionally, and published as versioned Base Model messages.

A representative retrieval query selects the reified CSPO records for a known Statement URI without mistaking one quad for the complete semantic object:

```
SELECT ?predicate ?object ?graph
WHERE {
  GRAPH ?graph {
    <urn:stmt:price:001> ?predicate ?object .
  }
}
```

The deserializer then resolves the referenced Occurrence and Resource URIs and any additional Statements needed to complete the object graph. Layer-specific retrieval adds the layer's root Kind signature and descendant Statement-pattern constraints; it does not instantiate a separate layer view class.

### 3.1.2 Resources {#3.1.2-resources}

Everything is a Resource identified by an URI, assigned a Prime Number ID, keeping track of its Occurrences and thus enabling the calculation of their CPPE (Prime Number Contextual Embedding) by means of the product of its Prime Number ID by the Prime Number IDs of the other Resources in their aggregated Occurrences contexts.

### 3.1.3 Occurrences {#3.1.3-occurrences}

An Occurrence represents a Resource participating in a Statement context and a CSPO position or other semantic role. It retains its own URI identity, the player Resource it represents, the Statement/context in which it occurs, an optional role Kind, and an optional hierarchical `parent` Occurrence.

Raw datasource Statements enter the Base Model as Resource/Occurrence structures whose domain `role` Kind MAY be unassigned. The position of an Occurrence in its containing Statement remains explicit through the Statement's `context`, `subject`, `predicate`, or `object` link. The absence of a role Kind means that the Occurrence has not yet been classified by a layer; it does not mean that its CSPO position is unknown. The `Augmentation::aggregate` phase performs supported Kind classification and populates the role links, preserving an unassigned or ambiguous state when evidence is insufficient.

Occurrences are hierarchical entities. A parent relationship is represented through the `parent : Occurrence` field and a parent-link Occurrence. In the hierarchical representation described here, the parent-link Occurrence's `player` identifies the parent Resource, its `occurrenceContext` identifies the child Occurrence being related, and its `role` identifies the hierarchical relationship Kind. Its own `parent` link MAY continue the hierarchy. This permits a child to participate in different contextual or structural hierarchies without conflating those links with its player Resource or its CSPO position.

#### 3.1.3.1 Hierarchical Relationship Typing Kind Inference {#3.1.3.1-hierarchical-relationship-typing-kind-inference}

The role Kind of a parent-link Occurrence SHOULD be inferred from explicit and versioned evidence in the following order:

1. **Explicit source semantics:** use an explicit source predicate, containment path, schema mapping, or declared relationship type when the datasource provides one. A configured mapping can associate predicates or source relationship classes with root Kinds such as `Containment`, `Composition`, `Ordering`, `Type`, or `State`.  
2. **Statement-pattern constraints:** match the child and parent Occurrences, their player Resources, contexts, and neighboring Statements against hierarchical Type Definition Statement patterns. A pattern may constrain the expected parent class/Kind, child class/Kind, cardinality, context, direction, and relationship Kind.  
3. **Ontology entailment:** use declared RDFS/OWL subclass, subproperty, inverse-property, or property-chain axioms where the configured reasoner supports them. The inferred schema relation supplies evidence for the parent-link role; it does not silently replace application-level validation.  
4. **Repeated structural evidence:** use FCA commonality, CPPE contextual signatures, or ML ranking to propose a relationship Kind when direct evidence is incomplete. These mechanisms return candidates with confidence and provenance, not authoritative assignments.

For example, an explicit `contains` or `hasPart` mapping may support `Containment` or `Composition`; an explicit sequence index or `precedes` relation may support `Ordering`; a declared subclass or instance-of relation may support `Type`; and a validated previous/current/next transition relation may support `State`. The mapping distinguishes containment from composition, and structural co-occurrence alone MUST NOT be treated as proof of either.

The inferred Kind MUST be written on the parent-link Occurrence only after it passes the applicable pattern, shape, evidence, and policy checks. If several relationship Kinds remain plausible, the system MUST preserve the candidate set and mark the role unresolved rather than arbitrarily selecting one. Every accepted assignment records the source Statements, rule or mapping version, inference method, confidence where applicable, and derivation identifier.

### 3.1.4 Context, Subject, Predicate, Object Resources {#3.1.4-context,-subject,-predicate,-object-resources}

Context, Subject, Predicate and Object are the positional roles of a Resource Occurrence instance in a Statement occurring context.

The role of a Resource Occurrence in a Statement is typed by its Statement Occurrence position and its Occurrence role type (Kind). A Resource can occur in more than one role Kind or occurrence position type (CSPO) in different Statements with its corresponding occurrence position role Kind type. The type of the role (Kind) of the Resource Occurrence is determined by the type of the position it plays in a given Statement (ContextKind, SubjectKind, PredicateKind, ObjectKind).

Context, Subject, Predicate and Object Resource classes are a “view” of those Resource Occurrences in those given occurrences positions typing Resources by its Statement occurrences position role (CSPO).

#### 3.1.4.1 Context {#3.1.4.1-context}

Resource (URI) whose Occurrences are the Statements in which this Resource URI occurs as a Statement Context.

#### 3.1.4.2 Subject {#3.1.4.2-subject}

Resource (URI) whose Occurrences are the Statements in which this Resource URI occurs as a Statement Subject.

#### 3.1.4.3 Predicate {#3.1.4.3-predicate}

Resource (URI) whose Occurrences are the Statements in which this Resource URI occurs as a Statement Predicate.

#### 3.1.4.4 Object {#3.1.4.4-object}

Resource (URI) whose Occurrences are the Statements in which this Resource URI occurs as a Statement Object.

## 3.2 Statements {#3.2-statements}

A Statement is a reified CSPO occurrence whose Context, Subject, Predicate, and Object positions each reference an Occurrence. An ordinary Resource-backed Occurrence identifies its player Resource, its optional positional role Kind, its parent Occurrence, and its occurring context Statement. Since Statement extends Occurrence and Resource, a Statement may be referenced directly as an Occurrence in another Statement's Context position, without an intermediate Occurrence `player` reference.

**Serialized records and parsed model objects are different levels.** A URI-identified *serialized Statement resource* is the RDF resource whose reification is encoded by one or more N-Quads records. An RDF4J `org.eclipse.rdf4j.model.Statement` is a single decoded RDF quad record (subject, predicate, object, and context); it is not, by itself, the complete semantic CSPO Statement. A parsed Base Model `Statement` is an in-memory object assembled by the deserializer from the serialized Statement resource, its linked Occurrences, player Resources, optional role Kinds, context, parent links, and provenance. Data, Information, and Knowledge do not define specialized Statement subclasses. It may represent several N-Quads records. The object instance is the parsed occurrence/model object; it is not the URI term in the file and not a single RDF4J quad. Serialization and deserialization MUST preserve this distinction and the stable URI identity connecting the two.

**Raw Statements** from Augmentation datasources are ordinary reified Base Model Statements whose participating Occurrences may not yet have domain role Kinds assigned. Their CSPO slots remain explicit through the Statement positional links. Layer agents consume these raw Statement streams; `Augmentation::aggregate` populates supported Occurrences with accepted Kinds, while ambiguous or unsupported assignments remain unassigned/candidate evidence.

Layer services consume and produce Base Model Message instances carrying generic Base Model objects and Statement streams. A Registry-backed URI-to-object index MAY accelerate lookup, while the Base Model Repository remains authoritative.

### 3.2.1 Statements are Hierarchical Kinded Resource Occurrences {#3.2.1-statements-are-hierarchical-kinded-resource-occurrences}

Because `Statement` extends `Occurrence` and `Resource`, a Statement may itself occur in another Statement, represent a Resource in a role, or participate as a child in a hierarchy. A Statement's CSPO links identify the four Occurrences it relates. Each linked Occurrence retains its player Resource, optional role Kind, occurrence context, and parent relationship.

A hierarchical Statement can describe containment, composition, ordering, type membership, state progression, dependency, or another declared relation between Statements and/or Resource Occurrences. The parent-link Occurrence identifies the parent Resource and the hierarchical relationship Kind while retaining the child Occurrence as its context. A parent chain may continue recursively.

The same Resource may therefore be described by multiple Statements and appear through multiple Occurrences in different domains or contexts. These Occurrences are joined through the player's stable Resource URI, not by merging their occurrence identities. Hierarchical role inference follows Section 3.1.3.1 and must preserve unresolved alternatives.

### 3.2.2 Statements as Type Definition Patterns {#3.2.2-statements-as-type-definition-patterns}

A Statement can be an observed assertion or a **pattern definition** for a family of conforming Statements. A Type Definition Statement (TDS) is itself an ordinary Base Model Statement whose CSPO Occurrences describe a reusable signature and constraints. The player Resource of a pattern Occurrence may be a Kind Resource (a nonterminal) or a concrete Resource (a terminal).

A pattern position is matched using the complete Occurrence structure: player Resource, assigned role Kind where present, CSPO slot, parent hierarchy, occurrence context, declared constraints, and provenance. A Kind Resource names a reusable nonterminal whose own hierarchical Kind-definition Statements determine its signature. A concrete Resource in a pattern position acts as a terminal that must match the corresponding concrete player or an explicitly accepted mapping.

A pattern can be represented schematically as:

```
EmployeeWorksForEmployerPattern:
  Context = EmploymentContextKind
  Subject = PersonSubjectKind
  Predicate = :worksFor
  Object = EmployerObjectKind
```

Here `PersonSubjectKind` and `EmployerObjectKind` are nonterminals, while `:worksFor` is a terminal Resource. The pattern is a graph-resident Statement, not a separate parser grammar or executable engine class. It can have child pattern Statements constraining cardinality, datatype, hierarchy, state, and required/optional descendants.

A concrete Statement conforms when its CSPO Occurrences and their linked Resource/Kind structures satisfy the pattern's signature and constraints. Exact, partial, absent, ambiguous, and invalid matches are distinct outcomes. A partial or ambiguous match remains evidence; it MUST NOT be silently promoted to an accepted classification.

**Statement patterns are also the schema and grammar representation.** A Kind declaration, layer root, child production, hierarchical relationship, and accepted derivation can all be represented as reified Statements connected through their parent Occurrences. This makes the Base Model recursive: its Statements describe both application data and the patterns used to interpret that data.

Pattern recognition and Kind assignment are separate from RDF parsing and object hydration. The owning Augmentation phase decides whether a match updates a Kind, contributes to a cluster, creates a contextual tendency, or materializes an accepted Statement. Every accepted result retains the pattern URI/version, source Statement URIs, exact Occurrence bindings, and provenance.

### 3.2.3 Statements Reification {#3.2.3-statements-reification}

A Statement is itself an Occurrence and Resource, so it can play a CSPO Occurrence role in another Statement or the player Resource role in another Occurrence.

## 3.3 Resource and occurrence semantics {#3.3-resource-and-occurrence-semantics}

An Occurrence represents participation in a Statement, including the occurrence context, CSPO position or role Kind, player Resource and a hierarchical parent Occurrence. A Resource-backed Occurrence identifies the participating Resource through `player`.

Occurrence identity is distinct from the identity of a Resource-backed player. Multiple occurrences may refer to the same Resource while representing different roles, contexts, or times; a Statement occurrence remains identifiable by its own Statement URI.

## 3.4 Kinds {#3.4-kinds}

Kinds aggregate occurrences that share structural attributes and, where applicable, corresponding attribute values.

The four CSPO Kind families are:

| Kind family | Player type | Attribute type | Value type |
| :---- | :---- | :---- | :---- |
| ContextKind (CK) | SubjectKind | PredicateKind | ObjectKind |
| SubjectKind (SK) | Subject | Predicate | Object |
| PredicateKind (PK) | Predicate | Subject | Object |
| ObjectKind (OK) | Object | Predicate | Subject |

Kinds are a typing mechanism that performs aggregation by means of a Kind’s PlayerType parameter type instances sharing the same AttributeType parameter type instances (type aggregation) and sharing the corresponding AttributeValue parameter type instances for those AttributeType instances (state aggregation).

A Kind is derived by aggregating all of the Statements on which a Kind type Player type instance (Occurrence of the same Resource) occurs and aggregating by this Occurrence’s Attribute and Value roles type values into their corresponding Kind type instances.

So, Player type Occurrences sharing common Attributes (type) and common Attribute Values (state) are aggregated into the same Kinds. They are Resources, reifiable as Context, Subject, Predicate, Object Occurrence Resources. Kinds as Occurrences Resources have their corresponding Kind (Meta Kind) in turn.

**Kinds hierarchies, basic inheritance:**

Subject Kind: If a Subject attribute set is the superset of another Subject attribute set, it can be regarded as an “extension” of the first Subject type. Idem for Context, Predicate, Object Kinds.

Leverage this with other inference mechanisms, FCA, for example, with SPO FCA Contexts, their corresponding objects and attributes and the lattice inferred formal concepts..

**Kinds ordering:**

A Subject “extended” (attributes subset) by another Subject attributes set can be regarded as being “before” the first Subject. This assumes the existence of a super type is necessary for the existence of a sub type.

### 3.4.1 Kind type and state {#3.4.1-kind-type-and-state}

The model distinguishes general structural type from a more specific state:

- A **type Kind** describes shared attributes across occurrences, without fixing every attribute value.  
- A **state Kind** specializes a type Kind by constraining one or more attribute values.

For example, `Employee` may be a SubjectKind under `Person`; `GoogleEmployee` may specialize `Employee` by constraining the employer value to Google.

Kind hierarchies MAY express generalization/specialization through attribute-set inclusion. The exact direction of a “before”, “super”, or “sub” relation MUST be defined consistently by the implementation and exposed explicitly; it MUST NOT be inferred from ambiguous naming alone.

## 3.5 Kinds as extensional functional definitions {#3.5-kinds-as-extensional-functional-definitions}

A Kind can be interpreted as an extensional function over its player, attribute, and value sets. Its occurrences supply the mappings between players and attribute/value pairs.

Conceptually:

- CK: `ContextKind(SubjectKind, PredicateKind) -> ObjectKind`  
- SK: `SubjectKind(Subject, Predicate) -> Object`  
- PK: `PredicateKind(Predicate, Subject) -> Object`  
- OK: `ObjectKind(Object, Predicate) -> Subject`

This functional view supports lookup and resolution. It does not imply that all such functions are total or single-valued; cardinality and ambiguity are governed by the relevant grammar and constraints.

## 3.6 Kinds Statements Reification {#3.6-kinds-statements-reification}

Kinds are aggregated and defined through reified Statements. A **Kind Declaration Statement is a Hierarchical Statement.** The Context position of each hierarchical Kind definition Statement references that hierarchical parent Occurrence.

Being Statement a subclass of Occurrence, a Statement could represent the Occurrence of a player Resource in a given role Kind being itself the Occurrence context.

This way, Statements about Resources in a given role could be aggregated and regarded as Occurrences of those Resources (Resource subclasses: Occurrences, Statements and Kinds).

The Statement as a Kinded Resource Occurrence Statement context is the Statement itself, the player is the Resource this Statement is about and the Statement as a Kinded Resource Occurrence Statement role Kind is the relationship between the Statement and the represented Resource (TODO).

Same Kind, multiple Statements: A Kind is defined by a set of Statements in which the Statements (as Occurrence) player roles are the defined Kinds (Occurrences player Resources), the Statement (as Occurrence) context is the Statement itself and the Statement (as Occurrence) role is the Kind being defined.

### 3.6.1 Kind Definition Statement Patterns {#3.6.1-kind-definition-statement-patterns}

A **Kind Definition Statement** is a hierarchical Kind definition Statement. Its Context position directly references the hierarchical parent Occurrence (Kind occurrence) of the Kind being defined, and its `contextRole` identifies the Kind-definition hierarchical relationship. Its Subject, Predicate, and Object Occurrences follow the positional family pattern:

```
ContextKind : (ContextKind, SubjectKind, PredicateKind, ObjectKind)
SubjectKind : (SubjectKind, Subject, Predicate, Object)
PredicateKind : (PredicateKind, Predicate, Subject, Object)
ObjectKind : (ObjectKind, Object, Predicate, Subject)

```

The alternation preserves each Kind family's player, attribute, and value orientation: ContextKind uses SubjectKind / PredicateKind / ObjectKind; SubjectKind uses Subject / Predicate / Object; PredicateKind uses Predicate / Subject / Object; and ObjectKind uses Object / Predicate / Subject. The Context position is a direct parent Occurrence reference; each SPO position remains an Occurrence. Kind Statement Context position remains the hierarchical parent Occurrence of the defined Kind hierarchical parent.

A Kind definition Statement is a Hierarchical Kinded Resource Occurrence Statement. A Kind is defined by the set of Kind Definition Statements who are Kinded Resource Occurrence Statements about that Kind (i.e.: ‘Employee’, Statement as Resource player / kind), with its hierarchical context position parent Occurrence (‘Person’ Kind Occurrence) and one Statement per aggregated Kind’s player, attribute and value positions. (TODO).

### 3.6.2 Meta-Kinds and Grammar Hierarchies {#3.6.2-meta-kinds-and-grammar-hierarchies}

A Kind is a Resource and may itself be classified by a **Meta-Kind**. When an Occurrence player is a Kind Resource, the Occurrence role Kind remains the CSPO positional role (`ContextKind`, `SubjectKind`, `PredicateKind`, or `ObjectKind`); it MUST NOT be replaced automatically by the Meta-Kind of the player Resource. The player identifies the referenced Kind symbol, while separate Meta-Kind Statements classify that symbol as, for example, a SubjectKind, PredicateKind, grammar nonterminal, production category, or layer-specific Kind.

Grammar hierarchies may therefore be represented as Kind and Meta-Kind hierarchies. Supertype/subtype relationships between Kinds and production-specialization relationships are represented by hierarchical Statements on the Type axis. Meta-Kinds classify the kinds of grammar symbols and production definitions; they do not erase the distinct identity of each Kind Resource or its positional Occurrence role.

## 3.7 Kinds Aggregation {#3.7-kinds-aggregation}

Kind aggregation operates over hierarchical Kind definition Statements whose Context position directly references the same Kind Declaration Statement.

Same Kind, multiple Statements: A Kind is defined by a set of Statements in which the Statements (as Occurrence) player roles are the defined Kinds (Occurrences player Resources), the Statement context is the Statement itself and the Statement role is the Kind being defined.

The declaration Statement's (as Occurrence) Kind player Resource `occurrences` collection records those Kind Statement occurrences; the associated Kind definition Statements provide the Kind's player, attribute, and attribute-value evidence. This set of Kind (as Resource) assertions is the extensional definition of the Kind.

For each Kind family, aggregation groups compatible players by shared attribute Kinds (type aggregation) and groups compatible attribute occurrences by shared values (state aggregation). Candidate matches may be supported by FCA, CPPE, and ML, but a Kind or state is materialized only when it conforms to the applicable hierarchical Type Definition Statement patterns and validation policy. The process preserves observed, inferred, and unresolved values separately.

### 3.7.1 Context Kind {#3.7.1-context-kind}

PlayerType: SubjectKind  
AttributeType: PredicateKind  
ValueType: ObjectKind

The Statement Context position ContextKind role Kind type aggregates the S, P, O occurrences role Kinds Player, Attribute and Values instead of the occurrences Resources. The aggregation process is the same as that of other Kind types: find / group by shared attributes: Predicate Kind (type aggregation), find / group by shared attribute values: Object Kind (state aggregation).

For example, for an Statement whose SPO Occurrences role Kinds are: (Employee, WorkingRelationship, Employee), a “dimensional” ContextKind “Employment” can be aggregated.

### 3.7.2 Subject Kind {#3.7.2-subject-kind}

PlayerType: Subject  
AttributeType: Predicate  
ValueType: Object

Aggregates a set of Statements Occurrences whose Subjects share common Predicates and those Predicates share common Objects.

For example, for an Statement whose SPO Occurrences Resources are: (:Peter, :worksFor, :someEnterprise), a SubjectKind “Employee” (type) / “SomeEnterpriseEmployee” (state) can be aggregated.

### 3.7.3 Predicate Kind {#3.7.3-predicate-kind}

PlayerType: Predicate  
AttributeType: Subject  
ValueType: Object

Aggregates a set of Statements Occurrences whose Predicates share common Subjects and those Subjects share common Objects.

For example, for an Statement whose SPO Occurrences Resources are: (:Peter, :worksFor, :someEnterprise), a PredicateKind “WorkingRelationship” (type) / “WorkingRelationshipAtSomeEnterprise” (state) can be aggregated.

### 3.7.4 Object Kind {#3.7.4-object-kind}

PlayerType: Object  
AttributeType: Predicate  
ValueType: Subject

Aggregates a set of Statements Occurrences whose Objects share common Predicates and those Predicates share common Subjects.

For example, for an Statement whose SPO Occurrences Resources are: (:Peter, :worksFor, :someEnterprise), an ObjectKind “Employeer” (type) / “PeterEmployeer” (state) can be aggregated.

# 5\. Application Intelligence: Augmentation pipeline {#5.-application-intelligence:-augmentation-pipeline}

The augmentation pipeline is organized along four service axes: **Augmentation Orchestrator**, **Data Service Agent**, **Information Service Agent**, and **Knowledge Service Agent**. The Orchestrator owns the canonical Base Model graph and the datasource serialization boundary. Each layer agent consumes and produces streams of generic Base Model `Statement` objects, interpreting those objects through its bootstrap root Kinds and descendant Statement-pattern signatures.

The Data, Information, and Knowledge layers are **domain views over instance data in the shared Base Model**, not specialized object models, separate semantic class hierarchies, or competing canonical graphs. A layer view is the set of Base Model Statements and Occurrences selected by its root Kind patterns, together with the matching results, candidate evidence, accepted Kind assignments, and provenance. A layer does not replace `Resource`, `Occurrence`, `Statement`, or `Kind` with layer-specific subclasses.

The lifecycle operations Apply, Fold, and Unfold are deprecated as layer responsibilities. Datasource parsing, graph persistence, and serialization remain Orchestrator IO concerns. A layer's semantic work is its **Merge** over Base Model Statement streams, using the cross-cutting phases `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate`.

## 5.1 Augmentation Orchestrator Agent {#5.1-augmentation-orchestrator-agent}

The Augmentation Orchestrator is the bidirectional coordinator between heterogeneous datasources, the Base Model triple store, and the three layer service agents. It consumes and produces N-Quads at datasource boundaries. Internally, it publishes and listens for **Base Model Messages** whose payloads are URI-identified `Resource`, `Occurrence`, `Statement`, and `Kind` object instances or references to immutable Base Model snapshots/deltas. A stream of semantic work is a stream of Base Model Statement instances, not a private layer serialization.

The Orchestrator MUST:

1. Consume N-Quads datasets or deltas from datasource adapters, preserving source identifiers, source graph/context, timestamps, source versions, and provenance.  
2. Parse N-Quads through RDF4J Rio, validate the Base Model quad profile, and store accepted source assertions in the canonical Base Model Repository.  
3. Hydrate or update the generic `BaseModelObjectModel` by grouping RDF quad records into semantic Statement resources and resolving their Resource and Occurrence references. Raw datasource Occurrences MAY have no domain role Kind assigned.  
4. Publish Base Model Message streams to Data, Information, and Knowledge agents. Each message identifies the target service, relevant Statement URIs or full objects, source and Base Model versions, schema/ontology version, event type, and correlation/causation metadata.  
5. Listen for Base Model Message results from all three agents. Validate that each result references existing source identities and contains explicitly described derived Statements, Kind assignments, or parent-link Occurrences with provenance.  
6. Apply accepted changes to the canonical Base Model graph without rewriting source assertions, conflating distinct Resource identities, or promoting unresolved candidates to facts.  
7. Serialize datasource-facing snapshots/deltas back to N-Quads when a configured datasource adapter or export endpoint requires them. Layer agents do not own a second serialization format.  
8. Publish accepted Base Model changes to every dependent layer agent and subscriber, using Resource and Occurrence dependencies to route the affected Statement streams.  
9. Maintain graph versions, message IDs, idempotency keys, replay checkpoints, derivation records, and schema/pattern versions; detect duplicate, cyclic, stale, or causally inconsistent publications.  
10. Support transactional commits, retries, dead-letter routing, backpressure, snapshot/replay, and observable delivery outcomes.

The exchange contract is:

| Direction | Payload | Responsibility |
| :---- | :---- | :---- |
| Datasource → Orchestrator | N-Quads dataset/delta | Parse source graph assertions into Base Model objects. |
| Orchestrator → Layer agent | Base Model Message / Statement stream | Publish generic Base Model objects selected as relevant to the receiving layer's root patterns. |
| Layer agent → Orchestrator | Base Model Message / Statement stream | Return accepted Kind assignments, derived Statements, parent-link Occurrences, candidate evidence, and derivation metadata. |
| Orchestrator → Datasource/export | N-Quads dataset/delta | Serialize accepted Base Model state through the canonical profile. |
| Orchestrator → subscribed layers | Base Model Message / Statement stream | Propagate accepted changes about shared Resources and dependent Statements. |

A layer result is not committed merely because the Orchestrator received it. The Orchestrator validates its shape, provenance, pattern version, graph-version preconditions, and idempotency before applying and republishing it. All repository mutation and broker publication remain explicit IO effects.

## 5.2 Data Service Agent {#5.2-data-service-agent}

The Data Service Agent interprets Base Model Statement streams through the Data bootstrap root Kinds and their descendant pattern Statements. Its domain concerns source-level entities and structures: `Class`, `Instance`, `Attribute`, and `Value`. These names identify semantic positions/pattern categories in the shared graph; they are not layer-specific Java object subclasses or a separate object model.

**Data root pattern and bootstrap Kinds:**

```
Data : (ClassKind, InstanceKind, AttributeKind, ValueKind)
```

The four root Kind Resources are bootstrap instances extending the corresponding Base Model positional Kind families: `ClassKind` in C, `InstanceKind` in S, `AttributeKind` in P, and `ValueKind` in O. The Data root pattern Statement and its child pattern Statements are composed by these bootstrap root Kinds. Descendant Kinds refine the permitted player Resource structures, attributes, values, state, hierarchy, and cardinality. The root Kinds and their declaration Statements are versioned Base Model data.

The Data agent regards a Statement as relevant when its CSPO Occurrences and their descendants satisfy, or are candidate matches for, the Data root or one of its child Kind patterns. It consumes and emits the same generic Base Model `Statement` and `Occurrence` instances. This includes raw Statements whose Occurrences have not yet received domain role Kinds and Statements already augmented by previous Aggregation runs.

**Data example — Product Instance Price.** A product instance with a price value today is represented by a Statement matching the Data signature: a product/class context, a particular product Instance, the `price` Attribute, and a literal or Resource-backed Value. The Data view retains the original source Statement and its provenance while Aggregation may classify its occurrences as Product, ProductInstance, PriceAttribute, and PriceValue Kinds.

**Data Merge phases:**

| Phase | Data responsibility | Inference family |
| :---- | :---- | :---- |
| Aggregation — `Augmentation::aggregate` | Classify recurring source structures; aggregate compatible Class, Instance, Attribute, and Value Kinds; attach supported role Kinds to previously raw Occurrences. | Classification of content types. |
| Alignment — `Augmentation::align` | Cluster or match compatible product, attribute, and value representations across sources; distinguish equivalence, compatibility, subsumption, and unresolved matches; materialize only accepted links. | Clustering of representation/state matches. |
| Activation — `Augmentation::activate` | Contribute product, price, available value, state, and participant evidence to contextual actions and state-transition candidates. | Regression over available content-type/state actions. |

The Data agent MUST preserve observed, inferred, candidate, retracted, and committed status distinctly. Similarity alone MUST NOT merge two product Resources. Every accepted Kind or derived Statement retains source Statement URIs, matched pattern paths, the relevant root/child Kind versions, and derivation provenance.

## 5.3 Information Service Agent {#5.3-information-service-agent}

The Information Service Agent interprets Base Model Statement streams through the Information bootstrap root Kinds and their descendant pattern Statements. Its domain concerns dimensions and facts: `Dimension`, `Fact`, `Axis`, and `AxisValue`. These are pattern-defined semantic roles in the same Base Model graph, not specialized object-model classes.

**Information root pattern and bootstrap Kinds:**

```
Information : (DimensionKind, FactKind, AxisKind, AxisValueKind)
```

The four root Kind Resources are bootstrap instances extending the corresponding Base Model positional Kind families: `DimensionKind` in C, `FactKind` in S, `AxisKind` in P, and `AxisValueKind` in O. The Information root pattern Statement and its child pattern Statements are composed by these root Kinds. Descendant patterns define dimensional membership, multiple axes, value types, order, units, mappings, correspondence classes, and temporal or regional scope.

The Information agent regards as relevant each Statement matching the Information root Kind signature or any descendant signature, including raw unclassified source Statements and Statements whose role Kinds were populated during a previous Aggregation phase. It consumes and emits generic Base Model objects. A Fact may be associated with more than one Dimension only through explicit membership Statements; the original source Statement context is not rewritten to simulate multiple membership.

**Information example — Temporal / Regional Product Price Variation.** Product price observations are represented as Facts within a ProductPrice Dimension, with Axes such as `date` and `store/region` and their AxisValues. Repeated observations preserve the original product and price Resources while their dimensional membership Statements make the temporal and regional comparison explicit.

**Information Merge phases:**

| Phase | Information responsibility | Inference family |
| :---- | :---- | :---- |
| Aggregation — `Augmentation::aggregate` | Classify recurring Dimension, Fact, Axis, and AxisValue structures; aggregate their positional Kinds and observed state/value groupings. | Classification of content types. |
| Alignment — `Augmentation::align` | Cluster and match corresponding Facts, axes, units, temporal values, and regional representations across sources; retain unresolved alternatives until accepted. | Clustering of representation/state matches. |
| Activation — `Augmentation::activate` | Contribute dimensional scopes, temporal/regional Facts, state histories, and participant evidence to contextual trend and interaction candidates. | Regression over available content-type/state actions. |

The Information agent MUST distinguish source observations from normalized or inferred Facts, maintain units and conversion provenance, and represent ordering through explicit hierarchy/axis Statements rather than message or N-Quads record order. A cluster is not an identity assertion; a correspondence is materialized only when its evidence and policy permit it.

## 5.4 Knowledge Service Agent {#5.4-knowledge-service-agent}

The Knowledge Service Agent interprets Base Model Statement streams through the Knowledge bootstrap root Kinds and their descendant pattern Statements. Its domain concerns contextual behavior: `Context`, `Interaction`, `Role`, and `Actor`. These concepts are represented by generic Base Model resources, occurrences, and statements classified through Knowledge Kind patterns; they are not a parallel class hierarchy.

**Knowledge root pattern and bootstrap Kinds:**

```
Knowledge : (ContextKind, InteractionKind, RoleKind, ActorKind)
```

The four root Kind Resources are bootstrap instances extending the corresponding Base Model positional Kind families: `ContextKind` in C, `InteractionKind` in S, `RoleKind` in P, and `ActorKind` in O. The Knowledge root pattern Statement and its child pattern Statements are composed by these bootstrap root Kinds. Descendant patterns describe behavior definitions, invocations, participation, role bindings, Preconditions, postconditions, permitted effects, and execution status.

The Knowledge agent regards as relevant Statements matching the Knowledge root and its descendants, as well as Data and Information Statements that provide evidence for a Knowledge pattern. It consumes and emits generic Base Model Statement messages. It keeps the distinctions between a declared behavior, a possible Interaction, a predicted outcome, an invoked Interaction, an executed action, and a committed state transition.

**Knowledge example — Contextual Product Price Tendencies.** A Knowledge Context may scope a product and a time/seasonal condition; an Interaction pattern may describe the price rising (or a tendency to rise); a Role identifies the semantic participation, and an Actor identifies the participating product, source, or decision agent according to the declared pattern. A statement that “product X price is rising in winter” is a contextual tendency derived from Data price observations and Information temporal/regional Facts. It is not an observed execution or an authoritative state change merely because a pattern matches.

**Knowledge Merge phases:**

| Phase | Knowledge responsibility | Inference family |
| :---- | :---- | :---- |
| Aggregation — `Augmentation::aggregate` | Classify recurring Context, Interaction, Role, and Actor structures; aggregate their positional Kinds and participation patterns. | Classification of content types. |
| Alignment — `Augmentation::align` | Cluster and match contextual, behavioral, role, and actor representations across sources and domains. | Clustering of representation/state matches. |
| Activation — `Augmentation::activate` | Aggregate Contexts and possible/current Interactions; estimate tendencies and available actions from Data and Information evidence; validate required Role/Actor bindings and execution policy. | Regression over verbs and available content-type/state actions. |

Knowledge pattern recognition or regression does not authorize external behavior. Invocation, execution, source-system write-back, and committed state transitions require explicit authorization, precondition checks, and auditable IO results. JAF MAY assist with media/content-type dispatch, but it does not define a semantic Role or authorize an Interaction.

## 5.5 Cross-layer Merge and Occurrence synchronization {#5.5-cross-layer-merge-and-occurrence-synchronization}

The three Augmentation phases are cross-cutting: each phase operates over the Data, Information, and Knowledge Statement views. The phases are performed by the owning service logic over the generic Base Model objects selected by the relevant layer patterns. No agent creates a private copy of a semantic Statement or claims exclusive ownership of a phase.

| Phase | Data | Information | Knowledge |
| :---- | :---- | :---- | :---- |
| **Aggregation — Classification** | Class / Instance / Attribute / Value Kinds | Dimension / Fact / Axis / AxisValue Kinds | Context / Interaction / Role / Actor Kinds |
| **Alignment — Clustering** | Product/entity, attribute, value, representation, and state matches | Dimension/fact/axis/value, temporal, and regional correspondence | Context/interaction/role/actor correspondence |
| **Activation — Regression** | Available entity/content-type and state actions | Available dimensional, temporal, regional, and state actions | Contextual verbs, tendencies, and role-bound actions |

A service agent MUST process the Statements matching its root Kind and descendant signatures, including (a) raw Statements whose Occurrences still have no assigned domain role Kind and (b) Statements already enriched by an earlier Aggregation phase. A phase may add a Kind assignment or derived Statement only with a recorded matching pattern, evidence, validation result, and provenance. Alignment is the phase that accepts and materializes supported cross-source correspondences; Activation evaluates contextual behavior candidates and does not by itself imply execution.

**Cross-domain synchronization uses Resource identity and Occurrence collections.** `Resource::occurrences : Occurrence[]` is the common index connecting all occurrences of the same player Resource, even when those occurrences appear in different domain patterns, Statement contexts, source systems, or layer subscriptions. When a Data Statement about a Product changes, for example, the Orchestrator publishes the changed Resource and affected Occurrence/Statement references to Information and Knowledge subscribers. Information recomputes temporal/regional Facts and dependent clusters; Knowledge refreshes affected Contexts, tendencies, and available Interactions. Changes in one domain therefore update related inferences in the others without collapsing distinct Occurrence identities.

Each layer MUST record the Base Model version, its root/child pattern version, the exact Resource and Occurrence dependencies, and the derivation IDs used for its current results. Dependency notifications SHOULD be incremental. Recomputing a dependent view MUST be idempotent for the same source version and pattern version. Conflicting or ambiguous results remain unresolved evidence until their owning phase accepts a resolution.

## 5.6 Shared helper services and State / IO boundary {#5.6-shared-helper-services-and-state-/-io-boundary}

The Registry, Naming, and Index services support all three agents. The Registry maps stable Resource/Statement/Occurrence identities and optional PrimeIDs; the Naming service manages URI namespaces and canonical labels; the Index service maintains reverse Resource-to-Occurrence lookups, Kind membership, hierarchy paths, and optional CPPE signatures. These services index the Base Model but MUST NOT create semantic equivalence solely from a shared label or numerical signature.

Repository reads/writes, N-Quads parsing and serialization, datasource access, broker publication, checkpoints, API calls, external actions, and optional source write-back are explicit IO effects. Semantic matching, classification, clustering, and candidate scoring SHOULD be deterministic for a fixed Base Model snapshot, pattern/schema versions, evidence, and configuration. The implementation MUST separate candidate computation from accepted graph mutation and MUST retain enough provenance to replay or retract derived results.

# 6\. Messaging and streaming infrastructure {#6.-messaging-and-streaming-infrastructure}

## 6.1 Messaging model {#6.1-messaging-model}

The pipeline uses asynchronous publish/subscribe messaging for Base Model events. The Orchestrator is the only boundary that translates between datasource N-Quads datasets and internal Base Model Message exchanges. Datasource adapters provide N-Quads snapshots/deltas; the Orchestrator parses them into generic Base Model Resources, Occurrences, Statements, and Kinds. It then publishes internal Base Model Messages to the Data, Information, and Knowledge service agents.

A Base Model Message carries generic Base Model object instances or URI references to an immutable Base Model snapshot/delta. Its semantic work payload is one or more Statement streams, plus the referenced Resource/Occurrence/Kind dependencies required to evaluate root and descendant patterns. Layer agents return the same generic object types in Base Model Messages; they do not serialize specialized layer objects or publish a private RDF format.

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

The transport media type is `application/n-quads` only when the payload is an N-Quads dataset crossing a datasource/export or repository interchange boundary. Internal service-agent traffic MUST identify its Base Model Message media/schema type and MUST NOT be mislabeled as N-Quads merely because the referenced snapshot can be serialized that way. Broker headers MAY duplicate routing and delivery metadata, but replay-relevant semantic metadata MUST be part of the Base Model Message or an immutable referenced Base Model snapshot. N-Quads graph-name C semantics remain governed by Section 3.1.1 whenever RDF serialization is used.

## 6.2 Stream topics and agents {#6.2-stream-topics-and-agents}

Logical stream names MAY be mapped to the selected broker. The implementation SHOULD provide distinct channels for:

- source-adapter N-Quads snapshots/deltas entering the Orchestrator;  
- Base Model Message inputs published by the Orchestrator to Data, Information, and Knowledge agents;  
- Base Model Message results returned by each agent;  
- merge-phase requests/outcomes for `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate`, each referencing the relevant Base Model graph version and pattern versions;  
- accepted Base Model changes and dependency notifications published by the Orchestrator;  
- ontology, root Kind, child Statement-pattern, source-mapping, and validation-shape lifecycle events.

Each input message MUST identify whether it is a full snapshot, incremental delta, replay event, or explicit reprocessing request. Each result MUST identify consumed message IDs, source Base Model version, pattern/ontology/mapping versions, exact Resource and Occurrence dependencies, proposed or accepted changes, and derivation provenance. A result MAY include diagnostics or a content-addressed reference to the relevant selected Statement set; it MUST NOT introduce a second authoritative layer graph.

The Orchestrator routes updates according to `Resource::occurrences`, Statement dependencies, root-pattern subscriptions, and declared cross-layer dependencies. A changed Resource may affect all three views. A Data classification may alter which Information Facts or Knowledge Contexts are relevant; an Information correspondence may affect Knowledge tendencies; and a Knowledge outcome may feed evidence into later Data/Information processing. These notifications preserve distinct Occurrence identities and use the shared player Resource URI to identify related participation.

## 6.3 Reliability requirements {#6.3-reliability-requirements}

The messaging implementation MUST define delivery semantics, retry behavior, idempotency keys, dead-letter handling, ordering guarantees, backpressure, and snapshot/replay behavior. At-least-once delivery MAY be used when consumers are idempotent. Exactly-once effects require explicit transaction or deduplication mechanisms and MUST NOT be assumed from the broker alone.

Message acknowledgement MUST be separated from semantic acceptance. Durable receipt may be acknowledged independently; a candidate merge result is accepted only after pattern/version checks, provenance validation, applicable SHACL/ShEx checks, semantic policy, and Base Model repository commit.

The implementation MUST address:

- **Ordering and partitioning:** preserve ordering where required for a Resource, Statement, source stream, or derivation dependency; do not infer semantic order from broker arrival time or N-Quads line order.  
- **Idempotency:** use message IDs and idempotency keys with the target Base Model version and pattern versions to prevent duplicate application.  
- **Retry and dead letters:** distinguish transient transport failures from malformed N-Quads, invalid Base Model reification, unsupported ontology/pattern versions, invalid references, semantic conflicts, and policy rejection. Non-retryable messages MUST be quarantined with diagnostic provenance.  
- **Backpressure and bounded work:** prevent a slow service agent or repository from causing unbounded buffering; expose consumer lag, retry counts, and rejection metrics.  
- **Snapshots and replay:** rebuild a service's selected Statement view from a Base Model snapshot plus ordered Base Model Messages using the exact ontology, root/child pattern, mapping, and validation versions recorded for replay.  
- **Atomicity and publication:** commit interdependent Base Model changes atomically; publish accepted results only after the repository transaction commits.  
- **Auditability:** preserve the source N-Quads dataset or immutable content hash, Base Model Message envelope, validation diagnostics, matching evidence, and resulting graph version.

An incomplete or unrecognized datasource Statement MUST NOT be silently dropped. It MUST remain represented as an unresolved Base Model object or be reported as an explicit parse/mapping error with the affected Resource/Statement URI and source version.

## 6.4 Messaging Pipeline {#6.4-messaging-pipeline}

The logical endpoint flow is:

```
Datasource Adapter
    -- N-Quads dataset/delta -->
Augmentation Orchestrator / Base Model Repository
    <--> Data Service Agent
         Base Model Message: matching Statement streams / accepted generic Base Model changes
    <--> Information Service Agent
         Base Model Message: matching Statement streams / accepted generic Base Model changes
    <--> Knowledge Service Agent
         Base Model Message: matching Statement streams / accepted generic Base Model changes
Augmentation Orchestrator / Base Model Repository
    -- N-Quads dataset/delta --> Datasource adapters / export endpoints
    -- Base Model Messages --> dependent agents and subscribers
```

The arrows represent logical asynchronous publications, not necessarily synchronous request/response calls. A correlation ID connects each input, processing result, and accepted repository update. The Orchestrator advances the Base Model version and republishes accepted changes. An agent MUST NOT assume its result is accepted merely because delivery was successful.

Datasource adapters, repository Rio readers/writers, and API import/export adapters are IO boundaries. They exchange N-Quads with the Orchestrator when the external contract is RDF dataset serialization. Internal Data/Information/Knowledge communication uses Base Model Message-encoded generic objects and Statement streams.

### 6.4.1 Base Model Message format and representation {#6.4.1-base-model-message-format-and-representation}

A Base Model Message is the internal envelope for exchanging generic Base Model instances. It may embed `Resource`, `Occurrence`, `Statement`, and `Kind` object instances, or carry stable URI references to an immutable Base Model snapshot/delta plus the dependency closure needed by the receiving agent. It does not define a specialized per-layer object model. A Message can contain a collection or ordered stream of semantic Statement instances; the order is transport metadata only unless an explicit Base Model ordering Statement says otherwise.

N-Quads is used at the datasource and repository serialization boundaries. When an internal message references an N-Quads snapshot, that snapshot is a transport/persistence representation of the shared graph, not a declaration that layer agents exchange N-Quads as their native object-message encoding. RDF4J Rio parses each quad record; the Base Model deserializer groups records by the URI-identified semantic Statement resource and resolves the associated Occurrences, Resources, optional role Kinds, parent links, and provenance. One RDF4J quad record is not, by itself, a complete semantic CSPO Statement object.

| Service agent | Bootstrap root pattern | Pattern-selected Statement stream |
| :---- | :---- | :---- |
| Data | `Data : (ClassKind, InstanceKind, AttributeKind, ValueKind)` | Source class, instance, attribute, and value Statements, raw or previously classified. |
| Information | `Information : (DimensionKind, FactKind, AxisKind, AxisValueKind)` | Dimensional fact, axis, axis-value, temporal, regional, and correspondence Statements. |
| Knowledge | `Knowledge : (ContextKind, InteractionKind, RoleKind, ActorKind)` | Context, interaction, role, actor, behavior, tendency, and execution-evidence Statements. |

Every RDF serialization of a Base Model Statement MUST retain the graph-name C rule in Section 3.1.1: the graph term is the URI of the concrete Context-position Occurrence, not a ContextKind, layer name, repository name, or generic message graph. If message-envelope metadata itself is serialized as RDF, it is reified as ordinary Base Model Statements and follows the same graph-name rule. Broker headers may carry non-semantic routing fields such as partition and delivery attempt.

Raw datasource Statements MAY contain Occurrences with no assigned domain role Kind. A receiving agent can select candidates by CSPO position, parent hierarchy, shared Resource references, and descendant dependencies, then let `Augmentation::aggregate` assign only Kinds supported by its patterns and policy. Aggregation-enriched Statements remain generic Base Model objects and may be consumed by any dependent agent.

Base Model Message envelope validation MUST check schema version, ontology/root-pattern versions, message ID, idempotency key, Base Model snapshot/version, referenced URI resolution, provenance, and allowed event type. Semantic acceptance remains a separate decision by the Orchestrator after the owning Augmentation phase has returned its proposed changes.

# 7\. Merge evidence and inference approaches {#7.-merge-evidence-and-inference-approaches}

The Merge phases use declarative Statement patterns as their semantic contracts and may combine FCA, CPPE, and ML evidence. Statement pattern definitions are ordinary Base Model Statements rooted in each layer's bootstrap Kinds. No separate Statement-pattern matching component owns pattern recognition, model mutation, or repository IO. The owning Data, Information, or Knowledge service evaluates the relevant patterns and controls the phase-specific acceptance policy.

## 7.1 Statement patterns as declarative merge contracts {#7.1-statement-patterns-as-declarative-merge-contracts}

A layer root Kind signature and its hierarchical child Statement patterns define which Base Model Statements are relevant, which Occurrence roles are expected, and which constraints must hold. Pattern evaluation takes generic `Statement` and `Occurrence` instances, the relevant Kind declaration Statements, and any versioned schema/constraint/evidence references. It returns match bindings, exact/partial/no/ambiguous/invalid status, unsatisfied constraints, candidate Kind assignments, and provenance references.

Pattern evaluation is not a separate object model and does not independently commit a transformation. `Augmentation::aggregate` accepts supported Kind classifications; `Augmentation::align` accepts supported correspondences and missing-link materialization; `Augmentation::activate` accepts contextual Interaction and state-transition candidates subject to authorization. RDF parsing and object hydration do not execute patterns as side effects.

### 7.1.1 Pattern evaluation inputs and outputs {#7.1.1-pattern-evaluation-inputs-and-outputs}

Inputs include the Base Model Statement stream, the matching layer root/child Kind patterns, explicit CSPO and parent Occurrence links, versioned RDFS/OWL and SHACL/ShEx constraints, process configuration, and any FCA/CPPE/ML evidence. Outputs include exact/partial/no/ambiguous/invalid match status, matched pattern paths, Occurrence-to-Kind bindings, unresolved constraints, candidate parent relationship Kinds, candidate correspondences or Interactions, and provenance. The owning Augmentation phase decides whether a candidate becomes accepted Base Model data.

## 7.2 FCA component-driven merge evidence {#7.2-fca-component-driven-merge-evidence}

FCA constructs incidence contexts from Resource and Occurrence evidence and discovers shared attributes, formal concepts, candidate Kinds, and schema relationships. Its results may support `Augmentation::aggregate` through type/state Kind discovery and `Augmentation::align` through schema correspondence and attribute implications. A formal concept is evidence for proposing a candidate Kind or hierarchical Statement pattern, not an independent assertion of identity or business meaning.

### 7.2.1 Inputs and outputs {#7.2.1-inputs-and-outputs}

Inputs include selected Subjects, Predicates, Objects, Occurrences, Kind role signatures, hierarchical membership, and the selected FCA perspective. Outputs include incidence relations, extents/intents, concept lattices, candidate generalizations/specializations, attribute implications, and provenance back to source Statements. An accepted concept may be represented as a candidate Kind or hierarchical Type Definition Statement after validation and registration.

## 7.3 CPPE component-driven merge evidence {#7.3-cppe-component-driven-merge-evidence}

CPPE assigns deterministic prime identifiers to Resources and calculates contextual signatures for selected Occurrences and hierarchical structures. It is an index and candidate-selection mechanism for containment checks, commonality, contextual similarity, and role/axis comparison. It does not prove semantic equivalence, causation, or correctness.

### 7.3.1 Inputs and outputs {#7.3.1-inputs-and-outputs}

Inputs include stable Resource URIs, Registry/Index prime identifiers, Occurrence role Kinds, Context Statements, hierarchy ContextKinds, and optional FCA incidence projections. Outputs include prime-ID assignments, cached contextual embeddings, candidate containment/intersection results, and comparison evidence. Each result MUST be explainable by references to the underlying Statements and Occurrences and validated by the owning Augmentation phase before it affects accepted model state.

## 7.4 ML component-driven merge evidence {#7.4-ml-component-driven-merge-evidence}

ML estimates classifications, correspondences, and state-flow outcomes from graph-derived features. It complements declared Statement patterns, FCA, and CPPE evidence; it does not replace those mechanisms or make inferred results authoritative.

### 7.4.1 Inputs and outputs {#7.4.1-inputs-and-outputs}

Inputs include CSPO role Kinds, Resource/Occurrence features, hierarchical ContextKinds and parent links, Kind and state history, dimensional Facts and Axes, FCA concepts, CPPE signatures, and labelled outcomes where available. Outputs include predicted Kind labels, cluster membership, correspondence scores, regression estimates, confidence/calibration metadata, and model/version provenance. Predictions remain candidates until the relevant Statement patterns, validation constraints, and layer policies accept or reject them.

## 7.5 Layer and evidence collaboration {#7.5-layer-and-evidence-collaboration}

| Domain view | Model vocabulary and semantic content | Contribution to Aggregation | Contribution to Alignment | Contribution to Activation | Supporting evidence |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **Data** | Class / Instance / Attribute / Value; source entities, properties, values, and structural Kinds. | Classifies and groups its four positional Kind families and shared attribute/value patterns. | Matches Data patterns and supplies entity, property, and value evidence for accepted correspondences. | Supplies entity, state, context, and participant evidence for cross-domain Context/Interaction candidates. | Statement patterns, FCA shared attributes, CPPE occurrence indexes, ML classification. |
| **Information** | Dimension / Fact / Axis / AxisValue; dimensional scopes, cross-source facts, axes, and state networks. | Classifies and groups its four positional Kind families and dimensional patterns. | Matches Information patterns and supplies dimensional, temporal, regional, and cross-source correspondence evidence. | Supplies dimensional, temporal, state-transition, and participant evidence for Context/Interaction candidates. | Statement patterns, FCA schema correspondences, CPPE contextual signatures, ML clustering. |
| **Knowledge** | Context / Interaction / Role / Actor; behavior definitions, invocations, participation, and execution state. | Classifies and groups its four positional Kind families and participation patterns. | Matches Knowledge patterns and supplies behavior, role, actor, and participant correspondence evidence. | Aggregates Contexts and current/possible Interactions using evidence from all views. | Statement patterns, FCA role concepts, CPPE behavior candidates, ML state-flow estimates. |

All three Augmentation phases operate across all domain views. Each uses the same URI-identified Base Model graph evidence; no mechanism may mutate source assertions or invent a new semantic identity merely because a pattern or similarity score matches.

# 8\. Datasources {#8.-datasources}

## 8.1 Datasource adapters {#8.1-datasource-adapters}

Special kind of Augmentation Pipeline Layer (publishes / subscribes).

Raw RDF CSPO URIs Quad Statement Messages Endpoint. Configured to produce configured datasource data and to consume updated Statements synchronizing state.

Adapters ingest graph exports or query endpoints from source applications. They SHOULD support RDF triples/quads, SPARQL endpoints, and other formats through transformation into the Base Model.

Each adapter MUST preserve source identifiers, source context, timestamps/version information where available, and provenance. Write-back is optional and separately governed.

Example Datasource Adapters backend implementations:  
R2RML / RML  
D2RQ  
Apache Any23  
Apache UIMA

### 8.1.1 State / IO Functional Monadic Approach {#8.1.1-state-/-io-functional-monadic-approach}

Datasource reads, writes, polling, event subscriptions, format conversion, and optional write-back MUST be explicit IO effects. The adapter SHOULD expose pure functions that normalize source records into Base Model Resources, Occurrences, and Statements, plus explicit commands for permitted write-back. Adapter state, checkpoints, source versions, and failure outcomes are retained for replay. A source-system update is never implied by an inferred or unfolded Statement; write-back requires an authorized policy and a source-specific transaction boundary.

# 9\. Unified API facade and agent integration {#9.-unified-api-facade-and-agent-integration}

## 9.1 Dynamic Contexts and Interactions API {#9.1-dynamic-contexts-and-interactions-api}

The facade exposes discoverable resource representations and executable interaction endpoints over activated semantic Statements.

It SHOULD provide:

- resource lookup and representation;  
- navigation links and related-resource traversal;  
- context discovery;  
- role and actor discovery;  
- interaction discovery and invocation;  
- state and transition inspection;  
- derivation/provenance inspection;  
- grammar/Kind metadata where authorized.

The source proposal describes a HAL-like, REST-discoverable, representational/conversational state-transfer interface. The precise endpoint schema, authentication model, and wire protocol remain implementation decisions and MUST be specified before deployment.

## 9.2 Resource representation and navigational state {#9.2-resource-representation-and-navigational-state}

Resource views expose the integrated semantic state and navigation affordances. Interaction endpoints expose available operations and their required input/context. Responses SHOULD include links to relevant Contexts, Interactions, Roles, Actors, and related Resources.

## 9.3 MCP binding {#9.3-mcp-binding}

The framework MAY expose discovered Resources, alignment tools, grammar inspection, and executable DCI interactions through Model Context Protocol (MCP) servers. Tool descriptions MUST communicate input requirements, side effects, authorization boundaries, and result semantics. External agents MUST NOT bypass Activation policies by invoking internal derivation functions directly.

## 9.4 Distributed identity and endpoint discovery {#9.4-distributed-identity-and-endpoint-discovery}

The framework MAY use W3C Decentralized Identifiers (DIDs) and DID Documents for cross-boundary identity and service endpoint discovery. DID resolution and endpoint trust policies MUST be explicit. DIDs complement, rather than replace, Resource identity and provenance.

## 9.5 Dynamic API Endpoints {#9.5-dynamic-api-endpoints}

The Dynamic API Facade exposes Knowledge-pattern Contexts, Roles, Interactions, and Actors as discoverable API Resources. It is a client-facing projection of generic Base Model Statements selected by the Knowledge root signature:

```
Knowledge : (ContextKind, InteractionKind, RoleKind, ActorKind)
```

Clients can browse available Contexts (Use Case definitions), inspect required Roles and possible Interactions, instantiate a new Interaction (Use Case instance), and inspect prior interaction evidence. API navigation state is explicit session state; it is not inferred from the order of requests or silently committed to the Base Model.

A request/response representation is translated at the API IO boundary into generic Base Model Context/Interaction Statements and a Base Model Message. The shared Augmentation pipeline then applies `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` across Data, Information, and Knowledge. Accepted changes return through the Orchestrator as Base Model Messages; datasource-facing N-Quads are emitted only when a datasource/export adapter requires RDF serialization.

The API may expose the following resource operations:

```
POST /contexts
POST /contexts/{context}
POST /contexts/{context}/interactions
POST /contexts/{context}/interactions/{interaction}
POST /resources/{resource}
```

The endpoint contract MUST distinguish a Context or Interaction definition, a possible Interaction, an invoked Interaction, an executed Interaction, and a committed state transition. A rendered representation or successful pattern match is not, by itself, authorization or execution.

### 9.5.1 Resource Representation and Navigational State {#9.5.1-resource-representation-and-navigational-state}

A rendered API Resource SHOULD carry its stable URI, representation version, current navigation Context, available child/related Resources, applicable Interactions, and provenance links. The navigation/session state is explicit and separate from authoritative Base Model state. Submitting a representation creates a Knowledge-pattern Base Model Message event that is validated and processed by the pipeline.

### 9.5.2 State / IO Functional Monadic Approach {#9.5.2-state-/-io-functional-monadic-approach}

API representation parsing and rendering SHOULD be pure transformations. Session/navigation state is carried explicitly; network calls, authentication/authorization, Base Model Message publication, and repository operations remain IO effects. The API MUST return the processing status and correlation identifier and MUST distinguish a candidate Interaction from an accepted or executed Interaction.

## 9.6 Dynamic API Endpoints Dynamic Frontend {#9.6-dynamic-api-endpoints-dynamic-frontend}

A dynamic frontend SHOULD use REST / HAL / conversational navigation to discover Knowledge Contexts, inspect Roles and Interactions, and instantiate or review current and previous Use Case executions. The frontend renders generic Base Model Resources selected by Knowledge root/child Statement patterns; it does not depend on an Activation-specific object model.

# 10\. Statements as pattern definitions {#10.-statements-as-pattern-definitions}

The Base Model uses the same reified CSPO `Statement` structure for source assertions, schema declarations, Kind definitions, layer patterns, hierarchical relationships, and accepted derivations. A Statement is therefore both a semantic occurrence and, when declared as a Type Definition Statement, a **pattern definition** for recognizing other Statements. No separate transformation engine is required: pattern semantics reside in the graph and are evaluated by the owning Augmentation service.

## 10.1 Purpose and scope {#10.1-purpose-and-scope}

Statement patterns provide the common declarative contract for classifying raw datasource Occurrences, interpreting layer-specific domain views, discovering Kinds, matching cross-source representations, and recognizing contextual behavior. Patterns are recursively represented as Base Model Statements and Kind Resources, so the grammar is inspectable, versionable, serializable, queryable, and provenance-linked using the same Base Model primitives as instance data.

A pattern definition does not assert that a matching instance exists. It specifies the structures that would qualify; a separate source or derived Statement provides the evidence of an instance.

## 10.2 Type Definition Statement structure {#10.2-type-definition-statement-structure}

A Type Definition Statement is an ordinary reified Statement with:

- a parent Occurrence / Context that identifies its place in a root or child pattern hierarchy;  
- Context, Subject, Predicate, and Object Occurrences that each point to a Kind Resource (a nonterminal) or a concrete Resource (a terminal);  
- role Kinds describing the CSPO position of each Occurrence;  
- optional child Statements defining required/optional descendants, cardinality, datatype, state, ordering, and contextual constraints;  
- an explicit pattern/version identity, status, and provenance.

The four layer roots are defined by their bootstrap Kind instances:

```
Data        : (ClassKind, InstanceKind, AttributeKind, ValueKind)
Information : (DimensionKind, FactKind, AxisKind, AxisValueKind)
Knowledge   : (ContextKind, InteractionKind, RoleKind, ActorKind)
```

The first Kind in each signature occupies C, the second S, the third P, and the fourth O. The root Kind instances extend the corresponding Base Model positional Kind families. The pattern's child Statements define the layer's more specific vocabulary and valid instance structures.

## 10.3 Nonterminals, terminals, and raw Statements {#10.3-nonterminals,-terminals,-and-raw-statements}

A Kind Resource used as the player of a pattern Occurrence is a nonterminal: a concrete Occurrence may conform if its player Resource and linked structure satisfy that Kind's definition. A concrete Resource used as a player is a terminal: it constrains the matching position to that Resource or a separately declared mapping. A pattern may mix nonterminals and terminals.

Raw datasource Statements are valid Base Model Statements even when their Occurrences have no assigned domain role Kind. Their CSPO position is known from the Statement links, but the more specific Data, Information, or Knowledge Kind is not yet known. The layer agent may match raw Occurrences structurally against its root/child patterns; `Augmentation::aggregate` assigns supported Kinds and records the resulting classification. A prior Aggregation result is simply another Base Model Statement/Occurrence input to subsequent matching and merge passes.

The distinction among assertion, pattern, and match is explicit:

| Item | Meaning | Authoritative status |
| :---- | :---- | :---- |
| Source Statement | A datasource assertion about Resources in a CSPO context. | Observed, with source provenance. |
| Type Definition Statement | A reusable pattern definition whose Occurrence players may be Kinds or terminals. | Declared/versioned schema or grammar data. |
| Pattern match | Bindings showing that an observed Statement satisfies all or part of a pattern. | Evidence; not a new source assertion. |
| Derived Statement | An accepted classification, correspondence, hierarchy, or contextual interpretation. | Inferred/accepted with derivation provenance. |

## 10.4 Pattern matching and Kind resolution {#10.4-pattern-matching-and-kind-resolution}

A match evaluates the complete pattern rather than a label or isolated triple. It compares:

1. CSPO slot positions and their Occurrence identities;  
2. each Occurrence's player Resource and optional role Kind;  
3. the occurrence context and parent-link hierarchy;  
4. child Statement patterns and required/optional descendants;  
5. declared cardinality, datatype, value, state, and contextual constraints;  
6. source mappings, ontology entailments, and provenance requirements.

The match result MUST be one of `exact`, `partial`, `no-match`, `ambiguous`, or `invalid`, with bindings and diagnostics. An unassigned role Kind is a resolvable gap, not an automatic mismatch, when the pattern permits classification from raw source evidence. An unresolved or ambiguous match MUST remain visible as candidate evidence.

Kind functional signatures remain useful as deterministic lookup descriptions. They express the permitted player/attribute/value relationships of a Kind, but do not imply totality or single-valuedness unless the pattern and shape constraints explicitly require it. A match may resolve an existing link; it does not create a new link unless the owning phase accepts and materializes that result.

## 10.5 Hierarchical patterns and parent relationship Kinds {#10.5-hierarchical-patterns-and-parent-relationship-kinds}

Pattern hierarchy is represented by parent-link Occurrences and hierarchical Type Definition Statements. The parent-link Occurrence identifies the parent Resource, references the child Occurrence as its context, and carries the hierarchical relationship Kind. Root relationship Kinds include `Containment`, `Composition`, `Ordering`, `Type`, and `State`; domain grammars may refine them.

Pattern matching may infer the appropriate parent relationship Kind from explicit source predicates, declared ontology property mappings, parent/child Kind signatures, context, and child Statement patterns. FCA, CPPE, and ML may rank candidate relationship Kinds when evidence is incomplete. Accepted relationship typing requires a unique supported result under the configured policy. Ambiguous candidates are retained with provenance and do not overwrite the parent link or child identity.

Recursive traversal MUST be bounded by the declared pattern hierarchy, maximum depth, cycle policy, and cardinality constraints. Cycles or repeated parent paths are reported as graph conditions, not traversed without limit.

## 10.6 Statement patterns across the Augmentation phases {#10.6-statement-patterns-across-the-augmentation-phases}

The three phases are applied to Data, Information, and Knowledge pattern families. They are cross-cutting operations rather than a one-to-one mapping between phase and domain:

| Phase | Pattern-driven operation | Example result |
| :---- | :---- | :---- |
| Aggregation — Classification | Match recurring raw Statement/Occurrence structures to root and child Kinds; group compatible players, attributes, and values; assign accepted role Kinds. | A product's observed attributes support a `ProductInstanceKind` or `PriceAttributeKind`. |
| Alignment — Clustering | Match State and Representation structures across Resources/sources; compare equivalent, compatible, subsumed, or translated patterns; materialize accepted correspondences. | Two differently represented product-price Facts are linked as a validated correspondence. |
| Activation — Regression | Match contextual State/Interaction patterns and estimate verbs, tendencies, or available content-type/state actions from prior Data and Information evidence. | A seasonal context supports a candidate “price tends to rise” Interaction. |

Each phase records its input Base Model version, matched pattern paths, evidence, result status, and derivation. The phase that owns a result is responsible for its acceptance rules and any graph mutation. Pattern recognition alone does not imply that an external action ran or that a predicted state became authoritative.

## 10.7 Validation, provenance, and truth maintenance {#10.7-validation,-provenance,-and-truth-maintenance}

A candidate match or derivation MUST retain:

- source Statement and Occurrence URIs;  
- the root and child Type Definition Statement URIs and versions;  
- exact CSPO and parent-link bindings;  
- schema, mapping, SHACL/ShEx, and reasoner versions where applicable;  
- inference method and evidence references (including FCA/CPPE/ML model versions);  
- assertion status (`observed`, `candidate`, `inferred`, `validated`, `accepted`, `retracted`, or `committed`);  
- timestamp, producer, derivation ID, and Base Model version.

If a source assertion or pattern is retracted or revised, dependent Kind assignments and derived Statements MUST be recomputed or retracted according to their recorded derivation graph. The system MUST retain the distinction between a candidate, a validated inference, an accepted graph update, and an externally committed action.

## 10.8 Errors, ambiguity, and incremental recomputation {#10.8-errors,-ambiguity,-and-incremental-recomputation}

Malformed Base Model structures fail structural validation. Valid structures that match no pattern remain unclassified and available for later grammar evolution. Partial matches identify missing fields or child Statements. Ambiguous matches retain all supported alternatives and the evidence distinguishing them. Invalid matches identify violated constraints. None of these outcomes silently rewrites the source Statement.

Incremental recomputation is driven by changed Resource, Occurrence, Statement, parent-link, Kind declaration, pattern, or schema dependencies. The service re-evaluates the affected pattern paths and publishes changed results through Base Model Messages. Repeated processing of the same graph/pattern versions MUST be idempotent.

# 11\. Formal Concept Analysis (FCA) Component {#11.-formal-concept-analysis-(fca)-component}

## 11.1 Purpose {#11.1-purpose}

FCA is an inference technique for discovering shared attributes, formal concepts, Kinds, and relational schemas from observed Base Model structures. It operates over incidence relations derived from reified Statements.

FCA is integrated into production-candidate discovery and functional merge to discover common semantic structures and generalizations. It operates over generic deserialized Base Model Statement/Occurrence values as well as the Base Model graph: generic Base Model `Statement` objects supply layer-specific CSPO Occurrence views without flattening away their Base Model identities or production bindings.

FCA is a supporting inference mechanism, not an independent semantic authority.

## 11.2 Complementary formal contexts {#11.2-complementary-formal-contexts}

The model defines three complementary perspectives:

| FCA context | FCA objects | FCA attributes | Interpretation |
| :---- | :---- | :---- | :---- |
| Subject-as-context | Statement Predicates | Statement Objects | Relationships and values associated with a Subject. |
| Predicate-as-context | Statement Subjects | Statement Objects | Subject/object patterns associated with a Predicate. |
| Object-as-context | Statement Subjects | Statement Predicates | Relationships through which an Object participates. |

For a selected context, FCA computes formal concepts consisting of an extent and intent. These concepts can provide evidence for candidate Kinds or relational schema productions.

## 11.3 Schema inference workflow {#11.3-schema-inference-workflow}

1. Select a Resource or predicate/context perspective.  
2. Construct the formal context from observed Statements.  
3. Compute the concept lattice.  
4. Identify extents/intents and recurring patterns;  
5. map candidate concepts to Kinds or production structures;  
6. validate against existing grammar constraints and source evidence;  
7. materialize accepted schema/Kind Statements with provenance.

For example, repeated `worksOn` Statements may support a candidate `DeveloperWorksOnProject` relational schema with Developer and Project domain/range Kinds. The candidate is not automatically authoritative; it must be validated and versioned.

## 11.4 Incremental FCA and safeguards {#11.4-incremental-fca-and-safeguards}

The implementation SHOULD support incremental lattice updates where practical. It MUST record the input snapshot and algorithm/version used.

FCA identifies formal commonality; it does not independently establish identity, causality, business meaning, or authorization. FCA-derived concepts are evidence for semantic inference, not a substitute for validation.

## 11.5 Formal context {#11.5-formal-context}

An FCA formal context is a triple:

\[ K \= (G, M, I) \]

where:

- (G) is the set of objects;  
- (M) is the set of attributes;  
- (I) is the incidence relation between objects and attributes.

An incidence pair ((g,m)\\in I) records that object (g) exhibits attribute (m). In the Base Model, each incidence may be represented by a reified Statement linking the selected FCA object to the selected FCA attribute. Objects may include Resources, Resource Occurrences, Statements, hierarchical structures, and production occurrences. Attributes may include Kinds, ContextKinds, dimensions, hierarchical relationships, production participation, and semantic constraints.

For example:

```
AliceWorksOnIncidence:
  ContextOccurrence(player=DeveloperProjectFCAContext,
                    role=FCAContextKind)
  SubjectOccurrence(player=:Alice, role=FCAObjectKind)
  PredicateOccurrence(player=:hasAttribute, role=IncidencePredicateKind)
  ObjectOccurrence(player=:worksOn, role=FCAAttributeKind)

BobWorksOnIncidence:
  ContextOccurrence(player=DeveloperProjectFCAContext,
                    role=FCAContextKind)
  SubjectOccurrence(player=:Bob, role=FCAObjectKind)
  PredicateOccurrence(player=:hasAttribute, role=IncidencePredicateKind)
  ObjectOccurrence(player=:worksOn, role=FCAAttributeKind)
```

The shared `DeveloperProjectFCAContext` anchors the selected perspective. Each incidence Statement MUST retain the source Statement and snapshot from which the incidence was derived.

## 11.6 Formal concepts {#11.6-formal-concepts}

A formal concept is a pair:

\[ (A, B) \]

where:

- (A\\subseteq G) is the **extent**, the set of objects sharing the selected attributes;  
- (B\\subseteq M) is the **intent**, the maximal common attribute set for those objects.

The resulting concept lattice can reveal semantic generalizations and specializations, candidate Kinds and productions, attribute implications, structural similarities, and schema correspondences. A concept is evidence for semantic induction, not an authoritative business classification until validated through the relevant Kind definition Statements and Statement-pattern matching Type Definition Statement patterns.

FCA can also support relational schema materialization. For a Predicate-as-Context such as `:worksOn`, the FCA objects are the observed Statement Subjects and the FCA attributes are the observed Statement Objects. A concept with extent `{dev1, dev2}` and intent `{projA, projB}` can support a candidate schema such as:

```
:DeveloperWorksOnProject a rdfs:Class, :RelationalSchema ;
    :hasDomain :Developer ;
    :hasRange :Project .
```

The result is a candidate upper concept / relational schema; it MUST retain its incidence evidence, source snapshot, FCA algorithm version, and validation status.

## 11.7 FCA-driven grammar induction {#11.7-fca-driven-grammar-induction}

FCA supports:

1. Candidate nonterminal discovery.  
2. Production generalization.  
3. Production specialization.  
4. Attribute discovery.  
5. Schema comparison.  
6. Structural redundancy detection.  
7. Missing constraint discovery.

Inferred productions must be validated before publication. For a layer-specific result, FCA proposes Kind/production candidates from the relevant Base Model Statement and Occurrence incidence structures. An accepted production is represented as a hierarchical Type Definition Statement whose positional Occurrences reference the corresponding Kind Resources as nonterminals. The accepted production is registered as Base Model instance data, while the FCA concept and its incidence evidence remain linked provenance.

## 11.8 FCA-driven merge {#11.8-fca-driven-merge}

During merge, FCA can:

1. Construct a formal context from existing and incoming structures.  
2. Compute relevant concepts.  
3. Identify common semantic attributes.  
4. Suggest generalizations or specializations.  
5. Supply candidate unifications.  
6. Contribute evidence to semantic derivation.

FCA does not directly overwrite or merge source Statements. It contributes candidate derivations to the Merge stream for the owning Data, Information, or Knowledge service agent. An accepted production or derivation is represented as a hierarchical Base Model Statement, linked to the appropriate root Kind pattern, and validated before publication.

## 11.9 Incremental FCA {#11.9-incremental-fca}

The implementation should update affected incidence relationships and concepts incrementally as new Statements arrive.

# 12\. Contextual Prime Product Embeddings (CPPE) Component {#12.-contextual-prime-product-embeddings-(cppe)-component}

## 12.1 Purpose {#12.1-purpose}

CPPE is a deterministic numerical indexing and comparison proposal based on assigning prime identifiers to Resources and calculating products that encode selected occurrence contexts. It supports candidate filtering and contextual comparison during Kind resolution, grammar recognition, Alignment, and Activation. It is an auxiliary index over the semantic graph, not a replacement for the graph, FCA, or matching against the declared Statement patterns.

Each Resource MAY be assigned a unique prime ID by the Registry / Index services. The embedding profile MUST specify which related Resources, Occurrences, CSPO positions, ContextKinds, and hierarchy axes contribute to each calculation. CPPE indexes may be attached to generic Base Model `Statement` objects records through stable Statement/Occurrence URIs; they MUST NOT replace those typed objects or their inherited Base Model links. Numeric matches remain candidate evidence and MUST be checked against the actual Statements and grammar.

## 12.2 Prime identifiers and Resource embeddings {#12.2-prime-identifiers-and-resource-embeddings}

Let (\\mathbb{P}) be the set of unique prime IDs assigned to Resource URIs. The Registry assigns an identifier function:

\[ \\operatorname{id}: Resource \\rightarrow \\mathbb{P} \]

A Resource's singleton embedding is its prime ID; a contextual embedding accumulates selected related Resource embeddings. For a Resource occurrence whose profile includes attributes and values, the proposal is:

\[ \\operatorname{emb}(r,o) \= \\operatorname{id}(r) \\times \\prod\_{a\\in Attributes(o)}\\operatorname{id}(a) \\times \\prod\_{v\\in Values(o)}\\operatorname{id}(v) \]

For a triadic occurrence ((c,o,a)), where (c) is Context, (o) is Object, and (a) is Attribute, the Prime Product Rule is:

\[ \\operatorname{emb}(c,o,a) \= \\operatorname{emb}(c)\\times\\operatorname{emb}(o)\\times\\operatorname{emb}(a) \]

Because each factor is a prime or a product of primes, the Fundamental Theorem of Arithmetic gives a unique prime factorization for each resulting integer. The selected profile determines which semantic factors are encoded; the product alone does not encode omitted graph structure.

For example, the `:worksFor` context may represent the set of Employees associated with an employer:

\[ \\operatorname{CPPE}(Google, worksFor) \= \\operatorname{id}(Alice)\\times\\operatorname{id}(Bob)\\times\\cdots \]

More generally, for context (C):

\[ CV(x,C) \= (c\_1,c\_2,\\ldots,c\_n) \]

where the components are the selected contextual dimensions for (x) under (C). The representation may be symbolic, relational, numerical, sparse, or hybrid, but MUST retain references to the semantic evidence from which it was calculated.

## 12.3 Relational Context Vectors and schema archetypes {#12.3-relational-context-vectors-and-schema-archetypes}

For a reified Statement, the proposed Relational Context Vector (RCV) is:

\[ RCV(statement) \= (S,P,O) \]

Each component is calculated from one of the three complementary FCA perspectives:

\[ \\begin{aligned} S &= calculateCPPE(statement.subject, SubjectAsContext)\\ P &= calculateCPPE(statement.predicate, PredicateAsContext)\\ O &= calculateCPPE(statement.object, ObjectAsContext) \\end{aligned} \]

- **S — Subject Context Embedding:** captures the selected predicate/object structure associated with the Subject.  
- **P — Predicate Context Embedding:** captures the selected subject/object pairs associated with the Predicate.  
- **O — Object Context Embedding:** captures the selected subject/predicate structure associated with the Object.

An implementation MAY cache the three components in a record such as `RCV(BigInteger s, BigInteger p, BigInteger o)`. Each cached value MUST be keyed by the graph snapshot and embedding-profile version.

An **Instance RCV** is calculated for a concrete Instance Definition Statement, such as `stmt_123: (:Alice, :worksOn, :Orion)`. A **Schema RCV (archetype)** summarizes the signatures of the instance Statements recognized by a Type Definition Statement / Kind production. Component-wise least common multiples are proposed:

\[ \\begin{aligned} S\_{schema} &= LCM(S\_1,S\_2,\\ldots,S\_n)\\ P\_{schema} &= LCM(P\_1,P\_2,\\ldots,P\_n)\\ O\_{schema} &= LCM(O\_1,O\_2,\\ldots,O\_n) \\end{aligned} \]

The resulting vector (RCV\_{schema}=(S\_{schema},P\_{schema},O\_{schema})) is the numerical archetype. The Index Service links it to the Type Definition Statement; each instance signature is linked to its matched Statement and the Kind resolutions that justified the match.

## 12.4 CPPE operators {#12.4-cppe-operators}

The original algebra proposes four complementary operators:

**Contains — contextual / subgraph filtering**

\[ x\\in Context(C)\\iff \\operatorname{emb}(x)\\bmod\\operatorname{id}(C)=0 \]

The test selects candidate objects whose embedding is divisible by the Context identifier. It may be implemented with integer remainder / modulo operations. The actual graph membership MUST still be checked when correctness or authorization depends on it.

**Intersection — Aggregation / commonality**

\[ Type(x,y)=gcd(\\operatorname{emb}(x),\\operatorname{emb}(y)) \]

The GCD extracts common prime factors and can suggest shared FCA attributes, contexts, or candidate type structure. It does not, by itself, prove equivalence or determine a unique semantic Kind.

**Axis Shift — Alignment / reprojection**

\[ Shift(x,A)=\\operatorname{emb}(x)\\times \\frac{\\operatorname{id}(NewContext)}{\\operatorname{id}(OldContext)} \]

The ratio re-projects a candidate embedding from an old Context / axis to a new one. The source and target Context / Axis Statements and ContextKinds MUST be retained; the ratio alone does not establish a valid mapping. The implementation MUST define exact integer arithmetic and divisibility conditions for this operation.

**Composition — n-ary / relational combination**

Composition combines selected participant and role signatures by multiplication. The corresponding Composition parent Statement and role Statements remain the authoritative semantic representation; the numeric product is a candidate index only.

## 12.5 Instance checking and subsumption {#12.5-instance-checking-and-subsumption}

The proposal checks whether an Instance RCV divides the corresponding Schema RCV component-wise:

\[ \\begin{aligned} isS &= (S\_{schema}\\bmod S\_{instance})=0\\ isP &= (P\_{schema}\\bmod P\_{instance})=0\\ isO &= (O\_{schema}\\bmod O\_{instance})=0\\ isInstanceOf &= isS\\land isP\\land isO \\end{aligned} \]

Equivalently, the instance components are factors of their corresponding schema components. This is a high-speed candidate check for Type Definition Statement matching; Statement-pattern matching MUST still resolve the production's Kind nonterminals and validate the concrete CSPO positions, ContextKind, constraints, and provenance.

## 12.6 Property-chain composition {#12.6-property-chain-composition}

The source proposal defines a composition operator for a property chain such as:

\[ (:Developer)-\[:worksOn\]-\>(:Project),\\quad (:Project)-\[:usesLanguage\]-\>(:Language) \\Rightarrow (:Developer)-\[:knowsLanguage\]-\>(:Language) \]

For two RCVs, the proposed operator is:

\[ compose(RCV\_1,RCV\_2) \]

with components stated as:

\[ \\begin{aligned} S\_{inferred} &= RCV\_1.s\\times RCV\_2.o\\ O\_{inferred} &= RCV\_1.s\\times RCV\_2.o\\ P\_{inferred} &= RCV\_1.p\\times RCV\_2.p \\end{aligned} \]

The source proposal specifies the same product for (S\_{inferred}) and (O\_{inferred}). It is retained here rather than silently changed; this equality is a design point that MUST be reviewed and validated before implementation.

For the corresponding schema archetypes:

\[ \\begin{aligned} RCV\_{worksOn} &= (S\_{wo},P\_{wo},O\_{wo})\\ RCV\_{usesLanguage} &= (S\_{ul},P\_{ul},O\_{ul})\\ S\_{kl} &= S\_{wo}\\times O\_{ul}\\ P\_{kl} &= P\_{wo}\\times P\_{ul}\\ O\_{kl} &= S\_{wo}\\times O\_{ul}\\ RCV\_{knowsLanguage} &= (S\_{kl},P\_{kl},O\_{kl}) \\end{aligned} \]

At query time, the Index Service retrieves the two source Instance RCVs, calculates `RCV_hypothetical = compose(RCV1, RCV2)`, retrieves `RCV_knowsLanguage_schema`, and applies `isInstanceOf`. A successful numeric test is candidate evidence only; the Statement patterns match both source Type Definition Statement paths and resolves the shared `:Orion` Resource and existing Kind / ContextKind links; any new link or Statement requires `Augmentation::align` materialization.

## 12.7 Graph pipeline algebra and stream actions {#12.7-graph-pipeline-algebra-and-stream-actions}

The CPPE proposal uses prime products to support stream filtering and comparison. The operators below express the intended algebra; implementation details MUST preserve the graph evidence and the exact embedding profile.

**Algebraic definitions and Prime Product Rule**

Let (\\mathbb{P}) be the set of unique Prime IDs assigned to Resource URIs. For a ContextPoint (x), (id(x)\\in\\mathbb{P}) is its singleton identity and (emb(x)) is its cumulative embedding. For a triadic occurrence:

\[ emb(c,o,a)=emb(c)\\times emb(o)\\times emb(a) \]

**A. Contains operator (subgraph filtering)**

To test whether an object belongs to Context (C) or possesses Attribute (A):

\[ x\\in Context(C)\\iff emb(x)\\bmod id(C)=0 \]

A reactive implementation may filter a stream using the equivalent remainder test:

```java
objectStream.filter(obj ->
    obj.getPrimeIDEmbedding().remainder(accountingID).equals(BigInteger.ZERO));
```

**B. Intersection operator (Aggregation)**

\[ Type(x,y)=gcd(emb(x),emb(y)) \]

The GCD of two embeddings represents their shared factors / attributes / contexts. A running GCD over selected SPO signatures may suggest the most specific common supertype; the candidate Kind must be checked against FCA concepts and Kind definition Statements.

**C. Axis Shift operator (Alignment)**

\[ Shift(x,A)=emb(x)\\times\\frac{id(NewContext)}{id(OldContext)} \]

The shift re-projects an object from an old axis to a new axis. The Information layer must retain both Axis Statements, their ContextKinds, and the matching evidence.

**Aggregation stage — algebraic type inference**

For all ContextPoints (x) sharing an attribute (a), the original stream-stage formula calculates a product of the participating object IDs:

\[ P\_a=\\prod\_{x\\in Objects(a)}id(x) \]

The accompanying candidate-membership description also refers to divisibility by the product of the selected attribute Prime IDs. Representing an attribute set (A), that test is:

\[ P\_A=\\prod\_{a\\in A}id(a),\\qquad emb(x)\\bmod P\_A=0 \]

The implementation MUST specify whether a given calculation is multiplying the IDs of objects sharing an attribute or the IDs of the attributes themselves; those are different products and MUST NOT be conflated. A candidate type membership test is:

\[ emb(x)\\bmod P\_A=0 \]

The original proposal describes this as an (O(1)) modulo lookup instead of an (O(N)) graph search. This is a target for benchmarking, not a guaranteed complexity bound: BigInteger operand size, factor growth, indexing, and updates affect actual cost.

**Alignment stage — vector / prime-space prediction**

For two objects (O\_1) and (O\_2), the proposed prime ratio is:

\[ d=\\frac{emb(O\_1)}{emb(O\_2)} \]

If the same ratio is observed for another pair ((O\_3,O\_4)), that shared ratio may suggest an analogy between their contexts (for example, CEO : Company A :: Principal : School B). The system MUST validate the corresponding ontology, Axis Statements, and ContextKinds before accepting an alignment.

**Activation stage — state-transition product**

The source proposal defines a transition signature as:

\[ Transition=emb(Prev)\\otimes emb(Next) \]

The Occurrence / interaction processing may also combine an actor and role signature:

\[ emb(Actor,Role)=id(Actor)\\times id(Role) \]

A match against a pre-calculated success pattern may trigger an Activation candidate (such as a webhook or UI transition). The meaning of (\\otimes), the success-pattern construction, authorization, and state commit conditions MUST be explicitly defined and validated; a numeric match alone MUST NOT execute a business operation.

## 12.8 Numerical querying and traversal {#12.8-numerical-querying-and-traversal}

Numerical properties may be used to prioritize graph queries:

- **Find by relational role:** find candidate Statements whose instance RCV Subject component divides the Subject component of a Developer schema RCV.  
- **Traversal by numerical similarity:** starting from Statement (A) with RCV (RCV\_A), rank candidate Statement (B) by (gcd(emb(B),emb(A))).

These are retrieval and ranking shortcuts. The returned Statements, their direct parent links, ContextKinds, and provenance remain the semantic source of truth.

## 12.9 Role and constraints {#12.9-role-and-constraints}

CPPE SHOULD be used as an index and candidate-selection / evidence mechanism alongside explicit graph and pattern validation. Its inputs and results MUST retain references to the relevant Base Model Statements and the exact Occurrence/Kind bindings used to calculate the embedding. It MUST NOT be treated as the sole proof of semantic equivalence or correctness.

Prime products can grow rapidly. Actual cost depends on operand size, factor growth, index strategy, and update frequency; Constant-time lookup claims MUST NOT be assumed. Implementations MUST document bounds, caching, arbitrary-precision arithmetic, snapshot consistency, collision / identifier-migration handling, and profile versioning. The unique factorization property applies only to a stable, injective assignment of distinct primes to Resource identities; changing the Registry mapping invalidates affected embeddings.

Any CPPE inference formula used for property chains, analogy, or state transitions MUST be formally specified and tested before it can materialize authoritative Statements. Each numeric result MUST retain a graph-level explanation, profile version, source snapshot, and the exact input Statement and hierarchy references.

## 12.10 FCA and CPPE cooperation {#12.10-fca-and-cppe-cooperation}

FCA discovers recurring attribute structures and generalizations. CPPE evaluates contextual patterns and relational compatibility. Matching against the declared Statement patterns consumes their candidate evidence together with hierarchical Type Definition Statement patterns and parsed Kind signatures; the owning layer process decides materialization.

Neither FCA nor CPPE independently commits a semantic merge. FCA discovers concept structure from incidence data; CPPE provides deterministic contextual signatures and candidate filtering. A combined result MUST preserve which evidence came from FCA, CPPE, exact graph matching, ontology axioms, or probabilistic models.

**Layer contribution:** Aggregation uses prime identifiers and contextual signatures to index candidate type / state patterns; Alignment uses Contains, Intersection, Axis Shift, and ratio comparison to prioritize ontology and dimensional matches; Activation uses Composition and transition signatures to find candidate role / state-flow patterns. In every case, hierarchical Statements remain the explanation and semantic record, while CPPE remains an auxiliary index.

# 13\. Machine Learning (ML) Component {#13.-machine-learning-(ml)-component}

The ML component provides optional statistical inference for the Data, Information, and Knowledge layers. It consumes graph-derived features and produces scored candidate classifications, clusters, correspondences, and state-flow estimates. The component is advisory: the layer's upper grammar, Statement-pattern matching and layer-process validation, provenance rules, and authorization policies determine whether a prediction is materialized.

## 13.1 Purpose {#13.1-purpose}

ML complements deterministic Statement patterns, FCA, and CPPE processing where the evidence is incomplete, noisy, probabilistic, or too large for exhaustive rule-based comparison. It MUST expose the model, feature, training-data, and inference versions used for each prediction. An ML result MUST NOT be treated as an observed fact or proof of identity, causality, or authorization.

## 13.2 Graph-derived features and training evidence {#13.2-graph-derived-features-and-training-evidence}

Feature extraction MAY use Resource and Occurrence properties; the typed CSPO links of generic Base Model `Statement` objects; their positional role Kinds; Kind declarations and type/state hierarchies; hierarchical parent links and ContextKinds; shared parent Statement occurrence collections; explicit ordering and PCN history; dimensional Facts, Axes, and Values; FCA concept memberships; CPPE contextual signatures; source quality and provenance; and previously validated outcomes. Every feature set MUST retain the source Statement URI, domain-view identifier, root/child pattern version, and exact Occurrence/Kind bindings from which it was derived.

Training labels MUST be traceable to an approved source, reviewed outcome, or validated derivation. Predicted values, unverified candidates, and derived data MUST NOT silently become ground-truth labels. Training and evaluation splits SHOULD account for source, entity, and time boundaries to reduce leakage. Sensitive source attributes MUST be governed by the applicable data policy and SHOULD be excluded unless their use is explicitly authorized.

## 13.3 Layer-specific ML responsibilities {#13.3-layer-specific-ml-responsibilities}

### 13.3.1 Aggregation — classification {#13.3.1-aggregation-—-classification}

Classification models propose Resource class, SubjectKind, PredicateKind, ObjectKind, ContextKind, type, and state assignments from observed Occurrence patterns, attributes, values, and hierarchy evidence. The Statement patterns match each candidate against the active hierarchical Kind-definition Type Definition Statements; `Augmentation::aggregate` decides whether a supported Kind grouping is accepted. The output may enrich candidate Kind resolution; it does not rewrite the source assertion.

### 13.3.2 Alignment — clustering {#13.3.2-alignment-—-clustering}

Clustering models group candidate-equivalent Resources, Kinds, schemas, and dimensional structures across sources. They may propose ontology matches, links, completion candidates, and dimensional order groupings. Each candidate is evaluated against the relevant Fact hierarchy: the Fact's direct Context reference identifies its dimensional scope, and its ContextRole identifies the axis / ordering relationship. Cluster membership is not identity; identity consolidation requires an explicit resolution policy and supporting evidence.

### 13.3.3 Activation — regression {#13.3.3-activation-—-regression}

Regression models estimate outcomes or transition likelihoods from interaction context, participating actors and roles, n-ary composition Statements, state history, and PCN evidence. They may propose role relationships, state-flow values, or candidate interaction outcomes. An estimate remains a prediction until validated; it MUST NOT be represented as an executed interaction or committed state change without execution evidence and authorization.

## 13.4 Runtime and implementation option: Apache Spark {#13.4-runtime-and-implementation-option:-apache-spark}

The ML component SHOULD expose a technology-neutral inference and training interface. **Apache Spark with MLlib is an optional implementation candidate** when data volume, distributed feature preparation, or batch/stream processing warrants a cluster runtime. It is not a Base Model requirement and MUST NOT be imposed on deployments whose workload is adequately served by a local or alternative ML runtime.

A Spark-backed implementation may provide distributed feature extraction, training, model evaluation, batch scoring, and streaming inference. Model artifacts and feature definitions MUST be versioned independently from the semantic grammar; an adapter maps prediction outputs to candidate Base Model evidence without making Spark-specific structures part of the CSPO model.

## 13.5 Model governance and semantic materialization {#13.5-model-governance-and-semantic-materialization}

Every prediction MUST retain the model/version, feature schema/version, training-data reference or snapshot, inference time, confidence or uncertainty information, and source Statement / hierarchy references. The system SHOULD monitor drift, calibration, false-positive rates, and layer-specific acceptance outcomes.

The acceptance path is: ML prediction → candidate Base Model Statement or Kind assignment (generic Base Model Statement instances) → Statement-pattern matching Type Definition Statement patterns and positional Kind/ContextKind validation → owning service-agent view update → layer policy decision → accepted derived Statement, if approved. Rejected and unresolved predictions remain auditable evidence and MUST NOT be silently discarded. ML MUST NOT bypass the Orchestrator's versioning, provenance, idempotency, or commit boundaries.

# 14\. Eclipse RDF4J triple store, ontology, and retrieval implementation {#14.-eclipse-rdf4j-triple-store,-ontology,-and-retrieval-implementation}

The Base Model MUST be persisted in an RDF triple/quad store. The specified implementation is **Eclipse RDF4J**, using Rio for N-Quads parsing/writing, Repository / RepositoryConnection for transactional storage and SPARQL access, and SAIL for storage composition, configured RDFS inference, validation, and logical views. N-Quads is the canonical serialization for datasource snapshots/deltas and Base Model repository exports; internal layer-agent communication uses Base Model Message encoding.

## 14.1 Repository topology and ownership {#14.1-repository-topology-and-ownership}

The runtime MUST expose a canonical Base Model repository and logical query/view endpoints for the three domain layers:

| Repository / view | Schema and pattern data | Responsibility |
| :---- | :---- | :---- |
| `augmentationRepository` | Base Model ontology, primitive Kind families, validation shapes, and Base Model pattern definitions. | Canonical persistence of source and accepted Base Model Statements, Resource/Occurrence/Kind identities, and provenance. |
| `dataRepository` | Data root/child Kind patterns and Data ontology terms. | Query view of Statements matching Class, Instance, Attribute, and Value signatures. |
| `informationRepository` | Information root/child Kind patterns and Information ontology terms. | Query view of Statements matching Dimension, Fact, Axis, and AxisValue signatures. |
| `knowledgeRepository` | Knowledge root/child Kind patterns and Knowledge ontology terms. | Query view of Statements matching Context, Interaction, Role, and Actor signatures. |

The Data, Information, and Knowledge repositories are logical views over the same Base Model identity space. They MUST NOT define specialized Statement or Occurrence subclasses, independent Resource identities, or competing canonical graphs. A layer view MAY cache matching Statement URIs, pattern bindings, indexes, derivations, or query results, but every semantic object remains the generic Base Model `Resource`, `Occurrence`, `Statement`, or `Kind`. Derived metadata MAY be held in versioned named graphs, provided it retains explicit links to its source and pattern Statements.

The four logical Repository objects MAY share a common SAIL backing store when the view implementation supports it. Otherwise, layer caches or projections MUST remain provenance-linked and consistent with the canonical Base Model repository. The implementation MUST document its physical topology, namespace/context ownership, schema bindings, transaction boundaries, and cache invalidation rules. RepositoryConnection objects are acquired per operation/thread and closed deterministically.

A representative setup is:

```java
Repository augmentationRepository = new SailRepository(baseModelSail);
Repository dataRepository        = new SailRepository(new LayerViewSail(baseModelSail, dataPatternBinding));
Repository informationRepository = new SailRepository(new LayerViewSail(baseModelSail, informationPatternBinding));
Repository knowledgeRepository   = new SailRepository(new LayerViewSail(baseModelSail, knowledgePatternBinding));
```

This is an architectural scaffold. Shared backing SAIL initialization and shutdown MUST have one owner; separate backing stores require an explicit synchronized projection of the same Base Model identities.

## 14.2 Base Model ontology and layer root schemas {#14.2-base-model-ontology-and-layer-root-schemas}

The Base Model ontology MUST define the primitive classes and properties described in Section 3.1.1. At minimum, it declares `Resource`, `Occurrence`, `Statement`, and `Kind`, their subclass relationships, the four CSPO properties, occurrence `player`, `occurrenceContext`, `role`, and `parent`, stable identity rules, and provenance/status vocabulary. It also declares the positional Kind families `ContextKind`, `SubjectKind`, `PredicateKind`, and `ObjectKind` and the layer bootstrap Kind resources.

Each layer has a versioned RDFS/OWL vocabulary and a root Type Definition Statement pattern. The signatures are:

| Logical layer | Root Type Definition Statement | C Kind | S Kind | P Kind | O Kind |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Data | `Data : (ClassKind, InstanceKind, AttributeKind, ValueKind)` | `ClassKind` | `InstanceKind` | `AttributeKind` | `ValueKind` |
| Information | `Information : (DimensionKind, FactKind, AxisKind, AxisValueKind)` | `DimensionKind` | `FactKind` | `AxisKind` | `AxisValueKind` |
| Knowledge | `Knowledge : (ContextKind, InteractionKind, RoleKind, ActorKind)` | `ContextKind` | `InteractionKind` | `RoleKind` | `ActorKind` |

The four Kind Resources for each layer are bootstrap Kind instances extending the corresponding Base Model positional Kind families. A layer's definition Statements and child pattern Statements are composed from these bootstrap roots and are persisted as Base Model instance data. Their URIs and versions are stable and discoverable through the registry; they are not Java class names or specialized object-model types.

RDFS SHOULD express declared class/property hierarchies, domains, ranges, and subproperties. OWL MAY express supported equivalence, disjointness, inverse properties, property chains, restrictions, and other ontology axioms. The implementation MUST state its supported OWL profile, reasoner, and inference configuration. Schema reasoning MAY expose declared ontology consequences, but it MUST NOT be treated as automatic assignment of a layer-specific Kind to a raw Occurrence. Such Kind classification remains an Aggregation result validated against the root and child Statement patterns.

## 14.3 SAIL views, SHACL/ShEx validation, and SPARQL access {#14.3-sail-views,-shacl/shex-validation,-and-sparql-access}

A suitable layer SAIL view delegates to the canonical Base Model SAIL and uses a versioned root pattern binding to expose matching Statement URIs and their dependency closure. It does not deserialize records into specialized layer classes and does not materialize missing semantic links merely by being queried.

```java
interface LayerPatternBinding {
  URI layerId();
  String ontologyVersion();
  String rootPatternVersion();
  Model ontologyAndPatternStatements();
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

- **Rio:** syntax parsing and serialization of RDF datasets, including N-Quads.  
- **Repository / RepositoryConnection:** graph storage, SPARQL queries, updates, and transactions.  
- **RDFS inferencer:** declared RDFS closure and schema-level class/property entailment.  
- **OWL-capable reasoner:** optional, explicitly configured OWL profile reasoning.  
- **ShaclSail:** normative graph-shape validation before a transaction is accepted.  
- **SPARQL evaluation / CONSTRUCT rules:** deterministic selection, traversal, and versioned inference-candidate generation.  
- **Layer pattern binding:** selects Statement streams matching a Data, Information, or Knowledge root Kind signature and its descendants.

SHACL shapes SHOULD validate complete Statement cardinalities, Occurrence/Resource/Kind references, allowed datatypes, parent-link constraints, provenance fields, and accepted status transitions. ShEx MAY supply an additional compact conformance schema for exchanged datasets or interoperability testing. A deployment MUST version its shape artifacts and MUST NOT allow SHACL and ShEx definitions to disagree without an explicit compatibility rule.

SPARQL `SELECT` queries retrieve the quad statements needed to reconstruct a semantic Statement and its Occurrences; `ASK` queries evaluate graph predicates; and `CONSTRUCT` queries MAY produce candidate entailment graphs. The candidate graph remains separate from accepted source/derived data until validation and the owning Augmentation phase commit it. Example layer selection is conceptually:

```
SELECT DISTINCT ?statement
WHERE {
  GRAPH ?contextOccurrence {
    ?statement <urn:bm:context> ?contextOccurrence ;
               <urn:bm:subject> ?subjectOccurrence ;
               <urn:bm:predicate> ?predicateOccurrence ;
               <urn:bm:object> ?objectOccurrence .
    ?subjectOccurrence <urn:bm:role> ?expectedSubjectKind .
    ?predicateOccurrence <urn:bm:role> ?expectedPredicateKind .
    ?objectOccurrence <urn:bm:role> ?expectedObjectKind .
  }
}
```

The query is illustrative: root pattern evaluation must also inspect the Context role, child Statement patterns, terminal Resource values, parent hierarchy, and any configured constraints. For raw Statements with unassigned roles, the layer can retrieve candidates by structural/CSPO dependencies and let Aggregation determine whether a Kind assignment is supported.

The implementation MUST distinguish ontology/schema inference, graph-shape validation, Statement-pattern matching, FCA/CPPE/ML evidence, and accepted Augmentation changes. Storing OWL axioms is not equivalent to executing a reasoner; passing SHACL is not proof of domain meaning; and returning a SPARQL query result is not a graph mutation.

## 14.4 N-Quads serialization, Statement retrieval, and merge lifecycle {#14.4-n-quads-serialization,-statement-retrieval,-and-merge-lifecycle}

**Datasource ingress.** RDF4J Rio reads the datasource N-Quads dataset and returns quad records. The Orchestrator validates graph-name C semantics, stable URI identity, namespace and version metadata, and source provenance before storing the records transactionally in `augmentationRepository`.

**Base Model hydration and retrieval.** The deserializer groups quad records by URI-identified semantic Statement Resources, resolves CSPO Occurrences, player Resources, optional role Kinds, parent links, and provenance, and hydrates generic `BaseModelObjectModel` instances. An unresolved URI or absent role Kind is retained explicitly; the deserializer MUST NOT guess a domain Kind or create a missing link. Retrieval through SPARQL/RepositoryConnection returns the same generic Base Model objects after the required URI links have been resolved.

**Layer selection and merge.** The Data, Information, and Knowledge agents receive Base Model Message streams of generic Statement instances selected by their root and descendant Kind patterns. Each agent may process statements with unassigned role Kinds, and it may process Statements enriched by earlier Aggregation runs. Its only semantic processing lifecycle is Merge, where the relevant functions `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` operate over the layer's matching data and shared Resource/Occurrence dependencies. FCA, CPPE, ML, RDFS/OWL entailments, SPARQL rules, and SHACL/ShEx constraints contribute evidence or validation; the phase's acceptance policy determines which result is materialized.

**Accepted serialization and publication.** An accepted change is represented as ordinary Base Model Statements, Occurrences, Kind links, and provenance. The Orchestrator serializes the updated Base Model through the same deterministic N-Quads profile, validates the candidate dataset, applies it in a Repository transaction, and publishes versioned Base Model Messages to dependent layer agents and N-Quads deltas to any datasource/export adapter. This replaces layer-level Apply/Fold/Unfold operations: layers do not own N-Quads serialization or a second object model.

Round-trip equivalence requires stable semantic Statement, Resource, Occurrence, Kind, and Context graph-name URIs; preserved literal datatypes; preserved parent/hierarchy links; and preserved status/provenance. Record ordering MUST NOT encode semantics. A layer root (`Data`, `Information`, or `Knowledge`) MUST NOT replace the Base Model primitive CSPO projection; its root Kinds and pattern Statements remain linked semantic data within the common graph.

## 14.5 Transactions, provenance, and governing invariants {#14.5-transactions,-provenance,-and-governing-invariants}

All RDF4J repository writes MUST use explicit transaction boundaries for multi-statement updates. A failed parse, shape validation, ontology/pattern version check, merge, or serialization MUST roll back the authoritative transaction or leave a clearly marked uncommitted candidate delta. Repository connections are scoped to the operation/thread and closed deterministically. Source ingestion, pattern registration, inference-candidate storage, accepted derived Statement publication, and downstream message delivery MUST be idempotent with respect to stable Statement URIs and source/message identifiers.

The implementation MUST preserve:

- one canonical Base Model identity space and one generic Resource / Occurrence / Statement / Kind object model;  
- Data, Information, and Knowledge as pattern-selected instance-data views, not specialized semantic object models;  
- layer root bootstrap Kinds and child Type Definition Statements as versioned Base Model data;  
- N-Quads graph-name semantics: graph name \= concrete Context Occurrence URI, with Context role Kind represented separately;  
- unassigned role Kinds on raw datasource Occurrences until an Augmentation phase accepts a classification;  
- same-player Resource identity across multiple independent Occurrences and layer views;  
- explicit parent-link Occurrences and relationship Kinds for hierarchy;  
- separation of source, pattern-definition, inferred, candidate, accepted, retracted, and committed Statements;  
- RDFS/OWL schema inference, SHACL/ShEx validation, SPARQL retrieval, Statement-pattern matching, and Augmentation merge as distinct responsibilities;  
- transactional updates, provenance, pattern/ontology versions, derivation links, and replayable message delivery;  
- datasource N-Quads serialization at the Orchestrator boundary and Base Model Message streams between the Orchestrator and layer agents.

RDF4J implementation references: [Repository API](https://rdf4j.org/documentation/programming/repository/), [SAIL API](https://rdf4j.org/documentation/reference/sail/), [Repository and SAIL configuration](https://rdf4j.org/documentation/reference/configuration/), and [Rio parsing/writing](https://rdf4j.org/documentation/programming/rio/).