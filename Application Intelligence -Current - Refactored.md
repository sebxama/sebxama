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

[3.1.1 Base Object Model N-Quads Serialization](#3.1.1-base-object-model-n-quads-serialization)

[3.1.2 Resources](#3.1.2-resources)

[3.1.3 Occurrences](#3.1.3-occurrences)

[3.1.4 Context, Subject, Predicate, Object Resources](#3.1.4-context,-subject,-predicate,-object-resources)

[3.1.4.1 Context](#3.1.4.1-context)

[3.1.4.2 Subject](#3.1.4.2-subject)

[3.1.4.3 Predicate](#3.1.4.3-predicate)

[3.1.4.4 Object](#3.1.4.4-object)

[3.2 Statements](#3.2-statements)

[3.2.1 Instance Definition Statements Interpretation](#3.2.1-instance-definition-statements-interpretation)

[3.2.2 Statements as Kinded Resource Occurrences Interpretation](#3.2.2-statements-as-kinded-resource-occurrences-interpretation)

[3.2.3 Statements Hierarchical Interpretation](#3.2.3-statements-hierarchical-interpretation)

[3.2.4 Type Definition Statements Interpretation](#3.2.4-type-definition-statements-interpretation)

[3.2.5 Statements Reification](#3.2.5-statements-reification)

[3.2.6 Hierarchical Kinded Resource Occurrence Statements and Contextual Axes](#3.2.6-hierarchical-kinded-resource-occurrence-statements-and-contextual-axes)

[3.2.6.1 Purpose](#3.2.6.1-purpose)

[3.2.6.2 Hierarchical structure](#3.2.6.2-hierarchical-structure)

[3.2.6.3 ContextKind inference from SPO occurrence roles](#3.2.6.3-contextkind-inference-from-spo-occurrence-roles)

[3.2.6.4 Upper hierarchy axes](#3.2.6.4-upper-hierarchy-axes)

[3.2.6.4.1 Containment](#3.2.6.4.1-containment)

[3.2.6.4.2 Ordering](#3.2.6.4.2-ordering)

[3.2.6.4.3 Composition and n-ary relationship roles](#3.2.6.4.3-composition-and-n-ary-relationship-roles)

[3.2.6.4.4 Type hierarchy](#3.2.6.4.4-type-hierarchy)

[3.2.6.4.5 State hierarchy](#3.2.6.4.5-state-hierarchy)

[3.2.6.5 Aggregation of Statements sharing a parent Occurrence](#3.2.6.5-aggregation-of-statements-sharing-a-parent-occurrence)

[3.2.6.6 Statements as Occurrences of the same Resource](#3.2.6.6-statements-as-occurrences-of-the-same-resource)

[3.2.6.7 Previous, Current, and Next (PCN) traversal](#3.2.6.7-previous,-current,-and-next-\(pcn\)-traversal)

[3.2.6.8 Evidence-bounded hierarchy induction](#3.2.6.8-evidence-bounded-hierarchy-induction)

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

[3.8 Kinds as Grammatical and Functional Entities](#3.8-kinds-as-grammatical-and-functional-entities)

[5\. Application Intelligence: Augmentation pipeline](#5.-application-intelligence:-augmentation-pipeline)

[5.1 Three layers](#5.1-three-layers)

[5.1.1 Unified Underlying Base Model](#5.1.1-unified-underlying-base-model)

[5.1.2 Streaming Agents Augmentation Pipeline](#5.1.2-streaming-agents-augmentation-pipeline)

[5.2 Layers Apply, Fold, Merge, and Unfold](#5.2-layers-apply,-fold,-merge,-and-unfold)

[5.3 Resource activation and functional State / IO](#5.3-resource-activation-and-functional-state-/-io)

[5.3.1 Functional State IO](#5.3.1-functional-state-io)

[5.3.1.1 Homoiconic Approach](#5.3.1.1-homoiconic-approach)

[5.4 Layer-specific Root Definition Statements and Object Models](#5.4-layer-specific-root-definition-statements-and-object-models)

[5.4.1 Data (Aggregation) Type Definition Statements](#5.4.1-data-\(aggregation\)-type-definition-statements)

[5.4.1.1 Aggregation Object Model](#5.4.1.1-aggregation-object-model)

[5.4.1.2 Aggregation N-Quads Serialization](#5.4.1.2-aggregation-n-quads-serialization)

[5.4.2 Information (Alignment) Type Definition Statements](#5.4.2-information-\(alignment\)-type-definition-statements)

[5.4.2.1 Alignment Object Model](#5.4.2.1-alignment-object-model)

[5.4.2.2 Alignment N-Quads Serialization](#5.4.2.2-alignment-n-quads-serialization)

[5.4.3 Knowledge (Activation) Type Definition Statements](#5.4.3-knowledge-\(activation\)-type-definition-statements)

[5.4.3.1 Activation N-Quads Serialization](#5.4.3.1-activation-n-quads-serialization)

[5.4.3.2 Activation Object Model](#5.4.3.2-activation-object-model)

[5.5 Augmentation Layers Agents](#5.5-augmentation-layers-agents)

[5.5.1 Augmentation Orchestrator Service Agent](#5.5.1-augmentation-orchestrator-service-agent)

[5.5.2 Data Layer Service Agent](#5.5.2-data-layer-service-agent)

[5.5.2.1 Data Layer Apply](#5.5.2.1-data-layer-apply)

[5.5.2.2 Data Layer Fold](#5.5.2.2-data-layer-fold)

[5.5.2.3 Data Layer Merge](#5.5.2.3-data-layer-merge)

[5.5.2.4 Data Layer Unfold](#5.5.2.4-data-layer-unfold)

[5.5.3 Information Layer Service Agent](#5.5.3-information-layer-service-agent)

[5.5.3.1 Information Layer Apply](#5.5.3.1-information-layer-apply)

[5.5.3.2 Information Layer Fold](#5.5.3.2-information-layer-fold)

[5.5.3.3 Information Layer Merge](#5.5.3.3-information-layer-merge)

[5.5.3.4 Information Layer Unfold](#5.5.3.4-information-layer-unfold)

[5.5.4 Knowledge Layer Service Agent](#5.5.4-knowledge-layer-service-agent)

[5.5.4.1 Knowledge Layer Apply](#5.5.4.1-knowledge-layer-apply)

[5.5.4.2 Knowledge Layer Fold](#5.5.4.2-knowledge-layer-fold)

[5.5.4.3 Knowledge Layer Merge](#5.5.4.3-knowledge-layer-merge)

[5.5.4.4 Knowledge Layer Unfold](#5.5.4.4-knowledge-layer-unfold)

[5.5.5 Helper Services](#5.5.5-helper-services)

[5.5.5.1 Registry Service](#5.5.5.1-registry-service)

[5.5.5.2 Naming Service](#5.5.5.2-naming-service)

[5.5.5.3 Index Service](#5.5.5.3-index-service)

[5.5.6 Cross-layer component collaboration](#5.5.6-cross-layer-component-collaboration)

[6\. Messaging and streaming infrastructure](#6.-messaging-and-streaming-infrastructure)

[6.1 Messaging model](#6.1-messaging-model)

[6.2 Stream topics and agents](#6.2-stream-topics-and-agents)

[6.3 Reliability requirements](#6.3-reliability-requirements)

[6.4 Messaging Pipeline](#6.4-messaging-pipeline)

[6.4.1 Base Model Messages Format Representation](#6.4.1-base-model-messages-format-representation)

[7\. Functional Merge Components Approaches](#7.-functional-merge-components-approaches)

[7.1 Functional Transformation Engine component-driven functional merge](#7.1-functional-transformation-engine-component-driven-functional-merge)

[7.1.1 Inputs and outputs](#7.1.1-inputs-and-outputs)

[7.2 FCA component-driven functional merge](#7.2-fca-component-driven-functional-merge)

[7.2.1 Inputs and outputs](#7.2.1-inputs-and-outputs)

[7.3 CPPE component-driven functional merge](#7.3-cppe-component-driven-functional-merge)

[7.3.1 Inputs and outputs](#7.3.1-inputs-and-outputs)

[7.4 ML component-driven functional merge](#7.4-ml-component-driven-functional-merge)

[7.4.1 Inputs and outputs](#7.4.1-inputs-and-outputs)

[7.5 Layer/component collaboration](#7.5-layer/component-collaboration)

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

[10\. Functional Transformation Engine](#10.-functional-transformation-engine)

[10.1 Purpose and scope](#10.1-purpose-and-scope)

[10.2 Type Definition Statement-driven transformation model](#10.2-type-definition-statement-driven-transformation-model)

[10.3 Parsed Statement and Occurrence matching](#10.3-parsed-statement-and-occurrence-matching)

[10.4 Kind functional signature resolution](#10.4-kind-functional-signature-resolution)

[10.5 Hierarchical production traversal and bounded transformations](#10.5-hierarchical-production-traversal-and-bounded-transformations)

[10.6 Aggregate process support: Kinds Aggregation across all domain models](#10.6-aggregate-process-support:-kinds-aggregation-across-all-domain-models)

[10.7 Align process support: matching, completion, and materialization across all domain models](#10.7-align-process-support:-matching,-completion,-and-materialization-across-all-domain-models)

[10.8 Activate process support: Context and Interaction aggregation across all domain models](#10.8-activate-process-support:-context-and-interaction-aggregation-across-all-domain-models)

[10.9 Parsing, serialization, persistence, and retrieval boundaries](#10.9-parsing,-serialization,-persistence,-and-retrieval-boundaries)

[10.10 Parsed object-model runtime contract](#10.10-parsed-object-model-runtime-contract)

[10.11 Provenance, reproducibility, and truth maintenance](#10.11-provenance,-reproducibility,-and-truth-maintenance)

[10.12 Errors, ambiguity, and incremental recomputation](#10.12-errors,-ambiguity,-and-incremental-recomputation)

[10.13 Core FTE responsibilities](#10.13-core-fte-responsibilities)

[10.14 Governing invariants](#10.14-governing-invariants)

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

[14\. Eclipse RDF4J triple store and SAIL implementation](#14.-eclipse-rdf4j-triple-store-and-sail-implementation)

[14.1 Repository topology and ownership](#14.1-repository-topology-and-ownership)

[14.2 RDFS / OWL schema artifacts](#14.2-rdfs-/-owl-schema-artifacts)

[14.3 Shared-model SAIL view and object-model adapters](#14.3-shared-model-sail-view-and-object-model-adapters)

[14.4 Fold, Merge, and Unfold repository lifecycle](#14.4-fold,-merge,-and-unfold-repository-lifecycle)

[14.5 Transactions, provenance, and invariants](#14.5-transactions,-provenance,-and-invariants)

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
- hierarchical Type Definition Statement vocabularies, controlled production-candidate induction, and Functional Transformation Engine pattern matching over deserialized object models;  
- Data, Information, and Knowledge augmentation views (retaining Aggregation, Alignment, and Activation as the existing typed model / repository identifiers);  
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

This document describes a semantic RDF-based data integration and intelligence framework with three **domain layers**: the **Data layer** (`Class`, `Instance`, `Attribute`, `Value`; existing `AggregationObjectModel`), the **Information layer** (`Dimension`, `Fact`, `Axis`, `AxisValue`; existing `AlignmentObjectModel`), and the **Knowledge layer** (`Context`, `Interaction`, `Role`, `Actor`; existing `ActivationObjectModel`). These are domain-model views of one shared CSPO Base Model. Separately, three **cross-cutting Augmentation processes** operate over the complete set of domain models: `Augmentation::aggregate` performs Kinds Aggregation in every model; `Augmentation::align` performs matching, completion, and accepted materialization in every model; and `Augmentation::activate` aggregates Contexts and their current / possible Interactions using evidence from every model. The historic names Aggregation, Alignment, and Activation identify the existing typed models and repositories; they do not assign one process exclusively to one domain layer.

From raw source graph data in the form of RDF Statements, from any backend / datasource capable of being exported into an (RDF) graph, obtain an executable representation of the underlying models: integrated applications backends / datasources graph representations. Intra and inter integrated applications Use Cases will be discovered and exposed through an unified Contexts and Interactions API Facade.

The underlying integrated applications backends / datasources are kept in sync with this framework inferences and Context(s) Interaction(s) data and state flows and transforms. The integrated applications keep working, reflecting changes made via these integration mechanisms, while this framework behaves as an interaction integration “agent”, capable of viewing and exposing an unified integration view of all the underlying integrated applications for further development of inter / intra application integration use cases.

A unified integration facade is generated from the semantic Contexts and Interactions inferred over the integrated datasource graph. Resource views expose the resulting integrated state; Interaction endpoints expose executable Contexts and state transitions; and each facade operation remains connected to the underlying Statements, Rules and application resources from which it was inferred.

The integrated facade is not a canonical CRUD API generated from a merged database schema. It is a semantic interaction facade generated from inferred Resources, Kinds, Relationships, Contexts, Roles, Actors and Interactions. Resource views provide unified read access, while Activation provides contextual operations whose execution may span multiple underlying applications.

This can be regarded as “reverse engineering” of business applications rendering them in an executable semantic model, which can run in parallel with original business applications, thus providing means for outlining potential inter-applications integration use cases.

### 1.5.1 Infer Intra and Inter Application Use Cases {#1.5.1-infer-intra-and-inter-application-use-cases}

* **Data domain view**: Raw RDF graph Statements are deserialized into the Data object model, whose `Class`, `Instance`, `Attribute`, and `Value` positions describe source-level entities, structures, and properties. This view contributes schema and occurrence evidence to all three Augmentation processes. For example, repeated `(:dev1, :worksOn, :projA)` patterns may support a DeveloperWorksOnProject class/Kind pattern.  
    
* **Information domain view**: `Dimension`, `Fact`, `Axis`, and `AxisValue` organize dimensional facts, cross-source relationships, and Previous / Current / Next (PCN) state networks. This view contributes dimensional and correspondence evidence to all three Augmentation processes.  
    
* **Knowledge domain view**: `Context`, `Interaction`, `Role`, and `Actor` represent DCI contexts, behavior definitions, possible/current interactions, participants, and execution evidence. This view contributes behavioral and participation evidence to all three Augmentation processes while preserving the distinction between a possible Interaction and an authorized or executed one.  
    
* **Cross-cutting process application**: `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` each traverse and update the Data, Information, and Knowledge object models. Their responsibilities are process-based, not a one-to-one mapping to the three domain layers. `aggregate` performs Kinds Aggregation; `align` performs matching, completion, and accepted materialization; and `activate` aggregates Contexts and their current / possible Interactions.  
    
* The framework infers Use Case types by modeling them as Contexts and Roles.  
    
* The framework infers Use Case executions by modeling them as Interactions and Actors.  
    
* By utilizing FCA / CPPE (deterministic), Machine Learning and LLMs, the system can estimate or infer state transitions and interaction outcomes directly from contextual information.  
    
* Using Information layer Dimensional Features, the framework infers types and instances of state transition networks (Previous, Current, Next) based on events, enabling the system to recognize structural hierarchies and contextual behaviors.  
    
* Through FCA (Formal Concept Analysis)  and CPPE, the framework infers relational schemas and upper-level ontology structures from observed statement patterns, providing the semantic vocabulary for roles and interactions.

### 1.5.2 Features Exposing the Unified Systems Facade {#1.5.2-features-exposing-the-unified-systems-facade}

* **Augmentation and domain models**: The Orchestrator holds the shared Base Model representation. Data, Information, and Knowledge adapters hydrate and serialize their respective typed views over that common graph. A shared Merge coordinator applies all three Augmentation processes—`aggregate`, `align`, and `activate`—to the composite model state and returns accepted changes for Unfold into the common Base Model representation.  
* **Dynamic Contexts and Interactions API**: A HAL-like / Representational (Conversation) State Transfer (REST) discoverable API layer that renders user interfaces and execution boundaries directly over activated knowledge statements. It exposes both system states (nouns/properties) and role behaviors (verbs) to represent interactive workflows dynamically. The framework exposes HAL-like or REST discoverable behavior APIs over activated knowledge statements, rendering message-driven interfaces for context interaction instances and role executions.  
* **Reactive Stream Augmentation Pipeline**: An asynchronous messaging pipeline operating across Data, Information, and Knowledge layers by a shared Augmentation topic (blackboard) that processes source data through fold, merge and unfold stream operations. This keeps underlying backends in sync with inferred context and state changes while exposing a unified integration view.  
* **Model Context Protocol (MCP) Binding**: An interface layer that exposes discovered domain resources, alignment tools, and executable DCI interactions as context-aware tool endpoints for external AI agents and LLMs. This feature exposes the discovered semantic resources, contexts, and executable interactions as discoverable tool interfaces, allowing external AI agents and LLMs to dynamically inspect and trigger behaviors exposed by the unified API.  
* **Distributed DID Registry and Endpoint Discovery**: A W3C Decentralized Identifier (DID) and DID Document registry layer that manages global resource identities, tracks data provenance, and advertises system service capabilities across administrative boundaries. DIDs establish cross-boundary identity and act as a distributed semantic registry, allowing the framework to advertise semantic business capabilities, synchronize graph states, and discover service endpoints across independently managed data sources.  
* **CPPE Numerical Index and Query Engine**: A deterministic arithmetic indexing and candidate-query mechanism that uses Contextual Prime Product Embeddings for subgraph candidate filtering (via prime divisibility / remainder), common-factor comparison, and type-pattern screening. These operations can prioritize graph candidates but do not guarantee constant-time execution, replace graph or grammar validation, or independently establish type subsumption. A candidate state-transition signature may trigger further evaluation of a declared activation pattern; it does not itself authorize or execute the activation.  
* **Type Definition Statements and Functional Transformations:** The system represents layer productions as hierarchical Type Definition Statements rooted at the Data, Information, and Knowledge layer definitions. The Functional Transformation Engine matches already-deserialized Statement / Occurrence objects against those patterns and resolves existing links through parsed Kind functional signatures. The three Augmentation processes are orthogonal to the three domain layers: each process traverses Data, Information, and Knowledge. Neither RDF parsing nor object hydration performs semantic inference.  
* **RDF, RDFS, OWL, and SPARQL:** These standardized graph infrastructures guarantee universal interoperability, allowing the facade to ingest, match, and query raw data streams from any legacy backend capable of exporting an RDF graph. Augmentation Base Model state and Aggregation, Alignment and Activation domain views are persisted and retrieved through the four Eclipse RDF4J Repository instances specified in Topic 14, with reads / writes wrapped into a functional monadic State / IO boundary.

Intra- and inter-application use cases emerge from the combined Data, Information, and Knowledge domain models. None of the three Augmentation processes belongs exclusively to one of those models.

The architecture separates **domain structure** from **operations**:

| Domain model | Four-position vocabulary | What the view represents |
| :---- | :---- | :---- |
| Data | `Class`, `Instance`, `Attribute`, `Value` | Source entities, structural types, properties, values, and their Kind definitions. |
| Information | `Dimension`, `Fact`, `Axis`, `AxisValue` | Dimensional facts, contextual axes, cross-source correspondences, and state networks. |
| Knowledge | `Context`, `Interaction`, `Role`, `Actor` | DCI contexts, behavioral definitions and occurrences, participation, and execution state. |

The same three processes are then applied to the complete set of these domain models:

| Augmentation process | Applied to Data | Applied to Information | Applied to Knowledge |
| :---- | :---- | :---- | :---- |
| `Augmentation::aggregate` | Aggregate the Data model's positional Kinds. | Aggregate the Information model's positional Kinds. | Aggregate the Knowledge model's positional Kinds. |
| `Augmentation::align` | Match, complete, and materialize supported Data-model links. | Match, complete, and materialize supported Information-model links. | Match, complete, and materialize supported Knowledge-model links. |
| `Augmentation::activate` | Contribute Data-model context, state, and participant evidence to Context / Interaction aggregation. | Contribute dimensional facts, axes, state, and participant evidence to Context / Interaction aggregation. | Aggregate Knowledge-model Contexts and current / possible Interactions, Roles, and Actors. |

`Augmentation::aggregate` is Kinds Aggregation across all three models; `Augmentation::align` is matching, completion, and accepted materialization across all three models; `Augmentation::activate` is Context and current / possible Interaction aggregation across all three models. The Functional Transformation Engine (FTE) assists each process by matching hydrated objects against the corresponding layer root Type Definition Statements and resolving already-existing links through parsed Kind functional signatures.

**Fold:** RDF4J Rio parses N-Quads; the Base Model deserializer hydrates the common Base Model object graph; each domain-layer adapter projects that graph into its typed object model. No semantic derivation occurs during parsing or hydration.

**Merge:** The shared Merge coordinator applies `Augmentation::aggregate`, then `Augmentation::align`, then `Augmentation::activate` to the composite `LayerModels` value. Each call traverses Data, Information, and Knowledge. The FTE supplies TDS matches, existing-link resolutions, diagnostics, and bounded plans; the owning process controls model updates. Only Alignment materializes entailed new links / Statement occurrences.

**Unfold:** Each updated domain object model serializes back into the common Base Model N-Quads profile. The Orchestrator validates and publishes the shared representation for synchronization.

### 1.6 Central architectural principle {#1.6-central-architectural-principle}

The CSPO Base Model is both:

1. The semantic substrate being interpreted.  
2. The recursive representation of grammars, productions, recognitions, and derivations used to interpret it.

Each domain layer supplies a root Type Definition Statement and explicit hierarchical descendants over its deserialized domain-view model. Every Augmentation process traverses the relevant root hierarchies for all three layers; the layer TDS patterns govern matching, Kind-signature resolution, validation, and transformation planning without assigning a process to only one layer.

The Functional Transformation Engine (FTE) provides pure Type Definition Statement pattern matching and parsed Kind-signature resolution to the three Augmentation process functions.

### 1.7 Architectural flow {#1.7-architectural-flow}

The overall flow is:

1. Ingest source RDF and represent it as URI-identified Base Model Statements in the common N-Quads profile.  
2. Decode N-Quads with RDF4J Rio and deserialize the reification links into Base Model Resource, Occurrence, and Statement objects.  
3. Hydrate the Data, Information, and Knowledge typed object-model views while preserving shared URI identities.  
4. Select each layer's root Type Definition Statement and traverse its explicit hierarchical descendants.  
5. Match parsed Statement / Occurrence objects against those Type Definition Statement patterns and resolve existing links through parsed Kind functional signatures.  
6. Run `Augmentation::aggregate` to perform Kinds Aggregation across all three layer models.  
7. Run `Augmentation::align` to match, complete, validate, and materialize accepted links / Statement occurrences across all three layer models.  
8. Run `Augmentation::activate` to aggregate Contexts and current / possible Interactions across all three layer models, subject to authorization and execution policy.  
9. Serialize the resulting layer object-model views back into the shared Base Model RDF N-Quads representation and publish accepted deltas.  
10. Persist and publish provenance, versions, diagnostics, and replay metadata.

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
| Domain layer | One of the three typed object-model views (Data, Information, Knowledge) over the shared Base Model; it defines domain vocabulary, not an exclusive processing operation. |
| Augmentation process | One of the cross-cutting operations `aggregate`, `align`, or `activate`, each applied to the composite set of Data, Information, and Knowledge models. |
| Dimensional fact | An Information-layer representation of related Dimensions, Facts, Axes, AxisValues, and contextual facts. |
| Context | Both a CSPO position and, in the Activation model, a semantic boundary within which roles and interactions are interpreted. |
| Interaction | An executable or observed behavior in an Activation context. |
| Role / Actor | A role describes a participant's function in an Activation Context; an actor is a participant occurrence performing that role in an Activation Interaction. |

# 3\. Foundational CSPO semantic model {#3.-foundational-cspo-semantic-model}

The original Resource → Occurrence → Statement → Kind conceptual hierarchy remains foundational.

The engine distinguishes:

- Resource identity.  
- Resource Occurrence.  
- Statement identity and assertion.  
- Kind classification and semantic interpretation.

Resource Occurrences are important entry points from which candidate Kinds can be retrieved.

Kinds remain representable within the Base Model rather than existing exclusively as engine-specific or in-memory symbols.

## 3.1 Base entities {#3.1-base-entities}

The Augmentation Pipeline is responsible for a publish / subscribe event mechanism over the common Base Model entities and Statements. The Base Model is a semantic RDF dataset, and **N-Quads is its sole canonical interchange, persistence-export, and message-exchange representation**. Each N-Quads record contains the RDF terms in the standard order `subject predicate object graph .`; the graph term is optional in the general N-Quads syntax but REQUIRED by this CSPO profile. The profile maps the N-Quads subject, predicate, and object terms to the Statement's S, P, and O positions, and maps the fourth (graph-name) term to **C: the Context occurrence Resource** of the CSPO Statement being described. The graph term MUST be the URI of the concrete Occurrence referenced by `Statement.context`. The graph name identifies the Context occurrence itself, not its role Kind. For a layer Statement, the graph name is the URI of the particular Occurrence instance occupying the layer schema's Context position (a `Class`, `Dimension`, or `Context` Occurrence, as applicable), never the corresponding `ClassKind`, `DimensionKind`, or `ContextKind`. All quads describing the same reified Statement MUST use the same Context-occurrence URI as their graph name. A complete published Statement MUST have a resolvable Context occurrence Resource; an incomplete model hydration MAY retain an unresolved Context internally but MUST NOT emit a canonical N-Quads quad without the graph-name term. Record order, line layout, and iteration order MUST NOT be treated as semantic identity or ordering.

The Data, Information, and Knowledge domain layers consume Base Model messages, fold their reified CSPO Statements into their respective typed views, and unfold accepted model changes back into Base Model N-Quads Statements. During Merge, the three cross-cutting Augmentation processes operate over all three views; there is no one-process-per-layer assignment. Both the common Base Model and each layer's domain-view graph are represented as RDF and exchanged in N-Quads. A layer's vocabulary and upper grammar determine its domain semantics; N-Quads provides the common graph serialization mechanism.

The Base Model is the shared semantic integration representation. Layer graphs are accumulated domain views over it, not competing canonical models. Each layer MUST retain references to the Base Model Resources, Occurrences, Statements, and provenance from which a domain-view structure was derived.

The Base Object Model consists of the following classes:

```
class Resource
+ ID : URI
+ primeID : BigInteger
+ occurrences : Occurrence[]

class Occurrence extends Resource
+ player : Resource
+ occurrenceContext : Statement
+ role : Kind

class Statement extends Occurrence
+ Statement(id : URI, context : Occurrence, subject : Occurrence,
+           predicate : Occurrence, object : Occurrence)
+ context : Occurrence
+ subject : Occurrence
+ predicate : Occurrence
+ object : Occurrence

// Holds all a Resource’s Context Occurrences
class Context extends Resource

// Holds all a Resource’s Subject Occurrences
class Subject extends Resource

// Holds all a Resource’s Predicate Occurrences
class Predicate extends Resource

// Holds all a Resource’s Object Occurrences
class Object extends Resource

abstract class Kind<PlayerType extends Resource,
          AttributeType extends Resource,
          ValueType extends Resource> extends Resource
  List<P> players
  Map<P, List<A>> attributes
  Map<Pair<P, A>, List<V>> values
  List<Statement> kindStatements
+ getPlayers : PlayerType[]
+ getAttributes(player : PlayerType) : AttributeType[]
+ getValues(player : PlayerType, attribute : AttributeType) : ValueType[]
+ getKindStatements() : Statement[]
+ getOccurrences() : Occurrence[] // Occurring Statements

// Positional Kind families are generic over the layer-specific grammar types
// occupying their player, attribute, and value roles.
class ContextKind
    extends Kind<SubjectKind, PredicateKind, ObjectKind>

class SubjectKind
    extends Kind<Subject, Predicate, Object>

abstract class PredicateKind
    extends Kind<Predicate, Subject, Object>

abstract class ObjectKind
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

### 3.1.1 Base Object Model N-Quads Serialization {#3.1.1-base-object-model-n-quads-serialization}

The Base Object Model is persisted / read from the following Statement structures. They are ordinary URIs in N-Quad statements, not parsed model Statements. They are the bootstrap Statements used to populate and persist the Base Object Model.

Statement context position resources (URIs) define the Base Model entity type being serialized on each Statement. The Statements are occurrences of the Resources representing the entity type being defined. The following Resources must be available for bootstrapping:

```
Resource Resource : bm:Resource
Statement Resource : bm:Statement
Occurrence Resource : bm:Occurrence
Context Resource : bm:Context
Subject Resource : bm:Subject
Predicate Resource : bm:Predicate
Object Resource : bm:Object
Kind Resource : bm:Kind
ContextKind Resource : bm:ContextKind
SubjectKind Resource : bm:SubjectKind
PredicateKind Resource : bm:PredicateKind
ObjectKindResource : bm:ObjectKind
```

The Base Model deserializer recognizes serialized Statement resources and their explicit type assertions by URI and schema mapping (‘bm:Statement’ IRI, for example) and instantiate / aggregate / populate the corresponding base model entities instance types.

Referenced Statement types (IRIs) inside Statements (‘Occurrence’ in ‘Statement’, for example) must be resolved by the Statement instances IRIs obtained, for example, by the RDF Store available RDF\* Statement reification mechanisms.

The canonical message representation is N-Quads. Each record has the standard form `<subject> <predicate> <object> <graph> .`; in this CSPO profile the fourth term is C, the Context-position Occurrence URI. The graph term is not an extra CSPO predicate or a Kind URI:

```
Resource : (Resource, URI, primeID, Occurrence); // Multiple Statements per Resource Occurrences.
Statement : (Statement, Kind, Occurrence, Resource); // One Statement per Occurrence Kind position.
Kind : (Kind, playerResource, attributeResource, valueResource)
Occurrence : (Occurrence, playerResource, contextStatement, roleKind);
Context : (Context, Statement, Occurrence, Resource); // One Statement per Context Occurrence
Subject : (Subject, Statement, Occurrence, Resource); // One Statement per Subject Occurrence
Predicate : (Predicate, Statement, Occurrence, Resource); // One Statement per Predicate Occurrence
Object : (Object, Statement, Occurrence, Resource); // One Statement per Object Occurrence
ContextKind : (ContextKind, SubjectKind, PredicateKind, ObjectKind)
SubjectKind : (SubjectKind, Subject, Predicate, Object)
PredicateKind : (PredicateKind, Predicate, Subject, Object)
ObjectKind : (ObjectKind, Object, Predicate, Subject)
```

So, for example, a N-Quads serialized Statement representing a Resource would be:

```
(‘urn:base:resource#ID’, 7, reifiedParsedOccurrenceStatementURI, bm:Resource');
```

### 3.1.2 Resources {#3.1.2-resources}

Everything is a Resource identified by an URI, assigned a Prime Number ID, keeping track of its Occurrences and thus enabling the calculation of their CPPE (Prime Number Contextual Embedding) by means of the product of its Prime Number ID by the Prime Number IDs of the other Resources in their aggregated Occurrences contexts.

### 3.1.3 Occurrences {#3.1.3-occurrences}

Participation of a Resource in an Statement occurrence playing a given role Kind in a given occurrence context (Statement) CSPO role. Occurrence role Kinds are of their corresponding CSPO Kinds counterparts (ContextKind, SubjectKind, PredicateKind, ObjectKind) respectively.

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

A Statement is a reified CSPO occurrence whose Context, Subject, Predicate, and Object positions each reference an Occurrence. An ordinary Resource-backed Occurrence identifies its player Resource, its positional role Kind, and its occurring context Statement. Since Statement extends Occurrence and Resource, a Statement may be referenced directly as an Occurrence in another Statement's Context position, without an intermediate Occurrence `player` reference.

**Serialized records and parsed model objects are different levels.** A URI-identified *serialized Statement resource* is the RDF resource whose reification is encoded by one or more N-Quads records. An RDF4J `org.eclipse.rdf4j.model.Statement` is a single decoded RDF quad record (subject, predicate, object, and context); it is not, by itself, the complete semantic CSPO Statement. A parsed Base Model `Statement` or layer-specific `AggregationStatement`, `AlignmentStatement`, or `ActivationStatement` is an in-memory object assembled by the object-model deserializer from the serialized Statement resource, its linked Occurrences, player Resources, role Kinds, context, and provenance. It may represent several N-Quads records. The object instance is the parsed occurrence/model object; it is not the URI term in the file and not a single RDF4J quad. Serialization and deserialization MUST preserve this distinction and the stable URI identity connecting the two.

The model distinguishes the following Statement Interpretations: Instance Definition Statements (observed data), Type Definition Statements (patterns over Kinds and Resources), and Hierarchical Statements (Statements whose Context position directly references a parent Statement and identifies a hierarchy ContextKind). The model also regards Statements being Occurrences of other player Resources in their given role Kinds (Statements as Kinded Resource Occurrences). These interpretations describe semantic roles and may overlap where a Statement is both a type definition and hierarchical.

### 3.2.1 Instance Definition Statements Interpretation {#3.2.1-instance-definition-statements-interpretation}

An **Instance Definition Statement** is an observed or asserted CSPO fact whose Occurrence players are instance Resources rather than Kind Resources. Its four Occurrences are retained as raw semantic evidence for subsequent Aggregation. The Resource referenced by each Occurrence remains distinct from the Occurrence itself; its `occurrences` collection records the Resource's participation in statements and roles.

For example:

```
AliceWorksForAcmeStatement:
  ContextOccurrence(player=:HRContext, role=EmploymentContextKind)
  SubjectOccurrence(player=:Alice, role=PersonSubjectKind)
  PredicateOccurrence(player=:worksFor, role=EmploymentPredicateKind)
  ObjectOccurrence(player=:Acme, role=EmployerObjectKind)
```

The players `:Alice`, `:worksFor`, and `:Acme` are instance Resources. The role Kinds classify their participation; they are not the players. Aggregation groups these occurrences with other evidence about the same Resources and recurring CSPO patterns.

### 3.2.2 Statements as Kinded Resource Occurrences Interpretation {#3.2.2-statements-as-kinded-resource-occurrences-interpretation}

Being Statement a subclass of Occurrence, a Statement could represent the Occurrence of a player Resource in a given role Kind being itself the Statement Occurrence context.

This way, Statements about Resources in a given role could be asserted and aggregated regarding them as Occurrences of those Resources (Resource subclasses: Occurrences, Statements and Kinds).

The Statement as a Kinded Resource Occurrence Statement context is the Statement itself, the player is the Resource this Statement is about and the Statement as a Kinded Resource Occurrence Statement role Kind is the relationship between the Statement and the represented Resource (TODO).

### 3.2.3 Statements Hierarchical Interpretation {#3.2.3-statements-hierarchical-interpretation}

A **Hierarchical Statement** is a reified Statement interpretation whose Context position is played directly by its parent Occurrence object. Because `Statement` extends `Occurrence` and `Resource`, the parent Occurrence may be another Statement. The parent Occurrence could have any other Resource subtype (Resource, Occurrence, Statement, Kinds) as their player Resource and its role Kind is determined by the hierarchical relationship type between the Statement and its parent context Occurrence.

A Hierarchical Statement is a Kinded Resource Occurrence Statement. It’s an Statement (as Occurrence) about its player Resource (or Resource subclass) in its given Occurrence role Kind. As such, a Hierarchical Statement about the ‘Employee’ Kind Resource (‘Employee’ as the Statement as a Kinded Resource Occurrence Statement player Resource) may have a ‘Person’ Kind Occurrence as its hierarchical context parent Occurrence. The Statement as a Kinded Resource Occurrence Statement context is the Statement itself and the Statement as a Kinded Resource Occurrence Statement role Kind is the relationship between the Statement and the represented Resource (TODO).

The Context position and its hierarchy role are distinct:

- `Statement.context` identifies the parent / upper Occurrence directly. This Statement parent object is the Occurrence playing the Context position  
- `Statement.context.player` identifies the parent / upper Occurrence player Resource (or Resource subclass: Occurrence, Statement and Kinds types).  
- `Statement.context.role` identifies the hierarchy relation type for this child-to-parent membership, inferred as a `ContextKind` from the context occurring Statement's Subject, Predicate, and Object role Kinds. It is not a role assigned to or stored on the parent Statement itself.

The standard upper relationship axes are Composition, Containment, Ordering, Type, and State. A more specific inferred ContextKind (for example, `LocationContextKind`) is aligned to one of these upper axes. A hierarchical Statement may itself be a Type Definition Statement when its CSPO Occurrence players include one or more Kind Resources.

Several hierarchical Statements may reference the same parent Occurrence directly. Because each child Statement is itself an Occurrence, the parent Occurrence player Resource’s `occurrences` collection records those child Statement occurrences, preserving the set of assertions made within that context. Hierarchical relationships are represented by explicit Statement-to-Occurrence Statement context position links and ContextKinds, never by N-Quads record order or message arrival order.

All layers Statements schema should be aligned to be Hierarchical Statements and Kinded Resource Occurrences Statements (TODO).

### 3.2.4 Type Definition Statements Interpretation {#3.2.4-type-definition-statements-interpretation}

A **Type Definition Statement** is a Statement with at least one CSPO Occurrence whose `player` Resource is a Kind. It defines a reusable pattern for a set of Statements: a Kind player in a position is a nonterminal that must resolve through another Kind definition; an ordinary Resource player is a terminal or fixed semantic value. The positions and their Occurrence role Kinds determine the pattern signature.

A Type Definition Statement therefore defines a set of conforming Statements rather than asserting only one source fact. It may contain a mixture of Kind nonterminals and Resource terminals. A Statement with no Kind Resource as a CSPO Occurrence player is interpreted as an Instance Definition Statement; where a pattern contains both Kinds and terminals, it remains a Type Definition Statement.

For example, a production pattern may constrain the Subject and Object through Kinds while fixing the Predicate as a terminal Resource:

```
EmployeeWorksForEmployerProduction:
  Context = EmployeeKindDeclarationStatement
  ContextRole = KindDefinitionContextKind
  SubjectOccurrence(player=PersonSubjectKind, role=SubjectKind)
  PredicateOccurrence(player=:worksFor, role=PredicateKind)
  ObjectOccurrence(player=EmployerObjectKind, role=ObjectKind)
```

Here `PersonSubjectKind` and `EmployerObjectKind` are nonterminals; `:worksFor` is a terminal. Recognition resolves the Kind references against their definitions and checks the concrete instance occurrences against the resulting pattern.

**Materialization:**

Type Definition Statements patterns apply to Statements whose CSPO Occurrences roles (Kinds) match the Statement definition Kind Occurring CSPOs.

A Type Definition Statement defines a pattern of possible instantiable Statements. Kinds as Functional definitions determine which possible Statements are backed by actual model instance Occurrences. (TODO).

### 3.2.5 Statements Reification {#3.2.5-statements-reification}

A Statement is itself an Occurrence and Resource, so it can play a CSPO Occurrence role in another Statement or the player Resource role in another Occurrence. This is the basis for hierarchical Statements, Kind definition Statements, grammar productions, dimensional facts, and interaction definitions.

A Resource-backed CSPO Occurrence retains its player Resource, positional role Kind, and occurrence Context. `ContextKind`, `SubjectKind`, `PredicateKind`, and `ObjectKind` are Resources and can be referenced as players in schema or grammar positions. The player Kind and the positional role Kind are distinct properties: one identifies the referenced semantic symbol; the other identifies the position played in the containing Statement.

### 3.2.6 Hierarchical Kinded Resource Occurrence Statements and Contextual Axes {#3.2.6-hierarchical-kinded-resource-occurrence-statements-and-contextual-axes}

Hierarchical Statements, given the Kinded Resource Occurrence semantics, provide the common structural representation for grammar productions, parsed structures, Kind definitions, class aggregation, dimensional facts, and interaction models. A hierarchy is a graph of reified Statements connected by direct Context-position references to parent Occurrences and typed by ContextKinds; it is not assumed to be a single tree.

A Hierarchical Statement is a Kinded Resource Occurrence Statement. It’s an Statement (as Occurrence) about its player Resource (or Resource subclass) in its given Occurrence role Kind. As such, a Hierarchical Statement about the ‘Employee’ Kind Resource (‘Employee’ Kind as the Statement as a Kinded Resource Occurrence Statement player Resource) may have a ‘Person’ Kind Occurrence as its hierarchical context parent Occurrence. The Statement as a Kinded Resource Occurrence Statement context is the Statement itself and the Statement as a Kinded Resource Occurrence Statement role Kind is the relationship between the Statement and the represented Statement (as Occurrence) player Resource (TODO).

#### 3.2.6.1 Purpose {#3.2.6.1-purpose}

Hierarchical Statements express relationships among Statements while preserving their identity and provenance. The same mechanism supports containment, n-ary composition, ordering, type generalization, state classification, dimensional organization, and behavior structure. These relationship types are represented as inferred or declared ContextKinds aligned to a small set of upper hierarchy axes.

#### 3.2.6.2 Hierarchical structure {#3.2.6.2-hierarchical-structure}

A Statement extends Occurrence and Resource. It can therefore occupy another Statement's Context position directly. In a hierarchical Statement, `context` references the parent / upper Occurrence object itself;. `Occurrence.role` is the inferred or declared `ContextKind` identifying the hierarchy relationship.

The required contract is:

| Hierarchical Statement field | Meaning |
| :---- | :---- |
| `context` | Direct reference to the parent / alignment Occurrence. |
| `context.role` | The inferred or declared `ContextKind` identifying the hierarchy relationship type / axis. |
| `context.player.occurrences` | The collection of child Statement occurrences that directly reference the parent in their Context position. |

The parent Occurrence and relationship ContextKind are independent semantics. A ContextKind is not the parent.  The ContextKind is attached to the child's Context-position Occurrence membership.

A Statement's canonical CSPO structure has one Context position. Where one semantic Statement participates in more than one hierarchy, each additional membership is represented by an explicit hierarchical membership Occurrence. This permits many parents and many children without changing the identity of the underlying assertion or treating the graph as a tree by assumption.

#### 3.2.6.3 ContextKind inference from SPO occurrence roles {#3.2.6.3-contextkind-inference-from-spo-occurrence-roles}

During its all-layer traversal, `Augmentation::align` proposes a candidate hierarchical ContextKind from the parent’s occurring Statement's Subject, Predicate, and Object Occurrence role Kinds. The inference input is the ordered positional-role signature, not the player Resource labels alone. The candidate ContextKind describes the recurring relation expressed by that combination of typed roles.

For example, a Statement with `CitySubjectKind`, `PlacementPredicateKind`, and `CountryObjectKind` supports the candidate `LocationContextKind`. The inferred Kind is aligned under the upper `ContainmentContextKind` axis when the evidence indicates that the location assertion participates in a geographic containment hierarchy. The inference record MUST retain its contributing SPO role Kinds, supporting Statements, confidence/evidence, grammar version, and alternatives.

ContextKind candidate inference is evidence-driven work of the cross-cutting `Augmentation::align` process; it is not a side effect of N-Quads parsing or object hydration and is not restricted to one domain model. Similar role patterns may have different meanings in different parent contexts; the process MUST preserve ambiguity until context, Kind hierarchy, and validation constraints establish an acceptable interpretation. It MUST NOT infer a causal relationship from role co-occurrence alone.

#### 3.2.6.4 Upper hierarchy axes {#3.2.6.4-upper-hierarchy-axes}

Specific inferred ContextKinds MUST be aligned to an upper set of hierarchy relationship types. The initial upper axes are:

| Upper axis | Relationship represented | Typical use |
| :---- | :---- | :---- |
| **Composition** | An n-ary whole made from participants or parts that have distinct semantic roles. | Production constituents, role-bearing relationships, behavior structures. |
| **Containment** | An Occurrence or structure scopes, contains, aggregates, or owns another Statement. | Resource descriptions, nested facts, dimensions, aggregate membership. |
| **Ordering** | Explicit sequence, precedence, or previous/current/next relationship. | Ordered facts, event sequences, state flows, production order. |
| **Type** | Generalization, specialization, supertype, subtype, or production refinement. | Kind hierarchies and grammar specialization. |
| **State** | State classification, refinement, and state-to-state progression. | State hierarchies, lifecycle descriptions, behavior state models. |

An inferred ContextKind such as `LocationContextKind`, `EmploymentContextKind`, `ProductionMemberContextKind`, or `PreviousStateContextKind` is aligned to the appropriate upper axis. Alignment may be refined as evidence accumulates, but the chosen axis and the evidence for it MUST be explicit. Composition and Containment are related but not interchangeable: Composition identifies role-bearing parts of a whole; Containment identifies the contextual inclusion or scope relationship.

##### 3.2.6.4.1 Containment {#3.2.6.4.1-containment}

Containment expresses that a parent Occurrence scopes or contains child Statements. It establishes structural membership and recursive context, but does not imply ordering or causality. Containment is suitable for descriptions, aggregate membership, nested facts, dimensions, and context scoping.

##### 3.2.6.4.2 Ordering {#3.2.6.4.2-ordering}

Ordering expresses explicit sequence, precedence, or relative position. It MUST be represented by an Ordering ContextKind and sufficient position or predecessor/successor evidence. N-Quads record order, broker arrival time, and the order in which a collection happens to be returned are not semantic ordering.

##### 3.2.6.4.3 Composition and n-ary relationship roles {#3.2.6.4.3-composition-and-n-ary-relationship-roles}

Composition represents a whole made from multiple participants or parts, each playing a distinct role. Since a CSPO Statement has four positions, an n-ary relationship is represented by a parent composition Statement and one or more hierarchical role Statements. Each role Statement identifies the shared composition parent and a role-specific ContextKind; the participant and role semantics are represented by its remaining Occurrences.

This structure supports relations with more than one participant, role, or value without flattening the relationship into unrelated binary facts. Composition MUST preserve the identity of the whole, each participant, each role, and the evidence connecting them.

##### 3.2.6.4.4 Type hierarchy {#3.2.6.4.4-type-hierarchy}

Type hierarchy Statements express generalization and specialization among Kinds. They are hierarchical Type Definition Statements when their patterns contain Kind Resources as players. Attribute-set inclusion and shared Kind definition evidence may suggest a supertype/subtype relationship, but the direction MUST be materialized explicitly and versioned. A Kind's name alone is not evidence of inheritance.

##### 3.2.6.4.5 State hierarchy {#3.2.6.4.5-state-hierarchy}

State hierarchy Statements classify and refine states, and may also connect states through an explicit Ordering axis. State classification and state transition are distinct: a refinement such as `PermanentEmployee` under `EmployeeState` is not by itself a temporal transition. A transition requires an explicit behavior/event Statement and supporting execution or temporal provenance.

#### 3.2.6.5 Aggregation of Statements sharing a parent Occurrence {#3.2.6.5-aggregation-of-statements-sharing-a-parent-occurrence}

Hierarchical Statements at the same level of a given relationship may assert different facts against the same parent Context Occurrence. Each child Statement directly references that parent in its Context position. Because every child Statement is itself an Occurrence, the parent Occurrence (as Resource) `occurrences` collection contains those child Statement occurrences.

The parent Occurrence therefore acts as the identity anchor for the set of child assertions. Enumerating its relevant child Statement occurrences yields the Statements belonging to that hierarchy level. The `contextRole` of each child identifies the relationship axis / type; shared parent identity alone does not imply that all children have the same relation type. Consumers MUST filter or group by both parent Statement and ContextKind.

#### 3.2.6.6 Statements as Occurrences of the same Resource {#3.2.6.6-statements-as-occurrences-of-the-same-resource}

Being Statement a subclass of Occurrence, a Statement could represent the Occurrence of a player Resource in a given role Kind being itself the Occurrence context.

This way, Statements about Resources in a given role could be aggregated and regarded as Occurrences of those Resources (Resource subclasses: Occurrences, Statements and Kinds).

The Statement as a Kinded Resource Occurrence Statement context is the Statement itself, the player is the Resource this Statement is about and the Statement as a Kinded Resource Occurrence Statement role Kind is the relationship between the Statement and the represented Resource (TODO).

#### 3.2.6.7 Previous, Current, and Next (PCN) traversal {#3.2.6.7-previous,-current,-and-next-(pcn)-traversal}

The model MUST provide a Previous, Current, Next (PCN) traversal facility over explicitly defined hierarchical Ordering relationships. Given a current Statement, a hierarchy/context identifier, and an Ordering ContextKind, the facility returns the nearest supported previous and next Statements plus the current Statement. It MUST preserve branch information where the ordering is not linear.

A PCN result MUST be based on explicit predecessor/successor links or validated position attributes within the same ordered Context. It MUST NOT infer a transition from ingestion order. State transitions may use the same facility when a State hierarchy is linked to explicit Ordering / event Statements; the resulting traversal remains distinct from causal proof.

Conceptual operations are:

```
previous(currentStatement, contextStatement, orderingContextKind)
current(currentStatement)
next(currentStatement, contextStatement, orderingContextKind)
```

Each result carries the hierarchy Context Occurrence, ContextKind, position / edge evidence, and provenance so a caller can distinguish an absent neighbor from an unresolved or ambiguous neighbor.

**Enumerable (in context) objects models interface:**

Enumerate Statements aggregated by their Contexts:

Resources, Occurrences, Statements, Kinds interface / facility for obtaining its constituent Statements in an CSPO Context:

```
interface IEnumerable
+ enumerate(Resource, Resource, Resource, Resource)
```

#### 3.2.6.8 Evidence-bounded hierarchy induction {#3.2.6.8-evidence-bounded-hierarchy-induction}

The level of nesting and the number of parent/child memberships depend on available evidence. `Augmentation::align` SHOULD materialize only the hierarchy depth and relationship edges supported by observed Statements, recurring role signatures, explicit source links, and validated Type Definition Statements in any of the three domain models. Parser and deserializer operations MUST NOT create these links. It MUST retain partial structures and uncertain links rather than completing a tree by assumption.

A hierarchy may be a tree, DAG, or more general graph. The model MUST preserve cycles as detected anomalies or explicitly permitted recursive relationships; it MUST NOT silently flatten them or assume a finite tree. Structural similarity, shared ContextKinds, or prime-product similarity can propose edges but cannot independently establish identity or causality.

## 3.3 Resource and occurrence semantics {#3.3-resource-and-occurrence-semantics}

An Occurrence represents participation in a Statement, including the occurrence context, CSPO position or role Kind, and provenance. A Resource-backed Occurrence identifies the participating Resource through `player`. When an Occurrence itself participates in a hierarchical Context position, its Occurrence identity is the direct reference and a separate `player` indirection is not used.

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

For each Kind family, aggregation groups compatible players by shared attribute Kinds (type aggregation) and groups compatible attribute occurrences by shared values (state aggregation). Candidate matches may be supported by FCA, CPPE, and ML, but a Kind or state is materialized only under the applicable FTE Type Definition Statement patterns and validation policy. The process preserves observed, inferred, and unresolved values separately.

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

### 3.8 Kinds as Grammatical and Functional Entities {#3.8-kinds-as-grammatical-and-functional-entities}

A Kind has two complementary interpretations:

- **Grammatical:** it is a nonterminal whose Kind definition Statements describe the structures that may be recognized or generated.  
- **Functional:** it resolves a recognized structure to a semantic category, role, relation, context, or value through its players, attributes, attribute values, constraints, and hierarchy.

A grammar production is represented as a hierarchical Type Definition Statement. Its Context position points to the declaration Statement for the production's left-hand Kind. Its remaining Occurrences describe the right-hand pattern. Kind Resources in those positions are nonterminals; ordinary Resources are terminals.

For example, a `Person` production may be defined through a `SubjectKindStatement` whose Subject, Predicate, and Object positions reference a Person-related SubjectKind, Name PredicateKind, and Text ValueKind. A concrete person description is then an Instance Definition Statement whose Occurrence players are Resources such as `:Alice` and `:AliceName`. After deserialization, the FTE matches that parsed instance against the hierarchical Kind Type Definition Statement and records the matched production and declaration Statement as provenance; the match does not parse the RDF syntax or derive a missing link.

This makes grammar definitions, grammar instances, and the data they describe addressable in the same CSPO model without conflating a Kind Resource, a Resource instance, and an Occurrence of either one.

# 5\. Application Intelligence: Augmentation pipeline {#5.-application-intelligence:-augmentation-pipeline}

A sequential message driven execution model, the Augmentation Pipeline performs, by means of message exchange streams processing, the Semantic Streams Augmentation of raw RDF CSPO URIs Quads input Statements (from configurable Datasources, by means of appropriate system Statements) into executable Augmentation “views”, models of knowledge gathered by means of (1) Aggregation, (2) Alignment and (3) Activation of Statements (messages) Augmentation layers pipeline phases encoded as corresponding layers domain models Statement types structures.

The Augmentation Orchestrator manages the unified Base Model. The Data, Information, and Knowledge agents each maintain a typed domain view over that same model and translate messages to and from their respective object-model adapters. The three shared Augmentation processes—`aggregate`, `align`, and `activate`—are coordinated over the combined state of all three views; they are not assigned one-to-one to the agents.

The Orchestrator and domain-view agents hold state (graphs) derived from previous message exchanges at their respective levels of abstraction. The Data, Information, and Knowledge views represent progressively richer domain descriptions, from source structures to dimensional relationships and executable contextual knowledge. Prior state from every view is available to each Augmentation process.

This blackboard approach is intended to be implemented as a reactive functional-stream pipeline in which domain-view agents consume and produce knowledge asynchronously and in parallel, while the shared Merge coordinator applies each cross-cutting process once per transaction.

Leverage Resource Content Types, JAF: JavaBeans Activation Framework, for implementing the DCI / DDD Design Pattern in the Knowledge layer. Resources Content Types and their corresponding verbs / operations determined by Activation contextual interaction roles.

## 5.1 Three layers {#5.1-three-layers}

The augmentation pipeline consists of three sequential but asynchronously coordinated layers:

| Domain layer | Typed domain view | Domain meaning represented by the model |
| :---- | :---- | :---- |
| Data (historic model name: Aggregation) | `Class`, `Instance`, `Attribute`, `Value` | Source entities, structural classifications, properties, values, and their Kind definitions. |
| Information (historic model name: Alignment) | `Dimension`, `Fact`, `Axis`, `AxisValue` | Dimensional facts, axes, cross-source correspondences, and state networks. |
| Knowledge (historic model name: Activation) | `Context`, `Interaction`, `Role`, `Actor` | Contextual use cases, behavior definitions/occurrences, participant roles, actors, and execution state. |

These are domain-model views, not process assignments. **All three processes—aggregate, align, and activate—operate over all three rows.** The historic names Aggregation, Alignment, and Activation remain as compatibility identifiers for the existing typed classes and repositories; they do not mean that Data only aggregates, Information only aligns, or Knowledge only activates. Each model remains a view over the same unified Base Model, and the views MUST NOT create disconnected competing sources of semantic truth.

### 5.1.1 Unified Underlying Base Model {#5.1.1-unified-underlying-base-model}

The Augmentation Orchestrator manages one unified Base Model RDF dataset. N-Quads is the canonical interchange, persistence-export, and message representation. Data, Information, and Knowledge are typed object-model views of this same underlying representation; they are not three independent graph identities, and they do not establish parallel canonical stores. Their historic implementation/repository identifiers remain `Aggregation`, `Alignment`, and `Activation` respectively so existing Java types and repository bindings remain stable.

| Logical layer | Existing typed model / repository names | Four CSPO positions | Root Type Definition Statement |
| :---- | :---- | :---- | :---- |
| Data | `AggregationObjectModel`, `aggregationRepository` | Class, Instance, Attribute, Value | `Class : (Class, Instance, Attribute, Value)` |
| Information | `AlignmentObjectModel`, `alignmentRepository` | Dimension, Fact, Axis, AxisValue | `Dimension : (Dimension, Fact, Axis, AxisValue)` |
| Knowledge | `ActivationObjectModel`, `activationRepository` | Context, Interaction, Role, Actor | `Context : (Context, Interaction, Role, Actor)` |

The Base Model remains the primitive entity object model: Resource, Occurrence, Statement, and Kind, with Context, Subject, Predicate, Object projections and their positional Kind families. It is not a fourth augmentation layer. The base signatures remain:

```
Resource : (Resource, Statement, Occurrence, Kind)
Statement : (Occurrence, Occurrence, Occurrence, Occurrence)
Occurrence : (Occurrence, Statement, Resource, Kind)
Kind : (Kind, Resource, Statement, Occurrence)
Context : (Context, Statement, Occurrence, Resource)
Subject : (Subject, Statement, Occurrence, Resource)
Predicate : (Predicate, Statement, Occurrence, Resource)
Object : (Object, Statement, Occurrence, Resource)
ContextKind : (ContextKind, SubjectKind, PredicateKind, ObjectKind)
SubjectKind : (SubjectKind, Subject, Predicate, Object)
PredicateKind : (PredicateKind, Predicate, Subject, Object)
ObjectKind : (ObjectKind, Object, Predicate, Subject)
```

A serialized URI-identified Statement resource is reified in the common Base Model RDF representation. RDF4J Rio decodes each N-Quads line into a low-level RDF4J `Statement` record. The Base Model deserializer groups those records by their reified Statement URI and constructs Base Model object instances. Each layer deserializer then projects the same identities and links into its typed object model, selecting the appropriate four Occurrence subclasses and root Kind family. Thus `AggregationStatement`, `AlignmentStatement`, and `ActivationStatement` are parsed domain-object instances over the same Base Model URI graph, not a different serialization dialect or separately minted assertion identity.

Each layer MUST preserve the Base Model Resource, Occurrence, and Statement URIs; typed CSPO positions; player Resource references; positional role Kinds; direct hierarchical Context links; and provenance. It MAY expose a different Java API, schema vocabulary, or indexed view, but MUST NOT silently duplicate an underlying source assertion under a new identity. A layer-local projection, class assertion, or derivation is linked to its source Base Model Statement and is marked with its layer, grammar/schema version, and assertion status.

The N-Quads graph-name term continues to represent C, the concrete Context Occurrence URI of the Statement being serialized. For the three layer roots, that term is respectively a `Class`, `Dimension`, or `Context` Occurrence URI—not the associated Kind URI. The exact quad order and line order are not semantic order. Parser/deserializer code decodes RDF syntax and hydrates model objects only; it MUST NOT infer Kinds, derive grammar productions, entail new links, or materialize missing Statements.

The four RDF4J Repository endpoints may share one physical SAIL store or expose transactionally consistent SAIL views. In either arrangement they are logical views over the same Base Model resource identities. All three object models MUST support deterministic `toStatements()` and `toNQuads()` plus inverse deserialization such that a round trip reconstructs equivalent Base Model and layer views, preserving URI identity, positions, Kind references, hierarchy, status, and provenance.

### 5.1.2 Streaming Agents Augmentation Pipeline {#5.1.2-streaming-agents-augmentation-pipeline}

The core of the framework is the Augmentation pipeline. It orchestrates Data, Information, and Knowledge processing of input Resources in a streaming fashion through N-Quads messages. The orchestrator is the exchange boundary and shared Base Model authority: it publishes Base Model snapshots or deltas to the relevant layer input streams and consumes Base Model derivations returned by each layer after object-model serialization.

Each pipeline Agent Service holds state derived from its previous interactions. A layer's state is an RDF graph of known domain-view Statements at that layer's level of abstraction, together with references to the Base Model version, source Statements, grammar version, mapping version, and transformation version from which the view was produced. The layer MUST be able to rebuild or reconcile its view from a Base Model snapshot plus subsequent deltas.

## 5.2 Layers Apply, Fold, Merge, and Unfold {#5.2-layers-apply,-fold,-merge,-and-unfold}

All layers use a common lifecycle. The lifecycle has deliberately separate RDF syntax, model hydration, semantic transformation, and persistence responsibilities:

- **Apply:** select and version the incoming Base Model N-Quads snapshot/delta, retrieve immutable layer-model snapshots, and coordinate the requested processes.  
- **Fold / deserialize:** RDF4J Rio parses N-Quads into RDF4J quad records; the Base Model deserializer groups records by URI-identified reified Statement resources and hydrates `BaseModelObjectModel`. The selected layer serializer/deserializer then constructs or refreshes its typed object-model view (`AggregationObjectModel`, `AlignmentObjectModel`, or `ActivationObjectModel`) by resolving explicit identities, positions, Kinds, and declared type mappings. No new semantic link is entailed by parsing, no production is induced by parsing, and no Type Definition Statement is applied as an inference side effect.  
- **Merge:** execute the three cross-cutting processes over the complete composite `LayerModels` value. In the shared Merge transaction, the coordinator calls `Augmentation::aggregate`, then `Augmentation::align`, then `Augmentation::activate`. Each call traverses the Data, Information, and Knowledge object models; none is assigned exclusively to one of them. The Functional Transformation Engine (FTE) assists every call by matching hydrated Statement / Occurrence objects to the relevant hierarchical Type Definition Statement patterns and resolving existing links through parsed Kind functional signatures. It returns match/binding/diagnostic values and bounded transformation plans; the owning process controls the update.  
- **Unfold / serialize:** each updated domain object model's `toStatements()` exposes its in-memory semantic Statement objects. Its `toNQuads()` serializes those objects back into the shared Base Model RDF reification profile, retaining source URI identity and linking layer-only projections/derivations through explicit Base Model Statements. RDF4J Rio writes the N-Quads dataset. The Orchestrator validates and persists accepted deltas in the canonical Base Model Repository.

`LayerModels` contains the canonical Base Model object model and all three domain views: `AggregationObjectModel` as Data, `AlignmentObjectModel` as Information, and `ActivationObjectModel` as Knowledge. Each process receives and returns this composite value, so it can inspect and update any view. Implementations MAY process unaffected partitions incrementally, but they MUST preserve the all-layer contract and publish dependency changes to affected views. A shared Merge transaction MUST execute each process once; individual layer agents MUST NOT independently repeat the complete all-layer pass for the same transaction.

```
LayerModels = {
  base        : BaseModelObjectModel,
  data        : AggregationObjectModel,  // Data: Class / Instance / Attribute / Value
  information : AlignmentObjectModel,   // Information: Dimension / Fact / Axis / AxisValue
  knowledge   : ActivationObjectModel   // Knowledge: Context / Interaction / Role / Actor
}

Augmentation::aggregate :
  (LayerModels, AugmentationState, ProcessConfig)
  -> State<AugmentationState, Result<LayerModels, AggregationError>>

Augmentation::align :
  (LayerModels, AugmentationState, ProcessConfig)
  -> State<AugmentationState, Result<LayerModels, AlignmentError>>

Augmentation::activate :
  (LayerModels, AugmentationState, ProcessConfig)
  -> State<AugmentationState, Result<LayerModels, ActivationError>>
```

The process contracts are:

| Cross-cutting process / functional entry point | Data model: `Class / Instance / Attribute / Value` | Information model: `Dimension / Fact / Axis / AxisValue` | Knowledge model: `Context / Interaction / Role / Actor` |
| :---- | :---- | :---- | :---- |
| Kinds Aggregation — `Augmentation::aggregate` | Aggregate its four positional Kind families and type/state groupings. | Aggregate its four positional Kind families and type/state groupings. | Aggregate its four positional Kind families and type/state groupings. |
| Matching / completion / materialization — `Augmentation::align` | Match Data TDS patterns; resolve correspondences; complete and materialize accepted Data links / Statements. | Match Information TDS patterns; resolve dimensional/cross-source correspondences; complete and materialize accepted links / Statements. | Match Knowledge TDS patterns; resolve behavioral/participant correspondences; complete and materialize accepted links / Statements. |
| Context / Interaction aggregation — `Augmentation::activate` | Contribute Data contexts, state, entities, and participant evidence to Context / current-possible Interaction aggregation. | Contribute dimensional scopes, Facts, Axes, state transitions, and participant evidence to Context / current-possible Interaction aggregation. | Aggregate Knowledge Contexts and current / possible Interactions, including their Roles and Actors. |

Every row applies to all three domain models. The FTE selects the corresponding root and descendant Type Definition Statements for each model; the process implementation applies the same operation to that model's own typed positions without coercing one layer's vocabulary into another.

The FTE is a pure helper for these process calls. It does not own repository IO, N-Quads parsing, persistence, grammar induction, or entailment. A Type Definition Statement match may identify an existing Statement/Occurrence link or return a transformation plan; only `Augmentation::align` may materialize an entailed link or new semantic Statement. `Augmentation::activate` may materialize a behavior candidate or execution record only under its own validation and authorization contract; it MUST NOT claim an external action occurred merely because a pattern matched.

Fold and Unfold MUST preserve Resource, Occurrence, reified Statement, graph-name Context-occurrence, and Kind identities wherever the view mapping is identity-preserving. All semantic additions retain source references, assertion status, derivation provenance, production bindings, and schema/grammar versions. XSLT MUST NOT be used. An unmapped or lossy projection MUST be exposed explicitly rather than silently dropping or inventing facts.

RDF4J repository reads/writes, broker publication, and State synchronization remain behind explicit functional State/IO boundaries. Semantic object-model transformations SHOULD be deterministic for a fixed model snapshot, Type Definition Statement version, mappings, and configuration.

**Lifecycle summary:**

| Phase | Representation / operation | Responsibility |
| :---- | :---- | :---- |
| Apply | Base Model N-Quads delta \+ versions | Route, scope, and retrieve immutable state. |
| Fold | N-Quads → RDF4J Rio records → Base Model object model → typed layer view | Decode and hydrate explicitly represented data; do not infer. |
| Merge | Typed Data / Information / Knowledge models → aggregate / align / activate process | Execute Kinds aggregation, matching/completion/materialization, or Context/Interaction aggregation. |
| Unfold | Layer object model → common Base Model RDF statements → N-Quads | Serialize the same shared representation for Orchestrator validation and persistence. |

The Merge computation is a functional stream over object-model values, not repeated parsing of raw message text. A stream event identifies changed Resources, Occurrences, Statement objects, and Type Definition Statement dependencies. Pure matching stages may use pattern matching, unification, keyed joins, and Kind-signature resolution. Effectful reads, writes, broker publication, and commits remain at the State/IO boundary.

## 5.3 Resource activation and functional State / IO {#5.3-resource-activation-and-functional-state-/-io}

The Knowledge domain model explicitly represents Context, Interaction, Role, and Actor Occurrences. `Augmentation::activate` is not a Knowledge-only operation: it aggregates Contexts and current / possible Interactions across Data, Information, and Knowledge models, using each view's TDS-defined contribution. Resource content types and their associated operations may be represented through declared Knowledge Type Definition Statements and DCI / DDD role structures. JavaBeans Activation Framework (JAF) may be used as an implementation aid for media/content-type handling; it does not define the semantic role or authorize an Interaction.

### 5.3.1 Functional State IO {#5.3.1-functional-state-io}

The Base Model and the Data, Information, and Knowledge views share one semantic RDF identity graph. Layer adapters serialize and deserialize these views through the common N-Quads representation. The State / IO boundary manages external effects: messaging, datasource access, repository reads/writes, API calls, stream checkpoints, and synchronization.

**Functional object-model and Merge-stream contract:**

The Base Model and layer object models are immutable semantic values passed explicitly between functional processing stages. Deserialization produces a typed `BaseModelObjectModel`, `AggregationObjectModel`, `AlignmentObjectModel`, or `ActivationObjectModel`. Each Merge computation receives the relevant parsed models, its explicit `AugmentationState`, and configuration, and returns a new immutable model set / delta, evidence, diagnostics, and success/failure as values.

```
MergeStep:
  (LayerModels, AugmentationState, ProcessConfig)
  -> State<AugmentationState,
       Writer<ProcessEvidence,
         Result<LayerModels, ProcessError>>>

MergeStream:
  Stream<LayerModelDelta>
  -> Stream<MergeStepResult>
```

`toStatements()` exposes the in-memory semantic Statement objects held by a model; `toNQuads()` serializes them into the shared Base Model RDF reification profile. The resulting N-Quads is not passed through a semantic parser to derive a second set of Statements. RDF4J Rio decodes the syntax on the next read, and the deserializer rehydrates equivalent objects by URI identity and explicit links. Repository mutation and broker publication remain explicit State / IO actions with checkpoint, replay, idempotency, and provenance metadata.

### 5.3.1.1 Homoiconic Approach {#5.3.1.1-homoiconic-approach}

The framework should represent the following artifacts recursively  
through the same semantic model:

\-   Kind definitions.  
\-   Grammar definitions.  
\-   Production definitions.  
\-   Production occurrences.  
\-   Grammar versions.  
\-   Object-model hydration results.  
\-   Type Definition Statement match and unification results.  
\-   Functional transformation plans and accepted process derivations.  
\-   Ontology correspondences.  
\-   Behavioral definitions and invocations.  
\-   State transitions.  
\-   Provenance records.

This enables the framework to describe its own semantic processing  
structures using its own semantic representation.

Primitive bootstrap operations are nevertheless required to access and  
interpret the Base Model before its Type Definition Statement hierarchies and FTE matching services are available.

## 5.4 Layer-specific Root Definition Statements and Object Models {#5.4-layer-specific-root-definition-statements-and-object-models}

The layer schemas are hierarchical Type Definition Statement (TDS) families over the common Base Object Model. The layer names Data, Information, and Knowledge identify the semantic views; the existing typed class families and repository identifiers remain Aggregation, Alignment, and Activation for compatibility. Each root TDS is the entry point for its layer production hierarchy. All layer object models serialize and deserialize through the same Base Object Model RDF N-Quads profile; the layer schema changes the typed projection, not the wire representation.

A serialized URI-identified Statement resource is represented by reification quads in the common Base Model vocabulary. A typed layer Statement object is reconstructed from those records by grouping on the Statement URI and resolving its four Occurrence references, player Resources, and positional Kinds. Every quad describing a given reified Statement uses the same graph-name term C: the concrete Occurrence URI occupying that Statement's Context position. In actual N-Quads syntax, the graph term is the fourth RDF term; the CSPO profile assigns it the semantic meaning C.

### 5.4.1 Data (Aggregation) Type Definition Statements {#5.4.1-data-(aggregation)-type-definition-statements}

The Data layer describes Classes, Instances, Attributes, and Values and their recurring structural Kinds. Its root Type Definition Statement is:

```
Class : (Class, Instance, Attribute, Value)
```

`Class` is the Context-position Occurrence, `Instance` the Subject, `Attribute` the Predicate, and `Value` the Object. The graph-name C for a Data Statement is the URI of the particular `Class` Occurrence instance, never `ClassKind`.

Data Type Definition Statements and their instances are hierarchical Kinded Resource Occurrence Statements. A root Kind definition describes the root production; child TDSs directly reference their parent Occurrence in the Context position, with the Context-role Kind specifying the hierarchy axis.

#### 5.4.1.1 Aggregation Object Model {#5.4.1.1-aggregation-object-model}

The domain object classes are as follows:

```java
package aggregation;

class Class extends Occurrence {}
class Instance extends Occurrence {}
class Attribute extends Occurrence {}
class Value extends Occurrence {}

// Each Kind inherits the Base Model Kind family matching its CSPO position.
class ClassKind extends base.ContextKind<InstanceKind, AttributeKind, ValueKind> {}
class InstanceKind extends base.SubjectKind<Instance, Attribute, Value> {}
class AttributeKind extends base.PredicateKind<Attribute, Instance, Value> {}
class ValueKind extends base.ObjectKind<Value, Attribute, Instance> {}

class AggregationStatement extends Statement {
  AggregationStatement(URI id, Class context, Instance subject,
                       Attribute predicate, Value object) {
    super(id, context, subject, predicate, object);
  }
  Class getClassOccurrence() { return LayerStatementSupport.requireOccurrence(context, Class.class); }
  Instance getInstanceOccurrence() { return LayerStatementSupport.requireOccurrence(subject, Instance.class); }
  Attribute getAttributeOccurrence() { return LayerStatementSupport.requireOccurrence(predicate, Attribute.class); }
  Value getValueOccurrence() { return LayerStatementSupport.requireOccurrence(object, Value.class); }
}

class AggregationObjectModel extends LayerObjectModel {
  Map<URI, AggregationStatement> aggregationStatements;
  Map<URI, Class> classes;
  Map<URI, Instance> instances;
  Map<URI, Attribute> attributes;
  Map<URI, Value> values;
  Map<URI, ClassKind> classKinds;
  Map<URI, InstanceKind> instanceKinds;
  Map<URI, AttributeKind> attributeKinds;
  Map<URI, ValueKind> valueKinds;
}
```

`ClassKind`, `InstanceKind`, `AttributeKind`, and `ValueKind` root instances are the Aggregation Type Definition Statements Kinds. `Class`, `Instance`, `Attribute`, and `Value` are Occurrence subclasses and are the typed objects stored in `AggregationObjectModel`. Each object retains its reified view Statement URI, Base Model source references, CSPO position, resolved root Kind, derivation, and Type Definition Statement match binding. The `AggregationObjectModel` exposes `toStatements()` and `toNQuads()` for its represented view Statements.

#### 5.4.1.2 Aggregation N-Quads Serialization {#5.4.1.2-aggregation-n-quads-serialization}

`AggregationObjectModel.toStatements()` returns the in-memory `AggregationStatement` and related parsed model objects. `toNQuads()` does not serialize Java objects as a new RDF dialect: it serializes the represented graph into the shared Base Object Model reification profile defined in 3.1.1.

For each Data `AggregationStatement` URI `S`, the serializer MUST emit the Base Model reification links for C/S/P/O, typed occurrence descriptions, and explicit links to player Resources and role Kinds. The following is a compact profile illustration; each line is a valid N-Quads record, with C represented by the fourth term:

```
<urn:stmt:data:alice-name> <bm:context> <urn:occ:class:person> <urn:occ:class:person> .
<urn:stmt:data:alice-name> <bm:subject> <urn:occ:instance:alice> <urn:occ:class:person> .
<urn:stmt:data:alice-name> <bm:predicate> <urn:occ:attribute:name> <urn:occ:class:person> .
<urn:stmt:data:alice-name> <bm:object> <urn:occ:value:alice-name> <urn:occ:class:person> .
<urn:stmt:data:alice-name> <rdf:type> <bm:Statement> <urn:occ:class:person> .
<urn:stmt:data:alice-name> <rdf:type> <aggregation:AggregationStatement> <urn:occ:class:person> .
<urn:occ:instance:alice> <rdf:type> <aggregation:Instance> <urn:occ:class:person> .
<urn:occ:instance:alice> <bm:player> <urn:resource:alice> <urn:occ:class:person> .
<urn:occ:instance:alice> <bm:role> <aggregation:InstanceKind> <urn:occ:class:person> .
```

The serializer MUST additionally preserve the Occurrence's `occurrenceContext`, its URI, player Resource, prime identifier where present, source Statement references, assertion/epistemic status, Type Definition Statement and production bindings, provenance, and any direct hierarchical parent/context membership. It MUST serialize Kind-definition TDSs as ordinary URI-identified Base Model Statement resources whose Occurrence players are Kind Resources (nonterminals), not as parsed Java Kind objects detached from the graph. Literal values retain datatype and language tags.

Deserialization is the inverse operation: RDF4J Rio decodes N-Quads into RDF4J quad records; the Base Model deserializer groups reification records by URI-identified Statement Resource and hydrates Base Model `Statement` / `Occurrence` objects; the Aggregation adapter projects those same objects into `AggregationStatement`, `Class`, `Instance`, `Attribute`, `Value`, and their Kind subclasses according to explicit RDF type/schema mappings. It resolves existing references only. It MUST NOT infer missing Attribute/Value links, create Kind groupings, or entail new Statements. `Augmentation::aggregate` performs Kinds Aggregation, and `Augmentation::align` owns semantic completion and new-link materialization.

RDF4J SHOULD implement the storage/view boundary with a shared base SAIL and a layer-specific stackable view SAIL. RDFS class and property hierarchies may be exposed through `SchemaCachingRDFSInferencer`; declared OWL class/property axioms may be loaded as schema artifacts where supported by the configured reasoner. Schema entailments may classify explicit layer types, but must not be confused with data-link completion. A round-trip MUST reconstruct an equivalent Base Model and Data-layer view with the same Statement, Occurrence, Resource, Kind, graph-name C, and provenance URIs.

### 5.4.2 Information (Alignment) Type Definition Statements {#5.4.2-information-(alignment)-type-definition-statements}

The Information layer describes Dimensions, Facts, Axes, AxisValues, correspondences, compatibility, translation, confidence, evidence, and unresolved mappings. Its root Type Definition Statement is:

```
Dimension : (Dimension, Fact, Axis, AxisValue)
```

`Dimension` is C, `Fact` is S, `Axis` is P, and `AxisValue` is O. The graph-name C is the URI of the concrete `Dimension` Occurrence, not `DimensionKind`. Information Type Definition Statements and their matched/materialized Facts are hierarchical Kinded Resource Occurrence Statements; a Fact's direct Context reference identifies its dimensional scope and its Context-role Kind identifies its containment, ordering, or other hierarchy relationship.

#### 5.4.2.1 Alignment Object Model {#5.4.2.1-alignment-object-model}

The domain object classes are:

```java
package alignment;

class Dimension extends Occurrence {}
class Fact extends Occurrence {}
class Axis extends Occurrence {}
class AxisValue extends Occurrence {}

class DimensionKind extends base.ContextKind<FactKind, AxisKind, AxisValueKind> {}
class FactKind extends base.SubjectKind<Fact, Axis, AxisValue> {}
class AxisKind extends base.PredicateKind<Axis, Fact, AxisValue> {}
class AxisValueKind extends base.ObjectKind<AxisValue, Axis, Fact> {}

class AlignmentStatement extends Statement {
  AlignmentStatement(URI id, Dimension context, Fact subject,
                     Axis predicate, AxisValue object) {
    super(id, context, subject, predicate, object);
  }
  Dimension getDimensionOccurrence() { return LayerStatementSupport.requireOccurrence(context, Dimension.class); }
  Fact getFactOccurrence() { return LayerStatementSupport.requireOccurrence(subject, Fact.class); }
  Axis getAxisOccurrence() { return LayerStatementSupport.requireOccurrence(predicate, Axis.class); }
  AxisValue getAxisValueOccurrence() { return LayerStatementSupport.requireOccurrence(object, AxisValue.class); }
}

class AlignmentObjectModel extends LayerObjectModel {
  Map<URI, AlignmentStatement> alignmentStatements;
  Map<URI, Dimension> dimensions;
  Map<URI, Fact> facts;
  Map<URI, Axis> axes;
  Map<URI, AxisValue> axisValues;
  Map<URI, DimensionKind> dimensionKinds;
  Map<URI, FactKind> factKinds;
  Map<URI, AxisKind> axisKinds;
  Map<URI, AxisValueKind> axisValueKinds;
}
```

`DimensionKind`, `FactKind`, `AxisKind`, and `AxisValueKind` root instances are the Alignment grammar's root non-terminals. `Dimension`, `Fact`, `Axis`, and `AxisValue` are Occurrence subclasses stored in `AlignmentObjectModel`. A dimensional `Fact` is represented as a hierarchical Statement. Its Context position directly references the parent Dimension or upper alignment Statement; its `contextRole` identifies the inferred Axis/ordering ContextKind. The ContextKind, rather than serialization order or a column position, determines how the Fact participates in the dimensional model. Each object retains its source facts/Statements, production binding, correspondence evidence, and derivation provenance. The object model exposes `toStatements()` and `toNQuads()`.

A Dimension may contain multiple Facts and Axes, and a Fact may be linked into multiple Dimensions through explicit membership Statements where evidence supports those correspondences. Alignment matching is not established by lexical similarity alone; equivalence, compatibility, subsumption, translation, and unresolved correspondence remain distinct result classifications.

#### 5.4.2.2 Alignment N-Quads Serialization {#5.4.2.2-alignment-n-quads-serialization}

`AlignmentObjectModel.toStatements()` returns the parsed in-memory `AlignmentStatement` and related model objects. `toNQuads()` serializes the represented model through the same Base Object Model RDF reification vocabulary and quad profile used by Data and Knowledge. A representative Information Statement is:

```
<urn:stmt:information:employee-position> <bm:context> <urn:occ:dimension:employment> <urn:occ:dimension:employment> .
<urn:stmt:information:employee-position> <bm:subject> <urn:occ:fact:alice-position> <urn:occ:dimension:employment> .
<urn:stmt:information:employee-position> <bm:predicate> <urn:occ:axis:department> <urn:occ:dimension:employment> .
<urn:stmt:information:employee-position> <bm:object> <urn:occ:axis-value:engineering> <urn:occ:dimension:employment> .
<urn:stmt:information:employee-position> <rdf:type> <bm:Statement> <urn:occ:dimension:employment> .
<urn:stmt:information:employee-position> <rdf:type> <alignment:AlignmentStatement> <urn:occ:dimension:employment> .
<urn:occ:fact:alice-position> <rdf:type> <alignment:Fact> <urn:occ:dimension:employment> .
<urn:occ:fact:alice-position> <bm:role> <alignment:FactKind> <urn:occ:dimension:employment> .
```

The complete serialization MUST retain Dimension, Fact, Axis, and AxisValue Occurrence identities; source Fact and Statement links; the role Kind and player Resource as separate references; hierarchical Context membership and ContextKinds; source/target correspondence endpoints and classifications; unit/datatype conversions; confidence/evidence; unresolved alternatives; mapping and Type Definition Statement versions; provenance; and epistemic status. Facts that are members of multiple Dimensions MUST retain separate explicit membership Statements rather than changing the Context of the original Fact Statement. Ordering MUST be represented by explicit hierarchy Statements, never by N-Quads line order.

Deserialization follows the common two-stage hydration path: Rio records → shared Base Model object instances → typed `AlignmentObjectModel` projection. The adapter reconstructs `AlignmentStatement`, Dimension, Fact, Axis, AxisValue, and Kind objects from the persisted URI links and explicit schema typing. It does not create correspondence links, fill absent axes/values, or entail new facts. `Augmentation::align` owns matching, completion, and accepted materialization; it is the sole process that may entail new links or Statement occurrences.

The Information SAIL view SHOULD reuse RDF4J stackable SAILs and RDFS/OWL schema inferencers for declared schema-level subsumption, equivalent class/property declarations, domain/range constraints, and configured property characteristics. Data-level candidate correspondences MAY be proposed by FCA concept lattices, structural graph-pattern matching/unification, anti-unification, constraint solvers, CPPE candidate filtering, and ML ranking. A configured RDFS/OWL reasoner or SPARQL `CONSTRUCT` rule set MAY produce entailment candidates; `CustomGraphQueryInferencer` may implement repeatable graph-query rules. Such candidates MUST pass Type Definition Statement matching, Kind signature resolution, evidence/provenance checks, and the Information-layer acceptance policy before the Alignment process materializes them. OWL axioms MUST NOT be treated as active reasoning merely because their triples are stored.

### 5.4.3 Knowledge (Activation) Type Definition Statements {#5.4.3-knowledge-(activation)-type-definition-statements}

The Knowledge layer describes Contexts, Interactions, Roles, Actors, behavior definitions, behavior occurrences, execution contexts, preconditions, transformations, outputs, postconditions, and state-transition provenance. Its root Type Definition Statement is:

```
Context : (Context, Interaction, Role, Actor)
```

`Context` is C, `Interaction` is S, `Role` is P, and `Actor` is O. The graph-name C is the URI of the concrete `Context` Occurrence, never `ContextKind`. This position order is normative and corrects earlier descriptions that placed `Interaction` in C. Knowledge Type Definition Statements and behavior instances are hierarchical Kinded Resource Occurrence Statements.

#### 5.4.3.1 Activation N-Quads Serialization {#5.4.3.1-activation-n-quads-serialization}

`ActivationObjectModel.toStatements()` exposes the in-memory parsed `ActivationStatement` instances and related objects. `toNQuads()` serializes them using the shared Base Object Model RDF reification profile; it does not define a fourth wire format. A representative Knowledge Statement is:

```
<urn:stmt:knowledge:transfer-invocation> <bm:context> <urn:occ:context:treasury> <urn:occ:context:treasury> .
<urn:stmt:knowledge:transfer-invocation> <bm:subject> <urn:occ:interaction:transfer-001> <urn:occ:context:treasury> .
<urn:stmt:knowledge:transfer-invocation> <bm:predicate> <urn:occ:role:initiator> <urn:occ:context:treasury> .
<urn:stmt:knowledge:transfer-invocation> <bm:object> <urn:occ:actor:alice> <urn:occ:context:treasury> .
<urn:stmt:knowledge:transfer-invocation> <rdf:type> <bm:Statement> <urn:occ:context:treasury> .
<urn:stmt:knowledge:transfer-invocation> <rdf:type> <activation:ActivationStatement> <urn:occ:context:treasury> .
<urn:occ:interaction:transfer-001> <rdf:type> <activation:Interaction> <urn:occ:context:treasury> .
<urn:occ:interaction:transfer-001> <bm:role> <activation:InteractionKind> <urn:occ:context:treasury> .
```

The serializer MUST preserve Context, Interaction, Role, and Actor Occurrence URIs and their corresponding player Resources; the Context/Interaction/Role/Actor CSPO positions; role Kind references; behavior definition and invocation identities; current/possible/predicted/executed/committed status; source Information Facts and Base Model Statements; explicit parent/child links; precondition and postcondition evaluations; authorization and execution evidence; and all grammar/version/provenance references. A possible Interaction MUST NOT serialize as an executed interaction, and a candidate transition MUST NOT be represented as committed state.

Deserialization uses the same inverse hydration path as the other views: RDF4J Rio records → Base Model Statement/Occurrence object graph → typed `ActivationObjectModel`. The Activation adapter reconstructs the Java object model from URI identity and explicit types, with no behavioral inference, no role authorization, and no creation of a missing Context or Interaction link. `Augmentation::activate` aggregates Contexts and current/possible Interactions across the three layer models; actual invocation, execution, and commit remain subject to the Knowledge process and external authorization/IO boundaries.

The Knowledge SAIL view SHOULD reuse the same base SAIL and schema-versioned RDFS/OWL artifacts as the other views. RDFS/OWL may classify declared Context, Interaction, Role, and Actor types and enforce schema constraints. They do not authorize behavior or prove that a predicted transition occurred. Round-trip equivalence requires identical serialized Statement URIs, Occurrence URIs, Context graph-name URIs, Kind URIs, status, and provenance.

#### 5.4.3.2 Activation Object Model {#5.4.3.2-activation-object-model}

The domain object classes are:

```java
package activation;

class Context extends Occurrence {}
class Interaction extends Occurrence {}
class Role extends Occurrence {}
class Actor extends Occurrence {}

class ContextKind extends base.ContextKind<InteractionKind, RoleKind, ActorKind> {}
class InteractionKind extends base.SubjectKind<Interaction, Role, Actor> {}
class RoleKind extends base.PredicateKind<Role, Interaction, Actor> {}
class ActorKind extends base.ObjectKind<Actor, Role, Interaction> {}

class ActivationStatement extends Statement {
  ActivationStatement(URI id, Context context, Interaction subject,
                      Role predicate, Actor object) {
    super(id, context, subject, predicate, object);
  }
  Context getActivationContextOccurrence() { return LayerStatementSupport.requireOccurrence(context, Context.class); }
  Interaction getInteractionOccurrence() { return LayerStatementSupport.requireOccurrence(subject, Interaction.class); }
  Role getRoleOccurrence() { return LayerStatementSupport.requireOccurrence(predicate, Role.class); }
  Actor getActorOccurrence() { return LayerStatementSupport.requireOccurrence(object, Actor.class); }
}

class ActivationObjectModel extends LayerObjectModel {
  Map<URI, ActivationStatement> activationStatements;
  Map<URI, Context> contexts;
  Map<URI, Interaction> interactions;
  Map<URI, Role> roles;
  Map<URI, Actor> actors;
  Map<URI, InteractionKind> interactionKinds;
  Map<URI, ContextKind> contextKinds;
  Map<URI, RoleKind> roleKinds;
  Map<URI, ActorKind> actorKinds;
}
```

`ContextKind`, `InteractionKind`, `RoleKind`, and `ActorKind` root instances are the Activation grammar's root non-terminals. `Context`, `Interaction`, `Role`, and `Actor` are Occurrence subclasses stored in `ActivationObjectModel`. The package-qualified `activation.ContextKind` MUST NOT be confused with the primitive Base Model `base.ContextKind`, and the layer's `Context` Occurrence MUST NOT replace the Base Model Context positional projection. Each object retains its input facts, source Base Model Statements, behavior definition or invocation classification, production binding, derivation, and predicted/executed/committed status. The object model exposes `toStatements()` and `toNQuads()`.

A behavior definition is a semantic production with an input schema, preconditions, transformation, output schema, postconditions, execution Context, and declared effects. A behavior definition is distinct from its invocation, execution, and state-transition materialization. The grammar roots provide entry points for recognizing the interaction structure and its Context, Role, and Actor participation; they do not themselves authorize execution.

## 5.5 Augmentation Layers Agents {#5.5-augmentation-layers-agents}

What layers consume / produce and how apply, fold, merge and unfold performs on each layer state graph.

### 5.5.1 Augmentation Orchestrator Service Agent {#5.5.1-augmentation-orchestrator-service-agent}

The Augmentation Orchestrator Service Agent is the bidirectional messaging coordinator and repository-facing owner of the unified Base Model representation. It maintains or coordinates access to the common RDF graph, exposes snapshots and deltas as N-Quads messages, and communicates with the Data, Information, and Knowledge domain-view agents. It routes, versions, validates, applies, and republishes Base Model messages. The shared Merge coordinator—not any one domain-view agent—invokes `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` over the composite `LayerModels` value.

The Orchestrator MUST:

1. Accept source-adapter events and normalize them into URI-identified, reified Base Model CSPO Statements serialized as N-Quads.  
2. Maintain the current Base Model graph/version and the event history needed for incremental processing, checkpointing, and replay.  
3. Publish full snapshots or scoped Base Model deltas to each relevant layer input stream. Messages MUST identify the target layer, Base Model version, event type, schema version, and correlation/causation identifiers.  
4. Receive each layer's unfolded Base Model N-Quads result, validate the N-Quads syntax and Base Model structure, and verify the referenced source Statements, Resource identities, provenance, and transformation metadata.  
5. Apply accepted layer deltas to the unified graph without overwriting source assertions or collapsing distinct Resource identities merely because a layer derived a correspondence.  
6. Record the producing layer, source event, layer-view version, upper-grammar version, Fold import grammar, mapping, and Base Model upper-grammar versions, derivation identifiers, and resulting Base Model version.  
7. Redistribute accepted deltas to dependent layers and subscribers according to declared layer dependencies, subscriptions, and routing policy.  
8. Detect replayed or cyclic publications using message IDs, idempotency keys, correlation/causation chains, producer identity, and Base Model versioning.  
9. Support snapshot/replay, retry, dead-letter routing, backpressure, and observable delivery outcomes.

The normal exchange is mediated by the Orchestrator: `Orchestrator → Layer` carries Base Model N-Quads snapshots/deltas for folding; `Layer → Orchestrator` carries the unfolded Base Model N-Quads delta and result metadata. A layer MAY expose its domain-view graph for diagnostics or persistence, but that view is not accepted as a Base Model update until its Unfold transformation has produced and validated the canonical Base Model representation.

The Orchestrator MUST distinguish an event received from a source adapter, an event sent to a layer, a layer result received, and a Base Model delta accepted for publication. Receipt of a layer message alone MUST NOT be interpreted as successful application of its delta. Publication and repository mutation remain explicit IO effects governed by the functional State / IO boundary.

### 5.5.2 Data Layer Service Agent {#5.5.2-data-layer-service-agent}

The Data Layer Service Agent owns the Data domain-model view and its adapter lifecycle. Its model represents Resource, Occurrence, Kind, Class, Instance, Attribute, and Value structures that characterize entities and relationships in the incoming data. It does not own the `aggregate` process: all three Augmentation processes operate over this Data view together with the Information and Knowledge views.

The Data Layer operates through its domain-model view, expressed by the Aggregation upper grammar:

```
Class : (Class, Instance, Attribute, Value)
```

Its domain vocabulary expresses type and state through Kinds: recurring player, attribute, and value structures and validated Kind definitions. The cross-cutting `Augmentation::aggregate` process performs Kinds Aggregation in this view and in the Information and Knowledge views. The FTE performs Type Definition Statement pattern matching and parsed Kind-signature resolution. FCA supplies formal-concept evidence for common attributes and candidate Kinds. CPPE / the Index Service assigns and maintains deterministic Resource PrimeIDs and contextual signatures used for candidate filtering. ML classification proposes Resource, type, and state assignments from occurrence and hierarchy features. The owning Augmentation process validates proposals against the applicable layer Type Definition Statements, Kind definitions, and policy before materialization.

#### 5.5.2.1 Data Layer Apply {#5.5.2.1-data-layer-apply}

The Apply operation is responsible for orchestrating the Data Layer Agent's event-processing lifecycle.

It consumes incoming Base Model Statement events from the Augmentation Orchestrator and maintains the Data Layer's accumulated domain-view state. Incoming events may represent newly discovered Resources, added or revised Statements, Resource Occurrences, changes in relationships, or updates to existing semantic structures.

The Apply operation MUST:

1. Receive and select incoming Base Model events relevant to the Data domain view.  
2. Retrieve the current Data (`AggregationObjectModel`) state and its dependencies.  
3. Preserve references to the original Resources, Statements, Occurrences, source systems, and provenance.  
4. Identify relevant Data root / descendant Type Definition Statements and their Context scope.  
5. Coordinate object-model hydration and submit the complete `LayerModels` value to the shared Merge coordinator, which applies all three Augmentation processes.  
6. Maintain the processing state necessary for incremental and reactive execution.  
7. Publish accepted shared-model results through the Data view's output interface.

The Data view MUST take into account its previously accumulated domain state. The shared Augmentation processes interpret incoming evidence in relation to the structures and Kinds already represented in all three models.

The Data Layer Agent SHOULD process independent event streams concurrently where dependencies permit, while preserving the consistency of the composite `LayerModels` state and the ordering constraints relevant to each derivation.

Apply coordinates hydration and the shared Merge lifecycle but MUST NOT itself introduce implicit semantic interpretations or bypass Type Definition Statement matching and process validation.

#### 5.5.2.2 Data Layer Fold {#5.5.2.2-data-layer-fold}

The Data (Aggregation) Fold operation deserializes the incoming common Base Model N-Quads representation into the shared Base Model object graph and hydrates `AggregationObjectModel` as a typed view over those same identities. RDF4J Rio decodes N-Quads into quad records; the Base Model deserializer groups them by URI-identified Statement resources; the Aggregation adapter creates `AggregationStatement` and the `Class`, `Instance`, `Attribute`, and `Value` Occurrence objects from explicit reification links, type assertions, and schema mappings.

The hydration operation MUST preserve each serialized Statement URI, its four Occurrence URIs, player Resource URIs, role Kind URIs, graph-name Context-occurrence URI, hierarchy links, source references, and provenance. It MUST distinguish grammar-definition Type Definition Statements from runtime instance Statements. It MUST NOT infer new Kinds, induce productions, classify unknown structures by similarity, or create missing Attribute/Value links. Kinds Aggregation is performed by `Augmentation::aggregate`; matching and accepted link materialization are performed by `Augmentation::align`; Context / Interaction aggregation is performed by `Augmentation::activate`. The FTE only supplies TDS matches and existing-link resolutions to those processes.

The Data object model MUST retain incomplete or unresolved structures as explicit model state and diagnostics. Its `toStatements()` / `toNQuads()` methods MUST round-trip the hydrated objects through the shared Base Model RDF profile.

#### 5.5.2.3 Data Layer Merge {#5.5.2.3-data-layer-merge}

The Data Layer Merge contributes the immutable `AggregationObjectModel`—including parsed `AggregationStatement`, `Class`, `Instance`, `Attribute`, `Value`, and Kind objects—to the shared process pipeline. The FTE matches these objects against the Data root TDS and descendants, returning existing-link bindings, shared attribute/value evidence, and ambiguity diagnostics. This is one typed input to the composite `LayerModels`; the Data Layer Agent does not own an exclusive Augmentation process.

**All-layer Merge process calls.** The shared Merge coordinator MUST apply all three functions to the complete `LayerModels` value, including Data, Information, and Knowledge, in this order:

```
Augmentation::aggregate(layerModels, augmentationState, processConfig)
  -> State<AugmentationState, Result<LayerModels, AggregationError>>
Augmentation::align(layerModels, augmentationState, processConfig)
  -> State<AugmentationState, Result<LayerModels, AlignmentError>>
Augmentation::activate(layerModels, augmentationState, processConfig)
  -> State<AugmentationState, Result<LayerModels, ActivationError>>
```

The coordinator MUST execute each process once per shared Merge transaction, not once per layer agent. For this Data view, the contributions are: `aggregate` groups its Class / Instance / Attribute / Value Kinds; `align` matches Data TDS patterns and completes / materializes accepted Data correspondences and links; and `activate` contributes Data state, entity, Context, and participant evidence to the cross-model aggregation of Contexts and current / possible Interactions. The same process calls also update the Information and Knowledge views according to their own TDS vocabularies.

The Data-model contribution to Kinds Aggregation SHOULD support the following activities.

**A. Kind and Class derivation**

Apply validated productions to derive or refine Classes and Kinds that generalize recurring Instance structures.

Instances sharing compatible structural characteristics may be grouped under a common Class or Kind. The derivation may identify common attributes, common value patterns, and shared relationships.

The system MUST preserve the distinction between an observed Instance and an inferred Class or Kind. A derived classification MUST retain the occurrences and productions that support it.

**B. Instance aggregation and structural composition**

Combine compatible Statements describing the same or related semantic entities into a coherent Aggregation view.

For example, Statements describing a Person, a spouse relationship, and a marriage date may support the derivation of a more general Husband or Marriage-related structure, depending on the applicable Kinds and productions.

The derivation MUST preserve the underlying Resource identities and source Occurrences. It MUST NOT treat structural similarity alone as sufficient evidence that two distinct Resources are identical.

**C. Attribute and Value derivation**

Identify shared Attributes, aggregate compatible Values, and derive missing or implied attribute structures when supported by the grammar and available evidence.

The process MAY infer that an Instance belongs to a Class based on its Attributes and Values, or derive a more general Attribute classification from recurring relationships.

The generator MUST distinguish between:

- An observed Attribute and Value.  
- An inferred Attribute or Value relationship.  
- A generalized Attribute pattern.  
- A hypothesized or unresolved value.

It MUST NOT invent factual attribute values merely to complete a production.

**D. Hierarchical and compositional derivation**

Apply productions describing the composition and containment of higher-level structures from lower-level Instances and their Attributes.

This includes recursive structures, aggregate memberships, cardinality constraints, and other relationships defined by the Aggregation upper grammar.

Candidate expansions MUST be bounded by production applicability, recursion depth, structural cardinality, Context, Kind compatibility, and the configured generation limits.

**E. Candidate validation and materialization**

Every generated structure MUST be evaluated against:

- Kind and Class compatibility.  
- Production conformity.  
- Required and optional constituents.  
- Cardinality and datatype constraints.  
- Attribute and Value compatibility.  
- Hierarchical and compositional consistency.  
- Contextual scope.  
- Supporting evidence and production status.

Only candidates satisfying the applicable validation and materialization policies MAY be materialized as derived Statements in the Data domain view. New entailed links / Statement occurrences remain subject to the cross-cutting `Augmentation::align` process; Kinds Aggregation does not independently entail missing links.

The Data-model Kinds Aggregation contribution MAY use FCA and other evidence mechanisms to support candidate selection, generalization, and validation. Such mechanisms contribute evidence; they do not independently establish semantic truth.

Accepted results MUST preserve derivation provenance, grammar version, source Statement references, and the evidence supporting each inferred structure.

#### 5.5.2.4 Data Layer Unfold {#5.5.2.4-data-layer-unfold}

The Data Unfold operation serializes the accepted `MergedAggregationObjectModel` through `toStatements()` / `toNQuads()` into the shared Base Model RDF reification profile. It preserves the original Base Model identities and emits typed Data-view metadata, accepted Kind aggregations, explicit derived Statement resources, and provenance. RDF4J Rio writes the N-Quads dataset; the Orchestrator validates the common graph-name C semantics and applies accepted deltas transactionally. No parser derivation occurs during Unfold.

### 5.5.3 Information Layer Service Agent {#5.5.3-information-layer-service-agent}

The Information Layer is the domain-model view for `Dimension`, `Fact`, `Axis`, and `AxisValue`. It represents dimensional structures and correspondence evidence between structures from different sources or domain models. Matching, completion, and materialization are not exclusive responsibilities of this view: the cross-cutting `Augmentation::align` process performs those operations over Data, Information, and Knowledge models.

The Information Layer operates through its domain-model view, expressed by the Alignment upper grammar:

```
Dimension : (Dimension, Fact, Axis, AxisValue)
```

The Information Layer view uses this representation to express N-ary dimensional relationships and to provide comparison structures whose original representations may differ. The cross-cutting processes `aggregate`, `align`, and `activate` all operate on this view.

#### 5.5.3.1 Information Layer Apply {#5.5.3.1-information-layer-apply}

The Apply operation orchestrates the Information Layer Agent's event-processing lifecycle.

It consumes Base Model Statements and structures available from all domain views, including Data classifications, Information dimensions/facts, and Knowledge contexts/interactions. It also retrieves the previously accumulated Information model and any relevant source/target structures required by the shared Augmentation processes.

The Apply operation MUST:

1. Receive Base Model and cross-layer derived Statement events relevant to the Information view.  
2. Retrieve the current Information (`AlignmentObjectModel`) state.  
3. Identify relevant source/target structures, Kinds, Contexts, and dimensional scopes.  
4. Retrieve existing correspondences, mappings, dimensional facts, and process evidence.  
5. Coordinate object-model hydration and submit the complete `LayerModels` value to the shared Merge coordinator, which applies all three Augmentation processes.  
6. Maintain dependencies between source structures, correspondences, and derived dimensional relationships.  
7. Publish accepted shared-model results through the Information view's output interface.

The Information Layer Agent MUST retain the identity and provenance of the source structures participating in a correspondence or alignment. Correspondence and compatibility results are derived semantic information; they MUST NOT automatically replace or collapse the original source identities.

Apply SHOULD support incremental processing. A change to one source structure should trigger re-evaluation of the alignments and dimensional facts that depend on it without requiring unrelated structures to be recomputed.

The operation MUST distinguish the recognition of a possible correspondence from its acceptance as a validated alignment.

#### 5.5.3.2 Information Layer Fold {#5.5.3.2-information-layer-fold}

The Information (Alignment) Fold operation uses RDF4J Rio and the common Base Model deserializer to hydrate `BaseModelObjectModel`, then constructs `AlignmentObjectModel` as a typed view over the same Statement, Occurrence, Resource, and Kind URIs. The adapter maps explicit layer types and the root TDS `Dimension : (Dimension, Fact, Axis, AxisValue)` to `AlignmentStatement` and the Dimension, Fact, Axis, and AxisValue Occurrence subclasses.

The deserializer MUST retain direct parent Context references, Context-role Kinds, ordering and containment Statements, correspondence metadata already present in the graph, source Fact links, and unresolved alternatives. It MUST NOT infer equivalence, fill missing dimensions/axes/values, create correspondences, or materialize links. The FTE later matches the hydrated model against the Information TDS hierarchy; `Augmentation::align` decides and materializes accepted matching/completion results.

#### 5.5.3.3 Information Layer Merge {#5.5.3.3-information-layer-merge}

The Information Layer Merge contributes immutable `AlignmentObjectModel` values and typed `Dimension`, `Fact`, `Axis`, and `AxisValue` Occurrence objects to the shared process pipeline. The FTE matches these objects against the Information root TDS and descendants, resolving existing links and returning incomplete-pattern diagnostics and candidate transformation plans. The Information Layer Agent does not own an exclusive process.

The shared Merge coordinator MUST apply `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` to the complete `LayerModels` value (Data \+ Information \+ Knowledge) in the common order defined in Section 5.2. For this Information view, `aggregate` groups the Dimension / Fact / Axis / AxisValue Kind families; `align` matches dimensional and cross-source structures and alone materializes accepted missing links / Statement occurrences; and `activate` contributes dimensional scopes, Facts, Axes, state transitions, and participant evidence to Context / current-possible Interaction aggregation. The same calls operate on the Data and Knowledge views in the same shared Merge transaction.

For the Information-model contribution, candidate links may be identified using configured RDFS/OWL reasoning, SPARQL `CONSTRUCT` rules / `CustomGraphQueryInferencer`, FCA concept implications, graph-pattern matching and structural unification, anti-unification, constraint solvers, CPPE candidate filtering, and ML ranking. `Augmentation::align` MUST validate endpoints, direction, cardinality, source identity, provenance, evidence, and schema/mapping versions before accepting a new link in any domain model. Similarity alone or merely stored-but-not-enabled OWL axioms MUST NOT be treated as entailment.

The Information-model contribution to matching and dimensional composition SHOULD support the following activities.

**A. Kind and production correspondence derivation**

Derive candidate correspondences between source and target Kinds and between their associated productions.

This includes identifying:

- Equivalent Kinds.  
- Compatible but differently structured Kinds.  
- Subsumption and specialization relationships.  
- Partial structural correspondences.  
- Functional similarities and differences.  
- Correspondences requiring explicit transformation.

The derivation MUST distinguish equivalence from compatibility and transformability. Similar input and output structures alone MUST NOT establish semantic equivalence.

**B. Dimensional fact generation**

Compose recognized source structures into dimensional facts containing the relevant dimensions, axes, and axis values.

The generator MAY derive higher-level facts by combining compatible Aggregation structures and their relationships.

For example, several source Statements describing a Person, a spouse relationship, a date, and related entities may be composed into a Marriage fact with explicit husband, wife, date, and other applicable axes.

Such compositions MUST conform to the cardinality, datatype, contextual, and dimensional constraints of the Information Type Definition Statements.

**C. Axis and value correspondence derivation**

Derive mappings between axes and values that represent the same or related semantic dimensions across different domain models.

This includes:

- Axis correspondence.  
- Axis specialization or generalization.  
- Value correspondence.  
- Attribute and relationship completion.  
- Dimensional projection.  
- Axis shifts and ordering transformations.  
- Context-dependent dimensional mappings.

The derivation MUST preserve the original axis and value references and record the mapping or transformation used.

**D. Dimensional compatibility and transformation**

Generate candidate transformations where dimensions are related but not directly identical.

Examples include:

- Identical dimensions.  
- The same dimension represented with convertible units.  
- Compatible dimensions using different structures.  
- Related dimensions requiring a semantic transformation.  
- Context-dependent correspondences.  
- Incompatible dimensions.  
- Dimensions for which the available evidence is insufficient.

Dimensional conversion and semantic translation MUST be explicit derivations. Original facts and values MUST remain identifiable, and the transformation provenance MUST be retained.

**E. Cross-source entity and relationship enrichment**

Generate missing or implied links and attributes when the correspondence evidence and Alignment grammar support their derivation.

The generator MAY complete a dimensional fact by deriving relationships between already aligned entities, or by composing corresponding source structures into a target domain representation.

It MUST NOT infer identity or factual equivalence solely because two entities participate in similar structures. Uncertain mappings MUST remain classified as partial, ambiguous, or hypothetical as appropriate.

**F. Candidate validation and materialization**

Generated alignment candidates MUST be evaluated against:

- Structural correspondence and unification constraints.  
- Kind and production compatibility.  
- Dimensional and unit compatibility.  
- Cardinality and datatype constraints.  
- Contextual and temporal conditions.  
- Functional compatibility.  
- Source and target identity preservation.  
- Evidence and confidence requirements.  
- The applicable Alignment merge policy.

The Information Layer Agent MUST distinguish the following kinds of outcomes:

- Exact identity.  
- Semantic equivalence.  
- Structural compatibility.  
- Subsumption or generalization.  
- Partial correspondence.  
- Transformable correspondence.  
- Conflict.  
- Ambiguity.  
- Unsupported or insufficient evidence.

Only candidates satisfying the applicable validation and materialization policies MAY be materialized as accepted alignment Statements.

The resulting Statements MUST identify the source and target structures, alignment classification, supporting evidence, confidence or score where computed, applicable mapping or translation rule, and derivation provenance.

#### 5.5.3.4 Information Layer Unfold {#5.5.3.4-information-layer-unfold}

The Information Unfold operation serializes the accepted `MergedAlignmentObjectModel` into the shared Base Model RDF reification profile. It retains both endpoints of each correspondence, the match classification, source/target Fact and Dimension identities, explicit newly materialized links, evidence, mapping/rule versions, and derivation provenance. RDF4J Rio writes the N-Quads dataset; the Orchestrator validates and applies it transactionally. Distinct source identities MUST NOT be collapsed unless an explicit identity-resolution policy has approved that operation. No parser derivation occurs during Unfold.

### 5.5.4 Knowledge Layer Service Agent {#5.5.4-knowledge-layer-service-agent}

The Knowledge Layer is the DCI domain-model view for application use cases, Contexts, Interactions, Roles, Actors, behavioral definitions, behavioral occurrences, and state transitions. It represents executable domain knowledge but does not exclusively own the Activation process; `Augmentation::activate` operates across all three domain models. The Knowledge view is expressed by the existing Activation upper grammar:

```
Context : (Context, Interaction, Role, Actor)
```

The Knowledge Layer consumes structures and evidence from all three domain models and represents behavioral structures from applicable productions. It distinguishes the description of a behavior from a particular invocation or execution of that behavior. All three Augmentation processes update this view, as well as Data and Information, during the same shared Merge transaction.

#### 5.5.4.1 Knowledge Layer Apply {#5.5.4.1-knowledge-layer-apply}

The Apply operation orchestrates the Knowledge Layer Agent's event-processing lifecycle.

It consumes Base Model Statements and the combined Data / Information / Knowledge state, including dimensional facts, aligned entities, relationships, behavioral definitions, interaction histories, and relevant state information.

The Apply operation MUST:

1. Receive Base Model and cross-layer derived Statement events relevant to the Knowledge view.  
2. Retrieve the current Knowledge (`ActivationObjectModel`) state.  
3. Identify relevant Contexts, Interactions, Roles, Actors, Kinds, and behavioral productions.  
4. Retrieve the current state and execution history required by applicable behavioral definitions.  
5. Coordinate object-model hydration and submit the complete `LayerModels` value to the shared Merge coordinator, which applies all three Augmentation processes; precondition evaluation, authorization, and external execution remain controlled effects.  
6. Maintain dependencies between behavioral definitions, their input structures, and resulting state transitions.  
7. Distinguish proposed, predicted, authorized, executed, and committed results.  
8. Publish accepted shared-model changes through the Knowledge view's output interface.

The Knowledge Layer Agent MUST consider the accumulated composite semantic state rather than evaluating each incoming event in isolation. A behavior may become applicable because several previously received Statements jointly satisfy its preconditions.

Apply MUST also preserve the distinction between identifying a possible behavior and authorizing its execution. The existence of a recognized behavioral production or a satisfied precondition MUST NOT automatically trigger an external operation.

The Knowledge Layer Agent MAY expose explicit, reactive, and predictive behavior modes according to the Activation-process policy.

- Explicit processing responds to a requested or declared behavior invocation.  
- Reactive processing identifies applicable behaviors as a result of changes in the current semantic state.  
- Predictive processing derives hypothetical or expected transitions without asserting that they have been executed.

Authorization and external side effects MUST remain controlled by their respective execution and governance boundaries.

#### 5.5.4.2 Knowledge Layer Fold {#5.5.4.2-knowledge-layer-fold}

The Knowledge (Activation) Fold operation hydrates `ActivationObjectModel` from the common Base Model RDF representation using RDF4J Rio, the Base Model deserializer, and the typed Activation adapter. The root TDS is `Context : (Context, Interaction, Role, Actor)`; the resulting `ActivationStatement` preserves that exact positional order and the same underlying URI identities.

The deserializer MUST distinguish Context and Interaction Occurrences and MUST NOT swap their CSPO positions. It MUST reconstruct only explicit Context, Interaction, Role, and Actor Occurrences and links and preserve behavior-definition, candidate, possible, current, predicted, executed, and committed status. It MUST NOT infer an eligible actor, authorize an operation, create a current or possible Interaction, or materialize a state transition. The FTE matches hydrated Knowledge objects against the Knowledge TDS hierarchy. `Augmentation::activate` aggregates Contexts and current / possible Interactions across Data, Information, and Knowledge; the Knowledge TDS supplies the explicit Context / Interaction / Role / Actor vocabulary, while the other views contribute contextual, state, and participant evidence.

#### 5.5.4.3 Knowledge Layer Merge {#5.5.4.3-knowledge-layer-merge}

The Knowledge Layer Merge contributes immutable `ActivationObjectModel` values and Context, Interaction, Role, and Actor Occurrences in the normative `(Context, Interaction, Role, Actor)` order to the shared process pipeline. The FTE matches them against the Knowledge root TDS and descendants, resolves existing Kind-signature bindings, and returns possible/current Interaction matches, role/actor bindings, precondition status, and bounded candidate plans.

The shared Merge coordinator MUST apply `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` to the complete `LayerModels` value (Data \+ Information \+ Knowledge) in the common order defined in Section 5.2. For this Knowledge view, `aggregate` groups Context / Interaction / Role / Actor Kind families; `align` matches behavior schemas and participant structures and materializes only accepted Knowledge links / Statement occurrences; and `activate` aggregates Knowledge Contexts with current / possible Interactions and their Role / Actor participation. Data and Information views are processed by those same calls and contribute entity, dimensional, state, and participant evidence.

Results MUST distinguish possible, current, predicted, validated, executed, and committed Interactions. Pattern matching MUST NOT authorize an operation or imply that an external effect occurred.

The Knowledge-model contribution to Context and Interaction aggregation SHOULD support the following activities.

**A. Behavioral invocation derivation**

Derive candidate Interactions and their corresponding Context, Role, and Actor structures from aligned semantic facts.

A behavioral definition may be applied to a recognized input structure to produce a candidate invocation containing concrete participants, input values, and execution Context.

For example, a MoneyTransfer definition may be applied to aligned source account, destination account, and amount facts to derive a candidate transfer Interaction.

The generated invocation MUST retain its reference to the behavioral definition and the source facts that satisfy its input pattern.

**B. Role and Actor derivation**

Generate the Role and Actor assignments required by the applicable Interaction.

This includes identifying which Resources participate as Actors, which Roles they perform, the Context in which they participate, and the Interaction to which those roles belong.

Role and Actor assignments MUST satisfy the behavioral production's structural and functional constraints. The presence of a Resource in an aligned fact MUST NOT by itself establish that it is authorized or qualified to perform a particular behavior.

**C. Preconditions and applicability evaluation**

Evaluate the preconditions associated with the behavioral production against the current semantic state.

Preconditions MAY include:

- Required entity and relationship structures.  
- Current values and state assignments.  
- Dimensional and temporal conditions.  
- Required Role and Actor participation.  
- Dependencies on prior Interactions or state transitions.  
- Authorization and policy conditions, where included in the applicable execution contract.

The evaluation result MUST distinguish satisfied, unsatisfied, incomplete, ambiguous, and indeterminate conditions.

A candidate transition MUST NOT be treated as applicable merely because its structural input pattern has been recognized.

**D. State-transition derivation**

Where preconditions are satisfied, `Augmentation::activate` MAY return candidate state-transition Statements for any affected domain view according to the matched Type Definition Statements and transformation plan. A candidate remains distinct from an executed or committed transition.

A transition describes how the relevant semantic state would change if the behavior were executed.

For example, a transfer behavior may generate candidate debit and credit interactions:

```
Candidate MoneyTransfer Interaction

:aTransferInteraction
    Context: MoneyTransfer

    :sourceAccount      :account123
    :destinationAccount :account456
    :amount             :anAmount

Candidate AccountDebit Interaction

:aDebitInteraction
    Role: AccountDebit
    Actor: :account123
    Amount: :anAmount

Candidate AccountCredit Interaction

:aCreditInteraction
    Role: AccountCredit
    Actor: :account456
    Amount: :anAmount
```

Hierarchical Statements Context Interaction Representation:

```
aTransferInteraction: (:aTransferInteraction, MoneyTransfer, :sourceAccount, :account123)
aTransferInteraction: (:aTransferInteraction, MoneyTransfer,:destinationAccount, :account456)
aTransferInteraction: (:aTransferInteraction, MoneyTransfer, :amount, :anAmount)
aDebitInteraction: (:aTransferInteraction, AccountDebit, :sourceAccount, :account123)
aDebitInteraction: (:aTransferInteraction, AccountDebit, :amount, :anAmount)
aCreditInteraction: (:aTransferInteraction, AccountCredit, :destinationAccount, :account456)
aCreditInteraction: (:aTransferInteraction, AccountCredit, :amount, :anAmount)
```

These structures describe a possible behavioral composition. They do not establish that a debit or credit operation has actually occurred.

The derivation MUST preserve the distinction between the expected resulting state and the actual state recorded after execution.

**E. Postcondition and consistency validation**

Evaluate the derived outputs and resulting state against the postconditions and constraints of the behavioral production.

Validation SHOULD consider:

- Input and output Kind compatibility.  
- Preconditions and postconditions.  
- Preserved entity identity and relationships.  
- State-transition consistency.  
- Dimensional and temporal constraints.  
- Interaction dependencies and ordering.  
- Transactional and concurrency constraints.  
- Applicable authorization and execution policies.

A candidate whose expected outputs violate the production's postconditions MUST NOT be materialized as a validated transition.

The Knowledge Layer MUST distinguish between a predicted result, a hypothetical result, a validated candidate, an executed result, and a committed state transition.

**F. Materialization modes**

The Knowledge-model contribution to the shared Activation process MUST support distinct materialization modes:

1. **Explicit materialization:** derives behavioral structures in response to a declared or requested invocation.  
2. **Reactive materialization:** derives candidate behaviors when changes in the current semantic state satisfy the conditions of an applicable production.  
3. **Predictive materialization:** derives hypothetical or expected behaviors and state transitions for evaluation or simulation.

Predictive and hypothetical materialization MUST NOT modify authoritative application state.

Recognizing a behavior or deriving a candidate Interaction MUST NOT itself authorize execution. Any actual execution, external side effect, or authoritative state modification requires the applicable authorization, transaction, and execution policies.

**G. Candidate validation and materialization**

Only candidates satisfying the applicable structural, semantic, behavioral, and policy constraints MAY proceed to the corresponding materialization stage.

The materialized results MUST distinguish:

- Behavioral definitions.  
- Candidate invocations.  
- Validated invocations.  
- Predicted or hypothetical transitions.  
- Executed transitions.  
- Committed state changes.

Every generated behavioral structure MUST preserve the originating production, grammar version, source facts, Context, Role and Actor bindings, precondition evaluation, expected postconditions, and derivation provenance.

The Knowledge-model contribution therefore supplies explicit, traceable behavioral possibilities to `Augmentation::activate`, while keeping semantic derivation separate from execution and external effects.

#### 5.5.4.4 Knowledge Layer Unfold {#5.5.4.4-knowledge-layer-unfold}

The Knowledge Unfold operation serializes the accepted `MergedActivationObjectModel` into the shared Base Model RDF reification profile. It preserves the Context / Interaction / Role / Actor positions, behavior definition and invocation identities, source Information Facts, precondition/postcondition results, authorization evidence, and possible/current/predicted/executed/committed status. RDF4J Rio writes N-Quads and the Orchestrator validates and applies accepted records transactionally. A predicted or hypothetical transition MUST NOT be encoded as an executed fact or committed state change. No parser derivation occurs during Unfold.

### 5.5.5 Helper Services {#5.5.5-helper-services}

Functional Helpers for Reactive Streams Processing.

#### 5.5.5.1 Registry Service {#5.5.5.1-registry-service}

Define Registry Helper API Functional Definitions.

#### 5.5.5.2 Naming Service {#5.5.5.2-naming-service}

Define Naming Helper API Functional Definitions.

#### 5.5.5.3 Index Service {#5.5.5.3-index-service}

Define Index Helper API FCA / CPPE / Sets / Functional Definitions.

### 5.5.6 Cross-layer component collaboration {#5.5.6-cross-layer-component-collaboration}

The four components cooperate within each layer but have different decision roles. FTE performs hierarchical Type Definition Statement pattern matching, parsed Kind-signature resolution, and bounded functional-plan construction over hydrated object models. It does not perform RDF parsing, production induction, semantic entailment, or persistence. FCA discovers shared attribute structure, formal concepts, and candidate Type Definition Statements. CPPE supplies deterministic Resource PrimeIDs and contextual indexing / comparison evidence. ML estimates classifications, clusters, or regression outcomes from graph-derived features. FCA, CPPE, and ML results are evidence or proposals; the owning Augmentation process applies its validation and materialization policy.

| Domain model | Semantic content represented | FTE contribution | FCA contribution | CPPE / Index contribution | ML evidence examples |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **Data** | Class / Instance / Attribute / Value structures and their Kinds. | Matches Data TDS patterns and resolves existing positional Kind signatures for each of the three Augmentation processes. | Finds common player/attribute/value concepts and candidate generalizations. | Assigns / indexes Resource PrimeIDs and contextual signatures for matching and filtering. | Classification may propose Resource, type, and state assignments. |
| **Information** | Dimension / Fact / Axis / AxisValue structures and dimensional relationships. | Matches Information TDS patterns and resolves existing hierarchy / correspondence links for each process. | Supplies concept implications and candidate schema correspondences. | Compares contextual signatures and role/axis compatibility. | Clustering may propose matches, completions, and dimensional ordering groups. |
| **Knowledge** | Context / Interaction / Role / Actor structures, behavior definitions, and state. | Matches Knowledge TDS patterns and resolves existing positional Kind signatures for each process. | Supplies reusable concept / role patterns. | Filters contextual behavior and transition candidates. | Regression may estimate role relationships and state-flow outcomes. |

These are differences in domain content and evidence, not process ownership. `aggregate`, `align`, and `activate` each consume FTE / component evidence from every row.

Each domain-layer agent owns its own **Apply**, **Fold**, and **Unfold** adapter work. The shared **Merge** coordinator then invokes `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` once each per transaction over the composite Data \+ Information \+ Knowledge `LayerModels` value, with FTE matches and component evidence from all three hydrated views. A layer agent does not own one of those processes exclusively. The parser / deserializer does not derive layer instance Statements or perform semantic inference. Component outputs MUST retain source Statement references, model and Type Definition Statement versions, training / inference metadata where applicable, and epistemic status (`observed`, `inferred`, `candidate`, `validated`, or `committed`).

# 6\. Messaging and streaming infrastructure {#6.-messaging-and-streaming-infrastructure}

## 6.1 Messaging model {#6.1-messaging-model}

The pipeline uses asynchronous publish/subscribe messaging for Base Model events. The canonical semantic payload is an RDF dataset serialized as **N-Quads**. The payload consists of URI-identified, reified Base Model Statements and the Resource, Occurrence, Kind, and provenance resources needed to interpret them. If message-envelope metadata is included in the N-Quads dataset, it MUST itself be represented as Base Model CSPO Statements, and each quad describing an envelope Statement MUST use that Statement's Context occurrence Resource URI (C) as its graph-name term. A generic message-metadata graph name MUST NOT be used. Broker transport headers MAY duplicate routing and delivery metadata, but semantic metadata needed for replay MUST be represented in the N-Quads payload or a referenced immutable dataset.

Messages flow in both directions between the Orchestrator and each of the three augmentation layers:

- **Orchestrator to layer:** a Base Model N-Quads snapshot or delta, addressed to the Data, Information, or Knowledge view (through the existing Aggregation, Alignment, or Activation repository identifier), for Apply and Fold.  
- **Layer to Orchestrator:** the accepted result after Merge and object-model serialization, serialized as a Base Model N-Quads delta, together with references to the layer object-model result and the versions/provenance needed to audit it.  
- **Orchestrator to dependent layers:** after validating and applying a layer's unfolded delta, the Orchestrator publishes the accepted Base Model changes to other subscribed layers according to dependency and routing policy.

The Orchestrator is the shared exchange boundary. Layers do not need to publish private domain-view syntax directly to other layers. A layer's domain-view object model and its N-Quads serialization MAY be retained or exposed for diagnostics, but the cross-layer semantic publication contract is the unfolded Base Model N-Quads representation.

A message SHOULD include the following RDF properties or equivalent reified metadata Statements:

```
messageId                 stable identifier for this message
messageType               snapshot, delta, layer input, layer result, retraction, etc.
eventType                 assertion, update, retraction, grammar change, derivation result, etc.
producer                  datasource, orchestrator, or layer agent
consumer / targetLayer    intended recipient or layer
payloadStatement          one or more reified Base Model Statement resources
payloadReference          optional immutable N-Quads dataset location
source / datasource       originating source system, where applicable
eventTime                 time asserted by the source/event
processingTime            time the event was processed
correlationId              end-to-end operation identifier
causationId                message/event that caused this message
idempotencyKey             stable deduplication key
baseModelVersion           source or resulting Base Model graph version
layerViewVersion           relevant layer-view snapshot/version
eventSequence              ordering/checkpoint sequence within its scope
schemaVersion              Base Model or message schema version
grammarVersion             applicable upper-grammar version
mappingVersion             semantic mapping/upper-ontology version
transformationGrammarVersion Fold import grammar or Base Model upper-grammar identifier/version/checksum
transformationDirection    Base-to-layer or layer-to-Base
provenance                 source, derivation, and evidence references
assertionStatus            observed, inferred, candidate, validated, retracted, etc.
```

The transport MUST identify the media type as `application/n-quads`. The N-Quads payload MUST identify the Base Model/message schema version in RDF statements. A broker MAY carry duplicated transport headers for routing, partitioning, or delivery, but the N-Quads dataset remains the replayable semantic record. If a payload is stored externally, its reference MUST resolve to an immutable, content-addressed or versioned N-Quads dataset. The graph-name IRI MUST always represent C, the Context occurrence Resource of the CSPO Statement being serialized; it MUST NOT be repurposed to represent a ContextKind, a layer root Kind, or a generic dataset, source, or message-metadata graph. Layer, source, and message scope MUST be expressed through their own reified properties, URI namespaces, payload boundaries, or transport headers.

A representative message-envelope metadata assertion is itself a reified Base Model CSPO Statement. This example shows the `messageType` field; other envelope fields are represented by sibling Statements using the same rule. The graph-name IRI is the Statement's Context occurrence Resource URI (C), not a Context-role Kind or a generic message-metadata graph identifier:

```
<urn:statement:message-type:00042> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#Statement> <urn:occurrence:message-context:00042> .
<urn:statement:message-type:00042> <https://example.org/augmentation/base-model#contextOccurrence> <urn:occurrence:message-context:00042> <urn:occurrence:message-context:00042> .
<urn:statement:message-type:00042> <https://example.org/augmentation/base-model#contextRoleKind> <urn:kind:ContextKind:MessageMetadata> <urn:occurrence:message-context:00042> .
<urn:statement:message-type:00042> <https://example.org/augmentation/base-model#subjectOccurrence> <urn:occurrence:message-subject:00042> <urn:occurrence:message-context:00042> .
<urn:statement:message-type:00042> <https://example.org/augmentation/base-model#predicateOccurrence> <urn:occurrence:message-predicate:00042> <urn:occurrence:message-context:00042> .
<urn:statement:message-type:00042> <https://example.org/augmentation/base-model#objectOccurrence> <urn:occurrence:message-object:00042> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-context:00042> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#Occurrence> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-context:00042> <https://example.org/augmentation/base-model#player> <urn:resource:message-envelope-context> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-context:00042> <https://example.org/augmentation/base-model#roleKind> <urn:kind:ContextKind:MessageMetadata> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-context:00042> <https://example.org/augmentation/base-model#occurrenceContext> <urn:statement:message-type:00042> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-subject:00042> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#Occurrence> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-subject:00042> <https://example.org/augmentation/base-model#player> <urn:message:layer-input:00042> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-subject:00042> <https://example.org/augmentation/base-model#roleKind> <urn:kind:SubjectKind:Message> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-subject:00042> <https://example.org/augmentation/base-model#occurrenceContext> <urn:statement:message-type:00042> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-predicate:00042> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#Occurrence> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-predicate:00042> <https://example.org/augmentation/base-model#player> <urn:property:messageType> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-predicate:00042> <https://example.org/augmentation/base-model#roleKind> <urn:kind:PredicateKind:MessageMetadataField> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-predicate:00042> <https://example.org/augmentation/base-model#occurrenceContext> <urn:statement:message-type:00042> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-object:00042> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#Occurrence> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-object:00042> <https://example.org/augmentation/base-model#player> <urn:value:LayerInput> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-object:00042> <https://example.org/augmentation/base-model#roleKind> <urn:kind:ObjectKind:MessageMetadataValue> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-object:00042> <https://example.org/augmentation/base-model#occurrenceContext> <urn:statement:message-type:00042> <urn:occurrence:message-context:00042> .
```

The message Statement and its Occurrences/Resources MUST be included in the N-Quads dataset or resolved from the immutable snapshot identified by the message metadata.

## 6.2 Stream topics and agents {#6.2-stream-topics-and-agents}

The Orchestrator manages the unified Base Model and coordinates the Data, Information, and Knowledge domain-view agents. Logical stream names MAY be mapped to the selected broker, but the implementation SHOULD provide distinct logical channels for:

- source-adapter events entering the Orchestrator;  
- Orchestrator-to-Data, Orchestrator-to-Information, and Orchestrator-to-Knowledge view inputs;  
- Data-view, Information-view, and Knowledge-view results returned to the Orchestrator;  
- shared Merge-process requests / outcomes for `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate`, each referencing the complete `LayerModels` snapshot/version;  
- accepted Base Model deltas and snapshots published by the Orchestrator to downstream subscribers;  
- Type Definition Statement, mapping, transformation, and schema lifecycle events.

Each layer input message MUST identify whether it is a full snapshot, incremental delta, replay event, or explicit reprocessing request. Each layer result MUST identify the input message(s) it consumed, the source Base Model version, the layer-view version, the grammar/mapping/transformation-grammar versions, and the resulting unfolded Base Model delta. The layer result MAY also reference the merged domain-view graph for inspection, but the Orchestrator applies only a validated Base Model representation.

The Orchestrator SHOULD route Base Model updates to each affected domain-view agent according to declared dependencies and subscriptions. A Data-view update may affect Information and Knowledge projections; an Information-view update may affect Data and Knowledge projections; and a Knowledge-view update may affect Data and Information projections. Independently of this routing, each shared Merge transaction applies `aggregate`, `align`, and `activate` across the complete composite `LayerModels` value. The order of those processes is defined in Section 5.2 and MUST NOT be confused with the domain-view routing order. Layer agents MAY hydrate or serialize independent partitions concurrently, subject to identity, context, and ordering constraints.

To prevent feedback loops, a layer MUST identify itself as producer of its unfolded delta and carry the causation/correlation chain of the input message. The Orchestrator MUST distinguish a newly derived Base Model Statement from a message echoing an already applied Statement. Re-publication of an accepted result MUST be idempotent and MUST NOT cause indefinite re-folding and re-publication without a new semantic delta or explicit reprocessing instruction.

## 6.3 Reliability requirements {#6.3-reliability-requirements}

The stream layer MUST define delivery semantics, retry behavior, idempotency keys, dead-letter handling, ordering guarantees, backpressure, and snapshot/replay behavior.

At-least-once delivery MAY be used if consumers are idempotent. Exactly-once effects require explicit transactional or deduplication mechanisms and MUST NOT be assumed from the broker alone. Message acknowledgement MUST be separated from semantic acceptance: a broker delivery may be acknowledged after durable receipt, while application of the delta remains contingent on N-Quads validation, Base Model validation, transformation-version checks, semantic policy, and repository commit.

The implementation MUST address:

- **Ordering and partitioning:** preserve ordering where required for a Resource, Statement, Context, source stream, or derivation dependency; do not infer global ordering from broker arrival time.  
- **Idempotency:** use message IDs and idempotency keys, together with the target Base Model version, to avoid applying the same delta twice.  
- **Retry and dead letters:** distinguish transient transport/processor failures from malformed N-Quads datasets, unsupported schema versions, invalid reification, failed grammar transformations, semantic conflicts, and policy rejection. Non-retryable messages MUST be quarantined with diagnostic provenance.  
- **Backpressure and bounded work:** prevent a slow layer or downstream repository from causing unbounded buffering; expose lag and rejection metrics.  
- **Snapshots and replay:** rebuild a layer view from a Base Model snapshot plus ordered deltas using the exact schema, Fold import grammar, mapping, layer upper-grammar, and Base Model upper-grammar versions recorded for the replay.  
- **Atomicity and publication:** apply a multi-Statement delta atomically when its statements are declared interdependent; otherwise declare partial-acceptance behavior explicitly. Publish the accepted result only after the Base Model update is committed.  
- **Auditability:** preserve the original N-Quads dataset or its immutable content hash, transformation outcome, validation diagnostics, and resulting graph version.

A failed Fold or Unfold transformation MUST NOT silently drop unmatched Statements or properties. It MUST produce an explicit transformation error or an unmapped-item record, with the affected Resource/Statement URI and transformation grammar version, and route the message according to the configured retry/quarantine policy.

## 6.4 Messaging Pipeline {#6.4-messaging-pipeline}

The logical endpoint flow is bidirectional between the Orchestrator and each domain-view agent:

```
Datasource Adapter
    -- Base Model N-Quads dataset -->
Augmentation Orchestrator / Base Model Repository
    <--> Data Layer Agent (legacy repository: aggregationRepository)
         Base Model N-Quads input / serialized Base Model N-Quads delta
    <--> Information Layer Agent (legacy repository: alignmentRepository)
         Base Model N-Quads input / serialized Base Model N-Quads delta
    <--> Knowledge Layer Agent (legacy repository: activationRepository)
         Base Model N-Quads input / serialized Base Model N-Quads delta
Augmentation Orchestrator / Base Model Repository
    -- accepted snapshots/deltas --> API Endpoints and datasource subscribers
```

The three bidirectional exchanges refresh typed domain views according to subscriptions and declared dependencies. The Merge coordinator applies `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` across all three views; the names of the historic repositories do not select or constrain which process is invoked.

The arrows represent logical publications, not necessarily synchronous request/response calls. A correlation ID connects the input message, layer processing, and returned result. The Orchestrator applies the layer's returned delta, advances the Base Model version, and republishes the accepted change to dependent subscribers. A layer MUST NOT assume that its output is accepted merely because the message was delivered to the Orchestrator.

Datasource and APIEndpoint adapters are IO boundaries (State / IO Monad). They exchange N-Quads Base Model messages with the Orchestrator; transformations to or from a datasource's native format remain the responsibility of the relevant adapter and are distinct from the layer-specific Base Model/domain-view grammar transformations.

### 6.4.1 Base Model Messages Format Representation {#6.4.1-base-model-messages-format-representation}

All messages carrying Base Model entities, reified Statement resources, snapshots, or deltas MUST use N-Quads (`application/n-quads`). The message payload carries the common Base Model RDF representation. Data, Information, and Knowledge do not define different wire formats; their typed Statement and Occurrence objects are projections over the same URI-identified graph.

RDF4J Rio parses each N-Quads record into one RDF4J quad record. The Base Model deserializer groups related quad records by the URI-identified reified Statement resource and constructs the semantic `Statement` object and its Occurrences. A layer adapter then hydrates its typed object-model view using the same Statement, Occurrence, Resource, and Kind URIs. A quad record is not a complete CSPO Statement object, and a Java Statement object may be represented by several quad records. No parse step infers missing links or creates additional Statement resources.

| Logical layer | Typed view classes | Canonical root CSPO tuple | Object-model serialization |
| :---- | :---- | :---- | :---- |
| Data (Aggregation) | Class, Instance, Attribute, Value | (Class, Instance, Attribute, Value) | Shared Base Model RDF reification profile |
| Information (Alignment) | Dimension, Fact, Axis, AxisValue | (Dimension, Fact, Axis, AxisValue) | Shared Base Model RDF reification profile |
| Knowledge (Activation) | Context, Interaction, Role, Actor | (Context, Interaction, Role, Actor) | Shared Base Model RDF reification profile |

Every message MUST retain the graph-name C rule defined in 3.1.1: the graph term is the URI of the concrete Context-position Occurrence of the reified Statement, not a ContextKind, layer name, repository name, or generic message graph. The message envelope itself is represented by ordinary Base Model Statement resources and follows the same rule. Broker headers MAY duplicate routing/delivery metadata, but replay-relevant semantic metadata MUST be in the N-Quads payload or an immutable referenced dataset.

Fold and Unfold are respectively deserialization/hydration and serialization. The layer object-model adapters MUST support deterministic round trips and preserve URI identity, CSPO position, occurrence-to-player and occurrence-to-role links, hierarchy, status, schema/TDS versions, derivation/provenance, and datatype/language metadata. `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` execute only after hydration, during Merge; `Augmentation::align` alone owns data-level entailment and completion across all three domain models.

# 7\. Functional Merge Components Approaches {#7.-functional-merge-components-approaches}

The layer Merge operation composes the FTE, FCA, CPPE, and ML components as complementary functional services. They operate over the same immutable, provenance-preserving layer object model. No component independently owns or silently commits a semantic merge.

## 7.1 Functional Transformation Engine component-driven functional merge {#7.1-functional-transformation-engine-component-driven-functional-merge}

The FTE is a pure helper called by `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate`. It receives typed parsed layer object-model Statements and Occurrences, traverses the relevant hierarchical root Type Definition Statements, matches patterns, resolves existing links with parsed Kind functional signatures, and returns match bindings, diagnostics, and bounded transformation plans. It does not parse RDF, induce productions, entail new links, persist data, or execute behavior.

### 7.1.1 Inputs and outputs {#7.1.1-inputs-and-outputs}

Inputs include the immutable `BaseModelObjectModel` and typed `AggregationObjectModel`, `AlignmentObjectModel`, and `ActivationObjectModel` snapshots/deltas; hierarchical root and child TDS objects; their versioned Kind definitions; explicit CSPO/hierarchy links; constraints and process configuration; and FCA / CPPE / ML evidence where applicable.

Outputs include exact/partial/no/ambiguous/invalid match results; parsed Kind-resolution bindings; matched TDS paths; existing-link resolutions; unsatisfied pattern diagnostics; bounded transformation plans; and provenance references. Accepted model updates are returned by the owning Augmentation process. New entailed links or Statement occurrences can be created only by `Augmentation::align`.

## 7.2 FCA component-driven functional merge {#7.2-fca-component-driven-functional-merge}

FCA constructs incidence contexts from Resource and Occurrence evidence and discovers shared attributes, formal concepts, candidate Kinds, and schema relationships. Its results may support `Augmentation::aggregate` through type/state Kind discovery and `Augmentation::align` through schema correspondence and attribute implications. The result is evidence for proposing candidate hierarchical Type Definition Statements or matching their patterns, not an independent assertion of identity or business meaning.

### 7.2.1 Inputs and outputs {#7.2.1-inputs-and-outputs}

Inputs include selected Subjects, Predicates, Objects, Occurrences, Kind role signatures, hierarchical membership, and the selected FCA perspective. Outputs include incidence relations, extents/intents, concept lattices, candidate generalizations/specializations, attribute implications, and provenance back to source Statements. The accepted concept may be represented as a candidate Kind or hierarchical Type Definition Statement after validation and registration; the FTE subsequently matches that declared pattern.

## 7.3 CPPE component-driven functional merge {#7.3-cppe-component-driven-functional-merge}

CPPE assigns deterministic prime identifiers to Resources and calculates contextual signatures for selected Occurrences and hierarchical structures. It is an index and candidate-selection mechanism for containment checks, commonality, contextual similarity, and role/axis comparison. It does not prove semantic equivalence, causation, or correctness.

### 7.3.1 Inputs and outputs {#7.3.1-inputs-and-outputs}

Inputs include stable Resource URIs, Registry/Index prime identifiers, Occurrence role Kinds, Context Statements, hierarchy ContextKinds, and optional FCA incidence projections. Outputs include prime-ID assignments, cached contextual embeddings, candidate containment/intersection results, and comparison evidence. The output MUST be explainable by references to the underlying hierarchical Statements and MUST be validated by the owning Augmentation process before it affects accepted model state.

## 7.4 ML component-driven functional merge {#7.4-ml-component-driven-functional-merge}

ML estimates classifications, correspondences, and state-flow outcomes from graph-derived features. It complements deterministic grammar, FCA, and CPPE evidence; it does not replace those mechanisms or make inferred results authoritative.

### 7.4.1 Inputs and outputs {#7.4.1-inputs-and-outputs}

Inputs include CSPO role Kinds, Resource / Occurrence features, hierarchical ContextKinds and parent links, Kind and state history, dimensional facts and axes, FCA concepts, CPPE signatures, and labelled outcomes where available. Outputs include predicted class/state labels, cluster membership, correspondence scores, regression estimates, confidence/calibration metadata, and model/version provenance. Predictions are retained as candidates until Type Definition Statement pattern constraints and layer policies accept or reject them.

## 7.5 Layer/component collaboration {#7.5-layer/component-collaboration}

| Domain model | Model vocabulary and semantic content | Contribution to `aggregate` | Contribution to `align` | Contribution to `activate` | FTE / component evidence |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **Data** | Class / Instance / Attribute / Value; source entities, properties, values, and structural Kinds. | Groups the Data model's four positional Kind families and shared attribute/value patterns. | Matches Data TDS patterns; supplies identity, property, and value evidence for accepted Data links / completion. | Supplies entity, state, context, and participant evidence for cross-model Context / Interaction aggregation. | FTE matches Data TDSs; FCA finds shared attributes; CPPE indexes occurrences; ML proposes classifications. |
| **Information** | Dimension / Fact / Axis / AxisValue; dimensional scopes, cross-source facts, axes, and state networks. | Groups the Information model's four positional Kind families and shared attribute/value patterns. | Matches Information TDS patterns; supplies dimensional and cross-source correspondence evidence for accepted links / completion. | Supplies dimensional, temporal, state-transition, and participant evidence for cross-model Context / Interaction aggregation. | FTE matches Information TDSs; FCA proposes schema correspondences; CPPE compares contextual signatures; ML clusters schemas and order groups. |
| **Knowledge** | Context / Interaction / Role / Actor; behavior definitions, invocations, participation, and execution state. | Groups the Knowledge model's four positional Kind families and shared attribute/value patterns. | Matches Knowledge TDS patterns; supplies behavior, role, actor, and participant links for accepted completion. | Aggregates Knowledge Contexts and current / possible Interactions, including Roles and Actors, using evidence from all views. | FTE matches Knowledge TDSs; FCA supplies role concepts; CPPE filters behavior candidates; ML estimates role relationships and state flow. |

All three Augmentation processes operate on every domain-model row in the table; no domain model owns a process exclusively. Across all models, Apply selects work, Fold deserializes Base Model N-Quads and hydrates typed object-model views, Merge runs the shared process functions with FTE pattern matches and component evidence, and Unfold serializes accepted model changes back into the same Base Model N-Quads representation. RDF parsing and object hydration do not derive instance Statements or perform semantic inference. Each component operates on the same identity-preserving graph evidence; no component may silently mutate source assertions.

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

Special kind of Augmentation Pipeline Layer (publishes / subscribes).

Activation pipeline layer production messages I/O API Facade for rendering Dynamic API Endpoints. Execution Approach: State / Representational Resources Conversation IO.

Render an interface / protocol of discoverable Contexts behavior (Use Cases) and Interactions instances (executions) API of the unified integrated datasources facade by means of Activation activated knowledge message statements.

Develop this interface as a protocol for clients browsing available Contexts, instantiating Contexts Interactions into new Use Cases instances or browsing previous Use Cases Interactions in a conversational (browsing state) manner. Allow for binding produced results or navigation state back into Augmentation pipeline for further Augmentation, Contexts and Interactions inference.

State / IO Monad functional approach for a DCI Contexts / Interactions API interface consuming and producing Knowledge-view messages. A user/API event is folded into the shared model state, processed by `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` across Data, Information, and Knowledge, then unfolded through the common Base Model representation.

Highlight how Knowledge-view Type Definition Statements and Context / Interaction / Role / Actor objects are rendered as API schemas, instances, and navigable representations. User interactions produce Knowledge-view input events that enter the shared all-model Augmentation pipeline; the three processes run over Data, Information, and Knowledge before accepted changes are unfolded and returned through the API State / IO boundary.

—

The "Dynamic API Endpoints" section of the document must outline how a generic API Facade could expose Knowledge layer Contexts, Roles, Interactions and Actors workflows (Use Cases, Use Case Instances) that can be browsed and executed by the API Resources rendered representations navigation means.

API Facade endpoints produced and consumed API Resources rendered representations (REST) conveys all the navigational “state” of a “session” (State Monad). These representations are built from and rendered to the Knowledge layer Context production Statements: (ContextKind, InteractionKind, RoleKind, ActorKind) over (Context, Interaction, Role, Actor). Leverage an State Monad pattern for navigational context and Augmentation pipeline state and an IO Monad for Knowledge layer Context production Statements transforms into API Endpoints rendered resources representations.

The API endpoints receive and produce rendered API Resource representations. An incoming representation is translated into explicit Knowledge-view Context / Interaction input Statements and a Base Model event. The shared Merge coordinator then applies `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` across all three domain models; the updated Knowledge view is rendered back into API Resource representations after accepted changes are unfolded.

This will be the “state” flowing across the rendered API endpoints resource representations and the backend Knowledge Layer message format in which API endpoints interactions resource representations are transformed back and forth (IO Monad). The initiating message (Resource) from a session could be the selection of a top level Context (Use Case). The client retrieves, inspects and posts back this representation and the response could be a list of the Use Case instances (Interactions) and a “New Interaction…” placeholder Resource. Then follow the same pattern for the other resource types: post a representation and obtain a list of available resources (parent, child, placeholder) for this resource type.

The "Generic Dynamic API Endpoints Browser / Designer" must outline

POST /contexts  
POST /contexts/{context}  
POST /contexts/{context}/interactions  
POST /contexts/{context}/interactions/{interaction}  
POST /resources/{resource}

### 9.5.1 Resource Representation and Navigational State {#9.5.1-resource-representation-and-navigational-state}

A rendered API Resource SHOULD carry its stable URI, representation version, current navigation Context, available child/related Resources, applicable Interactions, and links to provenance. The navigation state is explicit session state, not an implicit mutation of the Base Model. Submitting a representation creates a new Activation input event that is validated and processed by the pipeline.

### 9.5.2 State / IO Functional Monadic Approach {#9.5.2-state-/-io-functional-monadic-approach}

API representation parsing and rendering SHOULD be pure transformations. Session/navigation state is carried explicitly; network calls, authorization, Activation message publication, and repository operations remain IO effects. The API MUST return the processing status and correlation identifier and MUST distinguish a candidate Interaction from an accepted or executed Interaction.

## 9.6 Dynamic API Endpoints Dynamic Frontend {#9.6-dynamic-api-endpoints-dynamic-frontend}

A dynamic frontend should be provided that leverages Dynamic API Endpoints REST / HAL / Conversational dynamic natures of the APIs protocols and render a functional user interface for an user facing Activation Contexts discovery and navigation and Activation Contexts Interactions navigation and instantiation of current / previous executions.

# 10\. Functional Transformation Engine {#10.-functional-transformation-engine}

## 10.1 Purpose and scope {#10.1-purpose-and-scope}

The Functional Transformation Engine (FTE) is a pure, Type Definition Statement (TDS)-driven helper used by the three Augmentation processes: `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate`. It operates over already deserialized Base Model and layer object models and their parsed Statement / Occurrence instances. It is not an N-Quads parser, serializer, repository, grammar inducer, inference reasoner, or persistence service.

The FTE matches parsed object-model structures from all three domain layers against each layer's hierarchical Type Definition Statement productions, resolves existing Statement / Occurrence references through parsed Kind functional signatures, and returns typed match results, bindings, diagnostics, and transformation plans. It assists the owning Augmentation process but does not independently mutate a repository or materialize an entailed link. The `Augmentation::align` process is the sole owner of entailment and materialization of new links / Statement occurrences across all three domain models.

## 10.2 Type Definition Statement-driven transformation model {#10.2-type-definition-statement-driven-transformation-model}

A layer's production vocabulary is represented as hierarchical Type Definition Statements in the same CSPO Base Model. Each layer has exactly one declared root TDS for its four-position object model:

| Logical layer | Root TDS | Four positional Occurrence types | Root Kind family |
| :---- | :---- | :---- | :---- |
| Data | `Class : (Class, Instance, Attribute, Value)` | Class, Instance, Attribute, Value | ClassKind, InstanceKind, AttributeKind, ValueKind |
| Information | `Dimension : (Dimension, Fact, Axis, AxisValue)` | Dimension, Fact, Axis, AxisValue | DimensionKind, FactKind, AxisKind, AxisValueKind |
| Knowledge | `Context : (Context, Interaction, Role, Actor)` | Context, Interaction, Role, Actor | ContextKind, InteractionKind, RoleKind, ActorKind |

The root TDS identifies the production family and its CSPO positional schema. More specific productions are child hierarchical TDSs whose Context position directly references the parent production / declaration Occurrence and whose Context-role Kind describes the parent-child relationship axis. Production hierarchy follows the existing direct parent Occurrence semantics from Section 3.2.6; it is not inferred from N-Quads order or URI naming.

A production's CSPO Occurrence player may be a Kind Resource, acting as a nonterminal to be resolved through its own Kind-definition TDS, or an ordinary Resource, acting as a fixed terminal/value. The positional `role` Kind remains separate from the player Kind: `role` identifies the Context/Subject/Predicate/Object family; `player` identifies the semantic symbol referenced by the production. A Type Definition Statement may mix Kind nonterminals and fixed Resources, as specified in 3.2.4.

The root and child TDSs are ordinary URI-identified serialized Statement resources in the common Base Model graph. Once deserialized, their in-memory parsed Statement objects and Occurrences are linked by URI and hierarchy; an FTE production is not a separate parser grammar object detached from those statements.

## 10.3 Parsed Statement and Occurrence matching {#10.3-parsed-statement-and-occurrence-matching}

The FTE receives immutable parsed `Statement` objects from `BaseModelObjectModel`, `AggregationObjectModel`, `AlignmentObjectModel`, or `ActivationObjectModel`. For each Augmentation process it selects the relevant root TDS hierarchy for Data, Information, and Knowledge, traverses eligible child TDSs, and attempts structural matches against the parsed Statements and their four Occurrences in each view.

Matching compares:

1. Exact CSPO position and Occurrence subclass compatibility.  
2. The positional `role` Kind for each Occurrence.  
3. The Occurrence's player Resource or Kind Resource identity.  
4. The direct Context parent and its Context-role Kind / hierarchy axis.  
5. Required, optional, repeated, and constrained child Statement occurrences.  
6. Existing identity, attribute, value, and provenance links already present in the parsed object model.

The FTE MUST return one of: exact match, compatible/partial match, no match, ambiguous match, invalid structure, or unresolved Kind. Alternative matches remain explicit. No-match or incomplete structures may be passed to a layer process as evidence, but they MUST NOT be silently coerced to a different type.

## 10.4 Kind functional signature resolution {#10.4-kind-functional-signature-resolution}

Parsed Kind object instances expose the functional signatures defined in 3.5. The FTE uses these signatures to resolve links that already exist in the object model: which player Kind applies, which Attribute/Axis/Role Kind is expected, which Value/AxisValue/Actor Kind is compatible, and which existing child Statements supply required values. The FTE may retrieve candidate Kind objects by URI or indexed signature, then validate their player/attribute/value bindings against the actual parsed occurrences.

Kind resolution is not the same as link creation. If a required edge or Statement does not exist, the FTE reports the gap and returns the unsatisfied pattern or a proposed transformation plan. It MUST NOT invent the missing Occurrence, new link, or Statement. New semantic links, equivalences, completions, and entailed Statement occurrences are evaluated and materialized only by `Augmentation::align` under the Alignment policies.

The FTE MUST retain type Kind versus state Kind distinctions, multiple values, partial signatures, ambiguous resolutions, and conflicting evidence. It MUST NOT assume functions are total or single-valued unless the TDS and Kind constraints explicitly declare that cardinality.

## 10.5 Hierarchical production traversal and bounded transformations {#10.5-hierarchical-production-traversal-and-bounded-transformations}

For each process invocation, the FTE starts from the relevant root TDS in each of the Data, Information, and Knowledge models and follows explicit hierarchical child links. It matches the most specific applicable descendants while retaining each path of parent TDSs, ContextKinds, and Kind bindings. It may compose a matched path into a functional transformation plan containing input bindings, constraints, expected output pattern, and provenance requirements.

Traversal MUST be bounded by configured depth, node-count, recursion, and candidate limits. It MUST detect cycles and apply the declared recursive-production policy. Structural similarity, a shared parent, a CPPE signature, or a matching label may prioritize candidates but cannot alone establish identity, equivalence, causality, or permission to execute.

The FTE does not induce or publish new productions. Candidate production proposals may be produced by the separate FCA / graph-analysis workflow; they become usable only after represented as hierarchical layer TDSs, validated, versioned, and registered as active roots/descendants.

## 10.6 Aggregate process support: Kinds Aggregation across all domain models {#10.6-aggregate-process-support:-kinds-aggregation-across-all-domain-models}

For `Augmentation::aggregate`, the FTE traverses the Data, Information, and Knowledge root TDS hierarchies and matches each parsed model against its own four-position vocabulary: Data (`Class`, `Instance`, `Attribute`, `Value`), Information (`Dimension`, `Fact`, `Axis`, `AxisValue`), and Knowledge (`Context`, `Interaction`, `Role`, `Actor`). It resolves the corresponding existing positional Kind signatures and supplies group keys, shared attribute/value evidence, candidate type/state Kind bindings, and incomplete/conflict diagnostics.

The `Augmentation::aggregate` process performs Kinds Aggregation independently within each domain model's declared positions, while returning a composite updated `LayerModels`. The FTE supplies matches; `Augmentation::aggregate` groups parsed occurrences in all three models according to their own TDS and Kind policies. It is not a Data-layer-only operation.

## 10.7 Align process support: matching, completion, and materialization across all domain models {#10.7-align-process-support:-matching,-completion,-and-materialization-across-all-domain-models}

For `Augmentation::align`, the FTE traverses all three layer-root TDS hierarchies and matches parsed Data Statements against `Class` / `Instance` / `Attribute` / `Value` patterns, Information Statements against `Dimension` / `Fact` / `Axis` / `AxisValue` patterns, and Knowledge Statements against `Context` / `Interaction` / `Role` / `Actor` patterns. It resolves existing links through each model's Kind signatures and returns structural unification results, missing-pattern diagnostics, candidate mappings, and transformation plans.

The `Augmentation::align` process performs matching, completion, and materialization across Data, Information, and Knowledge views. This process alone is responsible for entailment of new semantic links / Statement occurrences in any of the three models. It decides whether a gap is supported by explicit equivalence/subsumption evidence, an RDFS/OWL entailment, a configured SPARQL rule, an FCA concept implication, structural constraint satisfaction, or a validated application mapping. Each accepted materialization receives a stable Statement URI, explicit endpoint/Occurrence links, provenance, rule/schema version, and epistemic status. Ambiguous or weak candidates remain unmaterialized evidence.

## 10.8 Activate process support: Context and Interaction aggregation across all domain models {#10.8-activate-process-support:-context-and-interaction-aggregation-across-all-domain-models}

For `Augmentation::activate`, the FTE traverses all three layer-root TDS hierarchies and locates Context / Interaction semantics and their supporting Roles / Actors in the parsed Data, Information, and Knowledge model objects. In Knowledge it matches the explicit `Context`, `Interaction`, `Role`, and `Actor` positions; in Data and Information it matches those views' own TDS patterns to identify contextual scopes, state, facts, entities, and participant evidence that support the same Context / Interaction aggregation. It resolves existing links and returns matched current Interaction structures, possible Interaction patterns, required Role/Actor bindings, precondition status, and candidate transition plans.

The `Augmentation::activate` process aggregates Contexts and their current / possible Interactions using all three domain models. It MUST distinguish a behavior definition from a current invocation, a possible Interaction from an executed one, and a predicted state from an authoritative committed state. Pattern recognition and role binding do not authorize a behavior or perform an external effect.

## 10.9 Parsing, serialization, persistence, and retrieval boundaries {#10.9-parsing,-serialization,-persistence,-and-retrieval-boundaries}

N-Quads syntax parsing is performed by Eclipse RDF4J Rio. Rio returns RDF4J quad records; an object-model deserializer groups records by their URI-identified reified Statement resources and hydrates the Base Model and selected layer models. Retrieval is performed by RDF4J Repository / RepositoryConnection and the applicable SAIL view. Serialization is performed by the Base Model and layer object models through deterministic `toStatements()` / `toNQuads()` operations and RDF4J Rio writers.

These activities do not perform semantic matching, inference, production derivation, or missing-link completion. The parser/deserializer MUST NOT infer a ContextKind from SPO patterns, induce a TDS, derive an Occurrence, or generate an absent Statement. It only decodes explicit triples/quads and hydrates the objects they identify, applying declared schema typing and explicit mapping metadata. RDFS/OWL schema inference may be exposed by an explicitly configured RDF4J SAIL stack, but data-level entailment/materialization remains the responsibility of the cross-cutting `Augmentation::align` process, regardless of which domain model is updated.

The FTE runs after hydration over parsed model objects. It may pattern-match TDSs and resolve existing Kind-based signatures but returns values and proposed transformation plans rather than writing or persisting. `Augmentation::align` chooses and materializes entailed links. The object model serializer then writes the updated common Base Model representation. Repository persistence is performed transactionally by the Orchestrator / repository boundary.

## 10.10 Parsed object-model runtime contract {#10.10-parsed-object-model-runtime-contract}

The Base Model and the three layer models retain their existing class identities and object structures. A `Statement` object extends `Occurrence` and `Resource`; layer Statement classes extend the Base Model Statement; each four-position layer class remains an Occurrence subclass; and each layer Kind remains a subclass of the corresponding Base Model positional Kind family. The Knowledge positions are Context / Interaction / Role / Actor in that order, with `ContextKind` inheriting the Base Model ContextKind family and `InteractionKind` inheriting the Base Model SubjectKind family.

Every object model MUST provide deterministic URI-keyed access to Statements, Resources, Occurrences, and Kinds, plus `toStatements()` and `toNQuads()`. The inverse deserializer MUST reconstruct equivalent model objects from the shared RDF representation. A low-level RDF4J quad record, a serialized URI-identified Statement resource, and an in-memory parsed `Statement` object are distinct identities/abstractions and MUST NOT be conflated.

Object-model snapshots are immutable. A process returns an updated snapshot or explicit delta, match bindings, diagnostics, and provenance. Repository reads/writes and message publication are outside the pure transformation core and are performed behind explicit State/IO boundaries.

## 10.11 Provenance, reproducibility, and truth maintenance {#10.11-provenance,-reproducibility,-and-truth-maintenance}

Every match, candidate transformation, accepted alignment, Kind aggregation, Context/Interaction grouping, or generated Statement MUST be traceable. Its provenance includes, as applicable, source Statement/Resource/Occurrence URIs; parsed object-model version; root and child TDS URIs/versions; resolved Kind URIs/signatures; layer/process version; evidence and rule versions; transformation input/output bindings; confidence or uncertainty; assertion status; and resulting Statement URI(s).

Source assertions remain distinguishable from inferred, aligned, generated, materialized, superseded, and invalidated Statements. Dependency tracking MUST support invalidation and recomputation when source evidence, Type Definition Statements, Kind definitions, mappings, schema axioms, or process policies change.

## 10.12 Errors, ambiguity, and incremental recomputation {#10.12-errors,-ambiguity,-and-incremental-recomputation}

The FTE MUST return explicit results for exact, partial, ambiguous, conflicting, unsupported, cyclic, and invalid matches. It MUST NOT silently choose among competing Kind resolutions or fill missing information. Match caches are keyed by stable Statement/Occurrence identity and the versions of the TDS hierarchy, Kind signatures, schema, and process configuration. Only affected patterns and dependent object-model partitions need to be reevaluated after a delta.

A failed transformation plan leaves the parsed model unchanged. An accepted `Augmentation::align` materialization is represented as a separate derived Statement with a stable URI and complete evidence chain. An Activation candidate does not become an executed Interaction without execution evidence and an authorized effect boundary.

## 10.13 Core FTE responsibilities {#10.13-core-fte-responsibilities}

The FTE responsibilities are intentionally limited to:

- For each process invocation, select and traverse the relevant Data, Information, and Knowledge root TDS hierarchies and their explicitly hierarchical child productions.  
- Match parsed Statement/Occurrence structures to Type Definition Statement patterns.  
- Resolve existing links and bindings through parsed Kind functional signatures.  
- Evaluate positional, hierarchical, cardinality, and declared attribute constraints.  
- Return exact / partial / ambiguous / invalid match results and diagnostics.  
- Produce bounded, pure transformation plans for the owning Augmentation process.  
- Preserve TDS, Kind, Statement, Occurrence, and evidence provenance in each result.

The FTE MUST NOT parse N-Quads, hydrate/persist object models, induce/register productions, entail new links, commit repository changes, or execute application behaviors.

## 10.14 Governing invariants {#10.14-governing-invariants}

1. **One common RDF representation:** Base, Data, Information, and Knowledge object models are views over the same URI identity graph and N-Quads profile.  
2. **TDS-driven productions:** each layer begins at its declared root TDS; every child production is a hierarchical TDS with explicit parent Occurrence and Context-role Kind.  
3. **Parsed object model input:** FTE operates only on hydrated model Statement/Occurrence objects, never on raw N-Quads text or isolated RDF4J quad records.  
4. **Kind roles remain distinct:** a positional role Kind is not the same as the player Kind/nonterminal.  
5. **Matching is not materialization:** FTE pattern matches and resolves existing links; Alignment alone entails and materializes new links / Statement occurrences.  
6. **Aggregation is all-layer:** `Augmentation::aggregate` performs Kind aggregation across Data, Information, and Knowledge models.  
7. **Alignment is all-layer:** `Augmentation::align` performs matching, completion, and materialization across all three models.  
8. **Activation is all-layer:** `Augmentation::activate` aggregates Contexts and current / possible Interactions across all three models.  
9. **Parsing is not inference:** Rio, deserializers, and SAIL view hydration do not infer new data-level links or derive missing semantic Statements.  
10. **Identity and provenance are preserved:** URI identities, CSPO positions, Context graph-name URI, hierarchy, Kind bindings, status, and derivation lineage survive round trips.  
11. **Observed is not inferred; possible is not executed:** epistemic and lifecycle statuses remain distinct.  
12. **Pure transformations, controlled effects:** the FTE is deterministic for fixed inputs and versions; repository persistence, message publication, and external effects are explicit IO operations.

# 11\. Formal Concept Analysis (FCA) Component {#11.-formal-concept-analysis-(fca)-component}

## 11.1 Purpose {#11.1-purpose}

FCA is an inference technique for discovering shared attributes, formal concepts, Kinds, and relational schemas from observed Base Model structures. It operates over incidence relations derived from reified Statements.

FCA is integrated into production-candidate discovery and functional merge to discover common semantic structures and generalizations. It operates over typed deserialized object-model values as well as the Base Model graph: `AggregationStatement`, `AlignmentStatement`, and `ActivationStatement` supply layer-specific CSPO Occurrence views without flattening away their Base Model identities or production bindings.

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

The resulting concept lattice can reveal semantic generalizations and specializations, candidate Kinds and productions, attribute implications, structural similarities, and schema correspondences. A concept is evidence for semantic induction, not an authoritative business classification until validated through the relevant Kind definition Statements and FTE Type Definition Statement patterns.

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

Inferred productions must be validated before publication. For a layer-specific result, FCA proposes Kind/production candidates from the relevant typed Statement and Occurrence incidence structures; the FTE encodes an accepted production with the positional Kind Resources as the corresponding Statement Occurrences' `player` non-terminals. The accepted production is registered as a hierarchical Type Definition Statement; the layer deserializer then hydrates its typed Statement/Kind projection on the next model refresh, while the FCA concept and its incidence evidence remain provenance.

## 11.8 FCA-driven merge {#11.8-fca-driven-merge}

During merge, FCA can:

1. Construct a formal context from existing and incoming structures.  
2. Compute relevant concepts.  
3. Identify common semantic attributes.  
4. Suggest generalizations or specializations.  
5. Supply candidate unifications.  
6. Contribute evidence to semantic derivation.

FCA does not directly overwrite or merge source Statements. It contributes candidate derivations to the functional Merge stream for the owning `AggregationObjectModel`, `AlignmentObjectModel`, or `ActivationObjectModel`; a resulting layer-specific Statement is admitted only after it is represented as a hierarchical Type Definition Statement, registered at the appropriate root, and hydrated/validated by the layer object-model adapter.

## 11.9 Incremental FCA {#11.9-incremental-fca}

The implementation should update affected incidence relationships and concepts incrementally as new Statements arrive.

# 12\. Contextual Prime Product Embeddings (CPPE) Component {#12.-contextual-prime-product-embeddings-(cppe)-component}

## 12.1 Purpose {#12.1-purpose}

CPPE is a deterministic numerical indexing and comparison proposal based on assigning prime identifiers to Resources and calculating products that encode selected occurrence contexts. It supports candidate filtering and contextual comparison during Kind resolution, grammar recognition, Alignment, and Activation. It is an auxiliary index over the semantic graph, not a replacement for the graph, FCA, or the FTE.

Each Resource MAY be assigned a unique prime ID by the Registry / Index services. The embedding profile MUST specify which related Resources, Occurrences, CSPO positions, ContextKinds, and hierarchy axes contribute to each calculation. CPPE indexes may be attached to `AggregationStatement`, `AlignmentStatement`, and `ActivationStatement` records through stable Statement/Occurrence URIs; they MUST NOT replace those typed objects or their inherited Base Model links. Numeric matches remain candidate evidence and MUST be checked against the actual Statements and grammar.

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

Equivalently, the instance components are factors of their corresponding schema components. This is a high-speed candidate check for Type Definition Statement matching; FTE pattern matching MUST still resolve the production's Kind nonterminals and validate the concrete CSPO positions, ContextKind, constraints, and provenance.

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

At query time, the Index Service retrieves the two source Instance RCVs, calculates `RCV_hypothetical = compose(RCV1, RCV2)`, retrieves `RCV_knowsLanguage_schema`, and applies `isInstanceOf`. A successful numeric test is candidate evidence only; the FTE matches both source Type Definition Statement paths and resolves the shared `:Orion` Resource and existing Kind / ContextKind links; any new link or Statement requires `Augmentation::align` materialization.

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

CPPE SHOULD be used as an index and candidate-selection / evidence mechanism alongside explicit graph and grammar validation. Its inputs and results MUST retain references to the typed layer Statement (`AggregationStatement`, `AlignmentStatement`, or `ActivationStatement`) and the exact Occurrence / Kind bindings used to calculate the embedding. It MUST NOT be treated as the sole proof of semantic equivalence or correctness.

Prime products can grow rapidly. Actual cost depends on operand size, factor growth, index strategy, and update frequency; Constant-time lookup claims MUST NOT be assumed. Implementations MUST document bounds, caching, arbitrary-precision arithmetic, snapshot consistency, collision / identifier-migration handling, and profile versioning. The unique factorization property applies only to a stable, injective assignment of distinct primes to Resource identities; changing the Registry mapping invalidates affected embeddings.

Any CPPE inference formula used for property chains, analogy, or state transitions MUST be formally specified and tested before it can materialize authoritative Statements. Each numeric result MUST retain a graph-level explanation, profile version, source snapshot, and the exact input Statement and hierarchy references.

## 12.10 FCA and CPPE cooperation {#12.10-fca-and-cppe-cooperation}

FCA discovers recurring attribute structures and generalizations. CPPE evaluates contextual patterns and relational compatibility. The FTE consumes their candidate evidence together with hierarchical Type Definition Statement patterns and parsed Kind signatures; the owning layer process decides materialization.

Neither FCA nor CPPE independently commits a semantic merge. FCA discovers concept structure from incidence data; CPPE provides deterministic contextual signatures and candidate filtering. A combined result MUST preserve which evidence came from FCA, CPPE, exact graph matching, ontology axioms, or probabilistic models.

**Layer contribution:** Aggregation uses prime identifiers and contextual signatures to index candidate type / state patterns; Alignment uses Contains, Intersection, Axis Shift, and ratio comparison to prioritize ontology and dimensional matches; Activation uses Composition and transition signatures to find candidate role / state-flow patterns. In every case, hierarchical Statements remain the explanation and semantic record, while CPPE remains an auxiliary index.

# 13\. Machine Learning (ML) Component {#13.-machine-learning-(ml)-component}

The ML component provides optional statistical inference for the Data, Information, and Knowledge layers. It consumes graph-derived features and produces scored candidate classifications, clusters, correspondences, and state-flow estimates. The component is advisory: the layer's upper grammar, FTE matching and layer-process validation, provenance rules, and authorization policies determine whether a prediction is materialized.

## 13.1 Purpose {#13.1-purpose}

ML complements deterministic FTE, FCA, and CPPE processing where the evidence is incomplete, noisy, probabilistic, or too large for exhaustive rule-based comparison. It MUST expose the model, feature, training-data, and inference versions used for each prediction. An ML result MUST NOT be treated as an observed fact or proof of identity, causality, or authorization.

## 13.2 Graph-derived features and training evidence {#13.2-graph-derived-features-and-training-evidence}

Feature extraction MAY use Resource and Occurrence properties; the typed CSPO links of `AggregationStatement`, `AlignmentStatement`, and `ActivationStatement`; their positional role Kinds; Kind declarations and type/state hierarchies; hierarchical parent links and ContextKinds; shared parent Statement occurrence collections; explicit ordering and PCN history; dimensional Facts, Axes, and Values; FCA concept memberships; CPPE contextual signatures; source quality and provenance; and previously validated outcomes. Every feature set MUST retain the source Statement URI, layer model, grammar version, and exact Occurrence/Kind bindings from which it was derived.

Training labels MUST be traceable to an approved source, reviewed outcome, or validated derivation. Predicted values, unverified candidates, and derived data MUST NOT silently become ground-truth labels. Training and evaluation splits SHOULD account for source, entity, and time boundaries to reduce leakage. Sensitive source attributes MUST be governed by the applicable data policy and SHOULD be excluded unless their use is explicitly authorized.

## 13.3 Layer-specific ML responsibilities {#13.3-layer-specific-ml-responsibilities}

### 13.3.1 Aggregation — classification {#13.3.1-aggregation-—-classification}

Classification models propose Resource class, SubjectKind, PredicateKind, ObjectKind, ContextKind, type, and state assignments from observed Occurrence patterns, attributes, values, and hierarchy evidence. The FTE matches each candidate against the active hierarchical Kind-definition Type Definition Statements; `Augmentation::aggregate` decides whether a supported Kind grouping is accepted. The output may enrich candidate Kind resolution; it does not rewrite the source assertion.

### 13.3.2 Alignment — clustering {#13.3.2-alignment-—-clustering}

Clustering models group candidate-equivalent Resources, Kinds, schemas, and dimensional structures across sources. They may propose ontology matches, links, completion candidates, and dimensional order groupings. Each candidate is evaluated against the relevant Fact hierarchy: the Fact's direct Context reference identifies its dimensional scope, and its ContextRole identifies the axis / ordering relationship. Cluster membership is not identity; identity consolidation requires an explicit resolution policy and supporting evidence.

### 13.3.3 Activation — regression {#13.3.3-activation-—-regression}

Regression models estimate outcomes or transition likelihoods from interaction context, participating actors and roles, n-ary composition Statements, state history, and PCN evidence. They may propose role relationships, state-flow values, or candidate interaction outcomes. An estimate remains a prediction until validated; it MUST NOT be represented as an executed interaction or committed state change without execution evidence and authorization.

## 13.4 Runtime and implementation option: Apache Spark {#13.4-runtime-and-implementation-option:-apache-spark}

The ML component SHOULD expose a technology-neutral inference and training interface. **Apache Spark with MLlib is an optional implementation candidate** when data volume, distributed feature preparation, or batch/stream processing warrants a cluster runtime. It is not a Base Model requirement and MUST NOT be imposed on deployments whose workload is adequately served by a local or alternative ML runtime.

A Spark-backed implementation may provide distributed feature extraction, training, model evaluation, batch scoring, and streaming inference. Model artifacts and feature definitions MUST be versioned independently from the semantic grammar; an adapter maps prediction outputs to candidate Base Model evidence without making Spark-specific structures part of the CSPO model.

## 13.5 Model governance and semantic materialization {#13.5-model-governance-and-semantic-materialization}

Every prediction MUST retain the model/version, feature schema/version, training-data reference or snapshot, inference time, confidence or uncertainty information, and source Statement / hierarchy references. The system SHOULD monitor drift, calibration, false-positive rates, and layer-specific acceptance outcomes.

The acceptance path is: ML prediction → candidate typed layer Statement or Kind assignment (`AggregationStatement`, `AlignmentStatement`, or `ActivationStatement`) → FTE Type Definition Statement patterns and positional Kind/ContextKind validation → owning layer object-model update → layer policy decision → accepted derived Statement, if approved. Rejected and unresolved predictions remain auditable evidence and MUST NOT be silently discarded. ML MUST NOT bypass the Orchestrator's versioning, provenance, idempotency, or commit boundaries.

# 14\. Eclipse RDF4J triple store and SAIL implementation {#14.-eclipse-rdf4j-triple-store-and-sail-implementation}

The triple-store implementation for the Augmentation Base Model and the three layer models MUST be **Eclipse RDF4J**. RDF4J provides the RDF `Repository` API for repository-level access and the Storage And Inference Layer (SAIL) API for pluggable storage, query, transaction, inference, and stackable view behavior. The canonical interchange and message representation remains N-Quads as specified in Section 3.1.

## 14.1 Repository topology and ownership {#14.1-repository-topology-and-ownership}

The runtime MUST expose one RDF4J `Repository` instance for each model:

| Repository | Schema / Type Definition Statements | Responsibility |
| :---- | :---- | :---- |
| `augmentationRepository` | Base Model primitive type definitions and base RDFS / OWL vocabulary | Canonical persistence of source and accepted augmented Base Model Statements, Resource/Occurrence/Kind identities, and provenance. |
| `aggregationRepository` | Data (Aggregation) RDFS / OWL schema and root TDS | Data-layer view of the shared Base Model; exposes Class, Instance, Attribute, Value and their Kinds. |
| `alignmentRepository` | Information (Alignment) RDFS / OWL schema and root TDS | Information-layer view of the shared Base Model; exposes Dimensions, Facts, Axes, AxisValues, and accepted correspondence derivations. |
| `activationRepository` | Knowledge (Activation) RDFS / OWL schema and root TDS | Knowledge-layer view of the shared Base Model; exposes Contexts, Interactions, Roles, Actors, and behavioral structures. |

The Augmentation Base Model Repository is the canonical repository and has its own Base Model grammar. The Data, Information, and Knowledge repositories (retaining their historic Aggregation, Alignment, and Activation IDs) are schema/TDS-driven views of that Base Model Repository, not alternative canonical stores and not independent identity spaces. Each layer Repository MUST preserve the source Statement and Resource URIs and expose source statements through a delegated view of the Base Model repository. Layer-derived statements, parse bindings, grammar artifacts, and derivations MAY be materialized in layer-specific named graphs/contexts or dedicated layer storage, but MUST retain links to the source Base Model identities and provenance. A layer view MUST NOT silently copy a source assertion under a new semantic identity.

The four Repository objects are separate logical access points with separate grammar bindings, namespaces, layer contexts, transaction boundaries, and lifecycle configuration. Their physical persistence MAY share a common SAIL backing store when the view implementation supports it; otherwise, layer storage MUST maintain a consistent, provenance-linked projection of the Base Model Repository. The implementation MUST document which arrangement is deployed. RDF4J `RepositoryConnection` objects are acquired per operation/thread and MUST be closed; transactional updates use `begin`, `commit`, and `rollback` as appropriate.

A representative construction is:

```java
Sail augmentationSail = new NativeStore(augmentationDataDirectory);
Repository augmentationRepository = new SailRepository(augmentationSail);

Repository aggregationRepository = new SailRepository(
    new LayerViewSail(augmentationSail, aggregationGrammar));
Repository alignmentRepository = new SailRepository(
    new LayerViewSail(augmentationSail, alignmentGrammar));
Repository activationRepository = new SailRepository(
    new LayerViewSail(augmentationSail, activationGrammar));
```

This is an architectural scaffold: the deployed implementation MUST centralize initialization/shutdown ownership for a shared backing SAIL, or provide separate backing SAILs and an explicit synchronized Base Model projection. It MUST NOT initialize or shut down a shared SAIL independently through multiple Repository wrappers.

## 14.2 RDFS / OWL schema artifacts {#14.2-rdfs-/-owl-schema-artifacts}

Each logical layer has a versioned RDFS / OWL schema artifact and a root Type Definition Statement hierarchy. The layer root signatures are:

| Logical layer | Root Type Definition Statement | Context Kind | Subject Kind | Predicate Kind | Object Kind |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Data / Aggregation | `Class : (Class, Instance, Attribute, Value)` | `ClassKind` | `InstanceKind` | `AttributeKind` | `ValueKind` |
| Information / Alignment | `Dimension : (Dimension, Fact, Axis, AxisValue)` | `DimensionKind` | `FactKind` | `AxisKind` | `AxisValueKind` |
| Knowledge / Activation | `Context : (Context, Interaction, Role, Actor)` | `ContextKind` | `InteractionKind` | `RoleKind` | `ActorKind` |

The schema artifacts SHOULD use `rdfs:Class`, `rdfs:subClassOf`, `rdf:Property`, `rdfs:subPropertyOf`, `rdfs:domain`, and `rdfs:range` for declared type/property relationships. OWL MAY express equivalence, disjointness, inverse properties, property chains, restrictions, and other supported axioms. The exact reasoner profile MUST be declared; storing OWL triples alone does not enable OWL entailment.

The canonical productions remain reified CSPO Type Definition Statements, not native parser grammar rules. Each production's Context position directly references its parent Occurrence and its other position Occurrences identify the applicable Kind nonterminals or Resource terminals. The positional role Kind and player Kind remain distinct. RDFS/OWL schema reasoning MAY classify or expose declared subclass/subproperty relationships through the configured SAIL stack; it MUST NOT silently create data-level correspondences in the object deserializer. Data-level links / Statement entailment are owned by `Augmentation::align`.

## 14.3 Shared-model SAIL view and object-model adapters {#14.3-shared-model-sail-view-and-object-model-adapters}

Each layer Repository MUST be exposed through an RDF4J SAIL stack over the same Base Model identity graph. A layer-specific SAIL view may expose schema-derived types and layer contexts while delegating storage to the Base Model SAIL. Separate logical Repository objects and layer-specific namespaces/contexts are permitted, but they MUST preserve the same Resource, Occurrence, and Statement URIs; no view may mint a replacement URI for a source assertion.

A suitable adapter contract is:

```java
interface LayerObjectModelAdapter<M extends LayerObjectModel> {
  URI layerId();
  String schemaVersion();
  String typeDefinitionSetVersion();
  Model rdfsOwlSchema();
  M deserialize(BaseModelObjectModel baseModel,
                Model explicitLayerMetadata);
  Model serializeToBaseModel(M layerModel);
}

interface LayerViewSailBinding<M extends LayerObjectModel> {
  Sail baseModelDelegate();
  LayerObjectModelAdapter<M> objectModelAdapter();
  // Exposes the shared RDF graph and explicitly typed layer projections.
  // Does not pattern-match productions or entail missing data links.
}

final class LayerViewSail extends AbstractNotifyingSail
                           implements StackableSail {
  Sail delegate; // shared Augmentation Base Model SAIL
  LayerViewSailBinding<?> binding;
}
```

The implementation SHOULD reuse RDF4J `AbstractSail` / `AbstractSailConnection`, `AbstractNotifyingSail` / `AbstractNotifyingSailConnection`, and stackable/delegating SAIL APIs as appropriate. Rio N-Quads readers/writers handle syntax conversion; Repository / RepositoryConnection handles query and transactional persistence; SAIL handles shared storage and configured inference/view behavior; the layer adapter performs explicit deserialization / serialization. The FTE is invoked by the owning Merge process after object hydration, not by the parser or SAIL's storage callback.

For schema reasoning, deployments MAY compose the shared base SAIL with `SchemaCachingRDFSInferencer` and a declared OWL-capable reasoner where required. `CustomGraphQueryInferencer` MAY support repeatable SPARQL CONSTRUCT rules, and `ShaclSail` MAY validate shape constraints. Reasoner choice and supported semantics MUST be explicit and versioned. SAIL inference configuration MUST distinguish schema closure from application-level matching/completion; only `Augmentation::align` materializes accepted new data links and Statement occurrences.

SAIL views MUST preserve unresolved and ambiguous matches as evidence rather than mutating the source graph. When a layer view is asynchronous, it MUST expose the source snapshot/version and projection watermark. Transaction completion and change notifications MUST be replayable and idempotent. A SAIL adapter MUST NOT conflate deserialization, FTE matching, an Augmentation process, and persistence as one opaque side effect.

## 14.4 Fold, Merge, and Unfold repository lifecycle {#14.4-fold,-merge,-and-unfold-repository-lifecycle}

**Fold / deserialization** begins when RDF4J Rio reads an N-Quads dataset and returns RDF4J quad records. The Orchestrator applies source records to the Base Model Repository in a transaction. The Base Model deserializer groups records by URI-identified reified Statement resources, resolves their Occurrence and Resource links, and hydrates `BaseModelObjectModel`. A layer adapter projects the same URI graph into its typed layer object model:

| Logical view / repository | Typed Statement object | Hydrated object model |
| :---- | :---- | :---- |
| Data / `aggregationRepository` | `AggregationStatement` | `AggregationObjectModel` |
| Information / `alignmentRepository` | `AlignmentStatement` | `AlignmentObjectModel` |
| Knowledge / `activationRepository` | `ActivationStatement` | `ActivationObjectModel` |

This step does not perform TDS derivation, Kind aggregation, correspondence inference, Context/Interaction aggregation, or missing-link completion. The deserializer may use explicit `rdf:type`, `rdfs:subClassOf`, and configured schema entailment to project types, but MUST only hydrate links present in the represented graph or explicitly supplied schema view. It MUST keep RDF4J quad records distinct from the semantic parsed Statement objects that they collectively describe.

**Merge** operates on the immutable typed object-model values. The appropriate phase invokes `Augmentation::aggregate`, `Augmentation::align`, or `Augmentation::activate`, each with all-layer scope. The FTE matches parsed Statement/Occurrence instances against the active root/descendant TDS hierarchy and resolves existing Kind signatures. It returns bindings and transformation plans. The process layer decides updates; Alignment alone may entail and materialize new links or Statement occurrences. FCA, CPPE, ML, RDFS/OWL, SPARQL rules, and constraints contribute candidate evidence under the process-specific policy.

**Unfold / serialization** asks the updated layer model for `toStatements()` and `toNQuads()`. The adapter serializes the same Base Model reification representation, adding only explicitly linked typed-view or derivation metadata. Rio writes the resulting N-Quads dataset. The Orchestrator validates the RDF syntax, graph-name C semantics, URI identity, source/provenance links, and version metadata, then applies accepted data in one RDF4J transaction. The resulting Base Model dataset is visible through every layer SAIL view.

All layer models are serializable views of the same graph, not independent formats. Unfold MUST NOT serialize a layer's `Class`, `Dimension`, or `Context` root as if it replaced the Base Model's primitive CSPO projection. It preserves each typed layer occurrence as an explicitly typed Occurrence, linked to the common Base Model Statement and source identity. The graph-name URI remains the concrete Context Occurrence URI for the reified Statement being serialized.

## 14.5 Transactions, provenance, and invariants {#14.5-transactions,-provenance,-and-invariants}

All RDF4J repository writes MUST use explicit transaction boundaries for multi-statement updates. A failed parse, grammar-version mismatch, validation failure, or failed merge/unfold MUST roll back the corresponding transaction or leave a clearly recorded uncommitted candidate delta; it MUST NOT leave a partially materialized authoritative model. Repository connections are scoped to the operation/thread and closed deterministically. Source statement ingestion, layer projection, grammar artifact registration, and Unfold publication MUST be idempotent with respect to stable Statement URIs and source/message identifiers.

The implementation MUST preserve:

- one canonical Augmentation Base Model identity space and its primitive type definitions;  
- one RDF4J Repository endpoint for the Base Model and one logical view each for Data, Information, and Knowledge (historic Aggregation, Alignment, and Activation identifiers);  
- schema/grammar-driven layer views over the Base Model repository, with explicit layer contexts and version bindings;  
- N-Quads graph-name semantics: graph name \= Context Occurrence URI, with Context-role Kind represented separately;  
- typed Statement subclasses and their same-identity typed Occurrence references;  
- positional Kind inheritance and Kind Resources as Type Definition Statement nonterminals;  
- distinct source, grammar-definition, layer-instance, inferred, generated, accepted, and committed Statements;  
- transactional updates, provenance, grammar versions, derivation links, and replayable layer-view refresh;  
- separation of RDF parsing, object-model hydration, FTE pattern matching, Augmentation processes, serialization, repository persistence, and external datasource effects.

RDF4J-specific implementation references: [Repository API](https://rdf4j.org/documentation/programming/repository/), [SAIL API](https://rdf4j.org/documentation/reference/sail/), [Repository and SAIL configuration](https://rdf4j.org/documentation/reference/configuration/), and [Rio parsing/writing](https://rdf4j.org/documentation/programming/rio/).