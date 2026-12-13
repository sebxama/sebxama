# **Application Intelligence** {#application-intelligence}

## Semantic Streams Augmentation {#semantic-streams-augmentation}

2026 Sebastián Samaruga. [https\://sebxama.blogspot.com](https://sebxama.blogspot.com)

This work is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

**Table of contents:**

- [Application Intelligence](#application-intelligence)
- [Semantic Streams Augmentation](#semantic-streams-augmentation)
- [Document conventions](#document-conventions)
- [1. Purpose and scope](#1.-purpose-and-scope)
  - [1.1 Purpose](#1.1-purpose)
  - [1.2 Architectural vision](#1.2-architectural-vision)
  - [1.3 In scope](#1.3-in-scope)
  - [1.4 Out of scope unless separately specified](#1.4-out-of-scope-unless-separately-specified)
  - [1.5 Summary](#1.5-summary)
    - [1.5.1 Infer Intra and Inter Application Use Cases](#1.5.1-infer-intra-and-inter-application-use-cases)
    - [1.5.2 Features Exposing the Unified Systems Facade](#1.5.2-features-exposing-the-unified-systems-facade)
    - [1.6 Central architectural principle](#1.6-central-architectural-principle)
    - [1.7 Architectural flow](#1.7-architectural-flow)
- [2. Core concepts and terminology](#2.-core-concepts-and-terminology)
- [3. Foundational CSPO semantic model](#3.-foundational-cspo-semantic-model)
  - [3.1 Base entities](#3.1-base-entities)
    - [3.1.1 Common Base Model Representation Statements](#3.1.1-common-base-model-representation-statements)
    - [3.1.1.1 Base Model primitive entity object model](#3.1.1.1-base-model-primitive-entity-object-model)
    - [3.1.2 Resources](#3.1.2-resources)
    - [3.1.3 Occurrences](#3.1.3-occurrences)
    - [3.1.4 Context, Subject, Predicate, Object Resources](#3.1.4-context,-subject,-predicate,-object-resources)
      - [3.1.4.1 Context](#3.1.4.1-context)
      - [3.1.4.2 Subject](#3.1.4.2-subject)
      - [3.1.4.3 Predicate](#3.1.4.3-predicate)
      - [3.1.4.4 Object](#3.1.4.4-object)
  - [3.2 Statements](#3.2-statements)
    - [3.2.1 Instance Definition Statements Interpretation](#3.2.1-instance-definition-statements-interpretation)
    - [3.2.2 Hierarchical Statements Interpretation](#3.2.2-hierarchical-statements-interpretation)
    - [3.2.3 Type Definition Statements Interpretation](#3.2.3-type-definition-statements-interpretation)
    - [3.2.4 Statements Reification](#3.2.4-statements-reification)
  - [3.3 Resource and occurrence semantics](#3.3-resource-and-occurrence-semantics)
  - [3.4 Kinds](#3.4-kinds)
    - [3.4.1 Kind type and state](#3.4.1-kind-type-and-state)
      - [3.4.1.1 Kinds type and state Statements model](#3.4.1.1-kinds-type-and-state-statements-model)
  - [3.5 Kinds as extensional functional definitions](#3.5-kinds-as-extensional-functional-definitions)
  - [3.6 Kinds Statements Reification](#3.6-kinds-statements-reification)
    - [3.6.2 Kind Definition Hierarchical Statement Patterns](#3.6.2-kind-definition-hierarchical-statement-patterns)
    - [3.6.3 Meta-Kinds and Grammar Hierarchies](#3.6.3-meta-kinds-and-grammar-hierarchies)
  - [3.7 Kinds Aggregation](#3.7-kinds-aggregation)
    - [3.7.1 Context Kind](#3.7.1-context-kind)
    - [3.7.2 Subject Kind](#3.7.2-subject-kind)
    - [3.7.3 Predicate Kind](#3.7.3-predicate-kind)
    - [3.7.4 Object Kind](#3.7.4-object-kind)
    - [3.8 Kinds as Grammatical and Functional Entities](#3.8-kinds-as-grammatical-and-functional-entities)
- [4. Hierarchical Statements and contextual axes](#4.-hierarchical-statements-and-contextual-axes)
  - [4.1 Purpose](#4.1-purpose)
  - [4.2 Hierarchical structure](#4.2-hierarchical-structure)
  - [4.3 ContextKind inference from SPO occurrence roles](#4.3-contextkind-inference-from-spo-occurrence-roles)
  - [4.4 Upper hierarchy axes](#4.4-upper-hierarchy-axes)
    - [4.4.1 Containment](#4.4.1-containment)
    - [4.4.2 Ordering](#4.4.2-ordering)
    - [4.4.3 Composition and n-ary relationship roles](#4.4.3-composition-and-n-ary-relationship-roles)
    - [4.4.4 Type hierarchy](#4.4.4-type-hierarchy)
    - [4.4.5 State hierarchy](#4.4.5-state-hierarchy)
  - [4.5 Aggregation of Statements sharing a parent Statement](#4.5-aggregation-of-statements-sharing-a-parent-statement)
  - [4.6 Root and upper hierarchy alignment Statements](#4.6-root-and-upper-hierarchy-alignment-statements)
  - [4.7 Previous, Current, and Next (PCN) traversal](#4.7-previous-current-next-pcn-traversal)
  - [4.8 Evidence-bounded hierarchy induction](#4.8-evidence-bounded-hierarchy-induction)
  - [4.9 Hierarchical schemas and instances](#4.9-hierarchical-schemas-and-instances)
- [5. Application Intelligence Augmentation pipeline](#5.-application-intelligence-augmentation-pipeline)
  - [5.1 Three layers](#5.1-three-layers)
    - [5.1.1 Unified Underlying Base Model](#5.1.1-unified-underlying-base-model)
    - [5.1.2 Streaming Agents Augmentation Pipeline](#5.1.2-streaming-agents-augmentation-pipeline)
  - [5.2 Layers Apply, Fold, Merge, and Unfold](#5.2-layers-apply,-fold,-merge,-and-unfold)
  - [5.3 Resources Activation](#5.3-resources-activation)
    - [5.3.1 Functional State IO](#5.3.1-functional-state-io)
    - [5.3.1.1 Homoiconic Approach](#5.3.1.1-homoiconic-approach)
  - [5.4 Layer-specific upper grammars](#5.4-layer-specific-upper-grammars)
    - [5.4.1 Aggregation upper grammar](#5.4.1-aggregation-upper-grammar)
    - [5.4.2 Alignment upper grammar](#5.4.2-alignment-upper-grammar)
    - [5.4.3 Activation upper grammar](#5.4.3-activation-upper-grammar)
  - [5.5 Augmentation Layers Agents](#5.5-augmentation-layers-agents)
    - [5.5.1 Augmentation Orchestrator Service Agent](#5.5.1-augmentation-orchestrator-service-agent)
    - [5.5.2 Aggregation Layer Service Agent](#5.5.2-aggregation-layer-service-agent)
      - [5.5.2.1 Aggregation Layer Apply](#5.5.2.1-aggregation-layer-apply)
      - [5.5.2.2 Aggregation Layer Fold](#5.5.2.2-aggregation-layer-fold)
      - [5.5.2.3 Aggregation Layer Merge](#5.5.2.3-aggregation-layer-merge)
      - [5.5.2.4 Aggregation Layer Unfold](#5.5.2.4-aggregation-layer-unfold)
    - [5.5.3 Alignment Service Agent](#5.5.3-alignment-service-agent)
      - [5.5.3.1 Alignment Layer Apply](#5.5.3.1-alignment-layer-apply)
      - [5.5.3.2 Alignment Layer Fold](#5.5.3.2-alignment-layer-fold)
      - [5.5.3.3 Alignment Layer Merge](#5.5.3.3-alignment-layer-merge)
      - [5.5.3.4 Alignment Layer Unfold](#5.5.3.4-alignment-layer-unfold)
    - [5.5.4 Activation Service Agent](#5.5.4-activation-service-agent)
      - [5.5.4.1 Activation Layer Apply](#5.5.4.1-activation-layer-apply)
      - [5.5.4.2 Activation Layer Fold](#5.5.4.2-activation-layer-fold)
      - [5.5.4.3 Activation Layer Merge](#5.5.4.3-activation-layer-merge)
      - [5.5.4.4 Activation Layer Unfold](#5.5.4.4-activation-layer-unfold)
    - [5.5.5 Helper Services](#5.5.5-helper-services)
      - [5.5.5.1 Registry Service](#5.5.5.1-registry-service)
      - [5.5.5.2 Naming Service](#5.5.5.2-naming-service)
      - [5.5.5.3 Index Service](#5.5.5.3-index-service)
    - [5.5.6 Cross-layer component collaboration](#5.5.6-cross-layer-component-collaboration)
- [6. Messaging and streaming infrastructure](#6.-messaging-and-streaming-infrastructure)
  - [6.1 Messaging model](#6.1-messaging-model)
  - [6.2 Stream topics and agents](#6.2-stream-topics-and-agents)
  - [6.3 Reliability requirements](#6.3-reliability-requirements)
  - [6.4 Messaging Pipeline](#6.4-messaging-pipeline)
    - [6.4.1 Base Model Messages Format Representation](#6.4.1-base-model-messages-format-representation)
- [7. Functional Merge Components Approaches](#7.-functional-merge-components-approaches)
  - [7.1 Semantic Grammar Engine component-driven functional merge](#7.1-semantic-grammar-engine-component-driven-functional-merge)
    - [7.1.1 Inputs and outputs](#7.1.1-inputs-and-outputs)
  - [7.2 FCA component-driven functional merge](#7.2-fca-component-driven-functional-merge)
    - [7.2.1 Inputs and outputs](#7.2.1-inputs-and-outputs)
  - [7.3 CPPE component-driven functional merge](#7.3-cppe-component-driven-functional-merge)
    - [7.3.1 Inputs and outputs](#7.3.1-inputs-and-outputs)
  - [7.4 ML component-driven functional merge](#7.4-ml-component-driven-functional-merge)
    - [7.4.1 Inputs and outputs](#7.4.1-inputs-and-outputs)
  - [7.5 Layer/component collaboration](#7.5-layer-component-collaboration)
- [8. Datasources](#8.-datasources)
  - [8.1 Datasource adapters](#8.1-datasource-adapters)
    - [8.1.1 State / IO Functional Monadic Approach](#8.1.1-state-io-functional-monadic-approach)
- [9. Unified API facade and agent integration](#9.-unified-api-facade-and-agent-integration)
  - [9.1 Dynamic Contexts and Interactions API](#9.1-dynamic-contexts-and-interactions-api)
  - [9.2 Resource representation and navigational state](#9.2-resource-representation-and-navigational-state)
  - [9.3 MCP binding](#9.3-mcp-binding)
  - [9.4 Distributed identity and endpoint discovery](#9.4-distributed-identity-and-endpoint-discovery)
  - [9.5 Dynamic API Endpoints](#9.5-dynamic-api-endpoints)
    - [9.5.1 Resource Representation and Navigational State](#9.5.1-resource-representation-and-navigational-state)
    - [9.5.2 State / IO Functional Monadic Approach](#9.5.2-state-io-functional-monadic-approach)
  - [9.6 Dynamic API Endpoints Dynamic Frontend](#9.6-dynamic-api-endpoints-dynamic-frontend)
- [10. Semantic Grammar Engine](#10.-semantic-grammar-engine)
  - [10.1 Purpose and scope](#10.1-purpose-and-scope)
  - [10.2 Semantic grammar model](#10.2-semantic-grammar-model)
  - [10.3 Kinds, productions, and semantic resolution](#10.3-kinds-productions-and-semantic-resolution)
    - [10.3.1 Kinds as nonterminals and resolvers](#10.3.1-kinds-as-nonterminals-and-resolvers)
    - [10.3.2 Productions as semantic objects](#10.3.2-productions-as-semantic-objects)
    - [10.3.3 Polymorphism and progressive completeness](#10.3.3-polymorphism-and-progressive-completeness)
  - [10.4 Statement foundation and self-description](#10.4-statement-foundation-and-self-description)
    - [10.4.1 CSPO graph model](#10.4.1-cspo-graph-model)
    - [10.4.2 Grammar represented in the semantic model](#10.4.2-grammar-represented-in-the-semantic-model)
  - [10.5 Levels of grammatical inference](#10.5-levels-of-grammatical-inference)
  - [10.6 Descriptive grammar and generative grammar](#10.6-descriptive-grammar-and-generative-grammar)
    - [10.6.1 Descriptive grammar](#10.6.1-descriptive-grammar)
    - [10.6.2 Generative grammar](#10.6.2-generative-grammar)
  - [10.7 Grammar induction and repository lifecycle](#10.7-grammar-induction-and-repository-lifecycle)
    - [10.7.1 Induction evidence](#10.7.1-induction-evidence)
    - [10.7.2 Induction process](#10.7.2-induction-process)
    - [10.7.3 Candidate production operations](#10.7.3-candidate-production-operations)
    - [10.7.4 Grammar repository and evolution](#10.7.4-grammar-repository-and-evolution)
  - [10.8 Parsing, interpretation, and validation](#10.8-parsing-interpretation-and-validation)
    - [10.8.1 Recognition and derivation are separate](#10.8.1-recognition-and-derivation-are-separate)
    - [10.8.2 Dynamic graph parsing](#10.8.2-dynamic-graph-parsing)
    - [10.8.3 Anomalies and grammar mismatch](#10.8.3-anomalies-and-grammar-mismatch)
  - [10.9 Layer-specific upper grammars](#10.9-layer-specific-upper-grammars)
    - [10.9.1 Aggregation](#10.9.1-aggregation)
    - [10.9.2 Alignment](#10.9.2-alignment)
    - [10.9.3 Activation](#10.9.3-activation)
  - [10.10 Semantic derivation and transformation](#10.10-semantic-derivation-and-transformation)
  - [10.11 Parser object models and runtime contract](#10.11-parser-object-models-and-runtime-contract)
  - [10.12 Provenance, reproducibility, and truth maintenance](#10.12-provenance-reproducibility-and-truth-maintenance)
  - [10.13 Core SGE responsibilities](#10.13-core-sge-responsibilities)
  - [10.14 Governing invariants](#10.14-governing-invariants)
- [11. Formal Concept Analysis (FCA) Component](#11.-formal-concept-analysis-fca-component)
  - [11.1 Purpose](#11.1-purpose)
  - [11.2 Complementary formal contexts](#11.2-complementary-formal-contexts)
  - [11.3 Schema inference workflow](#11.3-schema-inference-workflow)
  - [11.4 Incremental FCA and safeguards](#11.4-incremental-fca-and-safeguards)
  - [11.5 Formal context](#11.5-formal-context)
  - [11.6 Formal concepts](#11.6-formal-concepts)
  - [11.7 FCA-driven grammar induction](#11.7-fca-driven-grammar-induction)
  - [11.8 FCA-driven merge](#11.8-fca-driven-merge)
  - [11.9 Incremental FCA](#11.9-incremental-fca)
- [12. Contextual Prime Product Embeddings (CPPE) Component](#12.-contextual-prime-product-embeddings-cppe-component)
  - [12.1 Purpose](#12.1-purpose)
  - [12.2 Prime identifiers and Resource embeddings](#12.2-prime-identifiers-and-resource-embeddings)
  - [12.3 Relational Context Vectors and schema archetypes](#12.3-relational-context-vectors-and-schema-archetypes)
  - [12.4 CPPE operators](#12.4-cppe-operators)
  - [12.5 Instance checking and subsumption](#12.5-instance-checking-and-subsumption)
  - [12.6 Property-chain composition](#12.6-property-chain-composition)
  - [12.7 Graph pipeline algebra and stream actions](#12.7-graph-pipeline-algebra-and-stream-actions)
  - [12.8 Numerical querying and traversal](#12.8-numerical-querying-and-traversal)
  - [12.9 Role and constraints](#12.9-role-and-constraints)
  - [12.10 FCA and CPPE cooperation](#12.10-fca-and-cppe-cooperation)
- [13. Machine Learning (ML) Component](#13.-machine-learning-ml-component)
  - [13.1 Purpose](#13.1-purpose)
  - [13.2 Graph-derived features and training evidence](#13.2-graph-derived-features-and-training-evidence)
  - [13.3 Layer-specific ML responsibilities](#13.3-layer-specific-ml-responsibilities)
    - [13.3.1 Aggregation — classification](#13.3.1-aggregation-classification)
    - [13.3.2 Alignment — clustering](#13.3.2-alignment-clustering)
    - [13.3.3 Activation — regression](#13.3.3-activation-regression)
  - [13.4 Runtime and implementation option: Apache Spark](#13.4-runtime-and-implementation-option-apache-spark)
  - [13.5 Model governance and semantic materialization](#13.5-model-governance-and-semantic-materialization)
- [14. Eclipse RDF4J triple store and SAIL implementation](#14.-eclipse-rdf4j-triple-store-and-sail-implementation)
  - [14.1 Repository topology and ownership](#14.1-repository-topology-and-ownership)
  - [14.2 RDFS / OWL grammar artifacts](#14.2-rdfs--owl-grammar-artifacts)
  - [14.3 Grammar-alignment SAIL scaffold](#14.3-grammar-alignment-sail-scaffold)
  - [14.4 Fold, Merge, and Unfold repository lifecycle](#14.4-fold-merge-and-unfold-repository-lifecycle)
  - [14.5 Transactions, provenance, and invariants](#14.5-transactions-provenance-and-invariants)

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
- semantic grammar representation, induction, parsing, and generation;  
- Aggregation, Alignment, and Activation augmentation layers;  
- dimensional facts and state-transition networks;  
- Formal Concept Analysis (FCA), CPPE, set operations, and optional ML/LLM assistance;  
- grammar-driven merge, ontology matching, and semantic translation;  
- behavioral productions and state-transition materialization;  
- provenance, truth maintenance, versioning, replay, and incremental processing;  
- dynamic APIs, messaging, registries, indexing, and MCP integration.

## 1.4 Out of scope unless separately specified {#1.4-out-of-scope-unless-separately-specified}

- Replacing source application databases;  
- assuming every datasource supports transactional write-back;  
- treating inferred equivalence as permission to merge or overwrite source records;  
- authorizing business operations merely because a grammar recognizes them;  
- claiming causal relationships from structural co-occurrence alone;  
- prescribing a specific programming language, stream broker, FCA library, or ML runtime; Eclipse RDF4J is the mandated triple-store implementation in Topic 14.

## 1.5 Summary {#1.5-summary}

This document describes a semantic RDF based data integration and intelligence framework proposal. By means of an Aggregation, Alignment and Activation Augmentation pipeline layers graphs stream processing in the form of Context, Subject, Predicate, Object Quad Statements inputs: Infer graph Resource types, Occurrence Roles (Aggregation Augmentation Pipeline Layer). Merge / cluster equivalent entities, complete missing attributes / links / relationships (Alignment Augmentation Pipeline Layer). Infer Use Case types: Contexts / Roles, and Use Case executions: Interactions / Actors (Activation Augmentation PIpeline layer).

From raw source graph data in the form of RDF Statements, from any backend / datasource capable of being exported into an (RDF) graph, obtain an executable representation of the underlying models: integrated applications backends / datasources graph representations. Intra and inter integrated applications Use Cases will be discovered and exposed through an unified Contexts and Interactions API Facade.

The underlying integrated applications backends / datasources are kept in sync with this framework inferences and Context(s) Interaction(s) data and state flows and transforms. The integrated applications keep working, reflecting changes made via these integration mechanisms, while this framework behaves as an interaction integration “agent”, capable of viewing and exposing an unified integration view of all the underlying integrated applications for further development of inter / intra application integration use cases.

A unified integration facade is generated from the semantic Contexts and Interactions inferred over the integrated datasource graph. Resource views expose the resulting integrated state; Interaction endpoints expose executable Contexts and state transitions; and each facade operation remains connected to the underlying Statements, Rules and application resources from which it was inferred.

The integrated facade is not a canonical CRUD API generated from a merged database schema. It is a semantic interaction facade generated from inferred Resources, Kinds, Relationships, Contexts, Roles, Actors and Interactions. Resource views provide unified read access, while Activation provides contextual operations whose execution may span multiple underlying applications.

This can be regarded as “reverse engineering” of business applications rendering them in an executable semantic model, which can run in parallel with original business applications, thus providing means for outlining potential inter-applications integration use cases.

### 1.5.1 Infer Intra and Inter Application Use Cases {#1.5.1-infer-intra-and-inter-application-use-cases}

* **Intra-Application Schema and Type Discovery (Data Aggregation)**: Raw RDF graph statements exported from individual backend data sources can be processed to infer hidden object types, property definitions, and relational schemas. For example, analyzing raw triple statements like (:dev1, :worksOn, :projA) allows the framework to infer a structural DeveloperWorksOnProject schema with defined domain (Developer) and range (Project) types.  
    
* **Inter-Application Entity and Identity Resolution (Information Alignment)**: Equivalent entities and relationships across disparate backend streams can be merged, filling in missing attributes or cross-system links. This includes discovering structural analogies across different domain contexts, such as recognizing that Employee is to Employer in a corporate backend as Student is to School in an academic backend.  
    
* **State Transition and Event Flow Tracking (Information Alignment)**: Sequential data updates within or across applications can be mapped into ordered state networks. For instance, tracking previous, current, and next (PCN) states allows systems to infer behavioral paths like (Single, Marriage, Married) or employment cycles like (Unemployed, Employment, Employee). This knowledge is dimensionally aggregated by means of the Alignment Dimensional Facts Model View.  
    
* **Cross-System DCI Contexts and Role Executions (Knowledge Activation)**: Inter-application interactions are mapped into executable Data-Context-Interaction (DCI) contexts. Multi-department operational scenarios—such as linking employee role definitions, position timelines, and departmental interactions—are unified into an executable context statement like (EmploymentContextCK, EmploymentInteractionSK, EmploymentPositionRolePK, EmploymentEmployeeActorOK).  
    
* The framework infers Use Case types by modeling them as Contexts and Roles.  
    
* The framework infers Use Case executions by modeling them as Interactions and Actors.  
    
* By utilizing FCA / CPPE (deterministic), Machine Learning and LLMs, the system can estimate or infer state transitions and interaction outcomes directly from contextual information.  
    
* Using Alignment layer Dimensional Features, the framework infers types and instances of state transition networks (Previous, Current, Next) based on events, enabling the system to recognize structural hierarchies and contextual behaviors.  
    
* Through FCA (Formal Concept Analysis)  and CPPE, the framework infers relational schemas and upper-level ontology structures from observed statement patterns, providing the semantic vocabulary for roles and interactions.

### 1.5.2 Features Exposing the Unified Systems Facade {#1.5.2-features-exposing-the-unified-systems-facade}

* **Augmentation and Augmentation layers domain models**: Augmentation orchestrator agent holds a representation of the state of the entire pipeline in a common unified Base Model representation. Each layer is responsible for the interpretation of those graph statements into its own domain view model, merging and publishing the results back “unfolded” into the Augmentation Base Model representation.  
* **Dynamic Contexts and Interactions API**: A HAL-like / Representational (Conversation) State Transfer (REST) discoverable API layer that renders user interfaces and execution boundaries directly over activated knowledge statements. It exposes both system states (nouns/properties) and role behaviors (verbs) to represent interactive workflows dynamically. The framework exposes HAL-like or REST discoverable behavior APIs over activated knowledge statements, rendering message-driven interfaces for context interaction instances and role executions.  
* **Reactive Stream Augmentation Pipeline**: An asynchronous messaging pipeline operating across Aggregation, Alignment, and Activation layers by a shared Augmentation topic (blackboard) that processes source data through fold, merge and unfold stream operations. This keeps underlying backends in sync with inferred context and state changes while exposing a unified integration view.  
* **Model Context Protocol (MCP) Binding**: An interface layer that exposes discovered domain resources, alignment tools, and executable DCI interactions as context-aware tool endpoints for external AI agents and LLMs. This feature exposes the discovered semantic resources, contexts, and executable interactions as discoverable tool interfaces, allowing external AI agents and LLMs to dynamically inspect and trigger behaviors exposed by the unified API.  
* **Distributed DID Registry and Endpoint Discovery**: A W3C Decentralized Identifier (DID) and DID Document registry layer that manages global resource identities, tracks data provenance, and advertises system service capabilities across administrative boundaries. DIDs establish cross-boundary identity and act as a distributed semantic registry, allowing the framework to advertise semantic business capabilities, synchronize graph states, and discover service endpoints across independently managed data sources.  
* **CPPE Numerical Index and Query Engine**: A deterministic arithmetic indexing and candidate-query mechanism that uses Contextual Prime Product Embeddings for subgraph candidate filtering (via prime divisibility / remainder), common-factor comparison, and type-pattern screening. These operations can prioritize graph candidates but do not guarantee constant-time execution, replace graph or grammar validation, or independently establish type subsumption. A candidate state-transition signature may trigger further evaluation of a declared activation pattern; it does not itself authorize or execute the activation.  
* **Formal Grammars:** The system utilizes dynamic inferred grammatical production rules to formalize stream processing, evaluating rules and parsing raw statements to dynamically generate prompts, contextual rules, and interaction executions. This is the core of the “merge” operation of Augmentation Pipeline Layers, parameterized with an “upper” grammar for each Augmentation Layer (Aggregation, Alignment, Activation layers grammars / domain view models).  
* **RDF, RDFS, OWL, and SPARQL:** These standardized graph infrastructures guarantee universal interoperability, allowing the facade to ingest, match, and query raw data streams from any legacy backend capable of exporting an RDF graph. Augmentation Base Model state and Aggregation, Alignment and Activation domain views are persisted and retrieved through the four Eclipse RDF4J Repository instances specified in Topic 14, with reads / writes wrapped into a functional monadic State / IO boundary.

Based on the provided specification, intra- and inter-application use cases are inferred primarily through the "Activation" (Knowledge) phase of the framework's Augmentation semantic stream processing pipeline, while multiple specific implementation techniques are leveraged to expose these as a unified systems facade.

The pipeline integrates source system data through three sequential stream processing stages:

* **Aggregation (Data Layer):** The framework ingests raw Context, Subject, Predicate, Object (CSPO) RDF Resource statements from the source systems and infers foundational types and roles (Kinds). In the employment example, raw data is aggregated into production properties like EmploymentContextKind, EmployeeSubjectKind, EmploymentRelationshipPredicateKind, and EmployerObjectKind.  
* **Alignment (Information Layer):** The pipeline aligns these aggregated properties to establish dimensional facts rules, ontology matches, and links. It builds dimensional facts statements by aggregating elements such as an EmploymentDimension (Context), an EmployeePositionFact (Subject), EmployeeDepartmentAxis (Predicate) and DepartmentAxisValue (Object). The actual Alignment layer process is leveraged by the Semantic Grammars execution engine.  
* **Activation (Knowledge Layer):** The framework materializes the aligned rules into executable / executed use case roles, and interaction actors. For example, it translates the HR domain example rules into active contexts, producing statements that define the :anEmployment (DCI Interaction), Employment (DCI Context), EmployeeRole (Role), and :anEmployee (Actor). The actual behavior execution models, the state transitions statements materialization is leveraged by the Semantic Grammars execution engine.

By folding, merging and unfolding these statement streams, the pipeline infers resource types, matches equivalent entities across disparate datasources, and completes missing attributes to expose the resulting behaviors as a unified, executable Activation domain model.

**Folding:** Parse Base Model N-Quads with the Base Model upper grammar, derive layer-grammar instance Statements through the layer import productions, and parse those Statements with the layer upper grammar into the layer object model.

**Merge:** Process the parser-produced layer object model through the Semantic Grammar Engine and functional reactive merge components, producing an updated object model and accepted instance Statements.

**Unfold:** Obtain the Merge result object model instance Statements, serialize them as N-Quads, and parse them against the Base Model upper grammar. Publish the resulting Base Model Statement derivations as an N-Quads delta for Orchestrator synchronization.

### 1.6 Central architectural principle {#1.6-central-architectural-principle}

The CSPO Base Model is both:

1. The semantic substrate being interpreted.  
2. The recursive representation of grammars, productions, recognitions, and derivations used to interpret it.

Each Augmentation Pipeline layer supplies an upper grammar derived from its folded domain-view schema. That grammar governs recognition, resolution, validation, and semantic merging appropriate to the layer's responsibilities.

The Semantic Grammar Engine (SGE) implements these operations as functional, monadic, reactive computations over Statement streams.

### 1.7 Architectural flow {#1.7-architectural-flow}

The overall flow is:

1. CSPO Base Model.  
2. Resource Occurrence discovery.  
3. Kind retrieval and resolution.  
4. Hierarchical Statement recognition.  
5. Grammar induction and/or selection.  
6. Dynamic parsing.  
7. Semantic resolution and derivation.  
8. Grammar-driven layer merge.  
9. Parser-driven Unfold and Base Model Statement derivation publication.  
10. Provenance publication.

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
| Production | A reusable specification for recognizing, composing, constraining, or deriving a semantic structure. |
| Production occurrence | A concrete structure recognized or generated by a production. |
| Grammar | A versioned collection of symbols, productions, constraints, attributes, and resolution semantics. |
| Derivation | A recorded process that produces an interpretation, alignment, inferred Statement, or state transition from input evidence and rules. |
| Upper grammar | A layer-specific grammar describing the structures and constraints of a domain-view model. |
| Dimensional fact | An Alignment-layer representation of related dimensions, axes, values, and contextual facts. |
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

Kinds remain representable within the Base Model rather than existing exclusively as parser-specific symbols.

## 3.1 Base entities {#3.1-base-entities}

The Augmentation Pipeline is responsible for a publish / subscribe event mechanism over the common Base Model entities and Statements. The Base Model is a semantic RDF dataset, and **N-Quads is its sole canonical interchange, persistence-export, and message-exchange representation**. Each N-Quads record serializes one RDF triple and a graph-name term. In this specification, the graph-name term represents **C: the ContextOccurrence Resource** of the CSPO Statement being described. It MUST be the URI of the concrete Occurrence referenced by `Statement.contextOccurrence`; it is neither the parent Statement Resource nor the ContextOccurrence's `player`. Thus the N-Quads term order maps to the CSPO positions as graph name = C, subject = S, predicate = P, and object = O. The graph name identifies the ContextOccurrence itself, not its role Kind or player Resource. `ContextOccurrence.role` and `ContextOccurrence.player` are explicit, separately represented semantic links. For a layer Statement, the graph name is the URI of the particular typed Occurrence instance occupying the layer schema's Context position (a `Class`, `Dimension`, or `Interaction` Occurrence, as applicable), never the corresponding `ClassKind`, `DimensionKind`, or `InteractionKind`. All quads describing the same reified Statement MUST use the same ContextOccurrence URI as their graph name. A complete published Statement MUST have a resolvable ContextOccurrence Resource; incomplete parses MAY retain an unresolved Context internally but MUST NOT emit a canonical N-Quads quad without the graph-name term. Record order, line layout, and parser iteration order MUST NOT be treated as semantic identity or ordering.

The Aggregation, Alignment, and Activation layers consume Base Model messages, fold their reified CSPO Statements into their respective domain views, perform layer-specific semantic processing through the Semantic Grammar Engine, and unfold accepted domain-view results back into Base Model N-Quads Statements. Both the common Base Model and each layer's domain-view graph are represented as RDF and exchanged in N-Quads. A layer's vocabulary and upper grammar determine its domain semantics; N-Quads provides the common graph serialization mechanism.

The Base Model is the shared semantic integration representation. Layer graphs are accumulated domain views over it, not competing canonical models. Each layer MUST retain references to the Base Model Resources, Occurrences, Statements, and provenance from which a domain-view structure was derived.

The Base Model consists of the following identity-bearing objects. Each CSPO position is a distinct Occurrence resource. A Statement stores links to those four Occurrences; it does not use a parent Statement Resource through ContextOccurrence.player as its Context-position Occurrence.

```text
class Resource
  URI id
  BigInteger primeId
  List<Occurrence> occurrences
  apply(resources : Resource[]) : Resource[]

class Occurrence extends Resource
  Resource player                  // the Resource participating in this position
  Kind role                        // positional / semantic role Kind
  Statement contextStatement       // the Statement whose CSPO position this fills
  Map<String, Object> provenance

class ContextOccurrence extends Occurrence
  ContextKind role
class SubjectOccurrence extends Occurrence
  SubjectKind role
class PredicateOccurrence extends Occurrence
  PredicateKind role
class ObjectOccurrence extends Occurrence
  ObjectKind role

class Statement extends Occurrence
  Statement(URI id,
            ContextOccurrence contextOccurrence,
            SubjectOccurrence subjectOccurrence,
            PredicateOccurrence predicateOccurrence,
            ObjectOccurrence objectOccurrence)
  ContextOccurrence contextOccurrence
  SubjectOccurrence subjectOccurrence
  PredicateOccurrence predicateOccurrence
  ObjectOccurrence objectOccurrence
  Statement parentStatement()     // contextOccurrence.player when that Resource is a Statement
  ContextKind contextKind()        // contextOccurrence.role, checked as ContextKind
  String assertionStatus

// Positional projections over Resource identity; they are not separate identity spaces.
class Context extends Resource
class Subject extends Resource
class Predicate extends Resource
class Object extends Resource

abstract class Kind<PlayerType extends Resource,
                    AttributeType extends Resource,
                    ValueType extends Resource> extends Resource
  getPlayers() : PlayerType[]
  getAttributes(player : PlayerType) : AttributeType[]
  getValues(player : PlayerType, attribute : AttributeType) : ValueType[]
  getKindStatements() : Statement[]
  getOccurrences() : Occurrence[]

abstract class ContextKind<P extends Resource, A extends Resource, V extends Resource>
  extends Kind<P, A, V>
abstract class SubjectKind<P extends Resource, A extends Resource, V extends Resource>
  extends Kind<P, A, V>
abstract class PredicateKind<P extends Resource, A extends Resource, V extends Resource>
  extends Kind<P, A, V>
abstract class ObjectKind<P extends Resource, A extends Resource, V extends Resource>
  extends Kind<P, A, V>
```

A `Statement` remains a `Resource` and an `Occurrence`, but its inherited Occurrence identity does not replace its four position-specific Occurrence resources. Every position Occurrence MUST have `contextStatement` set to the Statement that owns that position. Its `player` is the participating Resource; in a hierarchical Context position that player is the parent Statement Resource. The `role` of the ContextOccurrence is the current Statement's ContextKind. The parent Statement is therefore reached as `child.contextOccurrence.player`, not by treating the parent Statement itself as the ContextOccurrence.

The reserved Resource `root` is the player for a root-level hierarchical ContextOccurrence. It is a Resource identity, not a Statement, Kind, or special Occurrence class. A child Statement's ContextOccurrence has `player = parentStatement`, `role = child.contextKind`, and `contextStatement = childStatement`.

Layer-specific position classes specialize the Base Model position classes. For example, Aggregation defines `Class extends ContextOccurrence`, `Instance extends SubjectOccurrence`, `Attribute extends PredicateOccurrence`, and `Value extends ObjectOccurrence`; its `AggregationStatement` stores those exact Occurrence objects in its inherited four positions.

### 3.1.1 Common Base Model Representation Statements {#3.1.1-common-base-model-representation-statements}

**Normative Base Model GPGE primitive signatures:**

```text
Resource : (Resource, Statement, Occurrence, Kind);
Occurrence : (Occurrence, Statement, Kind, Resource);
Statement : (Occurrence, Occurrence, Occurrence, Occurrence);
Kind : (Kind, Occurrence, Occurrence, Occurrence);
ContextKind : (ContextKind, Occurrence, Occurrence, Occurrence);
SubjectKind : (SubjectKind, Occurrence, Occurrence, Occurrence);
PredicateKind : (PredicateKind, Occurrence, Occurrence, Occurrence);
ObjectKind : (ObjectKind, Occurrence, Occurrence, Occurrence);
```

These are the fixed primitive Base Model grammar productions. Their tuple is ordered Context, Subject, Predicate, Object. The four `Occurrence` terms in a Statement production are separate Occurrence resources, concretely typed as `ContextOccurrence`, `SubjectOccurrence`, `PredicateOccurrence`, and `ObjectOccurrence`. Their `role` properties are correspondingly typed as `ContextKind`, `SubjectKind`, `PredicateKind`, and `ObjectKind`; each also has a `player` Resource and `contextStatement` pointing to its owning Statement. For a hierarchical Statement, the ContextOccurrence's `player` is the parent Statement Resource. For a root-level hierarchical Statement, that player is the reserved Resource `root`.

The four positional families remain distinct: `ContextKind`, `SubjectKind`, `PredicateKind`, and `ObjectKind` classify the roles of their corresponding Occurrences. A Kind used as an Occurrence `player` is a grammar symbol/nonterminal; the Occurrence's `role` remains its positional role Kind. These are different links and MUST NOT be conflated.

The canonical message representation is N-Quads. Each record has the form `subject predicate object graph .`; for this CSPO profile, graph name = C = the URI of the Statement's `ContextOccurrence`. It MUST equal the object of `bm:contextOccurrence`. It identifies the ContextOccurrence resource, not its player, not the parent Statement, and not its role Kind. All quads describing one reified Statement and its four position Occurrences MUST use that same C graph name. The ContextOccurrence's `player`, `role`, and `contextStatement` are explicit RDF properties.

A simple observed Statement is represented as follows. The example is N-Quads: every record describing the Statement uses the ContextOccurrence URI as its graph name.

```nquads
<urn:statement:employment:001> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#Statement> <urn:occurrence:context:001> .
<urn:statement:employment:001> <https://example.org/augmentation/base-model#contextOccurrence> <urn:occurrence:context:001> <urn:occurrence:context:001> .
<urn:statement:employment:001> <https://example.org/augmentation/base-model#subjectOccurrence> <urn:occurrence:subject:001> <urn:occurrence:context:001> .
<urn:statement:employment:001> <https://example.org/augmentation/base-model#predicateOccurrence> <urn:occurrence:predicate:001> <urn:occurrence:context:001> .
<urn:statement:employment:001> <https://example.org/augmentation/base-model#objectOccurrence> <urn:occurrence:object:001> <urn:occurrence:context:001> .
<urn:statement:employment:001> <https://example.org/augmentation/base-model#assertionStatus> "observed" <urn:occurrence:context:001> .
<urn:occurrence:context:001> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#ContextOccurrence> <urn:occurrence:context:001> .
<urn:occurrence:context:001> <https://example.org/augmentation/base-model#player> <urn:resource:hr-context> <urn:occurrence:context:001> .
<urn:occurrence:context:001> <https://example.org/augmentation/base-model#role> <urn:kind:ContextKind:Employment> <urn:occurrence:context:001> .
<urn:occurrence:context:001> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:employment:001> <urn:occurrence:context:001> .
<urn:occurrence:subject:001> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#SubjectOccurrence> <urn:occurrence:context:001> .
<urn:occurrence:subject:001> <https://example.org/augmentation/base-model#player> <urn:resource:employee:42> <urn:occurrence:context:001> .
<urn:occurrence:subject:001> <https://example.org/augmentation/base-model#role> <urn:kind:SubjectKind:Employee> <urn:occurrence:context:001> .
<urn:occurrence:subject:001> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:employment:001> <urn:occurrence:context:001> .
<urn:occurrence:predicate:001> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#PredicateOccurrence> <urn:occurrence:context:001> .
<urn:occurrence:predicate:001> <https://example.org/augmentation/base-model#player> <urn:property:worksFor> <urn:occurrence:context:001> .
<urn:occurrence:predicate:001> <https://example.org/augmentation/base-model#role> <urn:kind:PredicateKind:EmploymentRelation> <urn:occurrence:context:001> .
<urn:occurrence:predicate:001> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:employment:001> <urn:occurrence:context:001> .
<urn:occurrence:object:001> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#ObjectOccurrence> <urn:occurrence:context:001> .
<urn:occurrence:object:001> <https://example.org/augmentation/base-model#player> <urn:resource:acme> <urn:occurrence:context:001> .
<urn:occurrence:object:001> <https://example.org/augmentation/base-model#role> <urn:kind:ObjectKind:Employer> <urn:occurrence:context:001> .
<urn:occurrence:object:001> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:employment:001> <urn:occurrence:context:001> .
```

A hierarchical child uses a ContextOccurrence whose player is the parent Statement Resource. The ContextOccurrence itself belongs to the child Statement and records the child's ContextKind. The parent is not substituted for the ContextOccurrence:

```nquads
<urn:statement:south-america> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#Statement> <urn:occurrence:context:geography-root> .
<urn:statement:south-america> <https://example.org/augmentation/base-model#contextOccurrence> <urn:occurrence:context:geography-root> <urn:occurrence:context:geography-root> .
<urn:occurrence:context:geography-root> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#ContextOccurrence> <urn:occurrence:context:geography-root> .
<urn:occurrence:context:geography-root> <https://example.org/augmentation/base-model#player> <urn:resource:root> <urn:occurrence:context:geography-root> .
<urn:resource:root> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#Resource> <urn:occurrence:context:geography-root> .
<urn:occurrence:context:geography-root> <https://example.org/augmentation/base-model#role> <urn:kind:ContextKind:Root> <urn:occurrence:context:geography-root> .
<urn:occurrence:context:geography-root> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:south-america> <urn:occurrence:context:geography-root> .
<urn:statement:argentina> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#Statement> <urn:occurrence:context:argentina> .
<urn:statement:argentina> <https://example.org/augmentation/base-model#contextOccurrence> <urn:occurrence:context:argentina> <urn:occurrence:context:argentina> .
<urn:occurrence:context:argentina> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#ContextOccurrence> <urn:occurrence:context:argentina> .
<urn:occurrence:context:argentina> <https://example.org/augmentation/base-model#player> <urn:statement:south-america> <urn:occurrence:context:argentina> .
<urn:occurrence:context:argentina> <https://example.org/augmentation/base-model#role> <urn:kind:ContextKind:Location> <urn:occurrence:context:argentina> .
<urn:occurrence:context:argentina> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:argentina> <urn:occurrence:context:argentina> .
<urn:statement:argentina> <https://example.org/augmentation/base-model#subjectOccurrence> <urn:occurrence:subject:argentina> <urn:occurrence:context:argentina> .
<urn:statement:argentina> <https://example.org/augmentation/base-model#predicateOccurrence> <urn:occurrence:predicate:argentina> <urn:occurrence:context:argentina> .
<urn:statement:argentina> <https://example.org/augmentation/base-model#objectOccurrence> <urn:occurrence:object:argentina> <urn:occurrence:context:argentina> .
<urn:occurrence:subject:argentina> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#SubjectOccurrence> <urn:occurrence:context:argentina> .
<urn:occurrence:subject:argentina> <https://example.org/augmentation/base-model#player> <urn:resource:buenos-aires> <urn:occurrence:context:argentina> .
<urn:occurrence:subject:argentina> <https://example.org/augmentation/base-model#role> <urn:kind:SubjectKind:City> <urn:occurrence:context:argentina> .
<urn:occurrence:subject:argentina> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:argentina> <urn:occurrence:context:argentina> .
```

The parent Statement's `occurrences` index contains the child's ContextOccurrence because that Occurrence has `player = parentStatement`. Its `contextStatement` then resolves the child Statement. A complete published Statement MUST include or reference all four position Occurrences and the Resources, Kinds, and supporting Statements needed to interpret them. Standard RDF reification MAY be supplied as a compatibility projection, but MUST NOT replace the canonical occurrence links or stable Statement URI.

The N-Quads profile MUST preserve URI identity; datatype and language metadata; the four CSPO Occurrence identities; each Occurrence's `player`, positional `role`, and `contextStatement`; the ContextOccurrence URI carried as graph name C; assertion status; derivation links; and provenance. The parser MUST bind graph name C to the Statement's `contextOccurrence` and verify that each position Occurrence's `contextStatement` points to that Statement. For hierarchical children, it MUST resolve the parent through `contextOccurrence.player` when that player is a Statement. For root-level hierarchical statements, it MUST resolve `contextOccurrence.player` to the reserved `root` Resource. It MUST NOT infer the ContextKind from the graph name or from the parent Statement's own content. Inconsistent links are parse errors or retained validation anomalies, never cues to silently select one value. Blank nodes that must survive across message scopes MUST be assigned stable scoped identifiers. N-Quads record order MUST NOT encode semantic ordering, containment, or hierarchy.

### 3.1.1.1 Base Model primitive entity object model {#3.1.1.1-base-model-primitive-entity-object-model}

The Base Model parser MUST construct a typed, graph-preserving `BaseModelObjectModel` by parsing the canonical N-Quads dataset with the fixed Base Model GPGE grammar. The object model is a DOM-like graph with stable URI identity and object references; it MUST NOT introduce a second identity system, duplicate a Resource for each role, or collapse an Occurrence into its `player` Resource.

The primitive JavaBeans classes are:

```text
class Resource
  URI id
  BigInteger primeId
  Set<Occurrence> occurrences

class Occurrence extends Resource
  Resource player
  Kind role
  Statement contextStatement
  Map<String, Object> provenance

class ContextOccurrence extends Occurrence
  ContextKind role
class SubjectOccurrence extends Occurrence
  SubjectKind role
class PredicateOccurrence extends Occurrence
  PredicateKind role
class ObjectOccurrence extends Occurrence
  ObjectKind role

class Statement extends Occurrence
  ContextOccurrence contextOccurrence
  SubjectOccurrence subjectOccurrence
  PredicateOccurrence predicateOccurrence
  ObjectOccurrence objectOccurrence
  Statement parentStatement()  // contextOccurrence.player if it is a Statement
  ContextKind contextKind()    // contextOccurrence.role
  String assertionStatus

class Context extends Resource
class Subject extends Resource
class Predicate extends Resource
class Object extends Resource

abstract class Kind<P extends Resource, A extends Resource, V extends Resource>
  extends Resource
  List<P> players
  Map<P, List<A>> attributes
  Map<Pair<P, A>, List<V>> values
  List<Statement> kindStatements

abstract class ContextKind<P extends Resource, A extends Resource, V extends Resource>
  extends Kind<P, A, V>
abstract class SubjectKind<P extends Resource, A extends Resource, V extends Resource>
  extends Kind<P, A, V>
abstract class PredicateKind<P extends Resource, A extends Resource, V extends Resource>
  extends Kind<P, A, V>
abstract class ObjectKind<P extends Resource, A extends Resource, V extends Resource>
  extends Kind<P, A, V>

class ParseBinding
  URI grammarId
  String grammarVersion
  URI productionId
  String productionVersion
  URI matchedStatementId
  List<URI> sourceOccurrenceIds
  Map<String, URI> roleBindings
  List<URI> derivedStatementIds
  URI derivationId

abstract class ObjectModel
  Map<URI, Statement> statements
  List<ParseBinding> parseBindings
  List<Statement> toStatements()
  Iterable<String> toNQuads()

class BaseModelObjectModel extends ObjectModel
  Map<URI, Resource> resources
  Map<URI, Occurrence> occurrences
  Map<URI, Kind> kinds
```

The collections are indexes over one shared object graph. A Statement or Occurrence MUST NOT be copied merely because it appears in a typed index. Every position Occurrence's `contextStatement` points to its owner Statement. The ContextOccurrence's `player` identifies the parent Statement or the `root` Resource; its `role` is the owner's ContextKind. The other three Occurrence positions have their matching positional role Kind. `ParseBinding` identifies exact grammar and production versions, matched Statement, source Occurrences, positional bindings, derived Statements, and derivation record. Published snapshots MUST be immutable; the model remains a graph and preserves shared references, multiple parents on distinct axes, permitted cycles, and partial structures.

The Base Model primitive GPGE grammar is deliberately small and structural:

```text
BaseModelDataset ::= BaseModelStatementQuad*
BaseModelStatementQuad ::= Quad(ReificationSubject, ReificationPredicate,
                                 ReificationObject, ContextOccurrenceGraph)
ContextOccurrenceGraph ::= IRI(Statement.contextOccurrence.id)  // C
Statement ::= (ContextOccurrence, SubjectOccurrence,
               PredicateOccurrence, ObjectOccurrence)
ContextPosition ::= ContextOccurrence(player=Resource|Statement,
                                      role=ContextKind,
                                      contextStatement=Statement)
SubjectPosition ::= SubjectOccurrence(player=Resource|Kind|Statement,
                                      role=SubjectKind,
                                      contextStatement=Statement)
PredicatePosition ::= PredicateOccurrence(player=Resource|Kind|Statement,
                                         role=PredicateKind,
                                         contextStatement=Statement)
ObjectPosition ::= ObjectOccurrence(player=Resource|Kind|Statement,
                                    role=ObjectKind,
                                    contextStatement=Statement)
HierarchicalParent ::= Statement // appears as ContextOccurrence.player Resource
RootContext ::= Resource(root)   // appears as ContextOccurrence.player
KindDefinition ::= GPGEProduction(LHS=Kind, RHS=(C,S,P,O))
```

The graph-name IRI binds to the ContextOccurrence resource, not to its player and not to the parent Statement. The four CSPO links point to Occurrences; all four Occurrences point back to their owner through `contextStatement`. A hierarchical parent is resolved through `ContextOccurrence.player`, while the child's ContextKind is resolved through `ContextOccurrence.role`. The primitive grammar does not create layer root Kinds: each layer defines its own four typed Occurrence subclasses and four positional Kind subclasses.

`ParseBinding` MUST connect each recognized or derived object to the exact parser production, grammar version, source Statement/Occurrence identities, output Statement identity, and derivation record. The parser is authoritative for structure and bindings; object-model code MUST NOT infer an alternative tuple interpretation.

`BaseModelObjectModel.toStatements()` and `toNQuads()` MUST emit parseable reified N-Quads for the represented graph. Parsing that output with the same Base Model grammar MUST preserve Resource, Occurrence, Statement, Kind and positional identities; all four CSPO links; each Occurrence's `player`, `role`, and `contextStatement`; ContextOccurrence graph-name URI C; status, literals, and provenance. This is a semantic round trip; record order is not significant.

Unresolved references, incomplete structures, ambiguous layer interpretations, and unmatched Statements MUST remain explicitly represented in parse results and diagnostics. The Base Model object model is a typed projection of the N-Quads dataset, not a replacement for it.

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

A Statement is a reified CSPO structure whose four positions are separate Occurrence resources: ContextOccurrence, SubjectOccurrence, PredicateOccurrence, and ObjectOccurrence. Each Occurrence identifies its `player` Resource, positional `role` Kind, and owning `contextStatement`. In a hierarchical Statement, the parent Statement is the Resource player of the child's ContextOccurrence; the ContextOccurrence is not the parent Statement itself.

The model distinguishes Instance Definition Statements (observed data), Type Definition Statements (patterns over Kinds and Resources), and Hierarchical Statements (Statements whose ContextOccurrence.player identifies a parent Statement or the reserved `root` Resource, while ContextOccurrence.role identifies the child's ContextKind). These interpretations describe semantic roles and may overlap where a Statement is both a type definition and hierarchical.

### 3.2.1 Instance Definition Statements Interpretation {#3.2.1-instance-definition-statements-interpretation}

An **Instance Definition Statement** is an observed or asserted CSPO fact whose Occurrence players are instance Resources rather than Kind Resources. Its four Occurrences are retained as raw semantic evidence for subsequent Aggregation. The Resource referenced by each Occurrence remains distinct from the Occurrence itself; its `occurrences` collection records the Resource's participation in statements and roles.

For example:

```text
AliceWorksForAcmeStatement:
  ContextOccurrence(player=:HRContext, role=EmploymentContextKind)
  SubjectOccurrence(player=:Alice, role=PersonSubjectKind)
  PredicateOccurrence(player=:worksFor, role=EmploymentPredicateKind)
  ObjectOccurrence(player=:Acme, role=EmployerObjectKind)
```

The players `:Alice`, `:worksFor`, and `:Acme` are instance Resources. The role Kinds classify their participation; they are not the players. Aggregation groups these occurrences with other evidence about the same Resources and recurring CSPO patterns.

### 3.2.2 Hierarchical Statements Interpretation {#3.2.2-hierarchical-statements-interpretation}

A **Hierarchical Statement** is a reified Statement whose ContextOccurrence identifies its parent through its `player` Resource. Because `Statement` extends `Occurrence` and `Resource`, a parent Statement is a valid Resource player; however, it is not itself the child's ContextOccurrence. The child's ContextOccurrence is a distinct Occurrence resource.

The hierarchy contract is:

- `child.contextOccurrence.player` is the parent Statement Resource. For a root-level hierarchical Statement, it is the reserved Resource `root`.
- `child.contextOccurrence.role` is the ContextKind of the current (child) Statement. This role describes the child-to-parent relationship and is not a role stored on the parent.
- `child.contextOccurrence.contextStatement` is the current (child) Statement.
- The SubjectOccurrence, PredicateOccurrence, and ObjectOccurrence also have `contextStatement = child` and carry their corresponding positional role Kinds.

The parent Statement's `occurrences` collection indexes the ContextOccurrence whose `player` is that parent. The indexed occurrence's `contextStatement` resolves the child Statement. A convenience `Statement.parentStatement()` accessor MAY return `contextOccurrence.player` when the player is a Statement; this accessor is derived and MUST NOT replace the explicit ContextOccurrence link.

The standard upper relationship axes are Composition, Containment, Ordering, Type, and State. A more specific inferred ContextKind (for example, `LocationContextKind`) is aligned to one of these upper axes. A hierarchical Statement may also be a Type Definition Statement when its nonterminal players include Kind Resources. The hierarchy relation is represented by the ContextOccurrence's `role`, never by N-Quads record order or the parent's own SPO contents.

Several hierarchical Statements may use the same parent Statement as their ContextOccurrence player. They remain distinct because each child has its own ContextOccurrence and Statement identity. A statement may also participate under multiple parents on different axes by using explicit membership Statements; no implicit multiple-parent shortcut is introduced.

### 3.2.3 Type Definition Statements Interpretation {#3.2.3-type-definition-statements-interpretation}

A **Type Definition Statement** is a Statement with at least one CSPO Occurrence whose `player` Resource is a Kind. It defines a reusable pattern for a set of Statements: a Kind player in a position is a nonterminal that must resolve through another Kind definition; an ordinary Resource player is a terminal or fixed semantic value. The positions and their Occurrence role Kinds determine the pattern signature.

A Type Definition Statement therefore defines a set of conforming Statements rather than asserting only one source fact. It may contain a mixture of Kind nonterminals and Resource terminals. A Statement with no Kind Resource as a CSPO Occurrence player is interpreted as an Instance Definition Statement; where a pattern contains both Kinds and terminals, it remains a Type Definition Statement.

For example, a root production may constrain the Subject and Object through Kinds while fixing the Predicate as a terminal Resource:

```text
EmployeeWorksForEmployerProduction:
  gpge:lhsKind = EmployeeWorksForEmployerKind
  ContextOccurrence(player=root,
                    role=KindDefinitionContextKind,
                    contextStatement=EmployeeWorksForEmployerProduction)
  SubjectOccurrence(player=PersonSubjectKind,
                    role=SubjectKind,
                    contextStatement=EmployeeWorksForEmployerProduction)
  PredicateOccurrence(player=:worksFor,
                      role=PredicateKind,
                      contextStatement=EmployeeWorksForEmployerProduction)
  ObjectOccurrence(player=EmployerObjectKind,
                   role=ObjectKind,
                   contextStatement=EmployeeWorksForEmployerProduction)
```

Here `PersonSubjectKind` and `EmployerObjectKind` are nonterminals; `:worksFor` is a terminal. The ContextOccurrence's player is the reserved `root` Resource because this is a root production. Recognition resolves the Kind references against their hierarchical definitions and checks concrete instance occurrences against the resulting pattern.

### 3.2.4 Statements Reification {#3.2.4-statements-reification}

A Statement is itself an Occurrence and Resource, so it can be the `player` Resource of a ContextOccurrence in a child Statement. The ContextOccurrence remains a separate Occurrence with its own URI, role, and owner link. This is the basis for hierarchical Statements, Kind definition Statements, grammar productions, dimensional facts, and interaction definitions.

Every Resource-backed position Occurrence retains its `player` Resource, positional role Kind, and `contextStatement` owner. A ContextOccurrence's player may be a Statement Resource, Kind Resource, or ordinary Resource according to the production; a root-level hierarchical ContextOccurrence uses the reserved `root` Resource. `ContextKind`, `SubjectKind`, `PredicateKind`, and `ObjectKind` are Resources and may be referenced as players in grammar positions. The player Kind and the positional role Kind are distinct: one identifies the grammatical symbol; the other identifies the position played in the containing Statement.

## 3.3 Resource and occurrence semantics {#3.3-resource-and-occurrence-semantics}

An Occurrence represents a Resource's participation in a Statement through a CSPO position, role Kind, owning `contextStatement`, and provenance. Each position Occurrence has its own identity and identifies its participant through `player`. In a hierarchical Context position, `ContextOccurrence.player` is the parent Statement Resource; the ContextOccurrence remains a distinct resource, and its `contextStatement` identifies the child Statement that owns it.

Occurrence identity is distinct from the identity of its `player` Resource. Multiple Occurrences may refer to the same Resource while representing different roles, contexts, or times. Since a Statement is also a Resource, a parent Statement can be the `player` of a child Statement's ContextOccurrence without being conflated with that ContextOccurrence.

## 3.4 Kinds {#3.4-kinds}

Kinds aggregate occurrences that share structural attributes and, where applicable, corresponding attribute values.

The four CSPO Kind families are:

| Kind family | Player type | Attribute type | Value type |
| :---- | :---- | :---- | :---- |
| ContextKind (CK) | SubjectKind | PredicateKind | ObjectKind |
| SubjectKind (SK) | Subject | Predicate | Object |
| PredicateKind (PK) | Predicate | Subject | Object |
| ObjectKind (OK) | Object | Predicate | Subject |

A Kind is described extensionally by the Statements in which it occurs as the Kind role. Kinds are themselves Resources and can be reified and classified by meta-Kinds.

Kinds are a typing mechanism that performs aggregation by means of a Kind’s PlayerType parameter type instances sharing the same AttributeType parameter type instances (type aggregation) and sharing the corresponding AttributeValue parameter type instances for those AttributeType instances (state aggregation).

A Kind is defined by all of the Statements on which the Kind occurs as the Kind role of a corresponding CSPO Occurrence. So, Kinds can be viewed as a set of CSPO Statements where the Subjects are the corresponding Kind aggregated PlayerType instances, the Predicates are the corresponding aggregated Kind AttributeType instances and the Objects are the corresponding aggregated Kind AttributeValue instances.

Occurrences sharing common Attributes (type) and common Attribute Values (state) are aggregated into the same Kinds. They are Resources, reifiable as Context, Subject, Predicate, Object Occurrence Resources. Kinds as Occurrences Resources have their corresponding Kind (Meta Kind) in turn.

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

#### 3.4.1.1 Kinds type and state Statements model {#3.4.1.1-kinds-type-and-state-statements-model}

Kind type Statements: Employee

* For all Kind Resource Occurrences Attributes / Attributes Values (all states)  
* SubjectKind (Employee) : (SubjectKindParentContext :Person, EmployeeSubjectOccurrence, AttributeTypeOccurrence, AttributeValueOccurrence)

Kind state Statements: GoogleEmployee

* SubjectKind (GoogleEmployee) : (SubjectKindParentContext :Employee, EmployeeSubjectOccurrence, Attribute :employer, Value :Google)  
* Attributes, Values: Placeholders / Kinds.

**Kinds API:**

Kind super / sub Kind (type / state) traversal API.  
Kind as Occurrence Resource: Meta Kind.  
Resource multiple Occurrences different Kinds.  
Functional / Helpers.

## 3.5 Kinds as extensional functional definitions {#3.5-kinds-as-extensional-functional-definitions}

A Kind can be interpreted as an extensional function over its player, attribute, and value sets. Its occurrences supply the mappings between players and attribute/value pairs.

Conceptually:

- CK: `ContextKind(SubjectKind, PredicateKind) -> ObjectKind`  
- SK: `SubjectKind(Subject, Predicate) -> Object`  
- PK: `PredicateKind(Predicate, Subject) -> Object`  
- OK: `ObjectKind(Object, Predicate) -> Subject`

This functional view supports lookup and resolution. It does not imply that all such functions are total or single-valued; cardinality and ambiguity are governed by the relevant grammar and constraints.

## 3.6 Kinds Statements Reification {#3.6-kinds-statements-reification}

Kinds are Resources and GPGE left-hand-side symbols. A Kind definition is represented by one or more reified hierarchical production Statements; each production identifies its LHS Kind and uses its four CSPO Occurrences to encode the parent hierarchy and right-hand pattern.

### 3.6.2 Kind Definition Hierarchical Statement Patterns {#3.6.2-kind-definition-hierarchical-statement-patterns}

**GPGE** means **Grammars Productions Graph Encoding**. It is the normative grammar-production representation format. It encodes productions as reified hierarchical CSPO Statements and is based on the Kind-definition patterns in this section; this section MUST remain normative when defining Kinds in the Base Model or in any other context / layer. A GPGE production has an LHS Kind symbol and four typed RHS-position Occurrences. The compact notation is `LHS : (C, S, P, O)`.

The normative GPGE form for a Kind definition is:

```text
LHS : (ContextOccurrence(player=hierarchical parent Kind | root Resource,
                         role=ContextKind,
                         contextStatement=this Kind-definition Statement),
       SubjectOccurrence,
       PredicateOccurrence,
       ObjectOccurrence);
```

The compact notation requested for the SubjectKind family is:

```text
SubjectKind : (SubjectKind[hierarchical parent Kind / root Resource Occurrence],
               SubjectOccurrence, PredicateOccurrence, ObjectOccurrence);
```

In this compact notation, the left-hand `SubjectKind` is the Kind being defined. The bracketed first tuple member denotes the ContextOccurrence: its `player` is either the hierarchical parent Kind Resource or the reserved `root` Resource; its `role` is the current Kind-definition Statement's ContextKind; and its `contextStatement` is that current Statement. It does not mean that the Kind Resource itself is substituted for the ContextOccurrence.

The other three tuple members are distinct Occurrence resources. Their concrete classes are `SubjectOccurrence`, `PredicateOccurrence`, and `ObjectOccurrence`; their `player` Resources may be Kind Resources (nonterminals), Statements, or ordinary Resources (terminals/fixed values), as permitted by the production. Their `role` links remain `SubjectKind`, `PredicateKind`, and `ObjectKind` respectively, and each has `contextStatement` set to the current Kind-definition Statement.

The same pattern applies to the four Kind families, with their established player/attribute/value orientation. In the expanded form, the first CSPO slot is always a `ContextOccurrence`; the bracket identifies the player Resource of that occurrence. The compact form retains the corresponding LHS Kind name as shorthand:

```text
ContextKind : (ContextOccurrence[player=parent Kind | root Resource],
               SubjectOccurrence, PredicateOccurrence, ObjectOccurrence);
SubjectKind : (ContextOccurrence[player=parent Kind | root Resource],
               SubjectOccurrence, PredicateOccurrence, ObjectOccurrence);
PredicateKind : (ContextOccurrence[player=parent Kind | root Resource],
                 PredicateOccurrence, SubjectOccurrence, ObjectOccurrence);
ObjectKind : (ContextOccurrence[player=parent Kind | root Resource],
              ObjectOccurrence, PredicateOccurrence, SubjectOccurrence);
```

For a root Kind definition, the ContextOccurrence's `player` is `root`. For a specialized Kind, the ContextOccurrence's `player` is the parent Kind Resource. For example, a `PersonSubjectKind` production may be a root production; an `EmployeeSubjectKind` production may use `PersonSubjectKind` as its hierarchical parent. In both cases the ContextOccurrence `role` is the definition Statement's ContextKind and `contextStatement` points to that definition Statement.

The LHS Kind is recorded as the production's `gpge:lhsKind` and is the nonterminal being defined. Each Kind definition Statement has its own stable Statement URI and production URI/version. No extra declaration Statement is inserted between the Kind and its hierarchical definition productions. A Type Definition production uses Kind Resources as `player` values in its right-hand Subject, Predicate, and Object Occurrences; ordinary Resource players are terminals or fixed values. Concrete instance Statements use instance Resources as their players and are recognized against those productions. The ContextOccurrence's parent player and role remain independent from the right-hand nonterminal/terminal bindings.

A reified GPGE production can be serialized as N-Quads. This example defines `EmployeeSubjectKind` under `PersonSubjectKind`; each quad uses the production's ContextOccurrence URI as graph name C:

```nquads
<urn:statement:production:employee-subject> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#Statement> <urn:occurrence:context:employee-production> .
<urn:statement:production:employee-subject> <https://example.org/augmentation/base-model#contextOccurrence> <urn:occurrence:context:employee-production> <urn:occurrence:context:employee-production> .
<urn:statement:production:employee-subject> <https://example.org/augmentation/gpge#lhsKind> <urn:kind:SubjectKind:Employee> <urn:occurrence:context:employee-production> .
<urn:statement:production:employee-subject> <https://example.org/augmentation/base-model#subjectOccurrence> <urn:occurrence:subject:employee-production> <urn:occurrence:context:employee-production> .
<urn:statement:production:employee-subject> <https://example.org/augmentation/base-model#predicateOccurrence> <urn:occurrence:predicate:employee-production> <urn:occurrence:context:employee-production> .
<urn:statement:production:employee-subject> <https://example.org/augmentation/base-model#objectOccurrence> <urn:occurrence:object:employee-production> <urn:occurrence:context:employee-production> .
<urn:occurrence:context:employee-production> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#ContextOccurrence> <urn:occurrence:context:employee-production> .
<urn:occurrence:context:employee-production> <https://example.org/augmentation/base-model#player> <urn:kind:SubjectKind:Person> <urn:occurrence:context:employee-production> .
<urn:occurrence:context:employee-production> <https://example.org/augmentation/base-model#role> <urn:kind:ContextKind:KindDefinition> <urn:occurrence:context:employee-production> .
<urn:occurrence:context:employee-production> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:production:employee-subject> <urn:occurrence:context:employee-production> .
<urn:occurrence:subject:employee-production> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#SubjectOccurrence> <urn:occurrence:context:employee-production> .
<urn:occurrence:subject:employee-production> <https://example.org/augmentation/base-model#player> <urn:kind:SubjectKind:Employee> <urn:occurrence:context:employee-production> .
<urn:occurrence:subject:employee-production> <https://example.org/augmentation/base-model#role> <urn:kind:SubjectKind:Positional> <urn:occurrence:context:employee-production> .
<urn:occurrence:subject:employee-production> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:production:employee-subject> <urn:occurrence:context:employee-production> .
<urn:occurrence:predicate:employee-production> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#PredicateOccurrence> <urn:occurrence:context:employee-production> .
<urn:occurrence:predicate:employee-production> <https://example.org/augmentation/base-model#player> <urn:kind:PredicateKind:Name> <urn:occurrence:context:employee-production> .
<urn:occurrence:predicate:employee-production> <https://example.org/augmentation/base-model#role> <urn:kind:PredicateKind:Positional> <urn:occurrence:context:employee-production> .
<urn:occurrence:predicate:employee-production> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:production:employee-subject> <urn:occurrence:context:employee-production> .
<urn:occurrence:object:employee-production> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#ObjectOccurrence> <urn:occurrence:context:employee-production> .
<urn:occurrence:object:employee-production> <https://example.org/augmentation/base-model#player> <urn:kind:ObjectKind:Text> <urn:occurrence:context:employee-production> .
<urn:occurrence:object:employee-production> <https://example.org/augmentation/base-model#role> <urn:kind:ObjectKind:Positional> <urn:occurrence:context:employee-production> .
<urn:occurrence:object:employee-production> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:production:employee-subject> <urn:occurrence:context:employee-production> .
```

The production's ContextOccurrence player establishes the Kind hierarchy; its `role` records the Kind-definition ContextKind; its `contextStatement` identifies the production Statement. The Kind Resources in the RHS Occurrence players are the nonterminals to resolve during recognition.

### 3.6.3 Meta-Kinds and Grammar Hierarchies {#3.6.3-meta-kinds-and-grammar-hierarchies}

A Kind is a Resource and may itself be classified by a **Meta-Kind**. When an Occurrence player is a Kind Resource, the Occurrence role Kind remains the CSPO positional role (`ContextKind`, `SubjectKind`, `PredicateKind`, or `ObjectKind`); it MUST NOT be replaced automatically by the Meta-Kind of the player Resource. The player identifies the referenced Kind symbol, while separate Meta-Kind Statements classify that symbol as, for example, a SubjectKind, PredicateKind, grammar nonterminal, production category, or layer-specific Kind.

Grammar hierarchies may therefore be represented as Kind and Meta-Kind hierarchies. Supertype/subtype relationships between Kinds and production-specialization relationships are represented by hierarchical Statements on the Type axis. Meta-Kinds classify the kinds of grammar symbols and production definitions; they do not erase the distinct identity of each Kind Resource or its positional Occurrence role.

## 3.7 Kinds Aggregation {#3.7-kinds-aggregation}

Kind aggregation operates over the GPGE production Statements associated with each `gpge:lhsKind`. Their ContextOccurrences establish the Kind hierarchy: a root definition uses `player = root`, while a specialized Kind definition uses its parent Kind Resource as the ContextOccurrence player. The parent Kind's `occurrences` index contains these child ContextOccurrences, and each occurrence's `contextStatement` identifies the corresponding child production Statement. The LHS Kind plus its accepted GPGE production Statements provide the Kind's extensional player, attribute, and attribute-value definition.

For each Kind family, aggregation groups compatible players by shared attribute Kinds (type aggregation) and groups compatible attribute occurrences by shared values (state aggregation). Candidate matches may be supported by FCA, CPPE, and ML, but a Kind or state is materialized only under the applicable SGE grammar and validation policy. The process preserves observed, inferred, and unresolved values separately.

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

### 3.8 Kinds as Grammatical and Functional Entities {#3.8-kinds-as-grammatical-and-functional-entities}

A Kind has two complementary interpretations:

- **Grammatical:** it is a nonterminal whose Kind definition Statements describe the structures that may be recognized or generated.
- **Functional:** it resolves a recognized structure to a semantic category, role, relation, context, or value through its players, attributes, attribute values, constraints, and hierarchy.

A grammar production is represented as a hierarchical Type Definition Statement. Its GPGE LHS identifies the Kind being defined; its ContextOccurrence.player identifies the parent Kind Resource or `root`; its ContextOccurrence.role identifies the Kind-definition ContextKind; and its Subject, Predicate, and Object Occurrences describe the right-hand pattern. Kind Resources in those RHS positions are nonterminals; ordinary Resources are terminals or fixed values.

For example, a `PersonSubjectKind` production may have a root ContextOccurrence and RHS Occurrences whose players are a Person-related SubjectKind, Name PredicateKind, and Text ObjectKind. A concrete person description is an Instance Definition Statement whose Occurrence players are Resources such as `:Alice` and `:AliceName`. The parser recognizes that instance by resolving its Occurrences against the hierarchical Kind production and retains the production URI and grammar version as provenance.

This makes grammar definitions, grammar instances, and the data they describe addressable in the same CSPO model without conflating a Kind Resource, a Resource instance, and an Occurrence of either one.

# 4\. Hierarchical Statements and contextual axes {#4.-hierarchical-statements-and-contextual-axes}

Hierarchical Statements provide the common structural representation for grammar productions, parsed structures, Kind definitions, dimensional facts, and interaction models. A hierarchy is a graph of reified Statements connected through ContextOccurrences whose `player` Resources identify parent Statements or Kinds and whose `role` values are ContextKinds; it is not assumed to be a single tree.

## 4.1 Purpose {#4.1-purpose}

Hierarchical Statements express relationships among Statements while preserving their identity and provenance. The same mechanism supports containment, n-ary composition, ordering, type generalization, state classification, dimensional organization, and behavior structure. These relationship types are represented as inferred or declared ContextKinds aligned to a small set of upper hierarchy axes.

## 4.2 Hierarchical structure {#4.2-hierarchical-structure}

A Statement extends Occurrence and Resource, so it can be the `player` Resource of a child Statement's ContextOccurrence. The ContextOccurrence is a distinct Occurrence resource. It owns the child-to-parent membership link and is typed by the child's ContextKind.

The required contract is:

| Hierarchical Statement field | Meaning |
| :---- | :---- |
| `contextOccurrence` | The child's Context-position Occurrence resource. |
| `contextOccurrence.player` | The parent Statement Resource; for a root-level hierarchy, the reserved Resource `root`. |
| `contextOccurrence.role` | The ContextKind of the current (child) Statement, identifying the hierarchy relationship / axis. |
| `contextOccurrence.contextStatement` | The current (child) Statement that owns this ContextOccurrence. |
| `parentStatement()` | A derived convenience accessor that returns `contextOccurrence.player` when it is a Statement. |
| `parent.occurrences` | Includes the child ContextOccurrence; the child is obtained from that occurrence's `contextStatement`. |

The parent Statement and relationship ContextKind are independent semantics. A ContextKind is not the parent, and the parent's own Subject, Predicate, or Object does not substitute for it. The ContextKind is attached to the child's ContextOccurrence and MUST NOT be reconstructed from the parent content. Each of the four position Occurrences has `contextStatement` set to the current Statement; the ContextOccurrence's `role` is specifically the current Statement's ContextKind.

A Statement has one ContextOccurrence position. Where one semantic Statement participates in more than one hierarchy, each additional membership MUST be represented by an explicit hierarchical membership Statement. This permits many parents and many children without changing the identity of the underlying assertion or treating the graph as a tree by assumption.

## 4.3 ContextKind inference from SPO occurrence roles {#4.3-contextkind-inference-from-spo-occurrence-roles}

The SGE infers a candidate hierarchical ContextKind from the occurring Statement's Subject, Predicate, and Object Occurrence role Kinds. The inference input is the ordered positional-role signature, not the player Resource labels alone. The candidate ContextKind describes the recurring relation expressed by that combination of typed roles.

For example, a Statement with `CitySubjectKind`, `PlacementPredicateKind`, and `CountryObjectKind` supports the candidate `LocationContextKind`. The inferred Kind is aligned under the upper `ContainmentContextKind` axis when the evidence indicates that the location assertion participates in a geographic containment hierarchy. The inference record MUST retain its contributing SPO role Kinds, supporting Statements, confidence/evidence, grammar version, and alternatives.

ContextKind inference is evidence-driven. Similar role patterns may have different meanings in different parent contexts; the SGE MUST preserve ambiguity until context, Kind hierarchy, and validation constraints establish an acceptable interpretation. It MUST NOT infer a causal relationship from role co-occurrence alone.

## 4.4 Upper hierarchy axes {#4.4-upper-hierarchy-axes}

Specific inferred ContextKinds MUST be aligned to an upper set of hierarchy relationship types. The initial upper axes are:

| Upper axis | Relationship represented | Typical use |
| :---- | :---- | :---- |
| **Composition** | An n-ary whole made from participants or parts that have distinct semantic roles. | Production constituents, role-bearing relationships, behavior structures. |
| **Containment** | A Statement or structure scopes, contains, aggregates, or owns another Statement. | Resource descriptions, nested facts, dimensions, aggregate membership. |
| **Ordering** | Explicit sequence, precedence, or previous/current/next relationship. | Ordered facts, event sequences, state flows, production order. |
| **Type** | Generalization, specialization, supertype, subtype, or production refinement. | Kind hierarchies and grammar specialization. |
| **State** | State classification, refinement, and state-to-state progression. | State hierarchies, lifecycle descriptions, behavior state models. |

An inferred ContextKind such as `LocationContextKind`, `EmploymentContextKind`, `ProductionMemberContextKind`, or `PreviousStateContextKind` is aligned to the appropriate upper axis. Alignment may be refined as evidence accumulates, but the chosen axis and the evidence for it MUST be explicit. Composition and Containment are related but not interchangeable: Composition identifies role-bearing parts of a whole; Containment identifies the contextual inclusion or scope relationship.

### 4.4.1 Containment {#4.4.1-containment}

Containment expresses that a parent Statement scopes or contains child Statements. It establishes structural membership and recursive context, but does not imply ordering or causality. Containment is suitable for descriptions, aggregate membership, nested facts, dimensions, and context scoping.

### 4.4.2 Ordering {#4.4.2-ordering}

Ordering expresses explicit sequence, precedence, or relative position. It MUST be represented by an Ordering ContextKind and sufficient position or predecessor/successor evidence. N-Quads record order, broker arrival time, and the order in which a collection happens to be returned are not semantic ordering.

### 4.4.3 Composition and n-ary relationship roles {#4.4.3-composition-and-n-ary-relationship-roles}

Composition represents a whole made from multiple participants or parts, each playing a distinct role. Since a CSPO Statement has four positions, an n-ary relationship is represented by a parent composition Statement and one or more hierarchical role Statements. Each role Statement identifies the shared composition parent and a role-specific ContextKind; the participant and role semantics are represented by its remaining Occurrences.

This structure supports relations with more than one participant, role, or value without flattening the relationship into unrelated binary facts. Composition MUST preserve the identity of the whole, each participant, each role, and the evidence connecting them.

### 4.4.4 Type hierarchy {#4.4.4-type-hierarchy}

Type hierarchy Statements express generalization and specialization among Kinds. They are hierarchical Type Definition Statements when their patterns contain Kind Resources as players. Attribute-set inclusion and shared Kind definition evidence may suggest a supertype/subtype relationship, but the direction MUST be materialized explicitly and versioned. A Kind's name alone is not evidence of inheritance.

### 4.4.5 State hierarchy {#4.4.5-state-hierarchy}

State hierarchy Statements classify and refine states, and may also connect states through an explicit Ordering axis. State classification and state transition are distinct: a refinement such as `PermanentEmployee` under `EmployeeState` is not by itself a temporal transition. A transition requires an explicit behavior/event Statement and supporting execution or temporal provenance.

## 4.5 Aggregation of Statements sharing a parent Statement {#4.5-aggregation-of-statements-sharing-a-parent-statement}

Hierarchical Statements at the same level of a relationship may assert different facts against the same parent Statement. Each child has a distinct ContextOccurrence whose `player` is that parent and whose `contextStatement` is the child. The parent Statement's `occurrences` collection therefore contains the child ContextOccurrences, not the child Statements as if they were the Context position itself.

To enumerate child Statements, a consumer selects ContextOccurrences whose `player` is the parent, filters by the ContextOccurrence's `role` ContextKind, and follows `contextStatement`. Shared parent identity alone does not imply that all children have the same relation type; consumers MUST filter or group by both parent Statement and ContextKind.

For Kind hierarchies, a Kind Resource used as the ContextOccurrence player indexes its hierarchical child Kind-definition occurrences in the same way. The corresponding `contextStatement` identifies each child Kind-definition production. The production LHS remains explicit through `gpge:lhsKind`; no intermediate declaration node is inserted between the Kind and its production Statements.

## 4.6 Root and upper hierarchy alignment Statements {#4.6-root-and-upper-hierarchy-alignment-statements}

A hierarchy SHOULD identify a root or upper alignment Statement that provides its top-level context. A root-level Statement uses a ContextOccurrence whose `player` is the reserved Resource `root`; its `role` is the applicable root ContextKind and its `contextStatement` identifies the Statement. Other ContextOccurrences use their parent Statement as `player`.

A ContextOccurrence identifies the child-to-parent relationship, while its `contextStatement` identifies the child. Higher-level ContextKinds align domain-specific relationships to the upper Composition, Containment, Ordering, Type, and State axes. A hierarchy may have multiple upper contexts or roots where evidence supports multiple memberships; each membership MUST be explicit and traceable.

## 4.7 Previous, Current, and Next (PCN) traversal {#4.7-previous-current-next-pcn-traversal}

The model MUST provide a Previous, Current, Next (PCN) traversal facility over explicitly defined hierarchical Ordering relationships. Given a current Statement, a hierarchy/context identifier, and an Ordering ContextKind, the facility returns the nearest supported previous and next Statements plus the current Statement. It MUST preserve branch information where the ordering is not linear.

A PCN result MUST be based on explicit predecessor/successor links or validated position attributes within the same ordered Context. It MUST NOT infer a transition from ingestion order. State transitions may use the same facility when a State hierarchy is linked to explicit Ordering / event Statements; the resulting traversal remains distinct from causal proof.

Conceptual operations are:

```text
previous(currentStatement, contextStatement, orderingContextKind)
current(currentStatement)
next(currentStatement, contextStatement, orderingContextKind)
```

Each result carries the hierarchy Context Statement, ContextKind, position / edge evidence, and provenance so a caller can distinguish an absent neighbor from an unresolved or ambiguous neighbor.

## 4.8 Evidence-bounded hierarchy induction {#4.8-evidence-bounded-hierarchy-induction}

The level of nesting and the number of parent/child memberships depend on available evidence. The inference process SHOULD add only the hierarchy depth and relationship edges supported by observed Statements, recurring role signatures, explicit source links, and validated productions. It MUST retain partial structures and uncertain links rather than completing a tree by assumption.

A hierarchy may be a tree, DAG, or more general graph. The model MUST preserve cycles as detected anomalies or explicitly permitted recursive relationships; it MUST NOT silently flatten them or assume a finite tree. Structural similarity, shared ContextKinds, or prime-product similarity can propose edges but cannot independently establish identity or causality.

## 4.9 Hierarchical schemas and instances {#4.9-hierarchical-schemas-and-instances}

A hierarchy has a schema form (a Type Definition Statement / production pattern) and an instance form (concrete hierarchical Statement occurrences). A schema names Kind nonterminals and permitted relationship ContextKinds; an instance binds those positions to Resource and Statement players and retains the evidence for each edge.

For example, a geographic containment hierarchy can be represented as:

```text
GeographyRootStatement:
  ContextOccurrence(player=:root, role=RootContextKind,
                    contextStatement=GeographyRootStatement)
  SubjectOccurrence(player=:SouthAmerica, role=ContinentSubjectKind,
                    contextStatement=GeographyRootStatement)
  PredicateOccurrence(player=:hasRegion, role=ContainmentPredicateKind,
                      contextStatement=GeographyRootStatement)
  ObjectOccurrence(player=:SouthAmericaRegion, role=RegionObjectKind,
                   contextStatement=GeographyRootStatement)

SouthAmericaStatement:
  ContextOccurrence(player=GeographyRootStatement, role=ContainmentContextKind,
                    contextStatement=SouthAmericaStatement)
  SubjectOccurrence(player=:argentina, role=CountrySubjectKind,
                    contextStatement=SouthAmericaStatement)
  PredicateOccurrence(player=:locatedIn, role=PlacementPredicateKind,
                      contextStatement=SouthAmericaStatement)
  ObjectOccurrence(player=:southAmerica, role=ContinentObjectKind,
                   contextStatement=SouthAmericaStatement)

ArgentinaStatement:
  ContextOccurrence(player=SouthAmericaStatement, role=LocationContextKind,
                    contextStatement=ArgentinaStatement)
  SubjectOccurrence(player=:buenosAires, role=CitySubjectKind,
                    contextStatement=ArgentinaStatement)
  PredicateOccurrence(player=:locatedIn, role=PlacementPredicateKind,
                      contextStatement=ArgentinaStatement)
  ObjectOccurrence(player=:argentina, role=CountryObjectKind,
                   contextStatement=ArgentinaStatement)
```



The `ArgentinaStatement` SPO role signature supports `LocationContextKind`; that ContextKind is aligned to the Containment upper axis. Its ContextOccurrence has `player = SouthAmericaStatement`, `role = LocationContextKind`, and `contextStatement = ArgentinaStatement`. `SouthAmericaStatement` in turn has its own ContextOccurrence with `player = GeographyRootStatement`. A root-level hierarchy uses `player = root`. This preserves the distinction between the parent Resource, the ContextOccurrence, the relationship type, and the child Statement.

An ordered lifecycle uses the same mechanism with an Ordering ContextKind. Several state Statements share the lifecycle parent; their explicit order evidence supports PCN traversal. An n-ary composition uses a composition parent plus role Statements for each participant. Thus containment, ordering, state progression, and n-ary composition all use one reified hierarchical representation while retaining different ContextKinds and validation rules.

# 5\. Application Intelligence Augmentation pipeline {#5.-application-intelligence-augmentation-pipeline}

A sequential message driven execution model, the Augmentation Pipeline performs, by means of message exchange streams processing, the Semantic Streams Augmentation of raw RDF CSPO URIs Quads input Statements (from configurable Datasources, by means of appropriate system Statements) into executable Augmentation “views”, models of knowledge gathered by means of (1) Aggregation, (2) Alignment and (3) Activation of Statements (messages) Augmentation layers pipeline phases encoded as corresponding layers domain models Statement types structures.

Augmentation “orchestration” Agent has the responsibility of managing an unified underlying base model of which Aggregation, Alignment and Augmentation Agents have domain “views” of the underlying unified base model in respect to their own domain's responsibilities. Each Augmentation layer Agent is responsible for translating to each Augmentation layer “view” (domain model) Messages to Agents for processing (merge) and from Agents models to Augmentation Base Model for consumption and synchronization of the underlying base model.

Augmentation and Augmentation layers Agents hold “state” (graphs) of previously acquired knowledge given its past message exchange inputs in their corresponding level domain of abstraction. Each layer is considered to be a “lower level” representation of an upper / following layer level of domain knowledge, from raw Statements to executable models. The previous state is used for Aggregation, Alignment and Activation of current input knowledge.

This “blackboard” approach is intended to be implemented in a reactive functional streams pipeline manner where each agent consumes and produces knowledge asynchronously and in parallel.

Leverage Resource Content Types, JAF: JavaBeans Activation Framework, for implementing the DCI / DDD Design Pattern in the Activation layer. Resources Content Types and their corresponding verbs / operations determined by Activation contextual interaction roles.

## 5.1 Three layers {#5.1-three-layers}

The augmentation pipeline consists of three sequential but asynchronously coordinated layers:

| Layer | Domain view | Primary responsibility | Typical inference |
| :---- | :---- | :---- | :---- |
| Aggregation | Class, Instance, Attribute, Value; Resource/Occurrence/Kind | Infer intra-source types, roles, and structural patterns. | Kind and schema discovery. |
| Alignment | Dimension, Fact, Axis, AxisValue | Match and align entities, schemas, relations, dimensions, and state networks across sources. | Equivalence, compatibility, completion, and translation. |
| Activation | Interaction, Context, Role, Actor | Materialize executable contexts, role behaviors, interactions, and state transitions. | Use-case and behavior recognition/execution. |

Each layer is a domain-model view over the same unified underlying Base Model. The layers MUST NOT create disconnected competing sources of semantic truth.

### 5.1.1 Unified Underlying Base Model {#5.1.1-unified-underlying-base-model}

The Augmentation Orchestration Agent manages the unified underlying Base Model graph and exposes it as a publish / subscribe endpoint. The graph is stored and exchanged as an RDF dataset, with N-Quads as the canonical serialized representation of snapshots, event payloads, and deltas. The orchestrator sends Base Model N-Quads datasets to Aggregation, Alignment, and Activation and receives N-Quads datasets back from those layers. The exchange is bidirectional: the orchestrator fans out source and previously accepted derived Statements; each layer returns accepted results after parser-driven Unfold has produced Base Model Statements.

The Base Model is a **primitive entity object model**, not a fourth augmentation-layer upper grammar and not a collection of grammar root Kinds. Its primitive semantic substrate consists of Resource, Occurrence, Statement, and Kind entities, together with the Context, Subject, Predicate, and Object positional projections and the ContextKind, SubjectKind, PredicateKind, and ObjectKind role families. These concepts define how graph identity, participation, reified assertions, and CSPO positions are represented. They are parsed by the Base Model primitive parser into `BaseModelObjectModel`.

The Aggregation, Alignment, and Activation grammars build upon these primitives. Their root Kinds are represented as Resource / Kind entities in the Base Model; their domain-view definitions are reified Base Model Statements; and their runtime domain objects are layer-specific Occurrence subclasses that preserve links to underlying Base Model Resources, Occurrences, and Statements. The Base Model supplies common identity and structure, while each layer grammar supplies its own Occurrence classes, Kind subclasses, productions, constraints, and resolution rules.

Each layer owns a persistent typed object-model view and a corresponding RDF dataset. Its statements are serialized as N-Quads when exchanged or persisted. Aggregation uses the `Class`, `Instance`, `Attribute`, and `Value` Occurrence subclasses; Alignment uses `Dimension`, `Fact`, `Axis`, and `AxisValue`; Activation uses `Interaction`, `Context`, `Role`, and `Actor`. Each layer object preserves references to the same underlying Base Model Resources, Occurrences, Statements, and evidence; it is not a separate authoritative identity store.

Every layer MUST use the parser's derivation process for both Fold and Unfold. During Fold, the incoming Base Model N-Quads are parsed with the Base Model upper grammar; the SGE then applies the layer's versioned import productions to derive layer-grammar instance Statements for that layer's four CSPO Occurrence subclasses. Those derived layer Statements are represented as N-Quads and parsed against the layer upper grammar, using its four root-Kind non-terminals, to construct the typed layer object model. During Unfold, the Merge result object model supplies its accepted instance Statements (not grammar-definition/schema Statements); those Statements are represented as N-Quads and parsed against the Base Model upper grammar. The resulting Base Model parser derivations are the Base Model Statements published as an N-Quads delta for Orchestrator validation and synchronization.

The layer's upper grammar defines admissible layer structures and root-Kind resolution. The Base Model upper grammar defines the shared Base Model statement structure. The SGE parser performs N-Quads decoding, grammar recognition, Kind resolution, derivation, and object-model construction. **Parser derivations are the Fold and Unfold mechanism**: Fold derives layer-grammar instance Statements from the parsed Base Model; Unfold parses the Merge result's instance Statements against the Base Model upper grammar and publishes the resulting Base Model derivations. XSLT MUST NOT be used anywhere in Fold, Merge, or Unfold. A derivation that cannot preserve a structure faithfully MUST expose the unmapped or lossy structure explicitly rather than silently dropping or inventing facts. Grammar, mapping, and derivation versions MUST be recorded with each result.

Message and graph IO, repository reads and writes, broker publication, and state synchronization MUST be managed behind explicit functional State / IO boundaries. Semantic transformations SHOULD be pure and deterministic for a fixed graph, grammar version, mapping, and parameters. The State / IO boundary records the sequence and outcome of external effects so that processing can be replayed and audited.

**Base Model GPGE grammar:**

```text
Resource : (Resource, Statement, Occurrence, Kind);
Occurrence : (Occurrence, Statement, Kind, Resource);
Statement : (Occurrence, Occurrence, Occurrence, Occurrence);
Kind : (Kind, Occurrence, Occurrence, Occurrence);
ContextKind : (ContextKind, Occurrence, Occurrence, Occurrence);
SubjectKind : (SubjectKind, Occurrence, Occurrence, Occurrence);
PredicateKind : (PredicateKind, Occurrence, Occurrence, Occurrence);
ObjectKind : (ObjectKind, Occurrence, Occurrence, Occurrence);
```

These are the normative primitive productions used by every layer. `Statement` expands to four distinct CSPO Occurrences; each Occurrence has a Resource `player`, a positional `role` Kind, and an owning `contextStatement`. The ContextOccurrence's player is the parent Statement Resource for hierarchical children or `root` for a root-level hierarchy. Its role is the current Statement's ContextKind. A layer grammar MUST NOT redefine these Base Model semantics.

Each layer supplies a versioned GPGE grammar and a corresponding RDFS / OWL schema. **Import** productions map Base Model Statements and Occurrences into the layer's typed Occurrence subclasses and layer Statement subclass. **Export** productions map accepted layer Statements back into Base Model GPGE Statements. Import and export productions are explicit, separately versioned mappings; they need not be mathematical inverses when a layer adds derived structure or performs a partial/lossy translation. Both directions MUST preserve source identity, ContextOccurrence semantics, and provenance, and MUST record unmapped or ambiguous structures rather than silently discarding them.

### 5.1.2 Streaming Agents Augmentation Pipeline {#5.1.2-streaming-agents-augmentation-pipeline}

The core of the framework is the Augmentation pipeline. It orchestrates Aggregation, Alignment, and Activation of input Resources in a streaming fashion through N-Quads messages. The orchestrator is the exchange boundary and shared Base Model authority: it publishes Base Model snapshots or deltas to the relevant layer input streams and consumes Base Model derivations returned by each layer after parser-driven Unfold.

Each pipeline Agent Service holds state derived from its previous interactions. A layer's state is an RDF graph of known domain-view Statements at that layer's level of abstraction, together with references to the Base Model version, source Statements, grammar version, mapping version, and transformation version from which the view was produced. The layer MUST be able to rebuild or reconcile its view from a Base Model snapshot plus subsequent deltas.

## 5.2 Layers Apply, Fold, Merge, and Unfold {#5.2-layers-apply,-fold,-merge,-and-unfold}

Each augmentation agent implements the same functional processing pattern. The Orchestrator/layer boundary carries Base Model N-Quads snapshots or deltas. The parser, not a separate document transformation, performs Fold and Unfold through versioned grammar productions and derivations.

- **Apply:** accept relevant Base Model N-Quads events, validate routing and version scope, retrieve the current immutable layer object-model snapshot, and coordinate processing.
- **Fold:** parse the incoming message contents as N-Quads with Eclipse RDF4J Rio, preserving graph-name C as the URI of each Statement's ContextOccurrence. Validate that all four position Occurrences point back to their owner through `contextStatement`; validate that the ContextOccurrence's `player` and `role` represent the parent/root and current ContextKind. Apply the versioned Base-Model-to-layer GPGE import productions, align the resulting typed layer Statements to the layer RDFS/OWL schema, and parse them with the layer upper grammar. The `GrammarAlignmentSail` exposes the validated layer view and parser bindings; grammar-definition/schema Statements remain distinct from runtime layer instances.
- **Merge:** consume the parser-produced layer object model and its layer-grammar-derived Statements as immutable values. Functional reactive streams update affected object-model partitions, perform layer-specific inference, validate new layer Statements, and return an updated object model/delta containing accepted Statements plus derivation evidence and diagnostics. Merge returns the model; it does not directly mutate the Augmentation base repository.
- **Unfold:** convert the merged parser object model to its represented typed layer Statements, apply the versioned layer-to-Base-Model GPGE export productions, and parse the result with the Base Model grammar. The resulting Base Model Statements are serialized as a parseable N-Quads delta and submitted to the Orchestrator, which validates and applies the augmented Statements to the Augmentation Base Model Repository.

Fold and Unfold MUST preserve Resource, Occurrence, Statement, Context, and Kind identities wherever the transformation is identity-preserving. They MUST retain source references, assertion status, derivation provenance, exact production bindings, and grammar/mapping versions. A generated domain-view construct without a direct Base Model counterpart MUST be represented as an explicitly derived Base Model Statement with a stable identity and provenance. It MUST NOT be silently substituted for an observed source Statement.

The repository-backed sequence is:

1. The Fold parser reads the incoming message as N-Quads with RDF4J Rio and validates the CSPO reification profile: graph name C equals the ContextOccurrence URI; each of the four Occurrences has `contextStatement` equal to its owner Statement; and the ContextOccurrence's `player` and `role` bind the hierarchy parent/root and current ContextKind.
2. The Orchestrator applies the source N-Quads to the Augmentation Base Model Repository. Each participating layer Repository is populated with or exposes the same source Statements through its grammar-alignment view; this is a view over the Base Model repository, not a second canonical identity space.
3. The layer parser validates/reifies the source dataset with the Base Model GPGE grammar and resolves the applicable layer RDFS/OWL schema, layer GPGE upper-grammar version, four root Kinds, import productions, export productions, and the required Base Model grammar version for Unfold.
4. The `GrammarAlignmentSail` applies the Base-Model-to-layer import productions, aligns the result to the layer RDFS/OWL schema, and performs or schedules grammar induction from typed layer Occurrences and their positional role Kinds. Accepted GPGE production Statements use Kind Resources as RHS Occurrence players (nonterminals); runtime instance Statements use their concrete Resource or Statement players. The ContextOccurrence remains a distinct Occurrence whose player is the parent Statement, parent Kind, or `root`, as required by the production.
5. The layer parser emits typed `AggregationObjectModel`, `AlignmentObjectModel`, or `ActivationObjectModel` results, including `AggregationStatement`, `AlignmentStatement`, or `ActivationStatement` instances, exact production bindings, derivation metadata, and diagnostics. Grammar induction and recognition remain separately recorded and use a stable grammar version for the operation.
6. The Merge functional stream consumes the typed model and its grammar-derived Statements and returns a new immutable object model/delta with candidate or accepted derived Statements, bindings, evidence, and diagnostics.
7. Every derived or materially revised layer Statement is parsed through the same layer grammar before it is admitted to the accepted object model.
8. Unfold converts the merged parser object model to its accepted typed Statements, applies the layer-to-Base-Model export productions to create Base Model GPGE representation Statements, and parses them with the Base Model upper grammar. The Orchestrator validates the resulting N-Quads delta, records derivation provenance, and applies accepted augmented Statements to the Augmentation Base Model Repository before redistributing changes.

| Phase | Representation and transformation | Semantic responsibility |
| :---- | :---- | :---- |
| **Fold** | N-Quads → RDF4J Rio parse → layer Repository source view → Base Model validation → grammar alignment / induction → typed `ObjectModel_L` | Preserve source Statements, align them to the layer RDFS/OWL schema and upper grammar, induce productions from positional role Kinds, and emit typed layer Statements / Occurrences. |
| **Merge** | `ObjectModel_L` plus grammar-derived layer Statements → functional object-model streams → `MergedModel_L` plus parser-validated derived Statements | Apply upper grammar, component inference, incremental derivation, and validation over typed object-model values; return an updated immutable model. |
| **Unfold** | Merge result object model → typed layer Statements → Base Model grammar alignment / parse → N-Quads delta → Augmentation Repository update | Convert the merged model back to Statements, align layer Statements to Base Model grammar representations, and let the Orchestrator apply accepted augmented Statements to the Base Model Repository. |

The Merge computation is a functional reactive stream over object-model values, not repeated parsing of raw message text. A stream event identifies the changed Resources, Occurrences, Statements, and production dependencies. Pure `map` and `filter` stages perform recognition and validation; keyed grouping and aggregation combine compatible Occurrences; joins resolve shared identities and cross-model references; and incremental folds/reductions update only affected model partitions. The layer emits immutable object-model deltas with derivation evidence. Stateful reads, writes, broker publication, and commits remain at the explicit State/IO boundary. This gives replayable, back-pressure-aware processing while keeping parsing and semantic transformations deterministic for a fixed input, grammar version, and configuration.

Versioned GPGE import productions and GPGE export productions, validated against their matching RDFS/OWL layer schemas, are the only specified mechanisms for moving between Base Model and layer views. The Base Model primitive grammar remains normative for the canonical CSPO structure in both directions. No separate stylesheet, XSLT, or object-copy transformation is permitted. The Orchestrator maintains the unified underlying model and prevents a layer output from being mistaken for an already accepted Base Model update.

## 5.3 Resources Activation {#5.3-resources-activation}

Resource Activation is performed in the Activation Augmentation Pipeline layer merge phase. Consumed (Augmentation listened) Augmentation Underlying Base Model Statements are “folded” into Activation domain view model (Interaction, Context, Role, Actor) Statements, for example, and “merged” by means of Interactions, Contexts, Roles and Actors aggregation.

Leverage Resource Content Types, JAF: JavaBeans Activation Framework, for implementing the DCI / DDD Design Pattern in the Activation layer. Resources Content Types and their corresponding verbs / operations determined by Activation contextual interaction roles.

### 5.3.1 Functional State IO {#5.3.1-functional-state-io}

Base Model representation and Augmentation layers “views” of this model are to be aligned by Upper Ontologies which enables for seamless translation to / from base model and these views.

Augmentation layers Agents handle base model / layers “views” upper ontologies representations to / from transforms

Augmentation layers: re-augment underlying model layers persisted knowledge according to its "view" model. Augmentation layers re-consumption (from same / other Augmentation Layers Base Model sync): Meta Kinds?

State / IO world “state” preserved, history of previous stateful operations.

**Implement Stateful Operations via State / IO Monad approach:**

State modification: Messaging, Datasources, Dynamic API Endpoints and Augmentation Graphs Models synchronization read / writes  are to be handled in a pure functional fashion by means of a State / IO Monad approach.

Augmentation Base Model Graph read / writes, Aggregation, Alignment and Activation Graphs read / writes and Base Model from / to transforms and Message exchanges are to be handled in a pure functional stream State / IO Monad approach.

State / IO world “state” preserved, history of previous stateful operations. Augmentation and Augmentation layers graphs.

**Functional object-model and Merge-stream contract:**

The parser-produced Base Model and layer-specific object models MUST be immutable semantic values passed explicitly between functional processing stages. A layer's Merge computation MUST receive the parsed model together with its explicit layer state and environment, and MUST return a new model / delta with accumulated derivation evidence. A conceptual contract is:

```
MergeStep_L:
  MergeEnvironment_L
  -> State<LayerState_L,
       Writer<DerivationEvidence_L,
         Result<MergedModel_L, MergeError_L>>>

MergeStream_L:
  Stream<ParsedModel_L>
  -> Stream<MergeStepResult_L>
```

The `MergedModel_L` MUST contain the accepted updated layer object model and references to its derived or revised instance Statements. Candidate and rejected structures MAY remain available as separately classified results, but MUST NOT be confused with accepted model state. For Unfold, the layer object model exposes the accepted instance Statements (not grammar-definition/schema Statements) through its `toStatements()` view; they are serialized as N-Quads and parsed against the Base Model upper grammar. The parser's resulting Base Model derivations, rather than a separate stylesheet or object-copy operation, form the Base Model Statement delta. The parser and Merge core MUST NOT perform broker publication or repository mutation as hidden effects. Those operations remain explicit IO actions managed by the State / IO runtime, with checkpoint, replay, idempotency, and provenance metadata.

### 5.3.1.1 Homoiconic Approach {#5.3.1.1-homoiconic-approach}

The framework should represent the following artifacts recursively  
through the same semantic model:

\-   Kind definitions.  
\-   Grammar definitions.  
\-   Production definitions.  
\-   Production occurrences.  
\-   Grammar versions.  
\-   Parser recognition results.  
\-   Unification results.  
\-   Semantic derivations.  
\-   Ontology correspondences.  
\-   Behavioral definitions and invocations.  
\-   State transitions.  
\-   Provenance records.

This enables the framework to describe its own semantic processing  
structures using its own semantic representation.

Primitive bootstrap operations are nevertheless required to access and  
interpret the model before the full grammar engine is available.

## 5.4 Layer-specific upper grammars {#5.4-layer-specific-upper-grammars}

The Base Model GPGE grammar supplies Resource, Occurrence, Statement, Kind, the four CSPO Occurrence positions, and the hierarchy contract. Each augmentation layer defines four position-specific Occurrence subclasses, one typed Statement subclass, and four corresponding Kind subclasses. Layer Occurrence classes inherit from the matching Base Model position class; they are not Kinds. Layer Kinds inherit from the corresponding Base Model positional Kind family and are the layer grammar's four root non-terminals.

The common GPGE form is `LHS : (C, S, P, O)`. C, S, P, and O are distinct Occurrence resources, not their `player` Resources. The layer's typed Statement subclass stores the typed Occurrence references. The ContextOccurrence's `player` is the parent Statement or parent Kind Resource, or `root` at a root; its `role` is the current Statement's ContextKind; and its `contextStatement` is that Statement. Each S/P/O Occurrence is typed by its corresponding layer class and has its positional role Kind and owner Statement.

A layer Statement subclass exposes covariantly typed accessors that return the exact inherited Occurrence references. The constructor receives those position-specific Occurrence objects and passes them to the Base Model Statement constructor. No helper/support class, duplicate Occurrence, wrapper, or player-Resource substitution is needed. Parser validation against the layer GPGE production guarantees the expected types before the typed object is published.

### 5.4.1 Aggregation upper grammar {#5.4.1-aggregation-upper-grammar}

The Aggregation upper grammar describes composition, containment, aggregate membership, structural grouping, recursive semantic structures, cardinality, and relevant ordering. It supports structural classification, shared-property detection, and candidate Kind/production induction from source Statements.

The Aggregation GPGE Statement schema is:

```text
AggregationStatement : (Class, Instance, Attribute, Value);

class Class extends ContextOccurrence {}
class Instance extends SubjectOccurrence {}
class Attribute extends PredicateOccurrence {}
class Value extends ObjectOccurrence {}

class ClassKind extends base.ContextKind<InstanceKind, AttributeKind, ValueKind> {}
class InstanceKind extends base.SubjectKind<Instance, Attribute, Value> {}
class AttributeKind extends base.PredicateKind<Attribute, Instance, Value> {}
class ValueKind extends base.ObjectKind<Value, Attribute, Instance> {}

class AggregationStatement extends Statement {
  AggregationStatement(URI id, Class c, Instance s, Attribute p, Value o) {
    super(id, c, s, p, o);
  }
  @Override Class getContextOccurrence() { return (Class) super.getContextOccurrence(); }
  @Override Instance getSubjectOccurrence() { return (Instance) super.getSubjectOccurrence(); }
  @Override Attribute getPredicateOccurrence() { return (Attribute) super.getPredicateOccurrence(); }
  @Override Value getObjectOccurrence() { return (Value) super.getObjectOccurrence(); }
}
```

`ClassKind`, `InstanceKind`, `AttributeKind`, and `ValueKind` are the Aggregation grammar's root non-terminals. `Class`, `Instance`, `Attribute`, and `Value` are typed Occurrence classes. Their `player` values identify the participating Resource, Statement, or Kind; their `role` values remain their positional Kind family. The graph name of an Aggregation Statement's N-Quads records is the URI of its `Class` ContextOccurrence, not its parent player or `ClassKind`.

The Aggregation GPGE root production patterns use the same hierarchical rule as Base Model Kind definitions:

```text
ClassKind : (Class[player=parent Kind | root Resource], Instance, Attribute, Value);
InstanceKind : (Class[player=parent Kind | root Resource], Instance, Attribute, Value);
AttributeKind : (Class[player=parent Kind | root Resource], Instance, Attribute, Value);
ValueKind : (Class[player=parent Kind | root Resource], Instance, Attribute, Value);
```

In these shorthand patterns the first term is the typed ContextOccurrence subclass; its `player` is the parent Kind Resource or `root`. The remaining RHS Occurrences have the corresponding player/attribute/value orientation. The GPGE LHS Kind is recorded independently as `gpge:lhsKind`.

A structural grammar example is:

```text
Organization ::= OrganizationIdentity Department+
Department   ::= DepartmentIdentity Employee*
```

The `AggregationStatement : (Class, Instance, Attribute, Value)` schema is used for induction, recognition, and generation. The root Kind productions specify the nonterminals; the runtime Statement uses the four typed Occurrence classes.

### 5.4.2 Alignment upper grammar {#5.4.2-alignment-upper-grammar}

The Alignment upper grammar describes Dimensions, Facts, Axes, AxisValues, correspondences, compatibility, translation, confidence, evidence, and unresolved mappings. It supports cross-source matching, dimensional projection, ordering, state networks, and semantic translation.

The Alignment GPGE Statement schema is:

```text
AlignmentStatement : (Dimension, Fact, Axis, AxisValue);

class Dimension extends ContextOccurrence {}
class Fact extends SubjectOccurrence {}
class Axis extends PredicateOccurrence {}
class AxisValue extends ObjectOccurrence {}

class DimensionKind extends base.ContextKind<FactKind, AxisKind, AxisValueKind> {}
class FactKind extends base.SubjectKind<Fact, Axis, AxisValue> {}
class AxisKind extends base.PredicateKind<Axis, Fact, AxisValue> {}
class AxisValueKind extends base.ObjectKind<AxisValue, Axis, Fact> {}

class AlignmentStatement extends Statement {
  AlignmentStatement(URI id, Dimension c, Fact s, Axis p, AxisValue o) {
    super(id, c, s, p, o);
  }
  @Override Dimension getContextOccurrence() { return (Dimension) super.getContextOccurrence(); }
  @Override Fact getSubjectOccurrence() { return (Fact) super.getSubjectOccurrence(); }
  @Override Axis getPredicateOccurrence() { return (Axis) super.getPredicateOccurrence(); }
  @Override AxisValue getObjectOccurrence() { return (AxisValue) super.getObjectOccurrence(); }
}
```

`DimensionKind`, `FactKind`, `AxisKind`, and `AxisValueKind` are the Alignment grammar's root non-terminals. `Dimension`, `Fact`, `Axis`, and `AxisValue` are the typed Occurrence classes. A dimensional Fact Statement has a ContextOccurrence of type `Dimension`; its `player` may be the parent Dimension Resource or an upper Alignment Statement, its `role` is the Fact Statement's inferred Axis/ordering ContextKind, and its `contextStatement` is the Fact Statement. The ContextKind, rather than serialization order or a column position, determines how the Fact participates in the dimensional model.

The Alignment GPGE roots are:

```text
DimensionKind : (Dimension[player=parent Kind | root Resource], Fact, Axis, AxisValue);
FactKind : (Dimension[player=parent Kind | root Resource], Fact, Axis, AxisValue);
AxisKind : (Dimension[player=parent Kind | root Resource], Fact, Axis, AxisValue);
AxisValueKind : (Dimension[player=parent Kind | root Resource], Fact, Axis, AxisValue);
```

A Dimension may contain multiple Facts and Axes. A Fact may be linked into multiple Dimensions only through explicit membership Statements. Alignment matching is not established by lexical similarity alone; equivalence, compatibility, subsumption, translation, and unresolved correspondence remain distinct result classifications.

### 5.4.3 Activation upper grammar {#5.4.3-activation-upper-grammar}

The Activation upper grammar describes Contexts, Interactions, Roles, Actors, behavior definitions, behavior occurrences, execution context, preconditions, transformations, outputs, postconditions, and state-transition provenance.

The Activation GPGE Statement schema is:

```text
ActivationStatement : (Interaction, Context, Role, Actor);

class Interaction extends ContextOccurrence {}
class Context extends SubjectOccurrence {}
class Role extends PredicateOccurrence {}
class Actor extends ObjectOccurrence {}

class InteractionKind extends base.ContextKind<ContextKind, RoleKind, ActorKind> {}
class ContextKind extends base.SubjectKind<Context, Role, Actor> {}
class RoleKind extends base.PredicateKind<Role, Context, Actor> {}
class ActorKind extends base.ObjectKind<Actor, Role, Context> {}

class ActivationStatement extends Statement {
  ActivationStatement(URI id, Interaction c, Context s, Role p, Actor o) {
    super(id, c, s, p, o);
  }
  @Override Interaction getContextOccurrence() { return (Interaction) super.getContextOccurrence(); }
  @Override Context getSubjectOccurrence() { return (Context) super.getSubjectOccurrence(); }
  @Override Role getPredicateOccurrence() { return (Role) super.getPredicateOccurrence(); }
  @Override Actor getObjectOccurrence() { return (Actor) super.getObjectOccurrence(); }
}
```

`InteractionKind`, `ContextKind`, `RoleKind`, and `ActorKind` are the Activation grammar's root non-terminals. The package-qualified `activation.ContextKind` is the Activation Subject-position Kind and MUST NOT be confused with primitive Base Model `base.ContextKind`. The layer's `Context` Occurrence is a `SubjectOccurrence` subclass; it does not replace the Base Model Context position. The `Interaction` ContextOccurrence's graph-name URI is C for an Activation Statement.

The Activation GPGE roots are:

```text
InteractionKind : (Interaction[player=parent Kind | root Resource], Context, Role, Actor);
activation.ContextKind : (Interaction[player=parent Kind | root Resource], Context, Role, Actor);
RoleKind : (Interaction[player=parent Kind | root Resource], Context, Role, Actor);
ActorKind : (Interaction[player=parent Kind | root Resource], Context, Role, Actor);
```

A behavior definition is a semantic production with an input schema, preconditions, transformation, output schema, postconditions, execution Context, and declared effects. A behavior definition is distinct from its invocation, execution, and state-transition materialization. The grammar roots provide entry points for recognizing the interaction structure and its Context, Role, and Actor participation; they do not themselves authorize execution.

## 5.5 Augmentation Layers Agents {#5.5-augmentation-layers-agents}

What layers consume / produce and how apply, fold, merge and unfold performs on each layer state graph.

### 5.5.1 Augmentation Orchestrator Service Agent {#5.5.1-augmentation-orchestrator-service-agent}

The Augmentation Orchestrator Service Agent is the bidirectional messaging coordinator and repository-facing owner of the unified Base Model representation. It maintains or coordinates access to the common RDF graph, exposes its snapshots and deltas as N-Quads messages, and communicates to and from the Aggregation, Alignment, and Activation layer agents. The orchestrator does not perform the layers' domain-specific merge logic; it routes, validates, versions, applies, and republishes their Base Model messages.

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

### 5.5.2 Aggregation Layer Service Agent {#5.5.2-aggregation-layer-service-agent}

The Aggregation Layer is responsible for transforming source-level Base Model Statements into structurally classified and semantically enriched representations. Its primary purpose is to discover and infer the underlying Resource, Occurrence, Kind, Class, Instance, Attribute, and Value structures that characterize the entities and relationships represented by the incoming data.

The Aggregation Layer operates through its domain-model view, expressed by the Aggregation GPGE production:

```
AggregationStatement : (Class, Instance, Attribute, Value);
```

Its responsibility is type and state inference through Kinds: discover recurring player, attribute, and value structures and materialize validated Kind definitions. The SGE performs descriptive grammar induction and Kind-pattern recognition. FCA supplies formal-concept evidence for common attributes and candidate Kinds. CPPE / the Index Service assigns and maintains deterministic Resource PrimeIDs and contextual signatures used for candidate filtering. ML classification proposes Resource, type, and state assignments from occurrence and hierarchy features. The layer validates all proposals against its Kind definitions and grammar before materialization.

#### 5.5.2.1 Aggregation Layer Apply {#5.5.2.1-aggregation-layer-apply}

The Apply operation is responsible for orchestrating the Aggregation Agent's event-processing lifecycle.

It consumes incoming Base Model Statement events from the Augmentation Orchestrator and maintains the Aggregation Layer's accumulated domain-view state. Incoming events may represent newly discovered Resources, added or revised Statements, Resource Occurrences, changes in relationships, or updates to existing semantic structures.

The Apply operation MUST:

1. Receive and select incoming Base Model events relevant to Aggregation.  
2. Retrieve the current Aggregation domain-view state and its associated dependencies.  
3. Preserve references to the original Resources, Statements, Occurrences, source systems, and provenance.  
4. Identify the relevant processing Context and ContextKind.  
5. Coordinate the folding, recognition, Kind resolution, semantic derivation, and merging operations.  
6. Maintain the processing state necessary for incremental and reactive execution.  
7. Publish accepted results through the Aggregation Agent's output interface.

The operation MUST take into account previously accumulated Aggregation knowledge. Classification and structural inference are not performed solely on isolated incoming Statements: newly received information must be interpreted in relation to the structures and Kinds already recognized by the layer.

The Aggregation Agent SHOULD process independent event streams concurrently where dependencies permit, while preserving the consistency of the semantic state and the ordering constraints relevant to each derivation.

Apply coordinates the operations but MUST NOT itself introduce implicit semantic interpretations or bypass the grammar and validation mechanisms of the SGE.

#### 5.5.2.2 Aggregation Layer Fold {#5.5.2.2-aggregation-layer-fold}

The Fold operation translates the incoming unified Base Model representation into the Aggregation domain-model view.

The Aggregation Agent MUST begin Fold by parsing the incoming message as N-Quads with RDF4J Rio and populating the Aggregation Repository's source view with those source Statements. The Aggregation `GrammarAlignmentSail` exposes the source data from the Augmentation Base Model Repository without replacing source identities. The parser then validates the dataset with the Base Model upper grammar into `BaseModelObjectModel`. The SGE applies the versioned Base-Model-to-Aggregation alignment/import productions to derive Aggregation-grammar instance Statements for the `Class`, `Instance`, `Attribute`, and `Value` Occurrence subclasses and performs the corresponding descriptive grammar induction/refinement. Those derived layer Statements are represented as N-Quads and parsed against the Aggregation upper grammar and its root non-terminals `{ClassKind, InstanceKind, AttributeKind, ValueKind}`. The resulting `AggregationObjectModel` retains links to source Base Model Statements and Occurrences. These are runtime instance/view Statements, not grammar-definition/schema Statements.

The import grammar MUST be selected against the message's declared Base Model schema version and the active Aggregation grammar/mapping version. Parsing MUST be deterministic for a fixed RDF graph, grammar, and parameters. It MUST NOT infer that similarly shaped Resources are identical; identity resolution and structural classification remain explicit SGE / Merge responsibilities.

The Aggregation parser MUST parse the derived Aggregation N-Quads view Statements against the Aggregation upper grammar with root non-terminals `{ClassKind, InstanceKind, AttributeKind, ValueKind}`, then materialize an `AggregationObjectModel` containing the distinct Occurrence subclasses `{Class, Instance, Attribute, Value}`. Each object MUST preserve its exact grammar-defined tuple position, resolved root-Kind identity, reified view-Statement URI, links to source Base Model Statements / Occurrences, hierarchy, production binding, and observed-versus-derived status. The parser model and parse-result envelope are the input to Aggregation Merge; the N-Quads representation alone is not the Merge object model.

For example, source Statements describing a Person and its relationships may be represented in the Aggregation view as candidate Instance and Attribute structures:

```
Source Statements:

(Person, :aPerson, :wife, :anotherPerson)
(Person, :aPerson, :marryDate, :aDate)

Folded Aggregation View:

Instance : :aPerson
Class    : Person
Attribute: :wife
Value    :anotherPerson

Attribute: :marryDate
Value    :aDate
```

Folding is also the principal point at which the folded structures and the layer's domain-view schema are analyzed by the SGE.

The Folding operation MUST support two complementary grammatical activities.

**A. Descriptive grammar induction and refinement**

The SGE analyzes the folded Statement structures to identify recurring patterns and infer candidate productions describing the Aggregation domain.

This includes:

- Recurring Class and Instance structures.  
- Shared Attributes and their possible Values.  
- Common structural relationships between Instances.  
- Context, Subject, Predicate, and Object role patterns.  
- Resource and Resource Occurrence classifications.  
- ContextKind, SubjectKind, PredicateKind, and ObjectKind patterns.  
- Structural composition, containment, grouping, and cardinality.  
- Type and State distinctions arising from recurring attributes and values.

Candidate productions MAY be inferred from repeated Statement patterns, shared attributes, common values, structural arrangements, and other available evidence.

Formal Concept Analysis (FCA) MAY contribute to the identification of shared properties and candidate generalizations. Other structural or statistical evidence mechanisms MAY also be used.

An induced production MUST retain its supporting occurrences, evidence, provenance, confidence, and epistemic status. It MUST be distinguished from an already validated production.

**B. Recognition against the Aggregation upper grammar**

The SGE recognizes incoming folded structures against the currently applicable Aggregation upper grammar.

Recognition identifies:

- Existing Classes and their Instances.  
- Candidate or previously resolved Kinds.  
- Attribute and Value structures.  
- Partial or incomplete Instance descriptions.  
- Recurring structural relationships.  
- Candidate correspondences with previously recognized Aggregation structures.  
- Structures that represent new variants or may require grammar evolution.

Kind retrieval and resolution MUST use the relevant Base Model Resource Occurrences and the semantic context of the incoming Statements.

An incoming structure that does not conform to an existing production MUST NOT automatically be rejected. It may represent an incomplete structure, an unknown variant, a new candidate Kind, or evidence that the descriptive grammar requires refinement.

Recognition and grammar induction MUST remain distinguishable. The active grammar version used for recognition MUST remain stable during the processing operation. Newly induced candidate productions become available for runtime use only after the applicable validation and publication policy is satisfied.

#### 5.5.2.3 Aggregation Layer Merge {#5.5.2.3-aggregation-layer-merge}

The Merge stream treats `AggregationObjectModel` as its typed input value. It keys incremental updates by Resource and Class/Instance identity, groups compatible Instance Occurrences, aggregates shared Attribute/Value bindings, and emits immutable Aggregation model deltas. Each inference result is tied to the parser production and Kind definitions that enabled it; accepted derived Statements are reparsed before they update the published object model.


The Merge operation applies the Aggregation upper grammar to derive new semantic structures from the recognized and resolved folded Statements. Its input is the immutable `AggregationObjectModel` emitted by the Aggregation parser, delivered through the Aggregation Merge reactive stream. Merge MUST operate on the typed `Class`, `Instance`, `Attribute`, and `Value` Occurrence objects, resolved through `{ClassKind, InstanceKind, AttributeKind, ValueKind}`, and their retained Statement / Occurrence references rather than treating raw N-Quads as its domain object model. Accepted derived Aggregation Statements MUST be parsed through the Aggregation parser and reflected in the returned `MergedAggregationObjectModel` before that model is made available to subsequent merge operations.

Its purpose is to enrich the Aggregation domain view by combining, generalizing, classifying, and completing compatible structures, and by materializing meaningful inferred Statements that follow from the available productions and evidence.

The SGE performs this operation as a constrained generative derivation rather than as an unrestricted graph expansion or simple union of incoming Statements.

The derivation process MUST be grounded in the existing Base Model Resources, Occurrences, Statements, and resolved Kinds wherever the production requires them.

The Aggregation Merge operation SHOULD support the following activities:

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

Only candidates satisfying the applicable validation and materialization policies MAY be materialized as derived Statements in the Aggregation domain view.

The Aggregation Merge operation MAY use FCA and other evidence mechanisms to support candidate selection, generalization, and validation. Such mechanisms contribute evidence; they do not independently establish semantic truth.

Accepted results MUST preserve derivation provenance, grammar version, source Statement references, and the evidence supporting each inferred structure.

#### 5.5.2.4 Aggregation Layer Unfold {#5.5.2.4-aggregation-layer-unfold}

The Unfold operation transforms the resulting Aggregation domain view back into the unified Base Model representation.

The Aggregation Agent MUST obtain the accepted instance Statements from the Merge result `MergedAggregationObjectModel` (not the Aggregation grammar-definition/schema Statements). It MUST serialize those represented Statements as N-Quads and parse them against the Base Model upper grammar. The SGE parser's derivation process recognizes the Base Model structure and emits the resulting reified CSPO Base Model Statements and Resource Occurrence relationships. It MUST reuse original Resource and Statement URIs where a derived Statement denotes the same semantic entity/assertion, and allocate stable new URIs for genuinely derived Resources, Occurrences, and Statements according to the Registry/Naming policy.

The parser's Base Model derivations MUST be serialized as a parseable Base Model N-Quads delta, not as an untyped Aggregation document. The delta MUST be validated against the Base Model upper grammar and carry the Aggregation grammar, mapping, input snapshot, and derivation identifiers before publication to the Orchestrator.

The Unfold parser derivation MUST preserve:

- Original Resource and Statement identities wherever applicable.  
- References to the source Occurrences used in the derivation.  
- The distinction between source assertions and derived Statements.  
- The inferred or validated status of generated Kinds and productions.  
- Derivation provenance and supporting evidence.  
- The Aggregation grammar version and relevant Context.  
- The semantic relationships between the original and derived structures.

Unfolding produces an explicit semantic delta containing additions, revisions, newly derived relationships, and any applicable retractions or invalidations.

The resulting Statements are published to the Augmentation Orchestrator and unified Base Model endpoint. They become available to the other pipeline layers, particularly Alignment, which may consume the classified and enriched Aggregation structures as input to cross-source comparison and dimensional alignment.

Unfolding MUST NOT silently overwrite source assertions or modify original datasource records. Any external write-back requires an explicit datasource policy, authorization, and transaction boundary.

### 5.5.3 Alignment Service Agent {#5.5.3-alignment-service-agent}

The Alignment Layer is responsible for establishing semantic correspondences and relationships between structures represented in the Aggregation domain view and structures originating from different sources or domain models.

Its main purpose is to align entities, Kinds, attributes, relationships, and dimensional structures, enabling the framework to recognize equivalent or compatible concepts, complete supported semantic relationships, and derive coherent cross-source representations.

The Alignment Layer operates through its domain-model view, expressed by the Alignment GPGE production:

```
AlignmentStatement : (Dimension, Fact, Axis, AxisValue);
```

The Alignment Agent uses this representation to express N-ary dimensional relationships and to compare semantic structures whose original representations may differ.

#### 5.5.3.1 Alignment Layer Apply {#5.5.3.1-alignment-layer-apply}

The Apply operation orchestrates the Alignment Agent's event-processing lifecycle.

It consumes Base Model Statements and, in particular, the classified and enriched structures made available by the Aggregation Layer. It also consumes previously accumulated Alignment knowledge and any relevant source or target domain structures required for comparison.

The Apply operation MUST:

1. Receive incoming Base Model and Aggregation-derived Statement events.  
2. Retrieve the current Alignment domain-view state.  
3. Identify the relevant source and target structures, Kinds, Contexts, and dimensional scopes.  
4. Retrieve existing correspondences, mappings, dimensional facts, and alignment evidence.  
5. Coordinate folding, recognition, correspondence resolution, generative derivation, validation, and merge.  
6. Maintain dependencies between source structures, correspondences, and derived dimensional relationships.  
7. Publish accepted alignment results through the unified Base Model endpoint.

The Alignment Agent MUST retain the identity and provenance of the source structures participating in an alignment. Correspondence and compatibility results are derived semantic information; they MUST NOT automatically replace or collapse the original source identities.

Apply SHOULD support incremental processing. A change to one source structure should trigger re-evaluation of the alignments and dimensional facts that depend on it without requiring unrelated structures to be recomputed.

The operation MUST distinguish the recognition of a possible correspondence from its acceptance as a validated alignment.

#### 5.5.3.2 Alignment Layer Fold {#5.5.3.2-alignment-layer-fold}

The Fold operation translates incoming Base Model and Aggregation Statements into the Alignment domain view.

The Alignment Agent MUST begin Fold by parsing the incoming message as N-Quads with RDF4J Rio and populating the Alignment Repository's source view with the source Statements, including accepted Aggregation results. The Alignment `GrammarAlignmentSail` exposes those Statements through the Alignment schema while retaining their Base Model identities. The parser then validates the dataset with the Base Model upper grammar into `BaseModelObjectModel`. The SGE applies versioned Base-Model-to-Alignment alignment/import productions to derive Alignment-grammar instance Statements for the `Dimension`, `Fact`, `Axis`, and `AxisValue` Occurrence subclasses and performs the corresponding descriptive grammar induction/refinement. Those derived layer Statements are represented as N-Quads and parsed against the Alignment upper grammar and its root non-terminals `{DimensionKind, FactKind, AxisKind, AxisValueKind}` into `AlignmentObjectModel`. Each dimensional Fact and AxisValue MUST retain references to the Base Model Statements and, where applicable, Aggregation-derived Statements from which it was recognized. These are runtime instance/view Statements, not grammar-definition/schema Statements.

The grammar transformation MUST preserve source and target Resource identities and distinguish an asserted source fact from a derived dimensional representation. Correspondence recognition, dimensional compatibility, and semantic translation remain SGE responsibilities.

The Alignment parser MUST parse the derived Alignment N-Quads view Statements against the Alignment upper grammar with root non-terminals `{DimensionKind, FactKind, AxisKind, AxisValueKind}`, then materialize an `AlignmentObjectModel` containing the `Dimension`, `Fact`, `Axis`, and `AxisValue` Occurrence subclasses. Each object MUST preserve its exact tuple position, resolved root-Kind identity, reified view-Statement URI, references to the source Base Model and Aggregation Statements, axis/value relationships, production binding, correspondence classification, and unresolved / ambiguous status. The parser model and parse-result envelope are the input to Alignment Merge; the N-Quads representation alone is not the Merge object model.

For example, source Statements describing a Person, a marriage relationship, and a marriage date may be folded into a Marriage dimensional fact:

```
Source Aggregation Statements:

(Person, :aPerson, :marriedWith, :anotherPerson)
(Person, :aPerson, :marryDate, :aDate)

Folded Alignment View:

Dimension : Marriage
Fact      : :aMarriage
Axis      : church
Value     : :aChurch

Axis      : date
Value     : :aDate

Axis      : husband
Value     : :aPerson

Axis      : wife
Value     : :anotherPerson
```

The folding operation MUST preserve references to the source Statements from which each dimensional fact and axis value has been derived.

The SGE performs the following grammatical activities during Folding.

**A. Descriptive grammar induction and refinement**

The SGE analyzes folded dimensional structures and alignment evidence to infer or refine productions describing the Alignment domain.

This includes:

- Dimension, Fact, Axis, and AxisValue patterns.  
- Repeated dimensional relationships across sources.  
- Corresponding Kinds and their structural attributes.  
- Attribute and relationship correspondences.  
- Common and differing axis arrangements.  
- Structural and functional similarities between domain models.  
- Contextual and temporal relationships.  
- Ordering and state/event relationships.  
- Candidate semantic translation and transformation patterns.

The induced grammar SHOULD capture both the structure of dimensional facts and the conditions under which different domain representations can be considered equivalent, compatible, related, or transformable.

Production induction MAY use evidence from existing alignments, shared Kinds, structural unification, FCA, CPPE, dimensional compatibility, and other configured evidence mechanisms.

Candidate productions MUST retain the source structures and evidence from which they were inferred. They MUST NOT become authoritative mappings merely because a pattern has been observed repeatedly.

**B. Recognition against the Alignment upper grammar**

The SGE recognizes the incoming folded structures against the applicable Alignment upper grammar.

Recognition identifies:

- Candidate correspondences between Kinds.  
- Candidate correspondences between productions.  
- Equivalent or structurally compatible entities.  
- Corresponding Attributes and relationships.  
- Dimensional facts and their axis arrangements.  
- Compatible or convertible dimensions and values.  
- Ordering relationships and state/event networks.  
- Partial, ambiguous, or unresolved mappings.

Recognition MUST consider more than lexical or identifier similarity. It SHOULD take into account structural composition, functional resolution, dimensional compatibility, contextual scope, and supporting instance-level evidence.

The Alignment grammar MUST allow uncertain and partial results. An unresolved correspondence MUST remain explicitly represented rather than being forced into an equivalence classification.

As with Aggregation, candidate productions inferred during Folding MUST be validated and published before becoming part of the active runtime grammar. Recognition MUST use a consistent grammar version throughout the derivation operation.

#### 5.5.3.3 Alignment Layer Merge {#5.5.3.3-alignment-layer-merge}

The Merge stream consumes `AlignmentObjectModel` values and immutable Fact/Dimension deltas. Functional joins correlate shared Resource identities and candidate mappings; keyed grouping and incremental aggregation update the affected Dimensions, Facts, Axes, and AxisValues. Candidate correspondences remain evidence-bearing values until parser productions and alignment constraints validate them; accepted changes emit a new object-model snapshot/delta rather than mutating the previous one.


The Merge operation applies the Alignment upper grammar to derive semantic correspondences and aligned structures from recognized and dimensionally represented input Statements. Its input is the immutable `AlignmentObjectModel` emitted by the Alignment parser, delivered through the Alignment Merge reactive stream. Merge MUST operate on the typed `Dimension`, `Fact`, `Axis`, and `AxisValue` Occurrence objects, resolved through `{DimensionKind, FactKind, AxisKind, AxisValueKind}`, and their retained Statement / Occurrence references. Accepted derived dimensional facts, correspondences, mappings, and transformations MUST be parsed through the Alignment parser and reflected in the returned `MergedAlignmentObjectModel` before that model is made available to subsequent merge operations.

Its purpose is to produce coherent cross-source semantic representations while preserving the original identities, structures, and provenance of the participating sources.

The SGE performs generative derivation to construct candidate dimensional facts, mappings, correspondences, links, and transformations that are permitted by the Alignment grammar.

The Alignment Merge operation SHOULD support the following activities.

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

Such compositions MUST conform to the cardinality, datatype, contextual, and dimensional constraints of the Alignment upper grammar.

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

The Alignment Agent MUST distinguish the following kinds of outcomes:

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

#### 5.5.3.4 Alignment Layer Unfold {#5.5.3.4-alignment-layer-unfold}

The Unfold operation transforms the accepted Alignment domain-view structures into the unified Base Model representation.

The Alignment Agent MUST obtain the accepted instance Statements from the Merge result `MergedAlignmentObjectModel` (not Alignment grammar-definition/schema Statements), serialize them as N-Quads, and parse them against the Base Model upper grammar. The parser's resulting Base Model Statement derivations form the Unfold result. The resulting Base Model N-Quads delta MUST retain both sides of each correspondence and its classification; it MUST NOT replace distinct source identities with a single identity unless an explicit identity-resolution policy has accepted that operation.

The output delta MUST preserve the Alignment grammar, mapping, input Base Model version, dimensional fact identities, and derivation provenance. It MUST be validated as Base Model N-Quads before it is published to the Orchestrator.

The Unfold parser derivation MUST preserve:

- The identities of the original source and target Resources.  
- References to the source Statements and Aggregation-derived structures.  
- Dimensional fact, dimension, axis, and axis value identities.  
- Alignment classifications and correspondence types.  
- Mapping and transformation definitions.  
- Supporting evidence and confidence information.  
- Grammar versions and derivation provenance.  
- Unresolved or ambiguous correspondence status.

Unfolding MUST publish explicit alignment Statements rather than silently rewriting the original source structures into a common representation.

The resulting semantic delta MAY include accepted correspondences, dimensional facts, axis and value mappings, completed relationships, and explicit transformation definitions.

The delta is published to the unified Base Model endpoint and made available to downstream layers, particularly Activation, which may use the aligned facts and relationships to derive behavioral contexts, interactions, roles, actors, and state transitions.

The Alignment Agent MUST preserve the distinction between a correspondence proposal, a validated mapping, and an authoritative identity resolution. Destructive source updates or external write-back require explicit authorization and datasource transaction policies.

### 5.5.4 Activation Service Agent {#5.5.4-activation-service-agent}

The Activation Layer is responsible for interpreting the aligned semantic structures as executable domain knowledge. Its principal purpose is to identify and derive application use cases, interaction contexts, roles, actors, behavioral definitions, behavioral occurrences, and state transitions.

The Activation Layer uses the DCI domain-model view, expressed by the Activation upper grammar:

```
Interaction : (Interaction, Context, Role, Actor)
```

The Activation Layer consumes aligned and dimensionally structured knowledge and derives behavioral structures from applicable productions. It distinguishes the description of a behavior from a particular invocation or execution of that behavior.

#### 5.5.4.1 Activation Layer Apply {#5.5.4.1-activation-layer-apply}

The Apply operation orchestrates the Activation Agent's event-processing and behavior-materialization lifecycle.

It consumes incoming Base Model Statements, particularly the dimensional facts, aligned entities, relationships, and transformations produced by the Alignment Layer. It also consumes existing Activation knowledge, behavioral definitions, interaction histories, and relevant state information.

The Apply operation MUST:

1. Receive incoming Base Model and Alignment-derived Statement events.  
2. Retrieve the current Activation domain-view state.  
3. Identify relevant Contexts, Interactions, Roles, Actors, Kinds, and behavioral productions.  
4. Retrieve the current state and execution history required by the applicable behavioral definitions.  
5. Coordinate folding, behavioral recognition, grammar derivation, precondition evaluation, validation, and materialization.  
6. Maintain dependencies between behavioral definitions, their input structures, and resulting state transitions.  
7. Distinguish proposed, predicted, authorized, executed, and committed results.  
8. Publish accepted behavioral and state-transition Statements through the unified Base Model endpoint.

The Activation Agent MUST consider the accumulated semantic state rather than evaluating each incoming event in isolation. A behavior may become applicable because several previously received Statements jointly satisfy its preconditions.

Apply MUST also preserve the distinction between identifying a possible behavior and authorizing its execution. The existence of a recognized behavioral production or a satisfied precondition MUST NOT automatically trigger an external operation.

The Activation Agent MAY operate in explicit, reactive, and predictive modes according to the applicable policy.

- Explicit processing responds to a requested or declared behavior invocation.  
- Reactive processing identifies applicable behaviors as a result of changes in the current semantic state.  
- Predictive processing derives hypothetical or expected transitions without asserting that they have been executed.

Authorization and external side effects MUST remain controlled by their respective execution and governance boundaries.

#### 5.5.4.2 Activation Layer Fold {#5.5.4.2-activation-layer-fold}

The Fold operation transforms incoming Base Model and Alignment Statements into the Activation domain-model view.

The Activation Agent MUST begin Fold by parsing the incoming message as N-Quads with RDF4J Rio and populating the Activation Repository's source view with relevant Base Model and Alignment source Statements. The Activation `GrammarAlignmentSail` exposes those Statements through the Activation schema while preserving their original identities and provenance. The parser then validates/reifies the dataset with the Base Model upper grammar into `BaseModelObjectModel`. The SGE applies versioned Base-Model-to-Activation alignment/import productions to derive Activation-grammar instance Statements for the `Interaction`, `Context`, `Role`, and `Actor` Occurrence subclasses and performs the corresponding descriptive behavioral grammar induction/refinement. Those derived layer Statements are represented as N-Quads and parsed against the Activation upper grammar and its root non-terminals `{InteractionKind, activation.ContextKind, RoleKind, ActorKind}` into `ActivationObjectModel`. The resulting Occurrence objects preserve source dimensional facts, relationships, attributes, values, and state/event hierarchies. These are runtime instance/view Statements, not grammar-definition/schema Statements.

The parser derivation MUST preserve the identities and provenance of aligned facts, participating Resources, and state/event records. It MUST maintain the distinction between behavior definitions, candidate invocations, predictions, and observed executions. Recognition of a behavior, authorization, and execution remain separate operations governed by the Activation upper grammar and policy boundaries; they are not effects of Fold.

The Activation parser MUST parse the derived Activation N-Quads view Statements against the Activation upper grammar with root non-terminals `{InteractionKind, activation.ContextKind, RoleKind, ActorKind}`, then materialize an `ActivationObjectModel` containing the distinct Occurrence subclasses `{Interaction, activation.Context, Role, Actor}`. Each object MUST preserve its exact tuple position, resolved root-Kind identity, reified view-Statement URI, aligned fact and Base Model source references, production binding, behavioral-definition versus invocation classification, and predicted / executed / committed status. The parser model and parse-result envelope are the input to Activation Merge; the N-Quads representation alone is not the Merge object model.

For example, aligned dimensional facts describing a money transfer may be folded into a candidate behavioral context:

```
Input Alignment Facts:

(Transfers, :aMoneyTransfer, :sourceAccount, :anAccount)
(Transfers, :aMoneyTransfer, :destinationAccount, :anotherAccount)
(Transfers, :aMoneyTransfer, :amount, :anAmount)

Folded Activation View:

Context     : MoneyTransfer
Interaction : :aMoneyTransfer
Role        : AccountDebit
Actor       : :sourceAccount
Role        : AccountCredit
Actor       : :destinationAccount
```

The folding operation MUST preserve references to the source dimensional facts and aligned Statements.

The SGE performs two complementary grammatical activities during Activation Folding.

**A. Descriptive behavioral grammar induction and refinement**

The SGE analyzes recognized Activation structures, existing interaction records, and behavioral evidence to infer or refine productions describing the Activation domain.

This includes:

- Context and Interaction structures.  
- Role and Actor participation patterns.  
- Behavioral definitions and their constituent structures.  
- Input and output Statement patterns.  
- Preconditions and postconditions.  
- Preserved entity structures.  
- State assignments and transformations.  
- Temporal and ordering relationships.  
- Interaction composition and dependencies.  
- Recurring invocation and execution patterns.

The descriptive Activation grammar SHOULD distinguish reusable behavioral definitions from individual behavioral invocations and executions.

For example, a MoneyTransfer behavior definition may describe the required source account, destination account, amount, preconditions, and expected state transformations. A particular transfer invocation represents a specific use of that definition with concrete participants and values.

Candidate behavioral productions MUST retain their evidence and provenance. Observed executions, inferred behavioral definitions, and hypothesized behavior patterns MUST remain epistemically distinct.

**B. Recognition against the Activation upper grammar**

The SGE recognizes incoming folded structures against the applicable Activation upper grammar.

Recognition identifies:

- Candidate Contexts and Interactions.  
- Role and Actor assignments.  
- Behavioral definitions and their possible invocations.  
- Input patterns and required participants.  
- Preconditions and currently satisfied conditions.  
- Preserved semantic structures.  
- Expected transformations and outputs.  
- Postconditions and possible resulting states.  
- Dependencies between behavioral productions.

Recognition MUST evaluate the semantic structure of the invocation, not merely the presence of a matching Interaction or Context identifier.

A candidate behavior may be recognized as complete, incomplete, ambiguous, invalid, or currently inapplicable depending on the resolved Kinds, constituent structures, preconditions, and available state information.

Recognition of a behavioral invocation MUST NOT be confused with its authorization or execution.

As with the other layers, newly inferred behavioral productions remain candidates until validated and published. Runtime recognition and derivation MUST use a consistent version of the Activation upper grammar.

#### 5.5.4.3 Activation Layer Merge {#5.5.4.3-activation-layer-merge}

The Merge stream consumes `ActivationObjectModel` values and relevant semantic-state events. It incrementally evaluates Interaction productions, binds Context/Role/Actor Occurrences, evaluates preconditions and postconditions, and emits immutable candidate or accepted behavior-model deltas. Functional stream processing may derive candidates reactively from changed dependencies, but execution and external effects remain separate authorized IO operations.


The Merge operation applies the Activation upper grammar to derive possible behavioral invocations, Interaction structures, and state transitions from recognized and aligned semantic structures. Its input is the immutable `ActivationObjectModel` emitted by the Activation parser, delivered through the Activation Merge reactive stream. Merge MUST operate on the typed `Interaction`, `Context`, `Role`, and `Actor` Occurrence objects, resolved through `{InteractionKind, activation.ContextKind, RoleKind, ActorKind}`, and their retained Statement / Occurrence references. Accepted derived behavioral definitions, invocations, and transition Statements MUST be parsed through the Activation parser and reflected in the returned `MergedActivationObjectModel`, retaining the distinction between candidate, validated, predicted, executed, and committed outcomes.

Its purpose is to transform declarative domain knowledge into explicit behavioral structures that describe what operations may be performed, under which conditions, by which Roles and Actors, and with what expected effects.

The SGE applies behavioral productions as constrained generative transformations. A production may describe an input pattern, preconditions, preserved structures, transformations, output patterns, and postconditions.

The Activation Merge operation SHOULD support the following activities.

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

Where preconditions are satisfied, the SGE MAY derive candidate state transitions according to the behavioral production.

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

The Activation Layer MUST distinguish between a predicted result, a hypothetical result, a validated candidate, an executed result, and a committed state transition.

**F. Materialization modes**

The Activation Merge operation MUST support distinct materialization modes:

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

The Activation Merge operation therefore turns aligned semantic knowledge into explicit, traceable behavioral possibilities while keeping semantic derivation separate from execution and external effects.

#### 5.5.4.4 Activation Layer Unfold {#5.5.4.4-activation-layer-unfold}

The Unfold operation transforms the accepted Activation domain-view results into the unified Base Model representation.

The Activation Agent MUST obtain the accepted instance Statements from the Merge result `MergedActivationObjectModel` (not Activation grammar-definition/schema Statements), serialize them as N-Quads, and parse them against the Base Model upper grammar. The parser's resulting Base Model Statement derivations form the Unfold result. The derivation MUST retain the distinction between a behavior definition, a candidate invocation, a predicted transition, an executed transition, and a committed state change.

The result MUST be a Base Model N-Quads delta. In particular, Unfold MUST NOT encode a predicted or hypothetical transition as an observed execution or committed state update. The delta MUST identify the Activation grammar, mapping, input Base Model version, policy/authorization outcome where applicable, and derivation provenance; the Orchestrator validates it before applying or redistributing it.

The Unfold parser derivation MUST preserve:

- The identity of the behavioral definition and its production.  
- The identities of the participating Contexts, Interactions, Roles, and Actors.  
- References to the source Alignment facts and Statements.  
- Input bindings and evaluated preconditions.  
- Preserved structures and expected transformations.  
- Expected and evaluated postconditions.  
- The distinction between predicted, hypothetical, executed, and committed states.  
- Execution history and transition provenance, where applicable.  
- Grammar versions, policy references, and authorization outcomes.

Unfolding MUST NOT convert a predicted or hypothetical transition into an executed fact.

Likewise, an Interaction definition MUST remain distinguishable from a particular invocation, and an invocation MUST remain distinguishable from an actual execution.

The resulting semantic delta may contain new behavioral definitions, candidate or validated Interaction structures, Role and Actor assignments, predicted transitions, executed transition records, and committed state changes, each carrying its proper epistemic and lifecycle status.

The unfolded Statements are published to the unified Base Model endpoint and become available to the facade and other dependent services.

Where actual application state synchronization or datasource write-back is required, it MUST occur through the separately governed execution and IO boundaries. The Activation Agent MUST NOT infer successful execution or commit merely from successful semantic derivation or unfolding.

### 5.5.5 Helper Services {#5.5.5-helper-services}

Functional Helpers for Reactive Streams Processing.

#### 5.5.5.1 Registry Service {#5.5.5.1-registry-service}

Define Registry Helper API Functional Definitions.

#### 5.5.5.2 Naming Service {#5.5.5.2-naming-service}

Define Naming Helper API Functional Definitions.

#### 5.5.5.3 Index Service {#5.5.5.3-index-service}

Define Index Helper API FCA / CPPE / Sets / Functional Definitions.


### 5.5.6 Cross-layer component collaboration {#5.5.6-cross-layer-component-collaboration}

The four components cooperate within each layer but have different decision roles. SGE owns grammar induction, parsing / recognition, Kind resolution, generation, and semantic derivation. FCA discovers shared attribute structure and formal concepts. CPPE supplies deterministic Resource PrimeIDs and contextual indexing / comparison evidence. ML estimates classifications, clusters, or regression outcomes from the graph features. FCA, CPPE, and ML results are evidence or proposals; the SGE and layer validation policy control semantic materialization.

| Layer | Main semantic responsibility | SGE | FCA | CPPE / Index | ML |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **Aggregation** | Type and state inference through Kinds. | Induces Kind and production definitions; recognizes instance structures. | Finds common player/attribute/value concepts and candidate generalizations. | Assigns / indexes Resource PrimeIDs and contextual signatures for matching and filtering. | Classification proposes Resource, type, and state assignments. |
| **Alignment** | Ontology matching, linking, completion, and dimensional ordering. | Parses and recognizes dimensions, facts, correspondences, axes, and ContextKind hierarchy. | Supplies concept similarity and candidate schema correspondences. | Compares contextual signatures and role/axis compatibility. | Clustering proposes matches, completions, and dimensional ordering groups. |
| **Activation** | Behavior grammars, n-ary role relationships, and state flows. | Generates and derives candidate interactions, role structures, and state transitions. | Supplies reusable concept/role patterns. | Filters contextual behavior and transition candidates. | Regression estimates role relationships and state-flow outcomes. |

For each layer, **Apply** selects and coordinates the event; **Fold** parses Base Model N-Quads and derives layer-grammar instance Statements for parsing into the layer object model; **Merge** combines SGE operations with component evidence and layer constraints over that object model; **Unfold** parses the Merge result object's accepted instance Statements against the Base Model upper grammar and publishes the resulting Base Model derivations. The component outputs MUST retain source Statement references, model and grammar versions, training / inference metadata where applicable, and epistemic status (`observed`, `inferred`, `candidate`, `validated`, or `committed`).

# 6\. Messaging and streaming infrastructure {#6.-messaging-and-streaming-infrastructure}

## 6.1 Messaging model {#6.1-messaging-model}

The pipeline uses asynchronous publish/subscribe messaging for Base Model events. The canonical semantic payload is an RDF dataset serialized as **N-Quads**. The payload consists of URI-identified, reified Base Model Statements and the Resource, Occurrence, Kind, and provenance resources needed to interpret them. If message-envelope metadata is included in the N-Quads dataset, it MUST itself be represented as Base Model CSPO Statements, and each quad describing an envelope Statement MUST use that Statement's Context occurrence Resource URI (C) as its graph-name term. A generic message-metadata graph name MUST NOT be used. Broker transport headers MAY duplicate routing and delivery metadata, but semantic metadata needed for replay MUST be represented in the N-Quads payload or a referenced immutable dataset.

Messages flow in both directions between the Orchestrator and each of the three augmentation layers:

- **Orchestrator to layer:** a Base Model N-Quads snapshot or delta, addressed to Aggregation, Alignment, or Activation, for Apply and Fold.
- **Layer to Orchestrator:** the accepted result after Merge and parser-driven Unfold, serialized as a Base Model N-Quads delta, together with references to the layer object-model result and the versions/provenance needed to audit it.
- **Orchestrator to dependent layers:** after validating and applying a layer's unfolded delta, the Orchestrator publishes the accepted Base Model changes to other subscribed layers according to dependency and routing policy.

The Orchestrator is the shared exchange boundary. Layers do not need to publish private domain-view syntax directly to other layers. A layer's domain-view object model and its N-Quads serialization MAY be retained or exposed for diagnostics, but the cross-layer semantic publication contract is the unfolded Base Model N-Quads representation.

A message SHOULD include the following RDF properties or equivalent reified metadata Statements:

```text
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

A representative message-envelope metadata assertion is itself a reified Base Model CSPO Statement. This example shows the `messageType` field; other envelope fields are represented by sibling Statements using the same rule. The graph-name IRI is the Statement's ContextOccurrence Resource URI (C), not its player Resource, parent Statement, ContextKind, or a generic message-metadata graph identifier:

```nquads
<urn:statement:message-type:00042> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#Statement> <urn:occurrence:message-context:00042> .
<urn:statement:message-type:00042> <https://example.org/augmentation/base-model#contextOccurrence> <urn:occurrence:message-context:00042> <urn:occurrence:message-context:00042> .
<urn:statement:message-type:00042> <https://example.org/augmentation/base-model#role> <urn:kind:ContextKind:MessageMetadata> <urn:occurrence:message-context:00042> .
<urn:statement:message-type:00042> <https://example.org/augmentation/base-model#subjectOccurrence> <urn:occurrence:message-subject:00042> <urn:occurrence:message-context:00042> .
<urn:statement:message-type:00042> <https://example.org/augmentation/base-model#predicateOccurrence> <urn:occurrence:message-predicate:00042> <urn:occurrence:message-context:00042> .
<urn:statement:message-type:00042> <https://example.org/augmentation/base-model#objectOccurrence> <urn:occurrence:message-object:00042> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-context:00042> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#ContextOccurrence> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-context:00042> <https://example.org/augmentation/base-model#player> <urn:resource:message-envelope-context> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-context:00042> <https://example.org/augmentation/base-model#role> <urn:kind:ContextKind:MessageMetadata> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-context:00042> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:message-type:00042> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-subject:00042> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#Occurrence> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-subject:00042> <https://example.org/augmentation/base-model#player> <urn:message:layer-input:00042> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-subject:00042> <https://example.org/augmentation/base-model#role> <urn:kind:SubjectKind:Message> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-subject:00042> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:message-type:00042> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-predicate:00042> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#Occurrence> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-predicate:00042> <https://example.org/augmentation/base-model#player> <urn:property:messageType> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-predicate:00042> <https://example.org/augmentation/base-model#role> <urn:kind:PredicateKind:MessageMetadataField> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-predicate:00042> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:message-type:00042> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-object:00042> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/augmentation/base-model#Occurrence> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-object:00042> <https://example.org/augmentation/base-model#player> <urn:value:LayerInput> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-object:00042> <https://example.org/augmentation/base-model#role> <urn:kind:ObjectKind:MessageMetadataValue> <urn:occurrence:message-context:00042> .
<urn:occurrence:message-object:00042> <https://example.org/augmentation/base-model#contextStatement> <urn:statement:message-type:00042> <urn:occurrence:message-context:00042> .
```

The message Statement and its Occurrences/Resources MUST be included in the N-Quads dataset or resolved from the immutable snapshot identified by the message metadata.

## 6.2 Stream topics and agents {#6.2-stream-topics-and-agents}

The Orchestrator manages the unified Base Model and coordinates Aggregation, Alignment, and Activation agents. Logical stream names MAY be mapped to the selected broker, but the implementation SHOULD provide distinct logical channels for:

- source-adapter events entering the Orchestrator;  
- Orchestrator-to-Aggregation, Orchestrator-to-Alignment, and Orchestrator-to-Activation layer inputs;  
- Aggregation-to-Orchestrator, Alignment-to-Orchestrator, and Activation-to-Orchestrator layer results;  
- accepted Base Model deltas and snapshots published by the Orchestrator to downstream subscribers;  
- grammar, mapping, grammar transformation, and schema lifecycle events.

Each layer input message MUST identify whether it is a full snapshot, incremental delta, replay event, or explicit reprocessing request. Each layer result MUST identify the input message(s) it consumed, the source Base Model version, the layer-view version, the grammar/mapping/transformation-grammar versions, and the resulting unfolded Base Model delta. The layer result MAY also reference the merged domain-view graph for inspection, but the Orchestrator applies only a validated Base Model representation.

The Orchestrator SHOULD route updates based on declared dependencies. Aggregation results may be forwarded to Alignment; accepted Alignment results may be forwarded to Activation; all layers MAY receive relevant Base Model changes directly when their declared subscriptions require them. This sequencing is dependency-aware rather than a requirement that all messages pass through every layer in a fixed synchronous chain. Layer agents MAY process independent partitions concurrently, subject to identity, context, and ordering constraints.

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

The logical endpoint flow is bidirectional between the Orchestrator and each layer:

```
Datasource Adapter
    -- Base Model N-Quads dataset -->
Augmentation Orchestrator / Base Model Repository
    <--> Aggregation Agent
         Base Model N-Quads input / parser-derived Base Model N-Quads result
    <--> Alignment Agent
         Base Model N-Quads input / parser-derived Base Model N-Quads result
    <--> Activation Agent
         Base Model N-Quads input / parser-derived Base Model N-Quads result
Augmentation Orchestrator / Base Model Repository
    -- accepted snapshots/deltas --> API Endpoints and datasource subscribers
```

The three bidirectional exchanges are independently routed according to subscriptions and declared dependencies. Aggregation outputs commonly provide input to Alignment, and Alignment outputs commonly provide input to Activation, but this dependency ordering is realized through Orchestrator publication rather than direct peer-to-peer message authority.

The arrows represent logical publications, not necessarily synchronous request/response calls. A correlation ID connects the input message, layer processing, and returned result. The Orchestrator applies the layer's returned delta, advances the Base Model version, and republishes the accepted change to dependent subscribers. A layer MUST NOT assume that its output is accepted merely because the message was delivered to the Orchestrator.

Datasource and APIEndpoint adapters are IO boundaries (State / IO Monad). They exchange N-Quads Base Model messages with the Orchestrator; transformations to or from a datasource's native format remain the responsibility of the relevant adapter and are distinct from the layer-specific Base Model/domain-view grammar transformations.

### 6.4.1 Base Model Messages Format Representation {#6.4.1-base-model-messages-format-representation}

All messages carrying Base Model entities, Statements, snapshots, or deltas MUST use N-Quads. The payload MUST represent fully reified Base Model CSPO Statements defined by the Base Model vocabulary and Base Model upper grammar (the fixed primitive grammar). The message envelope MUST also be represented as N-Quads statements and MUST refer to payload Statement URIs. N-Quads is the common serialization mechanism for the Base Model and layer views; each layer grammar determines the meaning of its view.

Each layer MUST provide versioned import productions for Fold. Unfold is performed by parsing the Merge result object's instance Statements against the Base Model upper grammar; the resulting parser derivations are the Base Model Statements. The layer-specific statement families are:

| Layer | Fold: derived layer-grammar instance Statements | Unfold: Merge result instance Statements parsed against Base Model upper grammar |
| :---- | :---- | :---- |
| Aggregation | `Class`, `Instance`, `Attribute`, `Value` | Accepted Aggregation instance Statements |
| Alignment | `Dimension`, `Fact`, `Axis`, `AxisValue` | Accepted Alignment instance Statements |
| Activation | `Interaction`, `Context`, `Role`, `Actor` | Accepted Activation instance Statements |

The Fold import grammar and its metadata MUST declare accepted Base Model schema versions, the target layer ontology/grammar version, derivation direction, parameters, and stable version/checksum identifiers. The Base Model upper grammar version used by Unfold MUST also be recorded. A layer MUST select compatible grammar versions and MUST reject, quarantine, or explicitly migrate unsupported versions rather than silently applying a best-effort derivation.

Fold MUST parse Base Model reified Statements and Occurrences with the Base Model upper grammar, derive the layer-grammar instance Statements through the layer import productions, and parse those derived Statements with the layer upper grammar and its four root-Kind non-terminals into the typed layer object model. Merge operates on that parser-produced object model. Unfold MUST obtain the Merge result object's accepted instance Statements (not grammar-definition/schema Statements), serialize them as N-Quads, parse them against the Base Model upper grammar, and emit the parser's resulting Base Model Statement derivations as an N-Quads delta for Orchestrator validation and synchronization. Fold derivations and Unfold parser derivations MUST preserve all declared round-trip invariant fields, including Resource and Statement URIs, Occurrence-to-player and Occurrence-to-role links, CSPO position, Context, source identity, source Statement references, assertion/derivation status, and applicable temporal/version metadata.

If a Merge result object model instance Statement cannot be represented losslessly under the Base Model upper grammar, Unfold MUST expose the unmapped construct or loss explicitly; it MUST NOT discard it or present a lossy projection as a faithful inverse. Grammar transformations do not decide identity equivalence, behavioral authorization, or whether a candidate is accepted. Those decisions remain with the SGE, layer upper grammar, and governance policies. The Orchestrator validates and commits the resulting delta.

# 7\. Functional Merge Components Approaches {#7.-functional-merge-components-approaches}

The layer Merge operation composes the SGE, FCA, CPPE, and ML components as complementary functional services. They operate over the same immutable, provenance-preserving layer object model. No component independently owns or silently commits a semantic merge.

## 7.1 Semantic Grammar Engine component-driven functional merge {#7.1-semantic-grammar-engine-component-driven-functional-merge}

The SGE owns the layer grammar lifecycle and the semantic acceptance path. It performs hierarchical Statement parsing, Type Definition Statement induction, Kind retrieval/resolution, recognition, unification, bounded generation, validation, and parser-driven Unfold by parsing accepted layer instance Statements against the Base Model upper grammar.

### 7.1.1 Inputs and outputs {#7.1.1-inputs-and-outputs}

Inputs include the parsed `ObjectModel_L` snapshot/delta stream; hierarchical Statements and ContextKinds; active upper grammar and grammar version; candidate Kinds and productions; FCA / CPPE / ML evidence; constraints, generation bounds, policies, and provenance.

Outputs include parsed structures and recognition results; induced candidate productions; resolved or unresolved Kinds; generated hierarchical candidate Statements; validated layer updates; projection-ready Base Model deltas; and derivation, validation, conflict, and provenance records.

## 7.2 FCA component-driven functional merge {#7.2-fca-component-driven-functional-merge}

FCA constructs incidence contexts from Resource and Occurrence evidence and discovers shared attributes, formal concepts, candidate Kinds, and schema relationships. It supports Aggregation type/state discovery and Alignment schema correspondence. The result is evidence for SGE induction or recognition, not an independent assertion of identity or business meaning.

### 7.2.1 Inputs and outputs {#7.2.1-inputs-and-outputs}

Inputs include selected Subjects, Predicates, Objects, Occurrences, Kind role signatures, hierarchical membership, and the selected FCA perspective. Outputs include incidence relations, extents/intents, concept lattices, candidate generalizations/specializations, attribute implications, and provenance back to source Statements. The SGE maps accepted concepts to Kind or production Statements under the applicable grammar.

## 7.3 CPPE component-driven functional merge {#7.3-cppe-component-driven-functional-merge}

CPPE assigns deterministic prime identifiers to Resources and calculates contextual signatures for selected Occurrences and hierarchical structures. It is an index and candidate-selection mechanism for containment checks, commonality, contextual similarity, and role/axis comparison. It does not prove semantic equivalence, causation, or correctness.

### 7.3.1 Inputs and outputs {#7.3.1-inputs-and-outputs}

Inputs include stable Resource URIs, Registry/Index prime identifiers, Occurrence role Kinds, Context Statements, hierarchy ContextKinds, and optional FCA incidence projections. Outputs include prime-ID assignments, cached contextual embeddings, candidate containment/intersection results, and comparison evidence. The output MUST be explainable by references to the underlying hierarchical Statements and MUST be validated by the SGE before it affects accepted model state.

## 7.4 ML component-driven functional merge {#7.4-ml-component-driven-functional-merge}

ML estimates classifications, correspondences, and state-flow outcomes from graph-derived features. It complements deterministic grammar, FCA, and CPPE evidence; it does not replace those mechanisms or make inferred results authoritative.

### 7.4.1 Inputs and outputs {#7.4.1-inputs-and-outputs}

Inputs include CSPO role Kinds, Resource / Occurrence features, hierarchical ContextKinds and parent links, Kind and state history, dimensional facts and axes, FCA concepts, CPPE signatures, and labelled outcomes where available. Outputs include predicted class/state labels, cluster membership, correspondence scores, regression estimates, confidence/calibration metadata, and model/version provenance. Predictions are retained as candidates until SGE grammar constraints and layer policies accept or reject them.

## 7.5 Layer/component collaboration {#7.5-layer-component-collaboration}

| Layer | SGE responsibility | FCA contribution | CPPE contribution | ML contribution |
| :---- | :---- | :---- | :---- | :---- |
| **Aggregation** | Induce and recognize Kind / production definitions; type and state resolution. | Discover common player, attribute, and value structures. | Assign Resource PrimeIDs; index occurrence and Kind contexts. | Classification of Resources, Kinds, types, and states. |
| **Alignment** | Recognize dimensions, facts, mappings, axes, and hierarchy. | Identify shared concepts and candidate schema matches. | Compare contextual and relational signatures. | Cluster matching entities/schemas and dimensional order groups. |
| **Activation** | Generate candidate behavior, role, interaction, and state-flow Statements. | Supply formal role/concept patterns. | Filter contextual behavior and transition candidates. | Regress likely n-ary role relationships and state-flow outcomes. |

Across all layers, Apply selects work, Fold parses Base Model representations and derives layer-grammar instance Statements for the layer object model, Merge composes component evidence with the layer upper grammar over that object model, and Unfold parses the accepted instance Statements against the Base Model upper grammar to produce Base Model derivations. Each component operates on the same identity-preserving graph evidence; no component may silently mutate source assertions.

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

### 8.1.1 State / IO Functional Monadic Approach {#8.1.1-state-io-functional-monadic-approach}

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

State / IO Monad functional approach for a DCI Contexts Interactions generic API interface consuming and producing Activation pipeline layer production messages. Messages fan in / fan out Augmentation pipeline for further execution and inference (merge, unfold, fold).

Highlight how Activation pipeline layer production messages are rendered as API schema, instances and inferences and how user interactions with this rendered interface modifies or produces new knowledge statements accordingly and how the Dynamic Endpoints communicate with Activation pipeline layer via a State / IO Monad approach for input / output / materialization of Activation production messages.

—

The "Dynamic API Endpoints" section of the document must outline how a generic API Facade could expose Activation layer Contexts, Roles, Interactions and Actors workflows (Use Cases, Use Case Instances) that can be browsed and executed by the API Resources rendered representations navigation means.

API Facade endpoints produced and consumed API Resources rendered representations (REST) conveys all the navigational “state” of a “session” (State Monad). These representations are built from and rendered to the Activation layer Context production Statements: (DCIContextCK, RoleSK, ActorPK, InteractionOK). Leverage an State Monad pattern for navigational context and Augmentation pipeline state and an IO Monad for Activation layer Context production Statements transforms into API Endpoints rendered resources representations.

The API endpoints receive and produce API Representations rendered resources. They receive an API Representation rendered resource, transforms it into Activation layer Context production Statements, performs Activation (fans in / fans out all the Augmentation pipeline layers for inference) and renders back the updated Activation layer knowledge into API Representations rendered resources format.

This will be the “state” flowing across the rendered API endpoints resource representations and the backend Activation Layer message format in which API endpoints interactions resource representations are transformed back and forth (IO Monad). The initiating message (Resource) from a session could be the selection of a top level Context (Use Case). The client retrieves, inspects and posts back this representation and the response could be a list of the Use Case instances (Interactions) and a “New Interaction…” placeholder Resource. Then follow the same pattern for the other resource types: post a representation and obtain a list of available resources (parent, child, placeholder) for this resource type.

The "Generic Dynamic API Endpoints Browser / Designer" must outline

POST /contexts  
POST /contexts/{context}  
POST /contexts/{context}/interactions  
POST /contexts/{context}/interactions/{interaction}  
POST /resources/{resource}

### 9.5.1 Resource Representation and Navigational State {#9.5.1-resource-representation-and-navigational-state}

A rendered API Resource SHOULD carry its stable URI, representation version, current navigation Context, available child/related Resources, applicable Interactions, and links to provenance. The navigation state is explicit session state, not an implicit mutation of the Base Model. Submitting a representation creates a new Activation input event that is validated and processed by the pipeline.

### 9.5.2 State / IO Functional Monadic Approach {#9.5.2-state-io-functional-monadic-approach}

API representation parsing and rendering SHOULD be pure transformations. Session/navigation state is carried explicitly; network calls, authorization, Activation message publication, and repository operations remain IO effects. The API MUST return the processing status and correlation identifier and MUST distinguish a candidate Interaction from an accepted or executed Interaction.

## 9.6 Dynamic API Endpoints Dynamic Frontend {#9.6-dynamic-api-endpoints-dynamic-frontend}

A dynamic frontend should be provided that leverages Dynamic API Endpoints REST / HAL / Conversational dynamic natures of the APIs protocols and render a functional user interface for an user facing Activation Contexts discovery and navigation and Activation Contexts Interactions navigation and instantiation of current / previous executions.

# 10\. Semantic Grammar Engine {#10.-semantic-grammar-engine}

## 10.1 Purpose and scope {#10.1-purpose-and-scope}

The **Semantic Grammar Engine (SGE)** is the shared semantic grammar, recognition, resolution, induction, and derivation capability of the Unified Model. It interprets RDF CSPO Statement occurrences as graph-structured semantic patterns, learns reusable productions from observed structures, resolves recognized structures through Kinds, and derives bounded candidate structures under explicit grammar, context, and policy constraints.

The SGE is an evolving semantic system rather than a one-time grammar compiler. It uses the Base Model as its identity and occurrence foundation and applies versioned, layer-specific upper grammars to the semantic responsibilities of Aggregation, Alignment, and Activation. It preserves the distinction between observed assertions, inferred patterns, generated hypotheses, validated derivations, and committed effects.

## 10.2 Semantic grammar model {#10.2-semantic-grammar-model}

A semantic grammar is a versioned collection of GPGE production Statements, LHS Kind Resources, RHS Occurrences, terminal Resources, constraints, attribute-resolution rules, and provenance. The LHS Kind is the nonterminal being defined and is stored as `gpge:lhsKind`. The production's ContextOccurrence identifies its hierarchical parent Kind or the reserved `root` Resource; its `role` is the production's ContextKind; and its `contextStatement` points to the production Statement. The Subject, Predicate, and Object Occurrences encode the RHS pattern. Kind Resources in those positions are nonterminals; ordinary Resource or Statement players are terminals or fixed values.

GPGE is the normative grammar-production representation. Each Base Model or layer GPGE grammar MUST have a corresponding versioned RDFS / OWL schema projection. RDFS describes the class and property hierarchy, domains, ranges, and layer-specific Occurrence subclasses. OWL MAY add restrictions, equivalence, disjointness, property characteristics, and cardinality semantics where supported by the configured reasoner. RDFS/OWL artifacts describe and constrain the vocabulary; they do not replace the reified GPGE production Statements or the SGE's recognition and derivation rules.

A production definition and its recognized or generated occurrence MUST remain distinct. A production records its LHS Kind, ContextOccurrence hierarchy, canonical CSPO pattern, constraints, resolution rules, grammar version, and status. A production occurrence records matched or generated Statements, resolved Kinds, alternatives, validation result, and provenance.

For example, the following `DeveloperWorksOnProject` GPGE production and a concrete instance use the same occurrence-mediated hierarchy:

```text
DeveloperWorksOnProjectProduction:
  gpge:lhsKind = DeveloperWorksOnProjectKind
  ContextOccurrence(player=DeveloperDomainKind, role=KindDefinitionContextKind,
                    contextStatement=DeveloperWorksOnProjectProduction)
  SubjectOccurrence(player=DeveloperSubjectKind, role=base.SubjectKind,
                    contextStatement=DeveloperWorksOnProjectProduction)
  PredicateOccurrence(player=:worksOn, role=base.PredicateKind,
                      contextStatement=DeveloperWorksOnProjectProduction)
  ObjectOccurrence(player=ProjectObjectKind, role=base.ObjectKind,
                   contextStatement=DeveloperWorksOnProjectProduction)

AliceWorksOnOrionInstance:
  ContextOccurrence(player=ProjectContextStatement, role=ContainmentContextKind,
                    contextStatement=AliceWorksOnOrionInstance)
  SubjectOccurrence(player=:Alice, role=DeveloperSubjectKind,
                    contextStatement=AliceWorksOnOrionInstance)
  PredicateOccurrence(player=:worksOn, role=WorksOnPredicateKind,
                      contextStatement=AliceWorksOnOrionInstance)
  ObjectOccurrence(player=:Orion, role=ProjectObjectKind,
                   contextStatement=AliceWorksOnOrionInstance)
```

The first is a Type Definition Statement because its RHS Occurrence players include Kind Resources; the second is an Instance Definition Statement because its players are concrete Resources. Recognition checks the instance against the production while retaining the production URI/version, ContextOccurrence parent, and source evidence.

The grammar is graph-oriented. It may draw on formal-language, attributed, typed-graph, graph-transformation, constraint-based, and description-logic approaches, together with unification and grammar induction. These are compatible foundations; this specification does not mandate one parsing algorithm or implementation technology.

## 10.3 Kinds, productions, and semantic resolution {#10.3-kinds-productions-and-semantic-resolution}

### 10.3.1 Kinds as nonterminals and resolvers {#10.3.1-kinds-as-nonterminals-and-resolvers}

A **Kind** has two inseparable roles:

1. **Grammatical role:** it identifies a semantic category that can act as a nonterminal and be expanded into hierarchical Statement structures.  
2. **Functional role:** it resolves a recognized structure into a semantic entity, role, relation, context, or other functional interpretation through associated attributes, constraints, and contextual relationships.

Kinds are retrieved from Base Model Resource Occurrences rather than assumed to exist only in a separately maintained parser symbol table. Candidate discovery may use explicit Kind references, occurrence relationships, Kind-defining Statements, type hierarchies, contextual relationships, production participation, and previously validated resolutions.

Kind retrieval and Kind resolution are separate operations. Retrieval returns possible Kinds; resolution evaluates their applicability to the structure, grammar, and Context. A Kind index may be maintained as a derived performance projection of the Base Model.

A structure may have multiple candidate Kind resolutions. The SGE MUST preserve ambiguity, partial resolution, context-dependent interpretations, unresolved candidates, and conflicts until an applicable resolution policy and sufficient evidence determine the outcome. It MUST NOT select an arbitrary definitive Kind.

### 10.3.2 Productions as semantic objects {#10.3.2-productions-as-semantic-objects}

A production is a first-class hierarchical Type Definition Statement. Its GPGE LHS identifies the left-hand Kind; its ContextOccurrence.player identifies the parent Kind or production Statement, or `root`; its ContextOccurrence.role identifies the hierarchy ContextKind; and its `contextStatement` identifies the production Statement. Its Subject, Predicate, and Object Occurrences describe the right-hand pattern. Kind Resources are nonterminals and ordinary Resource or Statement players are terminals or fixed values.

For example:

```text
PersonSubjectKindProduction:
  gpge:lhsKind = PersonSubjectKind
  ContextOccurrence(player=:root, role=KindDefinitionContextKind,
                    contextStatement=PersonSubjectKindProduction)
  SubjectOccurrence(player=PersonSubjectKind, role=base.SubjectKind,
                    contextStatement=PersonSubjectKindProduction)
  PredicateOccurrence(player=NamePredicateKind, role=base.PredicateKind,
                      contextStatement=PersonSubjectKindProduction)
  ObjectOccurrence(player=TextObjectKind, role=base.ObjectKind,
                   contextStatement=PersonSubjectKindProduction)

AliceNameInstanceStatement:
  ContextOccurrence(player=AliceDescriptionStatement, role=ContainmentContextKind,
                    contextStatement=AliceNameInstanceStatement)
  SubjectOccurrence(player=:Alice, role=PersonSubjectKind,
                    contextStatement=AliceNameInstanceStatement)
  PredicateOccurrence(player=:name, role=NamePredicateKind,
                      contextStatement=AliceNameInstanceStatement)
  ObjectOccurrence(player=:AliceNameLiteral, role=TextObjectKind,
                   contextStatement=AliceNameInstanceStatement)
```



A production occurrence MUST identify the production definition and grammar version that recognized or generated it, together with matched Statements, Kind resolution, alternatives considered, validation outcome, and provenance. Optionality, repetition, cardinality, and partial recognition are expressed through hierarchical members, attributes, and constraints. An alternative canonical pattern requires a distinct production identity or an explicitly versioned grammar change.

### 10.3.3 Polymorphism and progressive completeness {#10.3.3-polymorphism-and-progressive-completeness}

A Kind may resolve multiple productions that represent different structural completeness levels or context-dependent alternatives. The parser may recognize partial structures and progressively enrich their interpretation as additional Statements become available. The applicable production and resolution status MUST make completeness explicit; partial recognition does not automatically imply invalidity.

## 10.4 Statement foundation and self-description {#10.4-statement-foundation-and-self-description}

### 10.4.1 CSPO graph model {#10.4.1-cspo-graph-model}

A primitive assertion is a reified CSPO Statement with four distinct, position-specific Occurrences:

```text
Statement:
  ContextOccurrence(player=ParentStatement | ParentKind | Resource(root),
                    role=ContextKind, contextStatement=thisStatement)
  SubjectOccurrence(player=Resource | Kind | Statement,
                    role=SubjectKind, contextStatement=thisStatement)
  PredicateOccurrence(player=Resource | Kind | Statement,
                      role=PredicateKind, contextStatement=thisStatement)
  ObjectOccurrence(player=Resource | Kind | Statement,
                   role=ObjectKind, contextStatement=thisStatement)
```

For ordinary assertions, the ContextOccurrence player may be the applicable context Resource. For a hierarchical Statement, that player is the parent Statement Resource; for a root-level hierarchical Statement, it is the reserved `root` Resource. The ContextOccurrence's `role` is the current Statement's ContextKind, and its `contextStatement` is the current Statement. Every other position Occurrence also points back to the current Statement through `contextStatement`. The graph name C in N-Quads is the ContextOccurrence URI, not the player Resource.

A corpus of such Statements supplies evidence of recurring positional categories, datatype patterns, Context constraints, co-occurrence, containment, dependency, and recursive composition. These regularities are candidate grammatical evidence, not automatically universal rules. Their scope, support, provenance, and validation status MUST be retained. A graph pattern does not imply an ordering unless ordering is explicitly represented by hierarchical Statements or constraints.

### 10.4.2 Grammar represented in the semantic model {#10.4.2-grammar-represented-in-the-semantic-model}

Grammar symbols, Kinds, GPGE production definitions, hierarchical members, constraints, derivations, parsing results, and validation outcomes are represented as semantic Resources and reified Statement Occurrences in the same Base Model environment that the SGE interprets. This makes the grammar self-describing without conflating grammar schema with runtime domain data.

A GPGE production has an explicit LHS Kind and four RHS Occurrences. Its compact production notation is:

```text
LHS : (LHS, RHSSubjectOccurrence, RHSPredicateOccurrence, RHSObjectOccurrence);
```

The left-side `LHS` is the Kind Resource named by `gpge:lhsKind`. In the first tuple position, `LHS` is shorthand for the hierarchical ContextOccurrence player: the parent production Statement (or the reserved `root` Resource for a root production). For the specialized Kind-definition patterns in Section 3.6.2, that parent player is the parent Kind Resource or `root`. The RHS terms are Occurrence resources; their `player` may be the LHS/another Kind Resource (a nonterminal), a Statement, or an ordinary Resource (a terminal/fixed value). The ContextOccurrence `role` is the current production's ContextKind, and its `contextStatement` identifies the current production Statement.

The ContextOccurrence establishes the production hierarchy; the remaining Occurrences encode the right-hand pattern:

```text
ProductionStatement:
  gpge:lhsKind = ProductionLHSKind
  ContextOccurrence(player=ParentProductionStatement | ParentKind | root,
                    role=CompositionContextKind,
                    contextStatement=ProductionStatement)
  SubjectOccurrence(player=ProductionRHSSubjectKind,
                    role=base.SubjectKind,
                    contextStatement=ProductionStatement)
  PredicateOccurrence(player=:hasRHSMember,
                      role=base.PredicateKind,
                      contextStatement=ProductionStatement)
  ObjectOccurrence(player=ProductionRHSObjectKind,
                   role=base.ObjectKind,
                   contextStatement=ProductionStatement)
```

The Subject and Object players may identify Kind Resources (nonterminals), while a Predicate or Object may also be a terminal Resource or Statement when the grammar requires it. The ContextOccurrence player identifies the parent production or Kind hierarchy node; its `role` describes that membership, and `contextStatement` identifies the production itself. Resource and Occurrence identities, positional roles, and provenance MUST be preserved; implementations MUST NOT collapse a Kind or Statement Resource into its player Occurrence or replace Base Model identities with layer-local identifiers.

## 10.5 Levels of grammatical inference {#10.5-levels-of-grammatical-inference}

The SGE distinguishes five levels of inference. They describe increasing semantic scope and are not a mandatory sequential pipeline:

1. **Quad-level grammar:** valid or recurring component configurations within an individual CSPO Statement, including component categories, datatype restrictions, Context constraints, and positional compatibility.  
2. **Statement-pattern grammar:** recurring combinations of Statements, such as entity descriptions, relationships, classifications, and ownership structures.  
3. **Structural grammar:** nested and recursive compositions, dependencies, cardinalities, optional or required components, and ordering where ordering is semantically defined.  
4. **Semantic grammar:** mappings from recognized structures to semantic roles, relations, events, creations, assignments, associations, or state transitions. A frequent structural pattern alone does not establish its semantic interpretation.  
5. **Generative grammar:** productions and constraints used to propose structures that need not have previously occurred. Generated structures remain candidates until validated.

The terminal/nonterminal distinction is relative to the grammar level: an atomic Statement may be terminal at one level and a composite structure may function as a nonterminal at another.

## 10.6 Descriptive grammar and generative grammar {#10.6-descriptive-grammar-and-generative-grammar}

### 10.6.1 Descriptive grammar {#10.6.1-descriptive-grammar}

The descriptive grammar records structures directly observed or inferred from Statement occurrences. It captures recurring patterns and the evidence supporting generalizations. Each production MUST carry an epistemic status, including distinctions such as `observed`, `inferred`, `hypothesized`, and `validated`.

Induced productions MUST retain their supporting occurrences, provenance, confidence or evidence assessment, scope, and status. An inferred pattern does not establish that every instance must contain all observed components, nor that graph members have an ordering that the source does not express. For a layer-induced production, the encoding is a layer-typed reified CSPO Statement whose Context, Subject, Predicate, and Object Occurrences are typed by that layer's four Occurrence subclasses. In each production position, the Occurrence's `player` Resource is the corresponding positional Kind Resource (the nonterminal), not a concrete instance Resource. The Occurrence's `role` remains the positional Base Model Kind family (`base.ContextKind`, `base.SubjectKind`, `base.PredicateKind`, or `base.ObjectKind`). Concrete instance/view Statements instead use instance Resources as their Occurrence players. This distinction makes production recognition and instance recognition explicit.

### 10.6.2 Generative grammar {#10.6.2-generative-grammar}

The generative grammar uses permitted productions to derive possible Statement structures and hierarchical compositions. Generation is a proposal mechanism: a generated structure is not an observed fact, and its existence as a derivation does not establish that its represented event or state has occurred.

Generation MUST be governed by the selected layer's domain-model view and upper grammar, applicable Context and ContextKind, candidate Kind resolutions, functional constraints, evidence requirements, and generation policy. A production valid in one layer is not automatically valid in another.

Generation MUST be bounded. Relevant bounds include grammar version and production status, layer and domain scope, structural depth and cardinality, recursion and cycle detection, Contextual and dimensional constraints, evidence requirements, alternative branches, derivation steps, and computational resources. Reaching a bound MUST be reported as a bounded or incomplete result, not as proof that no further derivation exists.

Generated candidates MUST be evaluated against the applicable grammar and semantic constraints. Only candidates satisfying the relevant validation and materialization policy may be materialized as derived Statements. They MUST remain distinguishable from asserted or observed Statements and MUST NOT silently change authoritative state.

## 10.7 Grammar induction and repository lifecycle {#10.7-grammar-induction-and-repository-lifecycle}

### 10.7.1 Induction evidence {#10.7.1-induction-evidence}

Induction draws on Base Model Resource Occurrences, observed CSPO Statements, recurring hierarchical structures, Kind and type/state hierarchies, folded domain-view schemas, ontology axioms, dimensional structures, formal concept analysis (FCA), contextual pattern evidence (CPPE), validated derivations, and behavior definitions or histories.

### 10.7.2 Induction process {#10.7.2-induction-process}

The iterative induction process:

1. observes Statement occurrences and relevant model snapshots;  
2. extracts component types, predicate-object relationships, Context associations, datatype and cardinality features, co-occurrence, dependencies, containment, and recursive references;  
3. discovers recurring patterns through graph/subgraph discovery, similarity analysis, clustering, co-occurrence, and semantic configuration analysis;  
4. retrieves candidate Kinds from the participating layer Occurrences' positional `role` Kinds and identifies terminals, nonterminals, production boundaries, and hierarchical members;
5. infers attributes, cardinalities, constraints, contextual conditions, and recursive rules;  
6. generalizes patterns into candidate productions;  
7. validates structural consistency, semantic compatibility, ambiguity, evidence, and policy conditions; and  
8. registers accepted candidates in the versioned grammar repository.

Induction is distinct from grammar execution. Parsing results, anomalies, generated candidates, and new observations feed back into evaluation and subsequent induction. New evidence may support, refine, qualify, or conflict with existing productions.

### 10.7.3 Candidate production operations {#10.7.3-candidate-production-operations}

Candidate productions may be proposed through composition, generalization, specialization, substitution, recursion, unification, and abduction of missing structures. Candidate scoring may consider occurrence frequency, structural consistency, semantic compatibility, and validation against existing knowledge. Any scoring method, calibration, and weights remain configuration choices and MUST be recorded when used; a score alone is not proof of equivalence or validity.

### 10.7.4 Grammar repository and evolution {#10.7.4-grammar-repository-and-evolution}

The repository stores grammar symbols, productions, constraints, layer scope, versions, evidence, status, and provenance. The evolution lifecycle comprises observation, analysis, induction, registration, application, evaluation, revision, and versioning.

Grammar evolution MUST support conflicting-production detection, compatibility analysis, deprecation and supersession, dependency tracking, selective invalidation and recomputation, revalidation, backward-compatible parsing where feasible, and rollback to prior versions. Prior production occurrences and derivations retain the grammar version that recognized or generated them. Policies for promotion, deprecation, conflict resolution, and compatibility are explicit governance concerns.

## 10.8 Parsing, interpretation, and validation {#10.8-parsing-interpretation-and-validation}

### 10.8.1 Recognition and derivation are separate {#10.8.1-recognition-and-derivation-are-separate}

Recognition determines whether an input Statement or Statement collection matches a production under its constraints. Semantic derivation interprets the match through Kind resolution, attributes, Context, and functional rules. A recognized structure may still be incomplete, ambiguous, conflicting, invalid under a particular grammar version, or contextually inadmissible.

### 10.8.2 Dynamic graph parsing {#10.8.2-dynamic-graph-parsing}

The parser operates incrementally over Statement or event streams. It constructs and maintains hierarchical parse structures and parse alternatives, and supports partial and complete recognition. A conceptual processing cycle is:

1. ingest a source or derived Statement event;  
2. resolve source, Context, and processing layer;  
3. update hierarchy, containment, ordering, and dependency structures;  
4. retrieve relevant Resource Occurrences and candidate Kinds;  
5. bound candidate productions by Context, Kind hierarchy, axes, signatures, and structural limits;  
6. incrementally recognize and extend parse candidates;  
7. unify compatible structures and bindings;  
8. evaluate attributes, evidence, and constraints;  
9. classify results as valid, partial, ambiguous, conflicting, rejected, or novel;  
10. perform permitted Kind resolution and semantic derivation; and  
11. emit parse results, derived candidates, immutable deltas, and dependency updates.

A Statement may participate in more than one valid structure. The parser MUST preserve alternative derivations until the applicable resolution policy determines whether to accept, reject, or leave them unresolved.

### 10.8.3 Anomalies and grammar mismatch {#10.8.3-anomalies-and-grammar-mismatch}

An occurrence not explained by the current productions may be invalid under the selected grammar, represent a previously unmodeled datatype or structural variant, evidence a new production, or support an alternative interpretation. A mismatch MUST NOT automatically be treated as proof of invalidity in the wider Unified Model. Results distinguish nonconformance with a particular grammar version from general semantic invalidity.

## 10.9 Layer-specific upper grammars {#10.9-layer-specific-upper-grammars}

The SGE provides shared recognition, Kind retrieval and resolution, production matching, unification, constraint evaluation, provenance, and derivation. Each augmentation layer supplies its own domain-view schema, root-Kind registry, upper grammar, Context, and policies. Grammar scope and root Kind identity are URI- and version-based; matching local names do not make layer Kinds interchangeable.

A layer's schema identifies four CSPO **Occurrence subclasses**. Each subclass has one corresponding layer-scoped **Kind subclass**. The four Kind subclasses—not the Occurrence subclasses—are the grammar root non-terminals:

| Layer | CSPO Occurrence subclasses (Context, Subject, Predicate, Object) | Typed Statement subclass | Root Kind non-terminals and positional Base Model parents |
| :---- | :---- | :---- | :---- |
| Aggregation | `Class`, `Instance`, `Attribute`, `Value` | `AggregationStatement` | `ClassKind : base.ContextKind`; `InstanceKind : base.SubjectKind`; `AttributeKind : base.PredicateKind`; `ValueKind : base.ObjectKind` |
| Alignment | `Dimension`, `Fact`, `Axis`, `AxisValue` | `AlignmentStatement` | `DimensionKind : base.ContextKind`; `FactKind : base.SubjectKind`; `AxisKind : base.PredicateKind`; `AxisValueKind : base.ObjectKind` |
| Activation | `Interaction`, `Context`, `Role`, `Actor` | `ActivationStatement` | `InteractionKind : base.ContextKind`; `activation.ContextKind : base.SubjectKind`; `RoleKind : base.PredicateKind`; `ActorKind : base.ObjectKind` |

The layer-specific Occurrence subclasses inherit from the matching Base Model position class: Context-position classes extend `ContextOccurrence`, Subject-position classes extend `SubjectOccurrence`, Predicate-position classes extend `PredicateOccurrence`, and Object-position classes extend `ObjectOccurrence`. They are not Kinds and MUST NOT be modelled as Kind subclasses. Each layer Statement subclass extends Base Model `Statement` and exposes typed accessors for its four corresponding Occurrences in Context, Subject, Predicate, and Object order. The accessors MUST return the exact inherited references and preserve the same Statement and Occurrence identities; no duplicate Occurrence or player-Resource substitution is used. Their corresponding Kinds inherit from the matching Base Model positional Kind family (`base.ContextKind`, `base.SubjectKind`, `base.PredicateKind`, or `base.ObjectKind`) with layer-specific player/attribute/value parameters defined in Section 5.4. The Activation `activation.ContextKind` is package-qualified to distinguish it from primitive Base Model `base.ContextKind`; it is the Activation Subject-position Kind and therefore extends `base.SubjectKind`.

### 10.9.1 Aggregation {#10.9.1-aggregation}

The Aggregation upper grammar supports Kind aggregation and the composition of Statements and Resource Occurrences into groupings, hierarchies, and higher-level semantic objects. Its position-specific Occurrence classes are `Class extends ContextOccurrence`, `Instance extends SubjectOccurrence`, `Attribute extends PredicateOccurrence`, and `Value extends ObjectOccurrence`; its root non-terminals are `ClassKind`, `InstanceKind`, `AttributeKind`, and `ValueKind`. SGE induction uses observed Instance Definition Statements and Kind Occurrences to infer GPGE LHS Kinds and hierarchical production Statements. Kind aggregation groups compatible players, attributes, and values into candidate type and state Kinds; FCA and ML may contribute evidence, while the SGE validates accepted productions. The parser emits `AggregationObjectModel` with `AggregationStatement` instances whose four inherited CSPO links are typed as Class, Instance, Attribute, and Value Occurrences.

### 10.9.2 Alignment {#10.9.2-alignment}

The Alignment upper grammar supports ontology matching, semantic and dimensional alignment, correspondence discovery, and translation between domain models. Its position-specific Occurrence classes are `Dimension extends ContextOccurrence`, `Fact extends SubjectOccurrence`, `Axis extends PredicateOccurrence`, and `AxisValue extends ObjectOccurrence`; its root non-terminals are `DimensionKind`, `FactKind`, `AxisKind`, and `AxisValueKind`. SGE recognition/parsing operates primarily here: it parses `AlignmentStatement` instances whose inherited four CSPO links are typed as Dimension, Fact, Axis, and AxisValue Occurrences, and resolves them into `AlignmentObjectModel` against the Alignment GPGE productions. Kinds and productions are aligned against the Alignment view, with FCA, CPPE, and ML supplying candidate correspondence evidence. Matching is recursive and structural, not merely lexical. It compares Kind identity and labels, production hierarchies, relationships, datatype/cardinality/Context constraints, functional resolution, instance evidence, ontology axioms, and explicit mappings.

Alignment outcomes distinguish equivalence, compatibility, subsumption, specialization, generalization, partial correspondence, contextual correspondence, translation without strict equivalence, unresolved ambiguity, and incompatibility. Similarity scores rank candidates but do not establish equivalence. Translation is separate from matching, preserves source identity and provenance, records lossy or partial mappings, and validates the result against the target grammar. An alignment MUST NOT silently assert that differently identified Resources are identical.

### 10.9.3 Activation {#10.9.3-activation}

The Activation upper grammar supports behavior definitions, interaction recognition, behavior invocations, and state-transition derivation. Its position-specific Occurrence classes are `Interaction extends ContextOccurrence`, `Context extends SubjectOccurrence`, `Role extends PredicateOccurrence`, and `Actor extends ObjectOccurrence`; its root non-terminals are `InteractionKind`, `activation.ContextKind`, `RoleKind`, and `ActorKind`. SGE generation operates primarily here: it emits bounded candidate hierarchical Statements that may match one or more Kind productions, together with their Contexts, role relationships, and state-flow structures. Generated Statements remain candidates until grammar recognition, semantic validation, and activation policy accept them. A behavior definition is a semantic production with an input schema, preconditions, transformation, output schema, postconditions, execution Context, and declared effects. A behavior definition is distinct from its invocation, execution, and state-transition materialization.

A transition identifies its prior state, triggering event or behavior occurrence, resulting state, affected Resources and Occurrences, Context and Role, precondition and postcondition evaluations, and provenance. Materialization preserves the historical event and before/after state; it does not erase original source assertions.

The Activation model distinguishes asserted, observed, intended or possible, executed, derived, hypothetical, and committed state or transition results. Recognition is not execution; execution is not necessarily successful commitment. Authorization and side-effect permissions are evaluated separately. Behavioral transformations may use typed attributed graph-rewrite semantics, with explicit preserved, created, removed, and superseded structures, precondition validation, postcondition validation, and an auditable transition record. Its Merge stream operates over `ActivationObjectModel` and typed `ActivationStatement` instances, whose four CSPO links resolve to `Interaction`, `Context`, `Role`, and `Actor` Occurrences, not raw N-Quads.

## 10.10 Semantic derivation and transformation {#10.10-semantic-derivation-and-transformation}

The **Semantic Derivation Engine (SDE)** is the shared operational derivation capability built on the SGE. It is a logical subsystem and processing contract, not a second grammar repository or a replacement for the SGE.

The SGE supplies versioned grammars and productions, induction, hierarchical recognition, parsing, and functional Kind resolution. The SDE composes these capabilities through:

- recognition and resolution;  
- structural, attribute, relationship, and semantic unification;  
- generalization and specialization;  
- validated translation between semantic models;  
- explicit Statement or graph rewriting;  
- materialization of accepted derived Statements, transitions, and semantic deltas; and  
- validation of grammatical, structural, contextual, dimensional, functional, and policy constraints.

Semantic transformations may be representational, behavioral/state-changing, or inferential. They may share recognition and constraint services but MUST preserve distinct purposes and output classifications. Representational translation does not itself change represented real-world state; behavioral transition derivation may do so only under its execution and commitment policies. Recognition or unification MUST NOT implicitly persist data or perform external side effects.

The principal application capabilities are the Semantic Ontology Alignment Engine (SOAE), which uses shared recognition and derivation to establish and apply validated correspondences, and the Behavioral State Materialization Engine (BSME), which evaluates behavior productions and derives state transitions. They share semantic services but retain distinct validation objectives and effect boundaries.

## 10.11 Parser object models and runtime contract {#10.11-parser-object-models-and-runtime-contract}

The parser produces typed, graph-preserving JavaBeans-style object models in sync with its derived productions. A successful match alone is not a complete parse result: the parser returns the object model, the production bindings, derivation references, and diagnostics as one immutable parse result. Object models are simple DOM-like graphs of objects and references; they are not independent schemas or separately inferred interpretations.

The runtime distinguishes:

- **`BaseModelObjectModel`:** the primitive graph of Resources, Occurrences, Statements, Kinds, CSPO positional references, and provenance. It is constructed by parsing N-Quads with the fixed Base Model upper grammar.
- **`AggregationObjectModel`:** `AggregationStatement` instances over `Class`, `Instance`, `Attribute`, and `Value` Occurrences, plus `ClassKind`, `InstanceKind`, `AttributeKind`, and `ValueKind` root-Kind definitions and parse bindings.
- **`AlignmentObjectModel`:** `AlignmentStatement` instances over `Dimension`, `Fact`, `Axis`, and `AxisValue` Occurrences, plus `DimensionKind`, `FactKind`, `AxisKind`, and `AxisValueKind` root-Kind definitions and parse bindings.
- **`ActivationObjectModel`:** `ActivationStatement` instances over `Interaction`, `Context`, `Role`, and `Actor` Occurrences, plus `InteractionKind`, `activation.ContextKind`, `RoleKind`, and `ActorKind` root-Kind definitions and parse bindings.

Every layer Occurrence class MUST inherit from the corresponding Base Model position-specific Occurrence class. Each layer Statement class MUST inherit from Base Model `Statement` and expose typed accessors for its four layer Occurrences in canonical CSPO order. These accessors MUST return the exact inherited references; they MUST NOT allocate duplicate Occurrences, use a generic support/helper class, or substitute the player Resource for an Occurrence. The constructor's typed parameters and the layer GPGE parser enforce the position classes. Each layer Kind MUST inherit from the corresponding positional Base Model Kind family: the Context-position Kind from `base.ContextKind`, the Subject-position Kind from `base.SubjectKind`, the Predicate-position Kind from `base.PredicateKind`, and the Object-position Kind from `base.ObjectKind`. The two class families are not interchangeable: Occurrences are parsed domain instances; Kinds are grammar symbols/non-terminals that classify and resolve those instances. Each layer object model exposes URI-keyed collections for its typed Statement subclass, four Occurrence types, and four Kinds, plus parser-produced bindings and derivation metadata.

Grammar-definition Statements are first parsed as ordinary Base Model Statements and then interpreted as layer schema. They are not runtime domain instances. Conversely, a layer Occurrence is not a root Kind, and a primitive Base Model positional role Kind is not automatically a layer root Kind.

Object models MUST preserve stable Resource, Occurrence, Statement, and Kind identities; distinct Occurrences of a Resource; original CSPO positions and links; Context and explicit hierarchical/ordering relationships; layer and grammar scope; source Statement bindings; exact production and derivation references; evidence, confidence, validation and epistemic status; and partial, ambiguous, unresolved, or invalid results. Typed properties and navigation are projections over the source graph, not replacements for its identities or tuple positions. The graph may contain shared nodes, multiple parents on different axes, cycles where allowed, and partial structures; a tree view must not discard these properties.

For every node representing a parsed production, `ParseBinding` MUST identify the grammar URI/version, production URI/version, matched Statement URI, source Occurrence URIs, role-to-object bindings, derived Statement URI(s), and derivation record. If a production changes or is retracted, dependency links MUST identify which object-model nodes and derived Statements require invalidation or reparsing. The parser is authoritative: object-model builders MUST materialize only parser-derived productions and MUST NOT create a parallel, unbound interpretation.

Every Base Model and layer object model MUST provide a deterministic `toStatements()` view and a `toNQuads()` serializer. These operations emit parseable reified N-Quads Statements for the represented objects. The corresponding Base Model or layer grammar MUST be able to parse the emitted dataset and reconstruct an equivalent object model with the same declared invariant identities, positional links, Kind references, production bindings, Context occurrence graph-name URIs (C) and separately represented ContextOccurrence role Kind references, literal metadata, status, and provenance. Each quad's graph name MUST reproduce C, the URI of the Context occurrence Resource referenced by the Statement's `context` property. N-Quads record ordering is not part of the round-trip invariant.

Published object-model snapshots are immutable. Updates produce new snapshots or explicit immutable deltas. Read and traversal operations are observational; validation reports findings without silently repairing or discarding evidence; persistence and publication remain outside the pure parser computation.

The Base Model primitive parser and layer parsers use explicit functional processing contracts: parser state, evidence/diagnostics, and success or failure are returned as values. The parser core uses immutable inputs and outputs; external IO is handled by an effectful boundary. Newly generated or materially revised Statements MUST be parsed or validated at the representation level whose structural grammar defines them before admission to that level's object model. Re-parsing is limited to the emitted delta and affected dependencies to avoid unbounded self-republication. Layer Merge operations consume parsed models or immutable object-model deltas, not repeated ad hoc decoding of raw N-Quads.

## 10.12 Provenance, reproducibility, and truth maintenance {#10.12-provenance-reproducibility-and-truth-maintenance}

Every inferred, translated, generated, or materialized result is traceable through a first-class derivation record. As applicable, it identifies:

- input Statement, Resource, and Occurrence identities and source lineage;  
- grammar, production, layer, schema, and mapping versions;  
- candidate and resolved Kinds and alternative interpretations;  
- functional interpretation, attribute bindings, and constraints evaluated;  
- evidence sources, algorithm/model versions, confidence or evidence scores;  
- generated Statements, affected Resources, and output classification; and  
- execution Context, identity, time, and status where applicable.

Source assertions remain distinguishable from inferred, aligned, generated, translated, materialized, superseded, and invalidated Statements. Derived Statements reference the derivation and evidence on which they depend. Nondeterministic model-assisted steps record the model/version/configuration and outputs needed for audit, subject to data-retention policy.

Given the same source snapshot, grammar version, mappings, policies, and deterministic configuration, a derivation SHOULD be reproducible. Dependency tracking MUST support identification of downstream results affected by retracted or modified evidence or grammar rules, followed by the applicable invalidation, recomputation, revalidation, or historical-retention policy.

## 10.13 Core SGE responsibilities {#10.13-core-sge-responsibilities}

The logical responsibilities of the SGE are:

- **Grammar repository and version manager:** store symbols, productions, constraints, statuses, provenance, and versions.  
- **Kind and Context resolution:** retrieve candidate Kinds and resolve structures in their applicable semantic Context.  
- **Grammar inducer:** discover recurring patterns and infer candidate productions and constraints.  
- **Dynamic parser:** incrementally recognize and interpret Statement graphs, maintaining partial and alternative parses.  
- **Production generator:** propose bounded candidate structures and productions through composition and related operations.  
- **Unification and attribute evaluation:** combine compatible structures and evaluate bindings and inherited/synthesized attributes.  
- **Constraint validator:** assess structural, semantic, contextual, dimensional, empirical, and policy conformity.  
- **Semantic derivation capability:** derive interpretations, correspondences, translations, rewrites, and state-transition candidates under the SDE contract.  
- **Provenance and truth maintenance:** record derivation lineage and manage affected results.  
- **Grammar evolution manager:** handle conflicts, compatibility, deprecation, invalidation, recomputation, and rollback.

These are logical responsibilities and do not require separate executable services. FCA and CPPE may contribute structural generalization and contextual evaluation; graph-pattern mining, anti-unification, constraint solving, probabilistic grammar inference, and abductive reasoning are relevant techniques rather than mandated algorithms.

## 10.14 Governing invariants {#10.14-governing-invariants}

1. **One production, one canonical signature:** each Aggregation, Alignment, or Activation production has one canonical reified CSPO Statement type; alternative structures have separate production identities or an explicit grammar-version change.  
2. **Kind is grammar and semantics:** Kinds serve as nonterminals and as functional resolution entities.  
3. **Retrieval is not resolution:** candidate Kinds are discovered from Base Model occurrences and resolved only under grammar, Context, constraints, and policy.  
4. **Preserve ambiguity and incompleteness:** partial or alternative parses are represented explicitly; arbitrary resolution is prohibited.  
5. **Observed is not inferred; generated is not factual:** epistemic and lifecycle statuses remain distinct.  
6. **Layer scope and positional inheritance are binding:** each layer applies its own versioned upper grammar and root-Kind registry; each layer Statement subclass binds its four typed Occurrences in CSPO order; and each root Kind inherits from the corresponding Base Model positional Kind family. Productions do not transfer validity automatically across layers.  
7. **Recognition is not derivation or execution:** semantic derivation, persistence, external effects, and commitment are separate controlled steps.  
8. **Identity and provenance are preserved:** CSPO positions, Resource and Occurrence identities, evidence, derivation paths, and grammar versions remain traceable.  
9. **Results are validated and bounded:** candidate generation is constrained; materialization requires the applicable validation policy.  
10. **Grammar and derived models evolve explicitly:** versioning, dependency tracking, invalidation, recomputation, revalidation, and replay are supported.

# 11\. Formal Concept Analysis (FCA) Component {#11.-formal-concept-analysis-fca-component}

## 11.1 Purpose {#11.1-purpose}

FCA is an inference technique for discovering shared attributes, formal concepts, Kinds, and relational schemas from observed Base Model structures. It operates over incidence relations derived from reified Statements.

FCA is integrated into grammar induction and functional merge to discover common semantic structures and generalizations. It operates over the typed parser outputs as well as the Base Model graph: `AggregationStatement`, `AlignmentStatement`, and `ActivationStatement` supply layer-specific CSPO Occurrence views without flattening away their Base Model identities or production bindings.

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

\[
K = (G, M, I)
\]

where:

- \(G\) is the set of objects;
- \(M\) is the set of attributes;
- \(I\) is the incidence relation between objects and attributes.

An incidence pair \((g,m)\in I\) records that object \(g\) exhibits attribute \(m\). In the Base Model, each incidence may be represented by a reified Statement linking the selected FCA object to the selected FCA attribute. Objects may include Resources, Resource Occurrences, Statements, hierarchical structures, and production occurrences. Attributes may include Kinds, ContextKinds, dimensions, hierarchical relationships, production participation, and semantic constraints.

For example:

```text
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

\[
(A, B)
\]

where:

- \(A\subseteq G\) is the **extent**, the set of objects sharing the selected attributes;
- \(B\subseteq M\) is the **intent**, the maximal common attribute set for those objects.

The resulting concept lattice can reveal semantic generalizations and specializations, candidate Kinds and productions, attribute implications, structural similarities, and schema correspondences. A concept is evidence for semantic induction, not an authoritative business classification until validated through the relevant Kind definition Statements and SGE grammar.

FCA can also support relational schema materialization. For a Predicate-as-Context such as `:worksOn`, the FCA objects are the observed Statement Subjects and the FCA attributes are the observed Statement Objects. A concept with extent `{dev1, dev2}` and intent `{projA, projB}` can support a candidate schema such as the following N-Quads projection:

```nquads
<https://example.org/fca#DeveloperWorksOnProject> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2000/01/rdf-schema#Class> <urn:graph:fca:schema> .
<https://example.org/fca#DeveloperWorksOnProject> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://example.org/fca#RelationalSchema> <urn:graph:fca:schema> .
<https://example.org/fca#DeveloperWorksOnProject> <https://example.org/fca#hasDomain> <https://example.org/fca#Developer> <urn:graph:fca:schema> .
<https://example.org/fca#DeveloperWorksOnProject> <https://example.org/fca#hasRange> <https://example.org/fca#Project> <urn:graph:fca:schema> .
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

Inferred productions must be validated before publication. For a layer-specific result, FCA proposes Kind/production candidates from the relevant typed Statement and Occurrence incidence structures; the SGE encodes an accepted production with the positional Kind Resources as the corresponding Statement Occurrences' `player` non-terminals. The parser then updates the owning layer object model with a typed Statement/Kind projection and keeps the FCA concept and its incidence evidence as provenance.

## 11.8 FCA-driven merge {#11.8-fca-driven-merge}

During merge, FCA can:

1. Construct a formal context from existing and incoming structures.  
2. Compute relevant concepts.  
3. Identify common semantic attributes.  
4. Suggest generalizations or specializations.  
5. Supply candidate unifications.  
6. Contribute evidence to semantic derivation.

FCA does not directly overwrite or merge source Statements. It contributes candidate derivations to the functional Merge stream for the owning `AggregationObjectModel`, `AlignmentObjectModel`, or `ActivationObjectModel`; a resulting layer-specific Statement is admitted only after parsing and validation by that layer's upper grammar.

## 11.9 Incremental FCA {#11.9-incremental-fca}

The implementation should update affected incidence relationships and concepts incrementally as new Statements arrive.

# 12. Contextual Prime Product Embeddings (CPPE) Component {#12.-contextual-prime-product-embeddings-cppe-component}

## 12.1 Purpose {#12.1-purpose}

CPPE is a deterministic numerical indexing and comparison proposal based on assigning prime identifiers to Resources and calculating products that encode selected occurrence contexts. It supports candidate filtering and contextual comparison during Kind resolution, grammar recognition, Alignment, and Activation. It is an auxiliary index over the semantic graph, not a replacement for the graph, FCA, or the SGE.

Each Resource MAY be assigned a unique prime ID by the Registry / Index services. The embedding profile MUST specify which related Resources, Occurrences, CSPO positions, ContextKinds, and hierarchy axes contribute to each calculation. CPPE indexes may be attached to `AggregationStatement`, `AlignmentStatement`, and `ActivationStatement` records through stable Statement/Occurrence URIs; they MUST NOT replace those typed objects or their inherited Base Model links. Numeric matches remain candidate evidence and MUST be checked against the actual Statements and grammar.

## 12.2 Prime identifiers and Resource embeddings {#12.2-prime-identifiers-and-resource-embeddings}

Let \(\mathbb{P}\) be the set of unique prime IDs assigned to Resource URIs. The Registry assigns an identifier function:

\[
\operatorname{id}: Resource \rightarrow \mathbb{P}
\]

A Resource's singleton embedding is its prime ID; a contextual embedding accumulates selected related Resource embeddings. For a Resource occurrence whose profile includes attributes and values, the proposal is:

\[
\operatorname{emb}(r,o) = \operatorname{id}(r)
\times \prod_{a\in Attributes(o)}\operatorname{id}(a)
\times \prod_{v\in Values(o)}\operatorname{id}(v)
\]

For a triadic occurrence \((c,o,a)\), where \(c\) is Context, \(o\) is Object, and \(a\) is Attribute, the Prime Product Rule is:

\[
\operatorname{emb}(c,o,a)
= \operatorname{emb}(c)\times\operatorname{emb}(o)\times\operatorname{emb}(a)
\]

Because each factor is a prime or a product of primes, the Fundamental Theorem of Arithmetic gives a unique prime factorization for each resulting integer. The selected profile determines which semantic factors are encoded; the product alone does not encode omitted graph structure.

For example, the `:worksFor` context may represent the set of Employees associated with an employer:

\[
\operatorname{CPPE}(Google, worksFor)
= \operatorname{id}(Alice)\times\operatorname{id}(Bob)\times\cdots
\]

More generally, for context \(C\):

\[
CV(x,C) = (c_1,c_2,\ldots,c_n)
\]

where the components are the selected contextual dimensions for \(x\) under \(C\). The representation may be symbolic, relational, numerical, sparse, or hybrid, but MUST retain references to the semantic evidence from which it was calculated.

## 12.3 Relational Context Vectors and schema archetypes {#12.3-relational-context-vectors-and-schema-archetypes}

For a reified Statement, the proposed Relational Context Vector (RCV) is:

\[
RCV(statement) = (S,P,O)
\]

Each component is calculated from one of the three complementary FCA perspectives:

\[
\begin{aligned}
S &= calculateCPPE(statement.subject, SubjectAsContext)\\
P &= calculateCPPE(statement.predicate, PredicateAsContext)\\
O &= calculateCPPE(statement.object, ObjectAsContext)
\end{aligned}
\]

- **S — Subject Context Embedding:** captures the selected predicate/object structure associated with the Subject.
- **P — Predicate Context Embedding:** captures the selected subject/object pairs associated with the Predicate.
- **O — Object Context Embedding:** captures the selected subject/predicate structure associated with the Object.

An implementation MAY cache the three components in a record such as `RCV(BigInteger s, BigInteger p, BigInteger o)`. Each cached value MUST be keyed by the graph snapshot and embedding-profile version.

An **Instance RCV** is calculated for a concrete Instance Definition Statement, such as `stmt_123: (:Alice, :worksOn, :Orion)`. A **Schema RCV (archetype)** summarizes the signatures of the instance Statements recognized by a Type Definition Statement / Kind production. Component-wise least common multiples are proposed:

\[
\begin{aligned}
S_{schema} &= LCM(S_1,S_2,\ldots,S_n)\\
P_{schema} &= LCM(P_1,P_2,\ldots,P_n)\\
O_{schema} &= LCM(O_1,O_2,\ldots,O_n)
\end{aligned}
\]

The resulting vector \(RCV_{schema}=(S_{schema},P_{schema},O_{schema})\) is the numerical archetype. The Index Service links it to the Type Definition Statement; each instance signature is linked to its matched Statement and the Kind resolutions that justified the match.

## 12.4 CPPE operators {#12.4-cppe-operators}

The original algebra proposes four complementary operators:

**Contains — contextual / subgraph filtering**

\[
x\in Context(C)\iff \operatorname{emb}(x)\bmod\operatorname{id}(C)=0
\]

The test selects candidate objects whose embedding is divisible by the Context identifier. It may be implemented with integer remainder / modulo operations. The actual graph membership MUST still be checked when correctness or authorization depends on it.

**Intersection — Aggregation / commonality**

\[
Type(x,y)=gcd(\operatorname{emb}(x),\operatorname{emb}(y))
\]

The GCD extracts common prime factors and can suggest shared FCA attributes, contexts, or candidate type structure. It does not, by itself, prove equivalence or determine a unique semantic Kind.

**Axis Shift — Alignment / reprojection**

\[
Shift(x,A)=\operatorname{emb}(x)\times
\frac{\operatorname{id}(NewContext)}{\operatorname{id}(OldContext)}
\]

The ratio re-projects a candidate embedding from an old Context / axis to a new one. The source and target Context / Axis Statements and ContextKinds MUST be retained; the ratio alone does not establish a valid mapping. The implementation MUST define exact integer arithmetic and divisibility conditions for this operation.

**Composition — n-ary / relational combination**

Composition combines selected participant and role signatures by multiplication. The corresponding Composition parent Statement and role Statements remain the authoritative semantic representation; the numeric product is a candidate index only.

## 12.5 Instance checking and subsumption {#12.5-instance-checking-and-subsumption}

The proposal checks whether an Instance RCV divides the corresponding Schema RCV component-wise:

\[
\begin{aligned}
isS &= (S_{schema}\bmod S_{instance})=0\\
isP &= (P_{schema}\bmod P_{instance})=0\\
isO &= (O_{schema}\bmod O_{instance})=0\\
isInstanceOf &= isS\land isP\land isO
\end{aligned}
\]

Equivalently, the instance components are factors of their corresponding schema components. This is a high-speed candidate check for Type Definition Statement matching; SGE recognition MUST still resolve the production's Kind nonterminals and validate the concrete CSPO positions, ContextKind, constraints, and provenance.

## 12.6 Property-chain composition {#12.6-property-chain-composition}

The source proposal defines a composition operator for a property chain such as:

\[
(:Developer)-[:worksOn]->(:Project),\quad
(:Project)-[:usesLanguage]->(:Language)
\Rightarrow
(:Developer)-[:knowsLanguage]->(:Language)
\]

For two RCVs, the proposed operator is:

\[
compose(RCV_1,RCV_2)
\]

with components stated as:

\[
\begin{aligned}
S_{inferred} &= RCV_1.s\times RCV_2.o\\
O_{inferred} &= RCV_1.s\times RCV_2.o\\
P_{inferred} &= RCV_1.p\times RCV_2.p
\end{aligned}
\]

The source proposal specifies the same product for \(S_{inferred}\) and \(O_{inferred}\). It is retained here rather than silently changed; this equality is a design point that MUST be reviewed and validated before implementation.

For the corresponding schema archetypes:

\[
\begin{aligned}
RCV_{worksOn} &= (S_{wo},P_{wo},O_{wo})\\
RCV_{usesLanguage} &= (S_{ul},P_{ul},O_{ul})\\
S_{kl} &= S_{wo}\times O_{ul}\\
P_{kl} &= P_{wo}\times P_{ul}\\
O_{kl} &= S_{wo}\times O_{ul}\\
RCV_{knowsLanguage} &= (S_{kl},P_{kl},O_{kl})
\end{aligned}
\]

At query time, the Index Service retrieves the two source Instance RCVs, calculates `RCV_hypothetical = compose(RCV1, RCV2)`, retrieves `RCV_knowsLanguage_schema`, and applies `isInstanceOf`. A successful numeric test is candidate evidence only; the SGE checks both source productions, the shared `:Orion` Resource, Kind compatibility, ContextKinds, and the derivation policy before accepting the candidate Statement.

## 12.7 Graph pipeline algebra and stream actions {#12.7-graph-pipeline-algebra-and-stream-actions}

The CPPE proposal uses prime products to support stream filtering and comparison. The operators below express the intended algebra; implementation details MUST preserve the graph evidence and the exact embedding profile.

**Algebraic definitions and Prime Product Rule**

Let \(\mathbb{P}\) be the set of unique Prime IDs assigned to Resource URIs. For a ContextPoint \(x\), \(id(x)\in\mathbb{P}\) is its singleton identity and \(emb(x)\) is its cumulative embedding. For a triadic occurrence:

\[
emb(c,o,a)=emb(c)\times emb(o)\times emb(a)
\]

**A. Contains operator (subgraph filtering)**

To test whether an object belongs to Context \(C\) or possesses Attribute \(A\):

\[
x\in Context(C)\iff emb(x)\bmod id(C)=0
\]

A reactive implementation may filter a stream using the equivalent remainder test:

```java
objectStream.filter(obj ->
    obj.getPrimeIDEmbedding().remainder(accountingID).equals(BigInteger.ZERO));
```

**B. Intersection operator (Aggregation)**

\[
Type(x,y)=gcd(emb(x),emb(y))
\]

The GCD of two embeddings represents their shared factors / attributes / contexts. A running GCD over selected SPO signatures may suggest the most specific common supertype; the candidate Kind must be checked against FCA concepts and Kind definition Statements.

**C. Axis Shift operator (Alignment)**

\[
Shift(x,A)=emb(x)\times\frac{id(NewContext)}{id(OldContext)}
\]

The shift re-projects an object from an old axis to a new axis. The Alignment layer must retain both Axis Statements, their ContextKinds, and the matching evidence.

**Aggregation stage — algebraic type inference**

For all ContextPoints \(x\) sharing an attribute \(a\), the original stream-stage formula calculates a product of the participating object IDs:

\[
P_a=\prod_{x\in Objects(a)}id(x)
\]

The accompanying candidate-membership description also refers to divisibility by the product of the selected attribute Prime IDs. Representing an attribute set \(A\), that test is:

\[
P_A=\prod_{a\in A}id(a),\qquad emb(x)\bmod P_A=0
\]

The implementation MUST specify whether a given calculation is multiplying the IDs of objects sharing an attribute or the IDs of the attributes themselves; those are different products and MUST NOT be conflated. A candidate type membership test is:

\[
emb(x)\bmod P_A=0
\]

The original proposal describes this as an \(O(1)\) modulo lookup instead of an \(O(N)\) graph search. This is a target for benchmarking, not a guaranteed complexity bound: BigInteger operand size, factor growth, indexing, and updates affect actual cost.

**Alignment stage — vector / prime-space prediction**

For two objects \(O_1\) and \(O_2\), the proposed prime ratio is:

\[
d=\frac{emb(O_1)}{emb(O_2)}
\]

If the same ratio is observed for another pair \((O_3,O_4)\), that shared ratio may suggest an analogy between their contexts (for example, CEO : Company A :: Principal : School B). The system MUST validate the corresponding ontology, Axis Statements, and ContextKinds before accepting an alignment.

**Activation stage — state-transition product**

The source proposal defines a transition signature as:

\[
Transition=emb(Prev)\otimes emb(Next)
\]

The Occurrence / interaction processing may also combine an actor and role signature:

\[
emb(Actor,Role)=id(Actor)\times id(Role)
\]

A match against a pre-calculated success pattern may trigger an Activation candidate (such as a webhook or UI transition). The meaning of \(\otimes\), the success-pattern construction, authorization, and state commit conditions MUST be explicitly defined and validated; a numeric match alone MUST NOT execute a business operation.

## 12.8 Numerical querying and traversal {#12.8-numerical-querying-and-traversal}

Numerical properties may be used to prioritize graph queries:

- **Find by relational role:** find candidate Statements whose instance RCV Subject component divides the Subject component of a Developer schema RCV.
- **Traversal by numerical similarity:** starting from Statement \(A\) with RCV \(RCV_A\), rank candidate Statement \(B\) by \(gcd(emb(B),emb(A))\).

These are retrieval and ranking shortcuts. The returned Statements, their ContextOccurrence `player` links, ContextOccurrence `role` ContextKinds, `contextStatement` owner links, and provenance remain the semantic source of truth.

## 12.9 Role and constraints {#12.9-role-and-constraints}

CPPE SHOULD be used as an index and candidate-selection / evidence mechanism alongside explicit graph and grammar validation. Its inputs and results MUST retain references to the typed layer Statement (`AggregationStatement`, `AlignmentStatement`, or `ActivationStatement`) and the exact Occurrence / Kind bindings used to calculate the embedding. It MUST NOT be treated as the sole proof of semantic equivalence or correctness.

Prime products can grow rapidly. Actual cost depends on operand size, factor growth, index strategy, and update frequency; Constant-time lookup claims MUST NOT be assumed. Implementations MUST document bounds, caching, arbitrary-precision arithmetic, snapshot consistency, collision / identifier-migration handling, and profile versioning. The unique factorization property applies only to a stable, injective assignment of distinct primes to Resource identities; changing the Registry mapping invalidates affected embeddings.

Any CPPE inference formula used for property chains, analogy, or state transitions MUST be formally specified and tested before it can materialize authoritative Statements. Each numeric result MUST retain a graph-level explanation, profile version, source snapshot, and the exact input Statement and hierarchy references.

## 12.10 FCA and CPPE cooperation {#12.10-fca-and-cppe-cooperation}

FCA discovers recurring attribute structures and generalizations. CPPE evaluates contextual patterns and relational compatibility. The SGE combines both with hierarchical evidence, Kind compatibility, dimensional evidence, and grammar constraints.

Neither FCA nor CPPE independently commits a semantic merge. FCA discovers concept structure from incidence data; CPPE provides deterministic contextual signatures and candidate filtering. A combined result MUST preserve which evidence came from FCA, CPPE, exact graph matching, ontology axioms, or probabilistic models.

**Layer contribution:** Aggregation uses prime identifiers and contextual signatures to index candidate type / state patterns; Alignment uses Contains, Intersection, Axis Shift, and ratio comparison to prioritize ontology and dimensional matches; Activation uses Composition and transition signatures to find candidate role / state-flow patterns. In every case, hierarchical Statements remain the explanation and semantic record, while CPPE remains an auxiliary index.

# 13\. Machine Learning (ML) Component {#13.-machine-learning-ml-component}

The ML component provides optional statistical inference for the Aggregation, Alignment, and Activation layers. It consumes graph-derived features and produces scored candidate classifications, clusters, correspondences, and state-flow estimates. The component is advisory: the layer's upper grammar, SGE validation, provenance rules, and authorization policies determine whether a prediction is materialized.

## 13.1 Purpose {#13.1-purpose}

ML complements deterministic SGE, FCA, and CPPE processing where the evidence is incomplete, noisy, probabilistic, or too large for exhaustive rule-based comparison. It MUST expose the model, feature, training-data, and inference versions used for each prediction. An ML result MUST NOT be treated as an observed fact or proof of identity, causality, or authorization.

## 13.2 Graph-derived features and training evidence {#13.2-graph-derived-features-and-training-evidence}

Feature extraction MAY use Resource and Occurrence properties; the typed CSPO links of `AggregationStatement`, `AlignmentStatement`, and `ActivationStatement`; their positional role Kinds; GPGE LHS Kind definitions and type/state hierarchies; hierarchical parent links and ContextKinds; shared parent Statement ContextOccurrence collections; explicit ordering and PCN history; dimensional Facts, Axes, and Values; FCA concept memberships; CPPE contextual signatures; source quality and provenance; and previously validated outcomes. Every feature set MUST retain the source Statement URI, layer model, grammar version, and exact Occurrence/Kind bindings from which it was derived.

Training labels MUST be traceable to an approved source, reviewed outcome, or validated derivation. Predicted values, unverified candidates, and derived data MUST NOT silently become ground-truth labels. Training and evaluation splits SHOULD account for source, entity, and time boundaries to reduce leakage. Sensitive source attributes MUST be governed by the applicable data policy and SHOULD be excluded unless their use is explicitly authorized.

## 13.3 Layer-specific ML responsibilities {#13.3-layer-specific-ml-responsibilities}

### 13.3.1 Aggregation — classification {#13.3.1-aggregation-classification}

Classification models propose Resource class, SubjectKind, PredicateKind, ObjectKind, ContextKind, type, and state assignments from observed Occurrence patterns, attributes, values, and hierarchy evidence. The SGE checks each candidate against the Kind definition Statements and Aggregation productions. The output may enrich candidate Kind resolution; it does not rewrite the source assertion.

### 13.3.2 Alignment — clustering {#13.3.2-alignment-clustering}

Clustering models group candidate-equivalent Resources, Kinds, schemas, and dimensional structures across sources. They may propose ontology matches, links, completion candidates, and dimensional order groupings. Each candidate is evaluated against the relevant Fact hierarchy: the Fact Statement's `Dimension` ContextOccurrence identifies the dimensional scope through its `player`, its `role` identifies the axis / ordering relationship, and its `contextStatement` points back to the Fact Statement. Cluster membership is not identity; identity consolidation requires an explicit resolution policy and supporting evidence.

### 13.3.3 Activation — regression {#13.3.3-activation-regression}

Regression models estimate outcomes or transition likelihoods from interaction context, participating actors and roles, n-ary composition Statements, state history, and PCN evidence. They may propose role relationships, state-flow values, or candidate interaction outcomes. An estimate remains a prediction until validated; it MUST NOT be represented as an executed interaction or committed state change without execution evidence and authorization.

## 13.4 Runtime and implementation option: Apache Spark {#13.4-runtime-and-implementation-option-apache-spark}

The ML component SHOULD expose a technology-neutral inference and training interface. **Apache Spark with MLlib is an optional implementation candidate** when data volume, distributed feature preparation, or batch/stream processing warrants a cluster runtime. It is not a Base Model requirement and MUST NOT be imposed on deployments whose workload is adequately served by a local or alternative ML runtime.

A Spark-backed implementation may provide distributed feature extraction, training, model evaluation, batch scoring, and streaming inference. Model artifacts and feature definitions MUST be versioned independently from the semantic grammar; an adapter maps prediction outputs to candidate Base Model evidence without making Spark-specific structures part of the CSPO model.

## 13.5 Model governance and semantic materialization {#13.5-model-governance-and-semantic-materialization}

Every prediction MUST retain the model/version, feature schema/version, training-data reference or snapshot, inference time, confidence or uncertainty information, and source Statement / hierarchy references. The system SHOULD monitor drift, calibration, false-positive rates, and layer-specific acceptance outcomes.

The acceptance path is: ML prediction → candidate typed layer Statement or Kind assignment (`AggregationStatement`, `AlignmentStatement`, or `ActivationStatement`) → SGE grammar and positional Kind/ContextKind validation → owning layer object-model update → layer policy decision → accepted derived Statement, if approved. Rejected and unresolved predictions remain auditable evidence and MUST NOT be silently discarded. ML MUST NOT bypass the Orchestrator's versioning, provenance, idempotency, or commit boundaries.

# 14\. Eclipse RDF4J triple store and SAIL implementation {#14.-eclipse-rdf4j-triple-store-and-sail-implementation}

The triple-store implementation for the Augmentation Base Model and the three layer models MUST be **Eclipse RDF4J**. RDF4J provides the RDF `Repository` API for repository-level access and the Storage And Inference Layer (SAIL) API for pluggable storage, query, transaction, inference, and stackable view behavior. The canonical interchange and message representation remains N-Quads as specified in Section 3.1.

## 14.1 Repository topology and ownership {#14.1-repository-topology-and-ownership}

The runtime MUST expose one RDF4J `Repository` instance for each model:

| Repository | Grammar / schema | Responsibility |
| :---- | :---- | :---- |
| `augmentationRepository` | Augmentation Base Model grammar and base RDFS / OWL vocabulary | Canonical persistence of source and accepted augmented Base Model Statements, Resource/Occurrence/Kind identities, and provenance. |
| `aggregationRepository` | Aggregation RDFS / OWL schema and Aggregation upper grammar | Grammar-driven Aggregation view of the Base Model; exposes source Statements and Aggregation-aligned Statements and Kinds. |
| `alignmentRepository` | Alignment RDFS / OWL schema and Alignment upper grammar | Grammar-driven Alignment view of the Base Model and accepted upstream Aggregation results; exposes Dimensions, Facts, Axes, AxisValues, and correspondence derivations. |
| `activationRepository` | Activation RDFS / OWL schema and Activation upper grammar | Grammar-driven Activation view of the Base Model and accepted Alignment results; exposes Interactions, Contexts, Roles, Actors, and behavioral derivations. |

The Augmentation Base Model Repository is the canonical repository and has its own Base Model grammar. The Aggregation, Alignment, and Activation repositories are schema/grammar-driven views of that Base Model Repository, not alternative canonical stores and not independent identity spaces. Each layer Repository MUST preserve the source Statement and Resource URIs and expose source statements through a delegated view of the Base Model repository. Layer-derived statements, parse bindings, grammar artifacts, and derivations MAY be materialized in layer-specific named graphs/contexts or dedicated layer storage, but MUST retain links to the source Base Model identities and provenance. A layer view MUST NOT silently copy a source assertion under a new semantic identity.

The four Repository objects are separate logical access points with separate grammar bindings, namespaces, layer contexts, transaction boundaries, and lifecycle configuration. Their physical persistence MAY share a common SAIL backing store when the view implementation supports it; otherwise, layer storage MUST maintain a consistent, provenance-linked projection of the Base Model Repository. The implementation MUST document which arrangement is deployed. RDF4J `RepositoryConnection` objects are acquired per operation/thread and MUST be closed; transactional updates use `begin`, `commit`, and `rollback` as appropriate.

A representative construction is:

```java
Sail augmentationSail = new NativeStore(augmentationDataDirectory);
Repository augmentationRepository = new SailRepository(augmentationSail);

Repository aggregationRepository = new SailRepository(
    new GrammarAlignmentSail(augmentationSail, aggregationGrammar));
Repository alignmentRepository = new SailRepository(
    new GrammarAlignmentSail(augmentationSail, alignmentGrammar));
Repository activationRepository = new SailRepository(
    new GrammarAlignmentSail(augmentationSail, activationGrammar));
```

This is an architectural scaffold: the deployed implementation MUST centralize initialization/shutdown ownership for a shared backing SAIL, or provide separate backing SAILs and an explicit synchronized Base Model projection. It MUST NOT initialize or shut down a shared SAIL independently through multiple Repository wrappers.

## 14.2 GPGE-defined grammars and RDFS / OWL schema artifacts {#14.2-rdfs--owl-grammar-artifacts}

GPGE is the normative representation of each grammar's productions. The Base Model GPGE grammar and the Aggregation, Alignment, and Activation layer GPGE grammars MUST be stored as versioned reified CSPO Statements and MUST be renderable to versioned RDFS / OWL schema artifacts. The RDFS / OWL artifacts are semantic-schema projections of the GPGE definitions: they describe class inheritance, property domains/ranges, positional constraints, and supported ontology axioms. They do not replace GPGE as the production representation used by the SGE for parsing, Kind resolution, derivation, or generation.

The grammar inventory is:

| Grammar | Normative GPGE definition | RDFS / OWL projection |
| :---- | :---- | :---- |
| Base Model | `Resource`, `Occurrence`, `Statement`, `Kind`, `ContextKind`, `SubjectKind`, `PredicateKind`, and `ObjectKind` productions in Section 3.1.1. | `bm:Resource`, `bm:Occurrence`, four position-specific Occurrence classes, `bm:Statement`, `bm:Kind`, and four positional Kind classes; `player`, `role`, `contextStatement`, and four CSPO links. |
| Aggregation | `AggregationStatement : (Class, Instance, Attribute, Value)` plus `ClassKind`, `InstanceKind`, `AttributeKind`, and `ValueKind` hierarchical productions in Section 5.4.1. | `aggregation:Class`, `Instance`, `Attribute`, `Value`, `AggregationStatement`, and four root Kind subclasses with typed CSPO restrictions. |
| Alignment | `AlignmentStatement : (Dimension, Fact, Axis, AxisValue)` plus `DimensionKind`, `FactKind`, `AxisKind`, and `AxisValueKind` productions in Section 5.4.2. | `alignment:Dimension`, `Fact`, `Axis`, `AxisValue`, `AlignmentStatement`, and four root Kind subclasses with typed CSPO restrictions. |
| Activation | `ActivationStatement : (Interaction, Context, Role, Actor)` plus `InteractionKind`, `activation.ContextKind`, `RoleKind`, and `ActorKind` productions in Section 5.4.3. | `activation:Interaction`, `Context`, `Role`, `Actor`, `ActivationStatement`, and four root Kind subclasses with typed CSPO restrictions. |

The layer vocabularies MUST preserve these positional mappings:

| Layer | ContextOccurrence class / root Kind | SubjectOccurrence class / root Kind | PredicateOccurrence class / root Kind | ObjectOccurrence class / root Kind |
| :---- | :---- | :---- | :---- | :---- |
| Aggregation | `Class` / `ClassKind : base.ContextKind` | `Instance` / `InstanceKind : base.SubjectKind` | `Attribute` / `AttributeKind : base.PredicateKind` | `Value` / `ValueKind : base.ObjectKind` |
| Alignment | `Dimension` / `DimensionKind : base.ContextKind` | `Fact` / `FactKind : base.SubjectKind` | `Axis` / `AxisKind : base.PredicateKind` | `AxisValue` / `AxisValueKind : base.ObjectKind` |
| Activation | `Interaction` / `InteractionKind : base.ContextKind` | `Context` / `activation.ContextKind : base.SubjectKind` | `Role` / `RoleKind : base.PredicateKind` | `Actor` / `ActorKind : base.ObjectKind` |

RDFS SHOULD describe subclass, domain, and range relationships. OWL MAY add `allValuesFrom`, qualified cardinality, equivalence, disjointness, property characteristics, and class restrictions where the intended semantics are supported by the configured reasoner and SGE validation. A stored OWL axiom MUST NOT be treated as proof that OWL entailment is active. RDFS/OWL inference MUST be enabled explicitly through the SAIL stack when required; GPGE production recognition and layer-specific semantic validation remain SGE responsibilities.

**Base Model RDFS / OWL projection (N-Quads):**

```nquads
<https://example.org/augmentation/base-model#ContextOccurrence> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#Occurrence> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#SubjectOccurrence> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#Occurrence> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#PredicateOccurrence> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#Occurrence> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#ObjectOccurrence> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#Occurrence> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#Statement> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#Occurrence> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#player> <http://www.w3.org/2000/01/rdf-schema#domain> <https://example.org/augmentation/base-model#Occurrence> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#player> <http://www.w3.org/2000/01/rdf-schema#range> <https://example.org/augmentation/base-model#Resource> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#role> <http://www.w3.org/2000/01/rdf-schema#domain> <https://example.org/augmentation/base-model#Occurrence> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#role> <http://www.w3.org/2000/01/rdf-schema#range> <https://example.org/augmentation/base-model#Kind> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#contextStatement> <http://www.w3.org/2000/01/rdf-schema#domain> <https://example.org/augmentation/base-model#Occurrence> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#contextStatement> <http://www.w3.org/2000/01/rdf-schema#range> <https://example.org/augmentation/base-model#Statement> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#contextOccurrence> <http://www.w3.org/2000/01/rdf-schema#domain> <https://example.org/augmentation/base-model#Statement> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#contextOccurrence> <http://www.w3.org/2000/01/rdf-schema#range> <https://example.org/augmentation/base-model#ContextOccurrence> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#subjectOccurrence> <http://www.w3.org/2000/01/rdf-schema#range> <https://example.org/augmentation/base-model#SubjectOccurrence> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#predicateOccurrence> <http://www.w3.org/2000/01/rdf-schema#range> <https://example.org/augmentation/base-model#PredicateOccurrence> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#objectOccurrence> <http://www.w3.org/2000/01/rdf-schema#range> <https://example.org/augmentation/base-model#ObjectOccurrence> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#ContextKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#Kind> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#SubjectKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#Kind> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#PredicateKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#Kind> <urn:graph:base-model:schema> .
<https://example.org/augmentation/base-model#ObjectKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#Kind> <urn:graph:base-model:schema> .
```

**Aggregation RDFS / OWL projection (N-Quads):**

```nquads
<https://example.org/augmentation/aggregation#Class> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#ContextOccurrence> <urn:graph:aggregation:schema> .
<https://example.org/augmentation/aggregation#Instance> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#SubjectOccurrence> <urn:graph:aggregation:schema> .
<https://example.org/augmentation/aggregation#Attribute> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#PredicateOccurrence> <urn:graph:aggregation:schema> .
<https://example.org/augmentation/aggregation#Value> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#ObjectOccurrence> <urn:graph:aggregation:schema> .
<https://example.org/augmentation/aggregation#AggregationStatement> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#Statement> <urn:graph:aggregation:schema> .
<https://example.org/augmentation/aggregation#ClassKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#ContextKind> <urn:graph:aggregation:schema> .
<https://example.org/augmentation/aggregation#InstanceKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#SubjectKind> <urn:graph:aggregation:schema> .
<https://example.org/augmentation/aggregation#AttributeKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#PredicateKind> <urn:graph:aggregation:schema> .
<https://example.org/augmentation/aggregation#ValueKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#ObjectKind> <urn:graph:aggregation:schema> .
<https://example.org/augmentation/aggregation#AggregationStatement> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <urn:restriction:aggregation:statement-cspo> <urn:graph:aggregation:schema> .
<urn:restriction:aggregation:statement-cspo> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2002/07/owl#Restriction> <urn:graph:aggregation:schema> .
<urn:restriction:aggregation:statement-cspo> <http://www.w3.org/2002/07/owl#onProperty> <https://example.org/augmentation/base-model#contextOccurrence> <urn:graph:aggregation:schema> .
<urn:restriction:aggregation:statement-cspo> <http://www.w3.org/2002/07/owl#allValuesFrom> <https://example.org/augmentation/aggregation#Class> <urn:graph:aggregation:schema> .
<https://example.org/augmentation/aggregation#AggregationStatement> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <urn:restriction:aggregation:subject> <urn:graph:aggregation:schema> .
<urn:restriction:aggregation:subject> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2002/07/owl#Restriction> <urn:graph:aggregation:schema> .
<urn:restriction:aggregation:subject> <http://www.w3.org/2002/07/owl#onProperty> <https://example.org/augmentation/base-model#subjectOccurrence> <urn:graph:aggregation:schema> .
<urn:restriction:aggregation:subject> <http://www.w3.org/2002/07/owl#allValuesFrom> <https://example.org/augmentation/aggregation#Instance> <urn:graph:aggregation:schema> .
<https://example.org/augmentation/aggregation#AggregationStatement> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <urn:restriction:aggregation:predicate> <urn:graph:aggregation:schema> .
<urn:restriction:aggregation:predicate> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2002/07/owl#Restriction> <urn:graph:aggregation:schema> .
<urn:restriction:aggregation:predicate> <http://www.w3.org/2002/07/owl#onProperty> <https://example.org/augmentation/base-model#predicateOccurrence> <urn:graph:aggregation:schema> .
<urn:restriction:aggregation:predicate> <http://www.w3.org/2002/07/owl#allValuesFrom> <https://example.org/augmentation/aggregation#Attribute> <urn:graph:aggregation:schema> .
<https://example.org/augmentation/aggregation#AggregationStatement> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <urn:restriction:aggregation:object> <urn:graph:aggregation:schema> .
<urn:restriction:aggregation:object> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2002/07/owl#Restriction> <urn:graph:aggregation:schema> .
<urn:restriction:aggregation:object> <http://www.w3.org/2002/07/owl#onProperty> <https://example.org/augmentation/base-model#objectOccurrence> <urn:graph:aggregation:schema> .
<urn:restriction:aggregation:object> <http://www.w3.org/2002/07/owl#allValuesFrom> <https://example.org/augmentation/aggregation#Value> <urn:graph:aggregation:schema> .
```

The Alignment RDFS / OWL projection follows the same positional pattern (N-Quads):

```nquads
<https://example.org/augmentation/alignment#Dimension> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#ContextOccurrence> <urn:graph:alignment:schema> .
<https://example.org/augmentation/alignment#Fact> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#SubjectOccurrence> <urn:graph:alignment:schema> .
<https://example.org/augmentation/alignment#Axis> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#PredicateOccurrence> <urn:graph:alignment:schema> .
<https://example.org/augmentation/alignment#AxisValue> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#ObjectOccurrence> <urn:graph:alignment:schema> .
<https://example.org/augmentation/alignment#AlignmentStatement> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#Statement> <urn:graph:alignment:schema> .
<https://example.org/augmentation/alignment#DimensionKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#ContextKind> <urn:graph:alignment:schema> .
<https://example.org/augmentation/alignment#FactKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#SubjectKind> <urn:graph:alignment:schema> .
<https://example.org/augmentation/alignment#AxisKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#PredicateKind> <urn:graph:alignment:schema> .
<https://example.org/augmentation/alignment#AxisValueKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#ObjectKind> <urn:graph:alignment:schema> .
```

The Activation RDFS / OWL projection follows the same positional pattern (N-Quads):

```nquads
<https://example.org/augmentation/activation#Interaction> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#ContextOccurrence> <urn:graph:activation:schema> .
<https://example.org/augmentation/activation#Context> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#SubjectOccurrence> <urn:graph:activation:schema> .
<https://example.org/augmentation/activation#Role> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#PredicateOccurrence> <urn:graph:activation:schema> .
<https://example.org/augmentation/activation#Actor> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#ObjectOccurrence> <urn:graph:activation:schema> .
<https://example.org/augmentation/activation#ActivationStatement> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#Statement> <urn:graph:activation:schema> .
<https://example.org/augmentation/activation#InteractionKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#ContextKind> <urn:graph:activation:schema> .
<https://example.org/augmentation/activation#ContextKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#SubjectKind> <urn:graph:activation:schema> .
<https://example.org/augmentation/activation#RoleKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#PredicateKind> <urn:graph:activation:schema> .
<https://example.org/augmentation/activation#ActorKind> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <https://example.org/augmentation/base-model#ObjectKind> <urn:graph:activation:schema> .
```

For Alignment, OWL restrictions on the four Statement links range to `Dimension`, `Fact`, `Axis`, and `AxisValue`. For Activation, they range to `Interaction`, `Context`, `Role`, and `Actor`.

Each schema artifact MUST record its GPGE grammar URI/version, RDFS / OWL artifact URI/version, namespace, generation timestamp, and checksum. Schema projection MUST be deterministic for a fixed GPGE version and projection profile. Validation MUST report any schema/grammar drift instead of silently changing an executable production.

**GPGE production reification and RDFS / OWL alignment:**

A GPGE production is a normal Base Model Statement plus a `gpge:lhsKind` link and grammar metadata. The four positions are represented by their position Occurrences. In a production the RHS player Resources include Kind Resources for nonterminals and Resource/Statement terminals as allowed by the grammar. The ContextOccurrence's player is the parent production Statement, parent Kind Resource, or `root`; its role is a ContextKind; and its `contextStatement` is the production Statement. RDFS / OWL describes these classes and properties, while SGE reads the GPGE reification to execute the production.

**Layer import / export grammar alignment:**

Each layer MUST publish versioned GPGE import and export productions and their RDFS / OWL mapping metadata. An import production maps a Base Model input pattern to a typed layer Statement, including its typed `Class` / `Dimension` / `Interaction` ContextOccurrence and corresponding S/P/O Occurrences. An export production maps an accepted layer Statement back to one or more Base Model Statements. Import and export mappings MUST explicitly define identity preservation, created or derived resources, ContextOccurrence player/role/contextStatement handling, provenance, and treatment of partial or lossy mappings. An export MUST NOT assume that an imported layer Statement is unchanged or directly invertible after Merge.

The GPGE import/export mapping itself is a graph of reified production Statements and MUST be aligned with the source and target RDFS / OWL schemas. The SGE validates the mapping version and the target grammar before publishing the resulting object model or Base Model delta.

## 14.3 Grammar-alignment SAIL scaffold {#14.3-grammar-alignment-sail-scaffold}

Each layer Repository MUST be backed by an RDF4J SAIL stack containing a layer-specific `GrammarAlignmentSail` adapter. The adapter is a stackable SAIL view over the Augmentation Base Model SAIL (or over an explicitly synchronized Base Model projection). It binds exactly one layer GPGE grammar, RDFS/OWL schema version, import-production version, export-production version, four root-Kind definitions, and typed object-model adapter. Its parser constructs each layer Statement with the corresponding position-specific Occurrence classes and validates those exact references against the GPGE production.

The implementation scaffold consists of:

```java
interface LayerGrammarBinding {
  URI layerId();
  String grammarVersion();
  String importProductionVersion();
  String exportProductionVersion();
  Model schemaArtifact();              // versioned RDFS / OWL projection of GPGE
  LayerParseResult importAndParse(Model baseModelStatements);
  Model exportToBaseModel(ObjectModel mergedLayerModel);
}

final class GrammarAlignmentSail extends AbstractNotifyingSail
                                  implements StackableSail {
  Sail delegate;                       // Augmentation Base Model SAIL
  LayerGrammarBinding grammarBinding;  // one binding per layer Repository
  // Connection creation delegates storage and applies the layer view contract.
}

final class GrammarAlignmentSailConnection extends AbstractNotifyingSailConnection {
  SailConnection delegate;
  LayerGrammarBinding grammarBinding;
  // Reads expose source statements plus grammar-aligned layer statements.
  // Writes preserve source statements and stage validated layer derivations.
  // Transaction completion publishes the corresponding change notifications.
}
```

The concrete implementation SHOULD reuse RDF4J's `AbstractSail` / `AbstractSailConnection` base classes, or `AbstractNotifyingSail` / `AbstractNotifyingSailConnection` where change notifications are required. The layer adapter MUST implement the appropriate stackable/delegating SAIL contract and MUST delegate storage-level query and update operations rather than creating a second RDF engine. The SAIL connection owns the transaction-aware interaction with the delegate; the `LayerGrammarBinding` invokes the SGE and maps validated results to the corresponding object model.

The `GrammarAlignmentSail` responsibilities are:

1. Expose the source Statements from the Augmentation Base Model Repository in the selected layer Repository view without changing source identities or graph-name Context occurrences.
2. Load and version-check the layer GPGE upper grammar, its RDFS / OWL projection, four root Kinds, Base-Model-to-layer import productions, and layer-to-Base-Model export productions.
3. Intercept or observe source additions/removals and run the layer grammar alignment pipeline against the affected Statements and their dependencies.
4. Infer candidate productions from the actual layer Statement Occurrences and their positional role Kinds; encode accepted GPGE patterns with the LHS in `gpge:lhsKind` and Kind Resources as RHS `Occurrence.player` nonterminals. Each CSPO position remains a distinct typed Occurrence with its own `role` and `contextStatement`.
5. Materialize only validated layer Statements and their provenance into the layer view/context; preserve ambiguous, incomplete, unmatched, and rejected candidates as explicit parse diagnostics/evidence.
6. Emit immutable parser results and layer change notifications for Fold/Merge consumers.
7. Apply the versioned layer-to-Base-Model GPGE export productions to accepted layer Statement changes, then parse the emitted Base Model representation Statements with the Base Model grammar during Unfold.

The SAIL adapter MUST NOT collapse grammar induction, parsing, semantic merge, and persistence into an opaque side effect. It exposes storage/view operations and delegates grammar work to the SGE through explicit parse/derivation results. Expensive induction MAY be scheduled from transaction change events, but publication of the resulting layer view MUST be versioned, idempotent, and replayable. When a layer view is maintained asynchronously, the repository MUST expose its source snapshot/version and projection watermark so a consumer can distinguish current source data from a not-yet-refreshed view.

## 14.4 Fold, Merge, and Unfold repository lifecycle {#14.4-fold-merge-and-unfold-repository-lifecycle}

**Fold** starts with the incoming N-Quads message. RDF4J Rio parses it using the N-Quads format, preserving named graph contexts and RDF term identity. The parsed source Statements are applied to the Augmentation Base Model Repository and made visible/populated in the corresponding layer Repository source view. The layer's `GrammarAlignmentSail` then performs Base Model validation, layer schema alignment, grammar recognition and induction, and emits the typed parser object model:

| Layer Repository | Typed Statement subclass | Typed Context / Subject / Predicate / Object Occurrences | Emitted parser model |
| :---- | :---- | :---- | :---- |
| Aggregation | `AggregationStatement` | `Class`, `Instance`, `Attribute`, `Value` | `AggregationObjectModel` |
| Alignment | `AlignmentStatement` | `Dimension`, `Fact`, `Axis`, `AxisValue` | `AlignmentObjectModel` |
| Activation | `ActivationStatement` | `Interaction`, `Context`, `Role`, `Actor` | `ActivationObjectModel` |

Fold MUST preserve the original source Statements separately from layer-derived view Statements. Grammar induction and grammar recognition MUST be recorded as different activities. Every parser result includes the exact grammar and production versions, source Statement and Occurrence URIs, Kind/nonterminal bindings, derivation identifier, diagnostics, and source repository snapshot/projection watermark.

**Merge** consumes layer-grammar-derived Statements and the typed layer object model as functional stream values. Layer-specific functional transformations, FCA, CPPE, ML, and other configured components operate over these parsed values. The merge pipeline returns an updated immutable object model and its accepted/rejected candidate Statement deltas, diagnostics, and provenance. It does not write directly to the Augmentation Base Model Repository and does not bypass the layer grammar parser. Any newly derived layer Statement MUST be parsed/validated against the same layer grammar version before it is admitted to the returned object model.

**Unfold** converts the merged parser object model back into its represented layer-specific Statements using `toStatements()` / `toNQuads()`. The layer adapter applies the versioned layer-to-Base-Model GPGE export productions and parses the emitted Base Model representation Statements using the Augmentation Base Model grammar. The output is a Base Model N-Quads delta with source identity, derivation, mapping, grammar version, and epistemic status preserved. The Orchestrator validates the delta and applies accepted augmented Statements to `augmentationRepository` in a controlled RDF4J transaction. The resulting Base Model repository change is then visible to all dependent layer views and is published to the messaging pipeline.

Unfold MUST NOT write layer-local `Class`, `Dimension`, or `Interaction` semantics directly into the Base Model as if they were primitive positional roles. It emits Base Model grammar representation Statements that retain explicit links to the layer Statement, layer Occurrences, source Statements, layer grammar, and derivation. The N-Quads graph name continues to be the URI of the concrete ContextOccurrence for each reified Statement. Its `player`, `role`, and `contextStatement` remain explicit RDF properties; the graph name is not the parent player or ContextKind.

## 14.5 Transactions, provenance, and invariants {#14.5-transactions-provenance-and-invariants}

All RDF4J repository writes MUST use explicit transaction boundaries for multi-statement updates. A failed parse, grammar-version mismatch, validation failure, or failed merge/unfold MUST roll back the corresponding transaction or leave a clearly recorded uncommitted candidate delta; it MUST NOT leave a partially materialized authoritative model. Repository connections are scoped to the operation/thread and closed deterministically. Source statement ingestion, layer projection, grammar artifact registration, and Unfold publication MUST be idempotent with respect to stable Statement URIs and source/message identifiers.

The implementation MUST preserve:

- one canonical Augmentation Base Model identity space and its own primitive grammar;
- one RDF4J Repository endpoint for each of the Base Model, Aggregation, Alignment, and Activation models;
- schema/grammar-driven layer views over the Base Model repository, with explicit layer contexts and version bindings;
- N-Quads graph-name semantics: graph name = ContextOccurrence URI; its `player` identifies parent Statement/Kind/Resource (or `root`), its `role` identifies the current Statement's ContextKind, and its `contextStatement` identifies the current Statement;
- typed Statement subclasses and their same-identity typed Occurrence references;
- positional Kind inheritance and Kind Resources as induced-production nonterminals;
- distinct source, grammar-definition, layer-instance, inferred, generated, accepted, and committed Statements;
- transactional updates, provenance, grammar versions, derivation links, and replayable layer-view refresh;
- separation of parsing, grammar induction, functional Merge, Unfold, repository persistence, and external datasource effects.

RDF4J-specific implementation references: [Repository API](https://rdf4j.org/documentation/programming/repository/), [SAIL API](https://rdf4j.org/documentation/reference/sail/), [Repository and SAIL configuration](https://rdf4j.org/documentation/reference/configuration/), and [Rio parsing/writing](https://rdf4j.org/documentation/programming/rio/).
