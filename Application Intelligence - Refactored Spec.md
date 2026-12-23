# **Application Intelligence**

## Semantic Streams Augmentation

2026 Sebastián Samaruga. [https\://sebxama.blogspot.com](https://sebxama.blogspot.com)

This work is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Table of contents

- [Document conventions](#document-conventions)  
- [1\. Purpose and scope](#1.-purpose-and-scope)  
  - [1.1 Purpose](#1.1-purpose)  
  - [1.2 Architectural vision](#1.2-architectural-vision)  
  - [1.3 In scope](#1.3-in-scope)  
  - [1.4 Out of scope unless separately specified](#1.4-out-of-scope-unless-separately-specified)  
  - [1.5 Summary](#1.5-summary)  
  - [1.5.1 Intra- and inter-application use cases](#1.5.1-intra--and-inter-application-use-cases)  
  - [1.5.2 Unified systems facade](#1.5.2-unified-systems-facade)  
  - [1.6 Central architectural principle](#1.6-central-architectural-principle)  
  - [1.7 Architectural flow](#1.7-architectural-flow)  
- [2\. Core concepts and terminology](#2.-core-concepts-and-terminology)  
- [3\. Foundational SPO semantic model](#3.-foundational-spo-semantic-model)  
  - [3.1 Base entities](#3.1-base-entities)  
  - [3.1.1 Base Object Model N-Triples serialization and retrieval](#3.1.1-base-object-model-n-triples-serialization-and-retrieval)  
  - [3.2 Statements](#3.2-statements)  
    - [3.2.1 Statements are hierarchical Resource Occurrences](#3.2.1-statements-are-hierarchical-resource-occurrences)  
    - [3.2.2 Statements as Type Definition patterns](#3.2.2-statements-as-type-definition-patterns)  
    - [3.2.3 Terminal and nonterminal matching semantics](#3.2.3-terminal-and-nonterminal-matching-semantics)  
    - [3.2.4 Root Statements and Kind hierarchy bindings](#3.2.4-root-statements-and-kind-hierarchy-bindings)  
    - [3.2.5 Pattern evaluation contract](#3.2.5-pattern-evaluation-contract)  
  - [3.3 Hierarchical contextual axes and relationship type inference](#3.3-hierarchical-contextual-axes-and-relationship-type-inference)  
    - [3.3.1 Contextual axis hierarchy semantics](#3.3.1-contextual-axis-hierarchy-semantics)  
    - [3.3.2 Relationship type inference](#3.3.2-relationship-type-inference)  
    - [3.3.3 Relationship types and examples](#3.3.3-relationship-types-and-illustrative-examples)  
  - [3.4 Resource and occurrence semantics](#3.4-resource-and-occurrence-semantics)  
  - [3.5 Runtime Kinds, pattern interpretation, and Aggregation](#3.5-runtime-kinds,-pattern-interpretation,-and-aggregation)  
- [4\. Augmentation Pipeline Agents](#4.-augmentation-pipeline-agents)  
  - [4.1 Augmentation Orchestrator Agent](#4.1-augmentation-orchestrator-agent)  
    - [4.1.1 Augmentation Layers Orchestration](#4.1.1-augmentation-layers-orchestration)  
    - [4.1.2 Datasources IO](#4.1.2-datasources-io)  
    - [4.1.3 Service Endpoint Component Behavior Statements IO](#4.1.3-service-endpoint-component-behavior-statements-io)  
  - [4.2 Data Layer Agent](#4.2-data-layer-agent)  
    - [4.2.1 Aggregation](#4.2.1-data-layer-agent-aggregation)  
    - [4.2.2 Alignment](#4.2.2-data-layer-agent-alignment)  
    - [4.2.3 Activation](#4.2.3-data-layer-agent-activation)  
  - [4.3 Information Layer Agent](#4.3-information-layer-agent)  
    - [4.3.1 Aggregation](#4.3.1-information-layer-agent-aggregation)  
    - [4.3.2 Alignment](#4.3.2-information-layer-agent-alignment)  
    - [4.3.3 Activation](#4.3.3-information-layer-agent-activation)  
  - [4.4 Knowledge Layer Agent](#4.4-knowledge-layer-agent)  
    - [4.4.1 Aggregation](#4.4.1-knowledge-layer-agent-aggregation)  
    - [4.4.2 Alignment](#4.4.2-knowledge-layer-agent-alignment)  
    - [4.4.3 Activation](#4.4.3-knowledge-layer-agent-activation)  
  - [4.5 Activation phase and DCI encoding](#4.5-activation-phase-and-dci-encoding)  
  - [4.6 Cross-layer and Occurrence synchronization](#4.6-cross-layer-and-occurrence-synchronization)  
  - [4.7 Shared helper services](#4.7-shared-helper-services)  
    - [4.7.1 Naming](#4.7.1-naming)  
    - [4.7.2 Registry](#4.7.2-registry)  
    - [4.7.3 Index](#4.7.3-index)  
- [5\. Messaging and streaming infrastructure](#5.-messaging-and-streaming-infrastructure)  
  - [5.1 Messaging model](#5.1-messaging-model)  
  - [5.2 Base Model Message Format](#5.2-base-model-message-format)  
  - [5.3 Messaging Pipeline](#5.3-messaging-pipeline)  
- [6\. Merge evidence and inference approaches](#6.-merge-evidence-and-inference-approaches)  
  - [6.1 Statement patterns as declarative merge contracts](#6.1-statement-patterns-as-declarative-merge-contracts)  
    - [6.1.1 Pattern evaluation inputs and outputs](#6.1.1-pattern-evaluation-inputs-and-outputs)  
  - [6.2 FCA component-driven merge evidence](#6.2-fca-component-driven-merge-evidence)  
    - [6.2.1 FCA inputs and outputs](#6.2.1-fca-inputs-and-outputs)  
  - [6.3 CPPE component-driven merge evidence](#6.3-cppe-component-driven-merge-evidence)  
    - [6.3.1 CPPE inputs and outputs](#6.3.1-cppe-inputs-and-outputs)  
  - [6.4 ML component-driven merge evidence](#6.4-ml-component-driven-merge-evidence)  
    - [6.4.1 ML inputs and outputs](#6.4.1-ml-inputs-and-outputs)  
  - [6.5 Layer and evidence collaboration](#6.5-layer-and-evidence-collaboration)  
- [7\. Datasources](#7.-datasources)  
  - [7.1 Datasource adapters](#7.1-datasource-adapters)  
  - [7.2 Simple datasource example](#7.2-simple-datasource-example)  
- [8\. Service Endpoint Component](#8.-service-endpoint-component)  
  - [8.1 Purpose and inputs](#8.1-purpose-and-inputs)  
  - [8.2 Layer service domains and DCI rendering](#8.2-layer-service-domains-and-dci-rendering)  
  - [8.3 Endpoint discovery and illustrative routes](#8.3-endpoint-discovery-and-illustrative-routes)  
  - [8.4 Resource representation and navigation state](#8.4-resource-representation-and-navigation-state)  
  - [8.5 Invocation translation and IO boundary](#8.5-invocation-translation-and-io-boundary)  
  - [8.6 Agent integration and distributed identity](#8.6-agent-integration-and-distributed-identity)  
- [10\. Formal Concept Analysis (FCA) Component](#10.-formal-concept-analysis-\(fca\)-component)  
  - [10.1 Purpose](#10.1-purpose)  
  - [10.2 Complementary formal contexts](#10.2-complementary-formal-contexts)  
  - [10.3 Schema inference workflow](#10.3-schema-inference-workflow)  
  - [10.4 Incremental FCA and safeguards](#10.4-incremental-fca-and-safeguards)  
  - [10.5 Formal context](#10.5-formal-context)  
  - [10.6 Formal concepts](#10.6-formal-concepts)  
  - [10.7 Incremental FCA](#10.7-incremental-fca)  
- [11\. Contextual Prime Product Embeddings (CPPE) Component](#11.-contextual-prime-product-embeddings-\(cppe\)-component)  
  - [11.1 Purpose](#11.1-purpose)  
  - [11.2 Prime identifiers and Resource embeddings](#11.2-prime-identifiers-and-resource-embeddings)  
  - [11.3 Relational Context Vectors and schema archetypes](#11.3-relational-context-vectors-and-schema-archetypes)  
  - [11.4 CPPE operators](#11.4-cppe-operators)  
  - [11.5 Instance checking and subsumption](#11.5-instance-checking-and-subsumption)  
  - [11.6 Property-chain composition](#11.6-property-chain-composition)  
  - [11.7 Graph pipeline algebra and stream actions](#11.7-graph-pipeline-algebra-and-stream-actions)  
  - [11.8 Numerical querying and traversal](#11.8-numerical-querying-and-traversal)  
  - [11.9 Role and constraints](#11.9-role-and-constraints)  
  - [11.10 FCA and CPPE cooperation](#11.10-fca-and-cppe-cooperation)  
- [12\. Machine Learning (ML) Component](#12.-machine-learning-\(ml\)-component)  
  - [12.1 Purpose](#12.1-purpose)  
  - [12.2 Graph-derived features and training evidence](#12.2-graph-derived-features-and-training-evidence)  
  - [12.3 Layer-specific ML responsibilities](#12.3-layer-specific-ml-responsibilities)  
    - [12.3.1 Aggregation — classification](#12.3.1-aggregation-—-classification)  
    - [12.3.2 Alignment — clustering](#12.3.2-alignment-—-clustering)  
    - [12.3.3 Activation — regression](#12.3.3-activation-—-regression)  
  - [12.4 Runtime and implementation option: Apache Spark](#12.4-runtime-and-implementation-option:-apache-spark)  
  - [12.5 Model governance and semantic materialization](#12.5-model-governance-and-semantic-materialization)  
- [13\. Eclipse RDF4J triple store, ontology, and retrieval implementation](#13.-eclipse-rdf4j-triple-store,-ontology,-and-retrieval-implementation)  
  - [13.1 Repository topology and ownership](#13.1-repository-topology-and-ownership)  
  - [13.2 Base Model ontology and layer root schemas](#13.2-base-model-ontology-and-layer-root-schemas)  
  - [13.3 SAIL views, SHACL/ShEx validation, and SPARQL access](#13.3-sail-views,-shacl/shex-validation,-and-sparql-access)  
  - [13.4 N-Triples serialization, Statement retrieval, and phase lifecycle](#13.4-n-triples-serialization,-statement-retrieval,-and-phase-lifecycle)  
  - [13.5 Transactions, provenance, and governing invariants](#13.5-transactions,-provenance,-and-governing-invariants)  
- [14\. Generic Frontend Component](#14.-generic-frontend-component)  
  - [14.1 Purpose](#14.1-purpose)  
  - [14.2 Discovery and form generation](#14.2-discovery-and-form-generation)  
  - [14.3 Layer-specific browseable forms and use cases](#14.3-layer-specific-browseable-forms-and-use-cases)  
  - [14.4 Submission, validation, and result states](#14.4-submission,-validation,-and-result-states)  
  - [14.5 Security, accessibility, and version consistency](#14.5-security,-accessibility,-and-version-consistency)

---

## Document conventions {#document-conventions}

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** express requirement strength. This specification describes a semantic augmentation and execution-exposure layer over existing applications. It does not replace source application databases or establish a second canonical data model. The Base Model is the only shared semantic identity space; layer views, Kind bindings, endpoints, and frontend forms are derived from it.

The word *merge* is retained in Topic 6 only as a general description of evidence synthesis across sources. It is **not** a layer phase. Each layer executes exactly the three named phases **Aggregation**, **Alignment**, and **Activation** through versioned Statement-pattern evaluation.

---

# 1\. Purpose and scope {#1.-purpose-and-scope}

## 1.1 Purpose {#1.1-purpose}

The framework ingests semantic graph data from heterogeneous applications and represents it in one shared **Subject–Predicate–Object (SPO) Base Model**. It derives runtime Kinds, hierarchical Statement patterns, dimensional navigation structures, cross-source correspondences, Knowledge relationships, DCI projections, and layer-specific APIs. Source identity and provenance remain intact throughout ingestion, inference, activation, invocation, and optional write-back.

The Base Model is not a merged CRUD schema. It is a common graph substrate over which three independent semantic layers interpret the same Resources, Occurrences, and Statements.

## 1.2 Architectural vision {#1.2-architectural-vision}

The architecture consists of a canonical Base Model repository, an Augmentation Orchestrator, three independent layer agents, evidence components, a Service Endpoint Component, datasource adapters, and a generic frontend.

The layer signatures are:

- **Data — `(Instance, Attribute, Value)`:** source-level instances, attributes, values, and CRUD-relevant resource structure.  
- **Information — `(Fact, Axis, AxisValue)`:** dimensional Facts, Axes, AxisValues, cross-source correspondences, and hierarchical navigation paths.  
- **Knowledge — `(Relationship, Player, State)`:** relationships, participating Resources or Occurrences, and observed or inferred states.

All three layers are **independent**. None is a mandatory upstream dependency of another. Each layer selects its own Statement stream and runs Aggregation, Alignment, and Activation using its own root and descendant patterns. They share the Base Model repository, stable Resource/Occurrence/Statement identities, and versioned Base Model Message streams. A layer MAY use Statements or derived evidence produced by another layer, but such use MUST be declared as an explicit, versioned dependency rather than assumed by architecture.

The three phases are cross-cutting:

1. `Augmentation::aggregate` classifies Statement Occurrences and computes accepted runtime Kinds.  
2. `Augmentation::align` matches or clusters compatible Resources, Occurrences, patterns, values, and relationships, and materializes only accepted correspondences.  
3. `Augmentation::activate` derives DCI-facing service Statements and Context/navigation metadata from accepted layer results.

Activation emits generic SPO Statements whose three Occurrences are Kind-populated as `(Interaction, Role, Actor)`. This is an Activation/API projection, not the Knowledge root schema.

The **Service Endpoint Component** consumes these activated Statements and renders the Data, Information, and Knowledge service domains. It accepts client or agent invocations and translates them into generic Base Model Statement objects for validation and processing by the Orchestrator. It does not maintain a second semantic model or mutate the repository directly.

## 1.3 In scope {#1.3-in-scope}

- RDF ingestion and datasource adaptation, with N-Triples at serialization boundaries;  
- the Resource, Occurrence, Statement, and runtime Kind model;  
- reified SPO Statements and runtime Subject, Predicate, and Object projections;  
- hierarchical Statements, parent Occurrences, Type Definition Statement patterns, and terminal/nonterminal matching;  
- three independent, pattern-selected layers over one Base Model repository;  
- Aggregation, Alignment, and Activation in each layer;  
- root Resource and root Statement bootstrap definitions, positional base Kinds, and layer Kind hierarchies;  
- FCA, CPPE, and optional ML as evidence-producing components;  
- provenance, truth maintenance, versioning, replay, incremental processing, and messaging;  
- DCI `(Interaction, Role, Actor)` behavior projections and Context/navigation scopes;  
- the Service Endpoint Component, REST-style endpoint discovery, optional MCP bindings, and a generic form-rendering frontend;  
- Eclipse RDF4J persistence, SPARQL retrieval, RDFS/OWL reasoning, and SHACL/ShEx validation.

## 1.4 Out of scope unless separately specified {#1.4-out-of-scope-unless-separately-specified}

- replacing source application databases or requiring every datasource to support write-back;  
- treating a Kind match, similarity score, or hierarchy candidate as permission to merge or overwrite source records;  
- treating Knowledge as a mandatory derivative of Data or Information;  
- defining application behavior solely from a Knowledge relationship or DCI Interaction;  
- treating a rendered Interaction as authorization, execution, or proof of completion;  
- inferring ownership, causality, lifecycle, or destructive composition semantics from co-occurrence alone;  
- prescribing a specific broker, programming language, FCA library, or ML runtime.

## 1.5 Summary {#1.5-summary}

The Base Model schema declares the three root Resource triplets and a root Type Definition Statement for each layer. At runtime, each root Statement's Subject, Predicate, and Object Occurrences are bound to the corresponding layer root Kind instances. Each layer root Kind is an instance of its matching base positional Kind family (`SubjectKind`, `PredicateKind`, or `ObjectKind`) and parents that layer's descendant Kind hierarchy.

| Layer | Root Statement signature | Layer root Kinds | Parent positional Kinds |
| :---- | :---- | :---- | :---- |
| Data | `(bm:Instance, bm:Attribute, bm:Value)` | `InstanceKind`, `AttributeKind`, `ValueKind` | `SubjectKind`, `PredicateKind`, `ObjectKind` |
| Information | `(bm:Fact, bm:Axis, bm:AxisValue)` | `FactKind`, `AxisKind`, `AxisValueKind` | `SubjectKind`, `PredicateKind`, `ObjectKind` |
| Knowledge | `(bm:Relationship, bm:Player, bm:State)` | `RelationshipKind`, `PlayerKind`, `StateKind` | `SubjectKind`, `PredicateKind`, `ObjectKind` |

Kind objects and `Occurrence.role` bindings are runtime values; the persisted definitions are ordinary Base Model Resources, Occurrences, and Statements. The DCI Activation signature `(Interaction, Role, Actor)` is separate from the three layer roots.

## 1.5.1 Intra- and inter-application use cases {#1.5.1-intra--and-inter-application-use-cases}

- **Data:** source records such as `(:developerA, :worksOn, :projectB)` are hydrated as generic SPO Statements and classified against the Data root.  
- **Information:** Facts connect to Axes and AxisValues through separate Statements. Paths such as `Geography → Country → Region → City` or `Calendar → Year → Quarter → Month → Day` support dimensional navigation.  
- **Knowledge:** Statements matching the Relationship/Player/State root support relationship discovery and state characterization. The Knowledge layer can infer from its own source evidence; it may also consume linked Data or Information Statements as optional evidence.  
- **DCI projection:** Activation creates Interactions, Roles, and Actors, while Contexts group related interactions or navigation scopes. DCI is a derived representation, not a separate persisted object model.  
- **Service exposure:** Data offers CRUD-like workflows, Information offers dimensional navigation, and Knowledge offers relationship and participant discovery.  
- **Evidence:** Statement patterns define matching contracts; FCA and CPPE provide structural evidence; optional ML ranks or estimates candidates. None bypasses validation, provenance, or acceptance policy.

## 1.5.2 Unified systems facade {#1.5.2-unified-systems-facade}

The facade is built from the shared SPO Base Model, three independent pattern-selected layer views, the three cross-cutting phases, enriched Base Model Messages, activated DCI Statements, and the Service Endpoint Component. Resource identity remains common across layers. Runtime Kind bindings are computed and exchanged as derived message fields, not stored as a second ontology. Optional MCP servers and distributed identity discovery expose the same governed endpoint contracts to agents.

## 1.6 Central architectural principle {#1.6-central-architectural-principle}

The SPO Base Model is both the semantic substrate and the recursive representation of patterns, productions, recognitions, hierarchies, and derivations. Persisted semantics use only Resource, Occurrence, and Statement entities. Subject, Predicate, and Object projections and Kind bindings are computed at runtime.

Data, Information, and Knowledge are peers over one repository. Their root Statements, pattern versions, and subscriptions define their independent scopes. Cross-layer evidence is allowed through explicit links and shared messages, but the architecture does not impose a processing dependency among the three layers. DCI Contexts, Interactions, Roles, and Actors are Activation/API projections; `(Interaction, Role, Actor)` MUST NOT be mistaken for the Knowledge root signature.

## 1.7 Architectural flow {#1.7-architectural-flow}

1. Datasource adapters provide RDF or other source records with stable source identifiers, dataset identity, timestamps, and versions.  
2. The Orchestrator parses N-Triples through RDF4J Rio, validates the Base Model profile, hydrates generic Resources, Occurrences, and Statements, and commits source assertions transactionally.  
3. The Orchestrator publishes versioned Base Model Messages to the Data, Information, and Knowledge agents. Each independently selects Statements matching its root and descendant patterns.  
4. Each layer executes Aggregation and Alignment, retaining candidate and accepted results separately and recording evidence, pattern versions, and provenance.  
5. Each layer executes Activation and publishes generic DCI `(Interaction, Role, Actor)` Statements plus any Context/navigation metadata needed by its service domain.  
6. The Service Endpoint Component renders layer endpoints and descriptors. The generic frontend may turn those descriptors and activated Statements into browseable forms.  
7. A client invocation is translated into generic Base Model Statement objects and returned to the Orchestrator with correlation, client, and authorization metadata.  
8. The Orchestrator routes the request to the relevant layer phases, validates it, commits accepted changes, publishes new Base Model Messages, and asks a configured datasource adapter to write back only when an explicit policy permits it.

The implementation SHOULD favor immutable semantic values, deterministic transformations for fixed graph and pattern versions, explicit IO effects, provenance-preserving inference, and incremental recomputation.

# 2\. Core concepts and terminology {#2.-core-concepts-and-terminology}

| Term | Meaning |
| :---- | :---- |
| Resource | Identifiable semantic entity, normally addressed by a URI. |
| Occurrence | A Resource participating in a Statement through an SPO position; it may have a parent, containing Statement, and runtime Kind role. |
| Statement | A reified semantic occurrence with exactly Subject, Predicate, and Object Occurrences. A Statement is itself an Occurrence and Resource. |
| SPO | The three positional roles: Subject, Predicate, Object. |
| Kind | A runtime classification/generalization over Occurrences and their shared structural attributes and values; it also acts as a grammar nonterminal. |
| Base positional Kind | `SubjectKind`, `PredicateKind`, or `ObjectKind`, the runtime parent Kind family for a Statement position. |
| Layer root Kind | A layer-specific Kind attached to the root Statement's positional Occurrences and used as the parent for that layer's Kind hierarchy. |
| Raw Statement | A source assertion represented as a reified SPO Statement, possibly without domain Kind bindings. |
| Type Definition Statement (TDS) | An ordinary Statement registered as a reusable pattern for matching, classifying, or constraining other Statements. |
| Terminal | A pattern Occurrence with no runtime Kind; it matches its concrete player Resource by identity or explicit mapping. |
| Nonterminal | A pattern Occurrence with a runtime Kind; it matches the corresponding candidate position's Kind. |
| Hierarchical Statement | A Statement participating in containment, taxonomy, ordering, dependency, state progression, or another parent/child relationship. |
| Contextual Axis | An Information-layer Axis or AxisValue whose Occurrences may participate in a hierarchy used to navigate Facts. |
| Relationship / Player / State | Knowledge-layer root vocabulary for relationship instances, participants, and observed or inferred states. `Player` is distinct from the Base Model `Occurrence.player` property. |
| Aggregation | The phase that matches patterns and assigns supported runtime Kind roles. |
| Alignment | The phase that matches or clusters compatible representations and accepts supported correspondences. |
| Activation | The phase that emits DCI-facing Statements and service/navigation projections. |
| Derivation | A provenance-recorded process producing a classification, correspondence, inferred Statement, or state estimate. |
| DCI Context | An Activation/API grouping and navigation scope; not an SPO position, layer root Resource, or Kind family. |
| DCI Interaction / Role / Actor | Activation vocabulary for an interaction projection, a participation relation, and a participating Resource or agent. |
| Service Endpoint Component | Renders layer-specific endpoints from activated Statements and translates invocations into generic Base Model Statement objects. |

A *layer* is an independent pattern-selected semantic view over the shared Base Model. A *phase* is one of Aggregation, Alignment, or Activation. “Merge” describes evidence synthesis across sources and is not a fourth phase.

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

The former layer-leading Occurrences that classified Statements are now represented by the layer Statement's **Subject** and its inferred `SubjectKind`. There is no fourth Statement position, Base Model Context projection, or Context classification family. Knowledge root Resources are `bm:Relationship`, `bm:Player`, and `bm:State`; their Kinds are computed by the Knowledge layer's own Aggregation phase from its root and descendant patterns. Data and Information evidence may be linked as optional inputs but are not mandatory dependencies. DCI Contexts remain Activation/API grouping scopes only. The DCI projection `(Interaction, Role, Actor)` is emitted by Activation and is not the Knowledge root signature.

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

#### Base Model RDFS ontology schema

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

#### Employee / Employer instance data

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

#### Serialization and retrieval lifecycle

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

A Statement is a reified semantic Occurrence whose Subject, Predicate, and Object positions each reference an Occurrence. A Statement is itself an Occurrence and Resource: it has a stable identity and inherits `player : Resource`, optional `inStatement`, optional `parent`, and runtime `role : Kind` from Occurrence. Its `player` identifies the Resource the Statement is about. A Statement may itself appear as the Subject, Predicate, or Object Occurrence in another Statement and may participate in a hierarchy. These capabilities are independent and may coexist.

Every Statement has exactly three SPO links. There is no fourth Context position. DCI Contexts are Activation/API grouping scopes derived from ordinary Statements, occurrence paths, and DCI bindings.

Serialized RDF triples, semantic Statements, and runtime projections are distinct. One N-Triples record is one RDF triple. A URI-identified semantic Statement is reconstructed from the set of records describing that Statement Resource, including its three SPO Occurrence links. A runtime Statement object is hydrated from those records; its Subject/Predicate/Object projections and Kind bindings are computed after hydration.

### 3.2.1 Statements are hierarchical Resource Occurrences {#3.2.1-statements-are-hierarchical-resource-occurrences}

Because `Statement extends Occurrence extends Resource`, a Statement may be used anywhere a Resource or Occurrence is expected. An Occurrence may identify the Statement as its `player`; a Statement may be nested in another Statement's SPO position; and an Occurrence may point to a Statement through its parent hierarchy. `inStatement` identifies the containing Statement in which an Occurrence participates, while `parent` captures an optional hierarchical relationship. The links have distinct meanings and MUST NOT be conflated.

Hierarchical Statements can represent containment, composition, taxonomic/type membership, Axis parent/child structure, ordering, dependency, state progression, or another declared relationship. The relationship category is a runtime interpretation supported by source predicates, TDS constraints, ontology evidence, and validation—not a serialized Kind role. Distinct Occurrences MUST remain distinct even when they share the same player Resource.

### 3.2.2 Statements as Type Definition patterns {#3.2.2-statements-as-type-definition-patterns}

Any Statement MAY be registered as a **Type Definition Statement (TDS)**. A TDS is not a separate persisted class: it uses the same Resource, Occurrence, and Statement entities as source data. Its SPO Occurrences define a reusable signature; its child Statements may constrain required or optional descendants, cardinality, datatype, value/state, hierarchy, ordering, and permitted mappings. TDSs may themselves form a hierarchy through `parent` and `inStatement` links.

A pattern Occurrence is a terminal when it has no runtime Kind and a nonterminal when it has a runtime Kind. Kind names in a TDS identify runtime signature symbols. The pattern and its version/provenance are persisted as generic Base Model Statements; compiled match state and Kind bindings are runtime values.

### 3.2.3 Terminal and nonterminal matching semantics {#3.2.3-terminal-and-nonterminal-matching-semantics}

The evaluator MUST apply this precedence independently to Subject, Predicate, and Object:

1. **Terminal priority:** if the pattern Occurrence has no Kind, match its `player` Resource by stable identity or an explicit, versioned mapping. Do not reinterpret it as a nonterminal because a possible Kind exists elsewhere.  
2. **Nonterminal matching:** if the pattern Occurrence has a Kind, match that symbol against the corresponding candidate position's runtime Kind, respecting the Kind hierarchy, constraints, and pattern version.  
3. **Evidence status:** return `exact`, `partial`, `no-match`, `ambiguous`, or `invalid`, together with bindings and diagnostics. Partial or ambiguous evidence MUST NOT be promoted to accepted Kind assignments without the owning layer's policy decision.

### 3.2.4 Root Statements and Kind hierarchy bindings {#3.2.4-root-statements-and-kind-hierarchy-bindings}

The Base Model schema registers one root TDS Statement for each layer. Each root Statement has the layer's three bootstrap Resources as the players of its Subject, Predicate, and Object Occurrences. At Aggregation time, those three root Occurrences are role-bound to the corresponding layer root Kind instances. Each layer root Kind is an instance of the base positional Kind for that position and becomes the parent Kind for the layer’s descendant Kind hierarchy:

| Layer | Subject root binding | Predicate root binding | Object root binding |
| :---- | :---- | :---- | :---- |
| Data | `InstanceKind : SubjectKind` | `AttributeKind : PredicateKind` | `ValueKind : ObjectKind` |
| Information | `FactKind : SubjectKind` | `AxisKind : PredicateKind` | `AxisValueKind : ObjectKind` |
| Knowledge | `RelationshipKind : SubjectKind` | `PlayerKind : PredicateKind` | `StateKind : ObjectKind` |

The root Resources and root TDS Statements are persisted as ordinary Base Model entities. Layer root Kind instances are runtime-only, are parented by the positional base Kinds, and MUST NOT be emitted as RDF Kind entities or `bm:role` triples. The notation `InstanceKind : SubjectKind` means “InstanceKind is an instance of the SubjectKind family,” not an RDF subclass declaration.

### 3.2.5 Pattern evaluation contract {#3.2.5-pattern-evaluation-contract}

A pattern evaluation compares SPO position, Occurrence identity, player Resource, any existing Kind, `inStatement`, optional parent hierarchy, descendant TDSs, cardinality, datatype, value/state constraints, source mappings, ontology entailments, and provenance. The result includes matched pattern paths, exact/partial/no-match/ambiguous/invalid status, positional bindings, candidate Kind roles, unsatisfied constraints, evidence references, and a derivation identifier.

Pattern recognition does not itself create or overwrite an assertion. Aggregation accepts supported Kind assignments; Alignment accepts supported correspondences or links; Activation emits DCI projections from accepted layer results. Every accepted result is represented using generic Base Model entities with provenance. Retracted source or pattern evidence triggers recomputation or retraction of dependent results.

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

## 3.5 Runtime Kinds, pattern interpretation, and Aggregation {#3.5-runtime-kinds,-pattern-interpretation,-and-aggregation}

A Kind is a runtime classification abstraction, not an independently persisted Base Model entity. It is computed by evaluating reified Statements and Occurrences against registered TDS patterns. The Base Model persists Resources, Occurrences, and Statements; runtime Kinds and `Occurrence.role` bindings are reconstructed for a particular graph, pattern, and configuration version.

### Three positional Kind projections

`Subject`, `Predicate`, and `Object` are runtime projections over the Occurrences linked by a Statement. Their positional Kind families are:

```
SubjectKind   extends Kind<Subject, Predicate, Object>
PredicateKind extends Kind<Predicate, Subject, Object>
ObjectKind    extends Kind<Object, Predicate, Subject>
```

A SubjectKind groups Subject Occurrences by their shared Predicate structures and corresponding Object values. PredicateKind groups Predicate Occurrences by their Subject/Object participation. ObjectKind groups Object Occurrences by shared Predicate structures and corresponding Subjects. Kinds need not be total or single-valued unless an applicable pattern/shape explicitly requires that.

### Kinds as extensional functional definitions

At runtime a Kind can be queried as an extensional view over matching player Occurrences, shared attribute projections, and corresponding values:

```
KindView = (matching player Occurrences,
            shared attribute projections,
            corresponding value projections)
```

The positional interpretations are `SubjectKind(Subject, Predicate) → Object`, `PredicateKind(Predicate, Subject) → Object`, and `ObjectKind(Object, Predicate) → Subject`. These are runtime classifiers and indexes, not RDF entities or persisted collections.

### Root Resources, root Statements, and layer Kind hierarchies

The Base Model schema declares nine bootstrap root Resources and three root TDS Statements:

| Layer | Root TDS SPO signature | Runtime layer root Kinds | Parent positional Kind |
| :---- | :---- | :---- | :---- |
| Data | `(bm:Instance, bm:Attribute, bm:Value)` | `InstanceKind`, `AttributeKind`, `ValueKind` | `SubjectKind`, `PredicateKind`, `ObjectKind` respectively |
| Information | `(bm:Fact, bm:Axis, bm:AxisValue)` | `FactKind`, `AxisKind`, `AxisValueKind` | `SubjectKind`, `PredicateKind`, `ObjectKind` respectively |
| Knowledge | `(bm:Relationship, bm:Player, bm:State)` | `RelationshipKind`, `PlayerKind`, `StateKind` | `SubjectKind`, `PredicateKind`, `ObjectKind` respectively |

For each root TDS, the three persisted Occurrences point to the three root Resources. During Aggregation, their `role` bindings are populated with the corresponding layer root Kind instances (for example, `InstanceKind`, `AttributeKind`, and `ValueKind`). Each is an instance of its matching base positional Kind (`SubjectKind`, `PredicateKind`, or `ObjectKind`) and is the parent node for descendant layer Kinds. This establishes a common positional Kind system without introducing persisted Kind entities or changing the generic SPO model.

A compact runtime representation is:

```
DataRootStatement
  subject   Occurrence(player=bm:Instance,   role=InstanceKind)
  predicate Occurrence(player=bm:Attribute,  role=AttributeKind)
  object    Occurrence(player=bm:Value,      role=ValueKind)

InformationRootStatement
  subject   Occurrence(player=bm:Fact,       role=FactKind)
  predicate Occurrence(player=bm:Axis,       role=AxisKind)
  object    Occurrence(player=bm:AxisValue,  role=AxisValueKind)

KnowledgeRootStatement
  subject   Occurrence(player=bm:Relationship, role=RelationshipKind)
  predicate Occurrence(player=bm:Player,       role=PlayerKind)
  object    Occurrence(player=bm:State,        role=StateKind)
```

The role values shown are runtime bindings populated during Aggregation, not serialized fields.

### Runtime Kind Aggregation

Each layer's Aggregation phase receives generic Statements, their dependency closure, its root and child TDS versions, and the Base Model version. It MUST:

1. validate the message envelope, Statement identity, SPO links, player Resources, `inStatement` links, parent links, and provenance;  
2. resolve the layer root TDS and bind its three root Occurrences to the corresponding layer root Kind instances (for example, `InstanceKind`, `AttributeKind`, and `ValueKind`), each within the appropriate `SubjectKind`, `PredicateKind`, or `ObjectKind` family;  
3. evaluate terminal/nonterminal matches independently for all three positions;  
4. aggregate compatible Subject, Predicate, and Object Occurrences into supported layer Kinds and descendants;  
5. attach accepted Kind roles to the in-memory Occurrences and update the runtime Kind index;  
6. retain unresolved/ambiguous candidates and diagnostics without assigning arbitrary roles;  
7. return the same generic Statement objects in a versioned Base Model Message with match bindings, accepted/candidate status, evidence, and derivation provenance.

Aggregation MUST NOT rewrite source assertions or create a private layer object model. Runtime roles are recomputable from the same Base Model and pattern versions. Durable discoveries are represented as ordinary Base Model Statements and Occurrences with provenance.

# 4\. Augmentation Pipeline Agents {#4.-augmentation-pipeline-agents}

The Augmentation Pipeline contains one coordinating Orchestrator and three peer layer agents. The Orchestrator owns the shared repository boundary, datasource N-Triples boundary, Base Model Message routing, validation, and commit protocol. Each layer agent independently selects generic Base Model Statements through its root and descendant TDS patterns.

A layer phase is never called “Merge.” Each of the three layers runs the same ordered semantic pattern:

- **Aggregation:** classify matching Occurrences and bind accepted positional/domain Kinds.  
- **Alignment:** match compatible representations and cluster or resolve correspondences; materialize only approved links.  
- **Activation:** produce layer-specific DCI behavior Statements and service/navigation projections.

The phases operate on one shared identity space. No layer persists a specialized Statement class, owns a private canonical graph, or requires another layer to complete its phases.

## 4.1 Augmentation Orchestrator Agent {#4.1-augmentation-orchestrator-agent}

The Orchestrator coordinates datasource adapters, the canonical Base Model repository, the three independent layer agents, and the Service Endpoint Component. It parses and emits N-Triples at external RDF boundaries and exchanges Base Model Messages internally.

The Orchestrator MUST:

1. ingest source snapshots/deltas and retain source identity, source dataset/graph identity as provenance, timestamps, versions, and source offsets where available;  
2. parse N-Triples using RDF4J Rio, validate the Base Model profile, and hydrate generic Resource, Occurrence, and Statement objects;  
3. persist source assertions transactionally without rewriting source identity or collapsing distinct Occurrences;  
4. publish versioned Base Model Messages to each layer agent independently, using root-pattern subscriptions and Resource/Occurrence dependencies to select work;  
5. receive layer results, validate references, pattern versions, provenance, idempotency, and graph-version preconditions;  
6. distinguish candidate outputs from accepted graph changes and commit only after validation and owning-layer policy;  
7. publish committed changes to subscribed layers, the endpoint component, and other subscribers;  
8. serialize N-Triples snapshots/deltas only for configured datasource/export boundaries;  
9. maintain message IDs, idempotency keys, graph versions, derivation records, replay checkpoints, and pattern/schema versions;  
10. support retries, dead-letter routing, backpressure, snapshot/replay, audit events, and observable outcomes.

The Orchestrator is the only component that applies authoritative repository mutations. Layer agents return proposed generic Base Model objects, runtime role bindings, and provenance; receipt of a message is not semantic acceptance.

### 4.1.1 Augmentation Layers Orchestration {#4.1.1-augmentation-layers-orchestration}

Each layer subscribes to the shared Base Model stream and selects Statements against its own root TDS and descendants. The layer subscriptions and processing state are independent. The root definitions are:

| Layer agent | Root signature | Root Kind roles | Main semantic scope |
| :---- | :---- | :---- | :---- |
| Data Layer Agent | `(bm:Instance, bm:Attribute, bm:Value)` | `InstanceKind`, `AttributeKind`, `ValueKind` | Source instances, attributes, and values |
| Information Layer Agent | `(bm:Fact, bm:Axis, bm:AxisValue)` | `FactKind`, `AxisKind`, `AxisValueKind` | Facts, dimensions, values, and paths |
| Knowledge Layer Agent | `(bm:Relationship, bm:Player, bm:State)` | `RelationshipKind`, `PlayerKind`, `StateKind` | Relationships, participants, and states |

The Orchestrator may fan out the same Base Model version to all three agents. A layer can ignore nonmatching Statements, retain partial matches, or use other layer results when a registered dependency explicitly permits it. Knowledge is not scheduled after Data/Information by default; it processes its own stream and may follow explicit evidence links when present.

The common phase contract is:

| Phase | Input | Output |
| :---- | :---- | :---- |
| Aggregation | Raw or previously enriched generic Statements; root/child TDSs; schema and constraints | Match bindings, positional Kind assignments, diagnostics, derivation metadata |
| Alignment | Aggregated Statements; candidate correspondences; source mappings; optional FCA/CPPE/ML evidence | Clusters, equivalence/compatibility/subsumption candidates, accepted correspondence Statements |
| Activation | Accepted layer Statements and runtime Kinds | DCI `(Interaction, Role, Actor)` Statements, Context/navigation scopes, service behavior metadata |

Every phase records its input Base Model version, root/child pattern versions, evidence references, result status, and derivation ID. Phases MUST be idempotent for the same inputs and configuration.

### 4.1.2 Datasources IO {#4.1.2-datasources-io}

Datasource adapters are IO components, not semantic layer owners. They read exports, query endpoints, change streams, or source APIs; normalize records into generic Base Model entities; and optionally consume accepted changes for controlled write-back.

The adapter contract MUST preserve source Resource identifiers where available, source-record identifiers, dataset/graph identity as explicit provenance, timestamps, source versions/offsets, and mapping versions. RDF sources SHOULD use N-Triples or be normalized to the Base Model N-Triples profile. Non-RDF sources MUST be mapped to stable Resource, Occurrence, and Statement identities before publication.

Reads, polling, subscriptions, format conversion, writes, and write-back are explicit IO effects. Pure mapping functions SHOULD perform deterministic normalization; adapter state, checkpoints, source versions, retries, and errors MUST be retained for replay. Write-back is optional and requires a source-specific authorization and transaction boundary.

### 4.1.3 Service Endpoint Component Behavior Statements IO {#4.1.3-service-endpoint-component-behavior-statements-io}

The Orchestrator routes Activation outputs to the Service Endpoint Component as generic Base Model Statements whose SPO Occurrences are Kind-populated as `(Interaction, Role, Actor)`. These are **behavior Statements for service rendering**: they describe available interactions and participation bindings, not proof that a command has been authorized or executed.

The endpoint component MAY publish read-model/descriptor messages for client discovery. When a client submits an invocation, the endpoint translates the request into generic Base Model Resources, Occurrences, and SPO Statements and sends a `service.invocation` Base Model Message to the Orchestrator. The message MUST include the target layer, requested operation, selected Resource/Occurrence URIs, Role/Actor bindings, Context/navigation state when applicable, Base Model version, correlation ID, caller identity, and authorization evidence/reference.

All network IO, authentication, authorization, message publication, repository access, and datasource commands are explicit effects. The endpoint MUST NOT commit semantic changes or perform source write-back directly. It returns a correlation ID and processing status; acceptance and completion are reported only after the Orchestrator and any authorized adapter respond.

## 4.2 Data Layer Agent {#4.2-data-layer-agent}

The Data Layer Agent interprets Statements through the Data root `(bm:Instance, bm:Attribute, bm:Value)`. It operates on generic Base Model objects. The layer vocabulary selects instance/property/value structure; it does not create a separate Data object model.

**Example:** `(:product:42, :price, "19.95"^^xsd:decimal)` is a compact semantic view of a reified Statement. Aggregation may classify the positions as `ProductInstanceKind`, `PriceAttributeKind`, and `CurrencyValueKind`, while retaining the original source Statement and provenance.

### 4.2.1 Data Layer Agent Aggregation {#4.2.1-data-layer-agent-aggregation}

The agent evaluates raw or previously enriched Statements against the Data root TDS and descendants. It classifies Subject Occurrences as Instance Kinds, Predicate Occurrences as Attribute Kinds, and Object Occurrences as Value Kinds. It preserves datatype, units, source cardinality, null/missing status, and the distinction between source values and normalized values. Unsupported, partial, and ambiguous patterns remain candidate evidence.

### 4.2.2 Data Layer Agent Alignment {#4.2.2-data-layer-agent-alignment}

The agent compares entity, attribute, value, unit, and representation structures across sources. It distinguishes identity/equivalence from compatibility, translation, and subsumption. FCA, CPPE, and optional ML may rank candidates. Alignment MUST NOT merge Resource identities solely because labels or values are similar. Accepted correspondences are represented as generic Statements with source links, mapping/rule versions, confidence/evidence, and provenance.

### 4.2.3 Data Layer Agent Activation {#4.2.3-data-layer-agent-activation}

Activation creates Data-facing DCI behavior Statements for resource lookup and CRUD-like workflows. Actors represent participating users, services, or systems; Roles describe their participation in an interaction. The generated behavior metadata is rendered as endpoint operations, but read/write rights, source write-back, and operation completion remain governed independently.

## 4.3 Information Layer Agent {#4.3-information-layer-agent}

The Information Layer Agent interprets Statements through `(bm:Fact, bm:Axis, bm:AxisValue)`. A Fact may connect to multiple dimensions through separate SPO Statements. Axis and AxisValue Occurrences may form parent hierarchies. A single Statement never gains a fourth position for Context.

**Example:** a product-price observation is a Fact associated separately with a Calendar Axis/Day AxisValue and a Geography Axis/City AxisValue. Parent links and explicit hierarchy Statements support paths such as `Day → Month → Quarter → Year` and `City → Region → Country`.

### 4.3.1 Information Layer Agent Aggregation {#4.3.1-information-layer-agent-aggregation}

Aggregation classifies Fact, Axis, and AxisValue positions and detects supported axis/value hierarchy patterns. It validates membership Statements separately from parent/child Statements: a City parent link does not, by itself, prove that a Fact belongs to that City. Units, datatypes, time zones, ordering, missing values, and source observation status are retained.

### 4.3.2 Information Layer Agent Alignment {#4.3.2-information-layer-agent-alignment}

Alignment compares Facts, dimensions, values, temporal and regional representations, units, and hierarchy paths across sources. It preserves the distinction between equal values, convertible units, corresponding dimensions, and equivalent Facts. Path direction and order MUST come from explicit predicates, ordinals, timestamps, or registered patterns—not message or serialization order. Accepted correspondences are materialized as provenance-linked Statements.

### 4.3.3 Information Layer Agent Activation {#4.3.3-information-layer-agent-activation}

Activation emits dimensional-navigation behavior Statements and the Context/Role metadata required to expose Fact paths, Axis selection, AxisValue drill-down, filtering, and comparison. A Context is an API grouping/navigation scope, not a Base Model position. Roles bind the relevant participants to the selected navigation scope.

## 4.4 Knowledge Layer Agent {#4.4-knowledge-layer-agent}

The Knowledge Layer Agent independently interprets the shared Base Model through `(bm:Relationship, bm:Player, bm:State)`. It may use direct source relationship assertions, Knowledge-specific schemas, and explicit links to Statements in other layers. Data and Information evidence are optional inputs, not mandatory upstream requirements. The Knowledge layer does not define a separate behavior-definition grammar; DCI behavior projections are produced during Activation.

**Example:** a source may state `(:employment:17, :participant, :employee:17)` and `(:employment:17, :state, :active)`. The Knowledge root selects the relationship, participant, and state structure. A product-trend Knowledge Statement could also use linked temporal Facts as supporting evidence, provided those links and versions are explicit.

### 4.4.1 Knowledge Layer Agent Aggregation {#4.4.1-knowledge-layer-agent-aggregation}

Aggregation classifies Relationship, Player, and State Occurrences from the Knowledge root and descendant TDSs. It recognizes typed relationships, participant roles, state values, and hierarchical relationship patterns. Candidate states and relationship categories remain distinguished from observed or source-asserted values.

### 4.4.2 Knowledge Layer Agent Alignment {#4.4.2-knowledge-layer-agent-alignment}

Alignment matches relationship schemas, participant representations, state vocabularies, and relationship occurrences across sources. Optional evidence from Data or Information is joined only through explicit Resource/Statement references and recorded version dependencies. FCA, CPPE, and ML may contribute candidate evidence; identity, inverse relations, state equivalence, and directional semantics require explicit rules and acceptance policy.

### 4.4.3 Knowledge Layer Agent Activation {#4.4.3-knowledge-layer-agent-activation}

Activation projects accepted Relationship/Player/State structures into DCI `(Interaction, Role, Actor)` Statements and groups related interactions under Contexts when appropriate. An Interaction is a navigable/service-facing projection of a relationship occurrence, not an independently authored behavior implementation. An estimated state remains an estimate until supported by observation or a governed source event.

## 4.5 Activation phase and DCI encoding {#4.5-activation-phase-and-dci-encoding}

`Augmentation::activate` converts accepted layer results into DCI-facing generic Statements. The output Statement has three SPO Occurrences with the following runtime Kind roles:

```
Activated Statement
  subject   Occurrence(role=InteractionKind)
  predicate Occurrence(role=RoleKind)
  object    Occurrence(role=ActorKind)

DCI signature: (Interaction, Role, Actor)
```

This signature is common Activation output, not a fourth layer root. The Statement remains a generic Base Model Statement; runtime Kind bindings are included in enriched Base Model Messages and are not serialized as Kind triples.

Activation MUST:

1. select the accepted layer Statements and resolve their participating Occurrences and Resources;  
2. derive an Interaction projection matching the layer's service semantics;  
3. derive Role bindings from the accepted participation patterns;  
4. bind Actor projections to participating Resource/Occurrence identities;  
5. derive Context scopes from explicitly linked dimensional paths or relationship groupings where relevant;  
6. retain unresolved or ambiguous projections as candidates; and  
7. publish the activated Statements, dependency closure, Context references, pattern versions, provenance, derivation IDs, and diagnostics.

| Layer | Activated service meaning | DCI use |
| :---- | :---- | :---- |
| Data | Read/create/update/delete or resource workflow interaction | Actors participate in CRUD-like operations under explicit authorization. |
| Information | Fact exploration, dimensional filtering, drill-down, and comparison | Contexts scope the path; Roles describe participation. |
| Knowledge | Relationship and participant discovery/navigation | Interactions expose Relationship Occurrences; Contexts group related projections. |

Activation, rendering, invocation, semantic acceptance, external command authorization, and reported completion are separate states. Activation MUST NOT itself perform an external action.

## 4.6 Cross-layer and Occurrence synchronization {#4.6-cross-layer-and-occurrence-synchronization}

All layers use the same Resource, Occurrence, and Statement identities. `Resource::occurrences` is the inverse index of `Occurrence.player` and joins participation across statements and layers without collapsing Occurrence identities. A shared Resource change is published as a versioned Base Model Message; each subscribed layer determines independently whether its root or descendant patterns are affected.

Accepted Aggregation, Alignment, and Activation results are committed as shared generic Statement resources in the same Base Model repository; agents exchange references to those same identities rather than maintaining private layer copies. Cross-layer synchronization is event- and dependency-driven, not a hard processing sequence. A layer MAY consume another layer's accepted Statements when a registered pattern, mapping, or derivation declares that relationship. The consumer records the exact source Statement URIs, Resource/Occurrence dependencies, producer layer, Base Model version, and pattern/evidence versions. Unlinked layer outputs do not become implicit evidence merely because they share a repository.

On a changed dependency, the owning layer recomputes affected classifications, correspondences, and activation outputs. Retractions and pattern changes invalidate dependent derivations. Reprocessing the same dependency and pattern versions MUST be idempotent. Distinct Occurrences remain distinct even when they share a player Resource.

## 4.7 Shared helper services {#4.7-shared-helper-services}

### 4.7.1 Naming {#4.7.1-naming}

Naming assigns and resolves URI namespaces, stable canonical labels, aliases, and display labels. Labels are presentation aids, not identity assertions. Namespace and alias changes are versioned and provenance-linked.

### 4.7.2 Registry {#4.7.2-registry}

The Registry manages stable Resource, Occurrence, Statement, pattern, layer, and optional prime-ID registrations. It prevents accidental identity collisions and supports URI resolution, version tracking, and provenance lookup. A shared label or reused external identifier MUST NOT silently collapse distinct Resources.

### 4.7.3 Index {#4.7.3-index}

The Index maintains reverse Resource-to-Occurrence lookup, Statement dependencies, root/child pattern membership, runtime Kind membership, hierarchy paths, and optional CPPE signatures. Index entries are derived and rebuildable from the canonical graph plus versioned runtime metadata. An index result is a retrieval aid, not semantic proof.

# 5\. Messaging and streaming infrastructure {#5.-messaging-and-streaming-infrastructure}

## 5.1 Messaging model {#5.1-messaging-model}

The pipeline uses asynchronous publish/subscribe messaging for Base Model events. N-Triples is used at datasource and repository serialization boundaries; internal communication between the Orchestrator, layer agents, and Service Endpoint Component uses Base Model Message envelopes containing generic Resource, Occurrence, and Statement references or objects.

A message identifies the semantic work, selected Statements, their dependency closure, and the Base Model/schema/pattern versions required to reproduce the result. Runtime Kind bindings may be included as derived fields in an enriched message but are never treated as persisted RDF entities. Messages distinguish source assertions, pattern changes, candidate results, accepted changes, retractions, service invocations, and activation outputs.

Delivery acknowledgement is not semantic acceptance. A message may be durably received while its content remains partial, ambiguous, invalid, or rejected by policy.

## 5.2 Base Model Message Format {#5.2-base-model-message-format}

A Base Model Message SHOULD include:

| Field | Meaning |
| :---- | :---- |
| `messageId`, `messageType`, `eventType` | Stable message identity and event semantics (snapshot, delta, layer input/result, retraction, invocation, etc.). |
| `producer`, `consumer`, `targetLayer`, `phase` | Sender, destination, layer, and optional Aggregation/Alignment/Activation phase. |
| `statementIds`, `resourceIds`, `occurrenceIds` | Selected generic entities and dependency closure. |
| `snapshotRef`, `baseModelVersion`, `viewWatermark` | Immutable snapshot/delta reference and graph/view versions. |
| `schemaVersion`, `ontologyVersion`, `rootPatternVersion`, `mappingVersion` | Versions required for deterministic replay. |
| `sourceId`, `sourceVersion`, `eventTime`, `processingTime` | Source and processing lineage. |
| `correlationId`, `causationId`, `idempotencyKey` | Request/result correlation and duplicate suppression. |
| `provenance`, `evidenceRefs`, `derivationId` | Source, pattern, evidence, and inference lineage. |
| `assertionStatus`, `matchStatus`, `diagnostics` | Observed/candidate/inferred/accepted/retracted status, match result, and errors. |
| `runtimeBindings` | Optional runtime Kind/role bindings; never an RDF persistence instruction. |

An illustrative envelope is:

```json
{
  "messageId": "msg-104",
  "messageType": "layer.input",
  "eventType": "statement.delta",
  "producer": "augmentation-orchestrator",
  "consumer": "data-layer-agent",
  "targetLayer": "data",
  "phase": "aggregate",
  "statementIds": ["urn:stmt:employee:alice-employer"],
  "resourceIds": ["urn:resource:employee:alice", "urn:resource:attribute:employer", "urn:resource:employer:acme"],
  "occurrenceIds": ["urn:occ:subject:alice", "urn:occ:predicate:employer", "urn:occ:object:acme"],
  "baseModelVersion": 42,
  "rootPatternVersion": "data-root-v3",
  "schemaVersion": "bm-message-v1",
  "correlationId": "corr-employee-import-17",
  "idempotencyKey": "data-aggregate-42-urn:stmt:employee:alice-employer",
  "assertionStatus": "observed"
}
```

A layer result uses the same generic entity references and adds `matchStatus`, `runtimeBindings`, candidate/accepted changes, evidence references, diagnostics, and the consumed message IDs. Internal messages MUST NOT be mislabeled `application/n-triples`; that media type is reserved for actual N-Triples payloads crossing serialization boundaries.

## 5.3 Messaging Pipeline {#5.3-messaging-pipeline}

The Orchestrator publishes source and accepted changes to all relevant subscribers. Each layer processes the messages independently against its own root patterns. The Orchestrator validates and commits accepted results, then republishes the committed Base Model version. Activation outputs are routed to the Service Endpoint Component. Endpoint invocations return through the same Orchestrator boundary as generic Base Model Statements.

**Simple Augmentation/layer exchange example:**

1. A datasource adapter submits the N-Triples representation of `Alice — employer — Acme` and source provenance. The Orchestrator hydrates the reified Statement and commits Base Model version `42`.  
2. The Orchestrator publishes `msg-104` (above) to the Data Layer Agent. In parallel, it publishes equivalent Base Model Message references to the Information and Knowledge agents; each agent filters by its own root and TDS patterns.  
3. The Data agent returns a layer result with candidate or accepted bindings such as `subject: InstanceKind`, `predicate: AttributeKind`, and `object: ValueKind`, including matched pattern URIs and derivation provenance. The Orchestrator validates and commits accepted metadata/derived Statements as Base Model version `43`.  
4. The Information agent may return `no-match` for this particular Statement, while retaining it as a shared graph resource for other dimensional Facts. The Knowledge agent independently evaluates whether the Statement matches its own Relationship/Player/State patterns; it does not wait for Data or Information.  
5. Each agent continues Alignment and Activation when its own accepted inputs warrant them. Activated DCI Statements are published to the Service Endpoint Component, which refreshes the corresponding layer descriptors and browseable resources.

Logical flow:

```
Datasource Adapter -- N-Triples --> Orchestrator / Base Model Repository
                                      |             |              |
                                      v             v              v
                                  Data Agent   Information Agent  Knowledge Agent
                                      |             |              |
                                      +------ Base Model Results -+
                                                    |
                                      validate / commit / version
                                                    |
                                      activated Statements / DCI
                                                    v
                                       Service Endpoint Component
                                                    ^
                           generic invocation Statements / Base Model Message
                                                    |
                                             UI / Client / Agent
```

The broker implementation MUST define delivery guarantees, partitioning/order where needed, idempotency, retry/dead-letter handling, backpressure, snapshot/replay, and observability. At-least-once delivery is acceptable when consumers are idempotent. Exactly-once effects require explicit transaction/deduplication mechanisms and MUST NOT be assumed from the broker alone. Repository changes MUST commit before accepted-result messages are published.

# 6\. Merge evidence and inference approaches {#6.-merge-evidence-and-inference-approaches}

In this topic, *merge* means evidence synthesis across heterogeneous sources. It is not an executable phase or a layer agent responsibility. Pattern evaluation is performed inside the three layer phases: Aggregation uses classification evidence, Alignment uses correspondence evidence, and Activation uses accepted results to create DCI/service projections. Statement patterns are the declarative contracts; FCA, CPPE, and ML supply evidence to those contracts.

## 6.1 Statement patterns as declarative merge contracts {#6.1-statement-patterns-as-declarative-merge-contracts}

A layer root Statement and its hierarchical child TDSs define relevant SPO positions, terminal Resource anchors, Kind nonterminals, required descendants, cardinalities, datatypes, hierarchy semantics, and constraints. The same pattern language is used by Data, Information, and Knowledge agents over generic Base Model Statements. Patterns are versioned Base Model data, not executable transformation objects or a second schema model.

Pattern evaluation does not independently commit a change. Aggregation accepts supported Kind bindings; Alignment accepts supported correspondences and link materialization; Activation emits DCI Interaction/Role/Actor projections from accepted layer results. The Orchestrator remains responsible for authoritative validation and commit.

### 6.1.1 Pattern evaluation inputs and outputs {#6.1.1-pattern-evaluation-inputs-and-outputs}

**Inputs:** generic Statement/Occurrence objects; root Resource and root TDS; child TDS hierarchy; explicit SPO, `player`, `inStatement`, and `parent` links; graph and pattern versions; RDFS/OWL axioms; SHACL/ShEx constraints; mappings; provenance; and optional FCA/CPPE/ML evidence.

**Outputs:** exact/partial/no-match/ambiguous/invalid status; matched pattern paths; terminal/nonterminal bindings; candidate and accepted positional Kinds; unresolved constraints; candidate relationship types or correspondences; proposed derived Statements; diagnostics; evidence references; and derivation metadata. The owning phase and layer policy determine what is accepted.

## 6.2 FCA component-driven merge evidence {#6.2-fca-component-driven-merge-evidence}

FCA constructs incidence contexts from Resource and Occurrence evidence and discovers shared attributes, formal concepts, candidate Kinds, and schema relationships. It supports Aggregation through type/state discovery and Alignment through schema correspondence and attribute implications. A formal concept is evidence for a candidate Kind or TDS, not proof of identity or business meaning.

### 6.2.1 FCA inputs and outputs {#6.2.1-fca-inputs-and-outputs}

Inputs include selected Subject/Predicate/Object projections, Occurrences, Kind signatures, hierarchy membership, and the selected FCA perspective. Outputs include incidence relations, extents/intents, concept lattices, candidate generalizations/specializations, attribute implications, and provenance to source Statements. Accepted concepts are represented as generic TDS Statements after validation.

## 6.3 CPPE component-driven merge evidence {#6.3-cppe-component-driven-merge-evidence}

CPPE assigns deterministic prime identifiers to Resources and calculates contextual signatures for selected Occurrences and hierarchies. It is an index and candidate-selection mechanism for containment checks, commonality, contextual similarity, and role/axis comparison. It does not prove equivalence, causation, or correctness.

### 6.3.1 CPPE inputs and outputs {#6.3.1-cppe-inputs-and-outputs}

Inputs include stable Resource URIs, Registry/Index prime IDs, runtime Kind bindings, hierarchical Statements, and optional FCA projections. Outputs include prime assignments, cached embeddings, candidate containment/intersection results, and comparison evidence. Each result MUST be explainable through source Statements and Occurrences and validated by the owning phase before affecting accepted model state.

## 6.4 ML component-driven merge evidence {#6.4-ml-component-driven-merge-evidence}

ML estimates classifications, correspondences, relationship types, and state values from graph-derived features. It complements Statement patterns, FCA, and CPPE; it does not replace them or make predictions authoritative. Each layer can be scored independently; cross-layer features are optional, explicit joins.

### 6.4.1 ML inputs and outputs {#6.4.1-ml-inputs-and-outputs}

Inputs include positional Kind candidates, Resource/Occurrence features, parent paths, TDS versions, state history, optional dimensional facts, FCA concepts, CPPE signatures, and approved labels. Outputs include predicted Kind labels, cluster membership, correspondence scores, regression estimates, confidence/uncertainty, calibration metadata, and model provenance. Predictions remain candidates until the layer patterns, validation constraints, and acceptance policy approve them.

## 6.5 Layer and evidence collaboration {#6.5-layer-and-evidence-collaboration}

| Layer | Aggregation evidence | Alignment evidence | Activation evidence | Optional cross-layer collaboration |
| :---- | :---- | :---- | :---- | :---- |
| Data | Instance/Attribute/Value structures and shared positional patterns | Entity, attribute, unit, and value correspondences | CRUD/workflow participants and Data Actors | May consume explicitly linked Facts or Knowledge relationships; not required. |
| Information | Fact/Axis/AxisValue patterns and dimensional hierarchy | Facts, axes, units, time, geography, and path correspondences | Dimensional Contexts, Roles, and navigation Interactions | May link Data observations or Knowledge states with explicit provenance. |
| Knowledge | Relationship/Player/State patterns and participation structures | Relationship, participant, state, and inverse/directional correspondences | Relationship Occurrence Interactions and Context groupings | May consume linked Data/Information evidence; remains independently executable. |

All evidence must retain source Statement URIs, graph versions, pattern versions, method/model versions, and derivation IDs. No layer changes source assertions or creates identity solely from a similarity score.

# 7\. Datasources {#7.-datasources}

## 7.1 Datasource adapters {#7.1-datasource-adapters}

Datasource adapters are publish/subscribe IO components at the system boundary. They ingest exports, query endpoints, change streams, or application APIs and normalize records into generic Base Model Resources, Occurrences, and Statements. They may consume accepted updates for controlled synchronization, but write-back is optional.

Adapters SHOULD support RDF triples, SPARQL endpoints, and common tabular/structured formats through mappings such as R2RML/RML, D2RQ, Apache Any23, or Apache UIMA where appropriate. Each adapter MUST preserve source identifiers, source-record identity, dataset/graph identity as explicit provenance, timestamps, source versions/offsets, and mapping version. If the source uses named graphs, graph identity is represented as provenance because canonical N-Triples has no graph-name term.

Reads, writes, polling, subscriptions, parsing, mapping, and write-back are explicit IO effects. Pure normalization functions SHOULD map a fixed source record/version to deterministic Base Model identities. Adapter checkpoints, failures, retries, and source offsets MUST be persisted for replay. A candidate or inferred Statement is never permission to update a source system.

## 7.2 Simple datasource example {#7.2-simple-datasource-example}

Assume an HR source exports:

```
employee_id,employer_id,office_city
E-17,ACME,Paris
```

The adapter maps the row to stable Resources for employee `E-17`, employer `ACME`, and city `Paris`; creates Occurrences for each participation; and emits generic reified Statements. In compact semantic notation (each tuple expands to a Base Model Statement with three Occurrence links):

```
(:employee:E-17, :employer, :employer:ACME)
(:employee:E-17, :officeCity, :city:Paris)
```

The Data layer may classify the employee/employer attributes and values. The Information layer may independently classify the city as a Geography AxisValue or leave it unmatched until supporting patterns arrive. The Knowledge layer may independently process explicit employment relationship/state records if supplied. All layers reference the same Resource and Occurrence identities; any cross-layer conclusion must retain explicit evidence links.

# 8\. Service Endpoint Component {#8.-service-endpoint-component}

## 8.1 Purpose and inputs {#8.1-purpose-and-inputs}

The Service Endpoint Component is the unified API facade between activated semantic Statements and UI/client/agent consumers. It combines the earlier Service Endpoint and API facade responsibilities in one component. It consumes layer-specific activated Base Model Messages, including Kind-populated `(Interaction, Role, Actor)` Statements, Context/navigation metadata, root/child TDS references, current Base Model versions, and provenance.

It does not define a second API ontology. It renders endpoints from each layer's active patterns and accepted results, exposes representations and operation descriptors, and translates invocations back into generic Base Model Statement objects for the Augmentation Orchestrator.

## 8.2 Layer service domains and DCI rendering {#8.2-layer-service-domains-and-dci-rendering}

| Layer | Semantic input | Rendered API behavior | DCI projection |
| :---- | :---- | :---- | :---- |
| Data | `(Instance, Attribute, Value)` Statements and Kinds | Resource lookup, create/read/update/delete workflows, and resource relationships | Actors participate in CRUD/workflow Interactions through declared Roles. |
| Information | `(Fact, Axis, AxisValue)` Statements, Axis/AxisValue parent paths, and Kinds | Fact lookup, dimensional filtering, path traversal, drill-down, and comparison | Contexts scope navigation; Roles bind participants to path operations. |
| Knowledge | `(Relationship, Player, State)` Statements and Kinds | Relationship Occurrence discovery, participant browsing, state inspection, and relationship navigation | Interactions expose accepted Relationship Occurrences and are grouped by Contexts where applicable. |

An activated DCI Statement is a service-facing behavior description/projection. It is not an authorization grant or proof of execution. The component MUST distinguish a rendered representation, submitted invocation, accepted Base Model change, authorized external command, and reported completion.

## 8.3 Endpoint discovery and illustrative routes {#8.3-endpoint-discovery-and-illustrative-routes}

A common descriptor endpoint MAY expose available operations and representation schemas:

```
GET /api/services
GET /api/services/{layer}/descriptor?baseModelVersion={version}
GET /api/services/{layer}/render?baseModelVersion={version}
```

The descriptor SHOULD identify the layer, Base Model version, activated Statement URIs, root/child pattern versions, SPO Occurrences and Kind roles, DCI projection references, Context/navigation scopes, field datatypes/cardinality, available operations, unresolved candidates, and provenance links.

Illustrative layer routes are:

```
# Data
GET    /api/services/data/resources/{resource}
POST   /api/services/data/resources
PATCH  /api/services/data/resources/{resource}
DELETE /api/services/data/resources/{resource}
POST   /api/services/data/resources/{resource}/workflows/{operation}

# Information
GET  /api/services/information/facts/{fact}
GET  /api/services/information/facts/{fact}/paths
GET  /api/services/information/axes/{axis}/values/{value}/children
POST /api/services/information/navigation

# Knowledge
GET /api/services/knowledge/relationships/{relationship}/occurrences
GET /api/services/knowledge/contexts/{context}/interactions
GET /api/services/knowledge/relationships/{relationship}/participants

# Shared invocation
POST /api/services/{layer}/invocations
```

These routes illustrate service families and are not a mandated wire protocol. A production deployment MUST specify the exact schemas, media types, pagination, error model, authentication, authorization, idempotency, and concurrency/version behavior.

## 8.4 Resource representation and navigation state {#8.4-resource-representation-and-navigation-state}

A representation SHOULD include stable Resource and Statement URIs, representation and Base Model versions, available child/related Resources, runtime Kind metadata, activated Interactions/Roles/Actors, Context/path state, and source/derivation provenance. Information navigation exposes explicit Axis and AxisValue path links; path order MUST derive from semantic predicates, ordinals, or timestamps, not response order. Navigation/session state remains explicit and separate from authoritative Base Model state.

## 8.5 Invocation translation and IO boundary {#8.5-invocation-translation-and-io-boundary}

The invocation path is:

```
Activated layer Statements
  -> Service Endpoint Component renders descriptors and resources
  -> UI / client / agent submits an invocation
  -> endpoint validates request shape and translates it to generic Base Model Statements
  -> Base Model Message is published to the Augmentation Orchestrator
  -> owning layer runs Aggregation / Alignment / Activation as applicable
  -> Orchestrator validates, commits, versions, and republishes accepted changes
  -> endpoint refreshes the representation and reports status
```

Each invocation MUST carry a correlation ID, caller/client identity, requested operation, target layer, target Resource/Occurrence URIs, Role/Actor bindings, explicit Context/navigation state where relevant, Base Model version, idempotency key, and authorization evidence/reference. The endpoint MUST reject stale or malformed requests according to the deployment's concurrency contract and MUST NOT claim success before the Orchestrator reports acceptance or an authorized adapter reports external completion.

Representation parsing, descriptor generation, and request-to-Statement mapping SHOULD be pure transformations. Network calls, authentication/authorization, message publication, repository updates, and datasource write-back are explicit IO effects. The endpoint MUST NOT write directly to the canonical repository or mutate a source application outside its authorized adapter boundary.

## 8.6 Agent integration and distributed identity {#8.6-agent-integration-and-distributed-identity}

The framework MAY expose Resource discovery, dimensional navigation, Knowledge relationship browsing, provenance inspection, and governed invocations through Model Context Protocol (MCP) servers. Tool descriptions MUST communicate input requirements, side effects, authorization boundaries, translation into Base Model Statements, and result semantics. External agents MUST use the Service Endpoint Component and MUST NOT bypass Activation, Orchestrator validation, or invocation policy.

The framework MAY use W3C Decentralized Identifiers (DIDs) and DID Documents for cross-boundary identity and endpoint discovery. DID resolution, key ownership, and endpoint trust policies MUST be explicit. DIDs complement rather than replace Base Model Resource identity and provenance.

# 10\. Formal Concept Analysis (FCA) Component {#10.-formal-concept-analysis-(fca)-component}

## 10.1 Purpose {#10.1-purpose}

FCA is an inference technique for discovering shared attributes, formal concepts, Kinds, and relational schemas from observed Base Model structures. It operates over incidence relations derived from reified Statements.

FCA is integrated into Type Definition Statement candidate discovery and the Aggregation and Alignment phases to discover common semantic structures and generalizations. It operates over generic deserialized Base Model Statement/Occurrence values as well as the Base Model graph: generic Base Model `Statement` objects supply layer-specific SPO Occurrence views without flattening away their Base Model identities or production bindings.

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

The schema workflow also supports grammar induction: recurring FCA concepts may propose nonterminal Kinds, generalized or specialized productions, shared attributes, schema correspondences, and missing constraints. An accepted proposal is materialized as an ordinary hierarchical Type Definition Statement, linked to its incidence evidence and source snapshot. FCA does not overwrite source Statements or independently commit a graph change; it contributes evidence to the owning layer phase.

## 10.7 Incremental FCA {#10.7-incremental-fca}

The implementation should update affected incidence relationships and concepts incrementally as new Statements arrive.

# 11\. Contextual Prime Product Embeddings (CPPE) Component {#11.-contextual-prime-product-embeddings-(cppe)-component}

## 11.1 Purpose {#11.1-purpose}

CPPE is a deterministic numerical indexing and comparison proposal based on assigning prime identifiers to Resources and calculating products that encode selected occurrence contexts. It supports candidate filtering and contextual comparison during Aggregation, Alignment, Activation, Kind resolution, and grammar recognition. It is an auxiliary index over the semantic graph, not a replacement for the graph, FCA, or matching against the declared Statement patterns.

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

The CPPE proposal defines a composition operator for a property chain such as:

\[ (:Developer)-\[:worksOn\]-\>(:Project),\\triple (:Project)-\[:usesLanguage\]-\>(:Language) \\Rightarrow (:Developer)-\[:knowsLanguage\]-\>(:Language) \]

For two RCVs, the proposed operator is:

\[ compose(RCV\_1,RCV\_2) \]

with components stated as:

\[ \\begin{aligned} S\_{inferred} &= RCV\_1.s\\times RCV\_2.o\\ O\_{inferred} &= RCV\_1.s\\times RCV\_2.o\\ P\_{inferred} &= RCV\_1.p\\times RCV\_2.p \\end{aligned} \]

The CPPE proposal specifies the same product for (S\_{inferred}) and (O\_{inferred}). It is retained here rather than silently changed; this equality is a design point that MUST be reviewed and validated before implementation.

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

The CPPE proposal defines a transition signature as:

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

Neither FCA nor CPPE independently commits a semantic graph change. FCA discovers concept structure from incidence data; CPPE provides deterministic contextual signatures and candidate filtering. A combined result MUST preserve which evidence came from FCA, CPPE, exact graph matching, ontology axioms, or probabilistic models.

**Layer contribution:** Aggregation uses prime identifiers and contextual signatures to index candidate type / state patterns; Alignment uses Contains, Intersection, Axis Shift, and ratio comparison to prioritize ontology and dimensional matches; Activation uses Composition and transition signatures to find candidate role / state-flow patterns. In every case, hierarchical Statements remain the explanation and semantic record, while CPPE remains an auxiliary index.

# 12\. Machine Learning (ML) Component {#12.-machine-learning-(ml)-component}

The ML component provides optional statistical inference for the Data, Information, and Knowledge views. It consumes graph-derived features and produces scored candidate classifications, clusters, correspondences, hierarchy types, and state estimates. Knowledge predictions are produced from the Knowledge layer’s own graph features. Data and Information features MAY be joined as optional shared evidence when explicitly referenced; no layer is a mandatory upstream dependency of another. The component is advisory: Statement-pattern matching, validation, provenance rules, and acceptance policy determine whether a prediction is materialized.

## 12.1 Purpose {#12.1-purpose}

ML complements deterministic Statement patterns, FCA, and CPPE processing where the evidence is incomplete, noisy, probabilistic, or too large for exhaustive rule-based comparison. It MUST expose the model, feature, training-data, and inference versions used for each prediction. An ML result MUST NOT be treated as an observed fact or proof of identity, causality, or authorization.

## 12.2 Graph-derived features and training evidence {#12.2-graph-derived-features-and-training-evidence}

Feature extraction MAY use Resource and Occurrence properties; the typed SPO links of generic Base Model `Statement` objects; their positional runtime Kind classifications; Statement pattern definitions and type/state hierarchies; hierarchical parent links and SubjectKinds; shared parent Statement occurrence collections; explicit ordering and parent/child navigation (PCN) history; dimensional Facts, Axes, and Values; FCA concept memberships; CPPE contextual signatures; source quality and provenance; and previously validated outcomes. Every feature set MUST retain the source Statement URI, domain-view identifier, root/child pattern version, and exact Occurrence/Kind bindings from which it was derived.

Training labels MUST be traceable to an approved source, reviewed outcome, or validated derivation. Predicted values, unverified candidates, and derived data MUST NOT silently become ground-truth labels. Training and evaluation splits SHOULD account for source, entity, and time boundaries to reduce leakage. Sensitive source attributes MUST be governed by the applicable data policy and SHOULD be excluded unless their use is explicitly authorized.

## 12.3 Layer-specific ML responsibilities {#12.3-layer-specific-ml-responsibilities}

### 12.3.1 Aggregation — classification {#12.3.1-aggregation-—-classification}

Classification models propose SubjectKind, PredicateKind, ObjectKind, layer-specific type Kinds, and state Kinds from observed Occurrence patterns, attributes, values, and hierarchy evidence. The Statement patterns match each candidate against the active hierarchical pattern-definition Type Definition Statements; `Augmentation::aggregate` decides whether a supported Kind grouping is accepted. The output may enrich candidate Kind resolution; it does not rewrite the source assertion.

### 12.3.2 Alignment — clustering {#12.3.2-alignment-—-clustering}

Clustering models group candidate-equivalent Resources, Kinds, schemas, and dimensional structures across sources. They may propose ontology matches, links, completion candidates, and dimensional order groupings. Each candidate is evaluated against the relevant Fact and Axis hierarchies: explicit Fact-to-Axis SPO Statements identify dimensional scope, while runtime PredicateKind and ObjectKind roles identify Axis and AxisValue participation. Where configured and provenance-linked, Information paths MAY be shared as additional evidence for Knowledge Relationship / Player / State alignment; Knowledge alignment remains independently executable. Cluster membership is not identity; identity consolidation requires an explicit resolution policy and supporting evidence.

### 12.3.3 Activation — regression {#12.3.3-activation-—-regression}

Regression models may estimate state values or transition likelihoods from the layer’s own observations, dimensional paths, relationship/state history, and PCN evidence; shared evidence from other layers is optional and explicitly versioned. Any n-ary composition is represented by multiple linked SPO Statements rather than an additional positional slot. Predictions may contribute candidate State classifications or DCI projection evidence, but the Knowledge layer remains an inferred Relationship / Player / State view. An estimate remains a prediction until validated; it MUST NOT be represented as an executed operation or committed state change without execution evidence and authorization.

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

The schema package MUST also persist one root Type Definition Statement per layer. Each root Statement is an ordinary `bm:Statement` with three Occurrences whose `bm:player` values point to the corresponding root Resources. For example, the Data root is structurally:

```
Statement <urn:bm:pattern:root:data>
  subject   Occurrence <urn:bm:occurrence:root:data:subject>   player <urn:bm:Instance>
  predicate Occurrence <urn:bm:occurrence:root:data:predicate> player <urn:bm:Attribute>
  object    Occurrence <urn:bm:occurrence:root:data:object>    player <urn:bm:Value>
```

The Information and Knowledge root Statements use the same reification with `bm:Fact`/`bm:Axis`/`bm:AxisValue` and `bm:Relationship`/`bm:Player`/`bm:State`, respectively. These root Statements and Occurrences are serialized as normal Base Model entities. During Aggregation their three Occurrences are role-bound to the corresponding layer root Kind instances (`InstanceKind`/`AttributeKind`/`ValueKind`, `FactKind`/`AxisKind`/`AxisValueKind`, or `RelationshipKind`/`PlayerKind`/`StateKind`); each root Kind belongs to its matching `SubjectKind`, `PredicateKind`, or `ObjectKind` family.

| Layer | Subject root Resource | Predicate root Resource | Object root Resource | Inferred runtime Kind roles |
| :---- | :---- | :---- | :---- | :---- |
| Data | `bm:Instance` | `bm:Attribute` | `bm:Value` | `InstanceKind`, `AttributeKind`, `ValueKind` |
| Information | `bm:Fact` | `bm:Axis` | `bm:AxisValue` | `FactKind`, `AxisKind`, `AxisValueKind` |
| Knowledge | `bm:Relationship` | `bm:Player` | `bm:State` | `RelationshipKind`, `PlayerKind`, `StateKind` |

The root Resources seed Type Definition Statement matching. During Aggregation, the relevant layer computes the SubjectKind, PredicateKind, and ObjectKind classifications over the actual Occurrences in its stream. Knowledge Aggregation evaluates the Knowledge root Statement patterns over the shared Base Model. It MAY use linked Data or Information Statements as evidence, but neither layer is a mandatory upstream dependency. Activation separately emits DCI `(Interaction, Role, Actor)` Statement objects for service rendering.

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

## 13.4 N-Triples serialization, Statement retrieval, and phase lifecycle {#13.4-n-triples-serialization,-statement-retrieval,-and-phase-lifecycle}

**Datasource ingress.** RDF4J Rio reads the datasource N-Triples input and returns triple records. The Orchestrator validates the three-term SPO serialization profile, stable URI identity, namespace/version metadata, and source provenance before storing the records transactionally in `augmentationRepository`. Dataset graph identity supplied by an RDF dataset source is preserved as explicit provenance metadata, not as a fourth N-Triples term.

**Base Model hydration and retrieval.** The deserializer groups triple records by URI-identified semantic Statement Resources, resolves SPO Occurrences, player Resources, `inStatement` and parent links, and provenance, and hydrates generic `BaseModelObjectModel` instances. It does not retrieve runtime Kind classifications because none are persisted. Runtime Kind roles are computed later by layer Aggregation; the deserializer MUST NOT guess a domain Kind or create a missing link. Retrieval through SPARQL/RepositoryConnection returns the same generic Base Model objects after the required URI links have been resolved.

**Layer selection and phase execution.** The Data and Information agents receive generic Statement streams selected by their bootstrap root Resource triplets; the Knowledge agent independently selects Statements matching its `(Relationship, Player, State)` root triplet from the shared Base Model; optional evidence links to Data or Information remain explicit dependencies only for the derivations that use them. The services may also inspect raw source Statements and Statements previously evaluated by Aggregation. Each layer runs the three semantic phases `Augmentation::aggregate`, `Augmentation::align`, and `Augmentation::activate` through Statement-pattern matching over its selected data and declared Resource/Occurrence dependencies. There is no separate Merge phase. FCA, CPPE, ML, RDFS/OWL entailments, SPARQL rules, and SHACL/ShEx constraints contribute evidence or validation; the phase's acceptance policy determines which result is materialized.

**Accepted serialization and publication.** An accepted change is represented using ordinary Base Model Statements and Occurrences with provenance. Runtime Kind results and Occurrence role bindings are included in enriched internal Base Model Messages but are not serialized as links or entities. The Orchestrator serializes the updated Base Model through the deterministic N-Triples profile, validates the candidate dataset, applies it in a Repository transaction, and publishes versioned Base Model Messages to dependent layer agents and N-Triples deltas to datasource/export adapters. Layers do not own N-Triples serialization or a second object model.

Round-trip equivalence requires stable semantic Statement, Resource, and Occurrence URIs; preserved literal datatypes; preserved parent/`inStatement` hierarchy links; and preserved status/provenance. Runtime Kind classifications are recomputed from the persisted graph and the same pattern versions. Record ordering MUST NOT encode semantics. A layer root triplet (`Data`, `Information`, or `Knowledge`) MUST NOT replace the Base Model SPO projections; its bootstrap Resources and pattern Statements remain linked semantic data within the common graph.

## 13.5 Transactions, provenance, and governing invariants {#13.5-transactions,-provenance,-and-governing-invariants}

All RDF4J repository writes MUST use explicit transaction boundaries for multi-statement updates. A failed parse, shape validation, ontology/pattern version check, phase processing, or serialization MUST roll back the authoritative transaction or leave a clearly marked uncommitted candidate delta. Repository connections are scoped to the operation/thread and closed deterministically. Source ingestion, pattern registration, inference-candidate storage, accepted derived Statement publication, and downstream message delivery MUST be idempotent with respect to stable Statement URIs and source/message identifiers.

The implementation MUST preserve:

- one canonical Base Model identity space containing only persisted Resource / Occurrence / Statement entities, with runtime Kind and SPO projections derived from it;  
- Data, Information, and Knowledge as pattern-selected instance-data views, not specialized semantic object models;  
- layer root and child Type Definition Statements as versioned Base Model data, with Kind names serving only as runtime signature labels;  
- N-Triples serialization semantics: exactly three RDF terms per record and no graph-name term; source graph identity, if needed, is explicit provenance metadata;  
- no serialized role-Kind bindings; runtime Kind classifications remain absent, ambiguous, or computed according to the evidence available;  
- same-player Resource identity across multiple independent Occurrences and layer views;  
- explicit parent-link Occurrences for hierarchy, with relationship categories computed as runtime Kinds;  
- separation of source, pattern-definition, inferred, candidate, accepted, retracted, and committed Statements;  
- RDFS/OWL schema inference, SHACL/ShEx validation, SPARQL retrieval, Statement-pattern matching, and Augmentation phases as distinct responsibilities;  
- transactional updates, provenance, pattern/ontology versions, derivation links, and replayable message delivery;  
- datasource N-Triples serialization at the Orchestrator boundary and Base Model Message streams between the Orchestrator and layer agents.

RDF4J implementation references: [Repository API](https://rdf4j.org/documentation/programming/repository/), [SAIL API](https://rdf4j.org/documentation/reference/sail/), [Repository and SAIL configuration](https://rdf4j.org/documentation/reference/configuration/), and [Rio parsing/writing](https://rdf4j.org/documentation/programming/rio/).

# 14\. Generic Frontend Component {#14.-generic-frontend-component}

## 14.1 Purpose {#14.1-purpose}

The Generic Frontend Component renders browseable forms and navigation from the Service Endpoint Component's layer descriptors and activated Base Model Statements. It is metadata-driven: it MUST NOT hard-code source-specific schemas or depend on a separate frontend ontology. It discovers the available layer APIs, representations, DCI Interactions, Roles, Actors, Contexts, field constraints, and links, then renders controls appropriate to the declared semantics.

## 14.2 Discovery and form generation {#14.2-discovery-and-form-generation}

At startup or on refresh, the frontend requests `/api/services` and the relevant `/api/services/{layer}/descriptor`. It uses the descriptor's Base Model version and pattern/schema versions to generate browseable navigation and forms. A form field is bound to a Resource/Occurrence/Statement reference and MUST retain its semantic identity, datatype, cardinality, validation rules, provenance, and applicable Role/Actor participation.

The renderer SHOULD support labels and URI links, text/number/date/boolean/enum controls, multi-value fields, relationship pickers, hierarchical selectors, read-only evidence panels, pagination, filtering, and explicit navigation paths. Missing metadata is shown as unresolved or read-only rather than guessed from labels.

## 14.3 Layer-specific browseable forms and use cases {#14.3-layer-specific-browseable-forms-and-use-cases}

| Layer | Browseable form | Example use case |
| :---- | :---- | :---- |
| Data | Resource list/detail forms; create/edit forms generated from Instance/Attribute/Value Kinds; operation controls shown only when the activated DCI descriptor exposes them | Browse employees, inspect employer attributes, submit an authorized employee update. |
| Information | Fact explorer; Axis/AxisValue tree selectors; dimension filters; breadcrumb/path navigation; comparison views | Select a product-price Fact, drill by Geography and Calendar, compare regions or periods. |
| Knowledge | Relationship browser; participant/Actor panels; State inspection; Context-filtered Interaction lists; provenance/evidence drill-down | Browse employment relationships, inspect participants and active/inactive state evidence. |

The UI MUST label Knowledge predictions and inferred states as such. A relationship browse form MUST NOT be presented as an executable behavior editor unless a separately authorized service contract explicitly supports that operation.

## 14.4 Submission, validation, and result states {#14.4-submission,-validation,-and-result-states}

On submit, the frontend sends a typed invocation to the Service Endpoint Component. It MUST include the selected Base Model version, semantic URI bindings, caller identity, DCI Role/Actor references where applicable, Context/navigation scope, and a client-generated idempotency key. The endpoint translates the request into generic Base Model Statements and returns a correlation ID.

The frontend MUST distinguish at least: **draft**, **submitted**, **processing**, **accepted**, **rejected**, **committed**, and **externally completed**. A form-level validation pass is advisory; server-side TDS, SHACL/ShEx, authorization, and layer policy remain authoritative. The client MUST NOT write directly to RDF4J or a datasource. Errors and unresolved matches SHOULD link to the relevant Statement, pattern, and provenance evidence.

## 14.5 Security, accessibility, and version consistency {#14.5-security,-accessibility,-and-version-consistency}

The frontend MUST enforce the endpoint's authentication and authorization contract, avoid exposing fields or operations not present in the activated descriptor, protect against stale Base Model versions, and clearly indicate read-only or inferred data. Controls SHOULD be keyboard accessible, have programmatic labels, communicate validation state, and provide text alternatives for hierarchy and graph navigation. The UI SHOULD refresh descriptors when schema/pattern versions change and MUST NOT silently reuse stale forms for a newer Base Model version.