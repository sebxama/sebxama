# **Application Intelligence**

## Semantic Streams Augmentation

2026 Sebastián Samaruga. [https\://sebxama.blogspot.com](https://sebxama.blogspot.com)

This work is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

**Table of Contents:**

[1\. Architectural vision](#1.-architectural-vision)

[2\. Foundational SPO semantic model](#2.-foundational-spo-semantic-model)

[2.1 Base entities](#2.1-base-entities)

[2.2 Resources](#2.2-resources)

[2.3 Occurrences](#2.3-occurrences)

[2.3.1 Hierarchical Relationship Typing Kind Inference](#2.3.1-hierarchical-relationship-typing-kind-inference)

[2.4 Subject, Predicate, Object runtime projections](#2.4-subject,-predicate,-object-runtime-projections)

[2.4.1 Subject](#2.4.1-subject)

[2.4.2 Predicate](#2.4.2-predicate)

[2.4.3 Object](#2.4.3-object)

[2.5 Statements](#2.5-statements)

[2.5.1 Statements are hierarchical Resource Occurrences](#2.5.1-statements-are-hierarchical-resource-occurrences)

[2.5.2 Statements alignment matching](#2.5.2-statements-alignment-matching)

[2.5.3 Pattern evaluation contract](#2.5.3-pattern-evaluation-contract)

[2.6 Kinds](#2.6-kinds)

[2.6.1 Kind type and state](#2.6.1-kind-type-and-state)

[2.6.2 Kinds as extensional functional definitions](#2.6.2-kinds-as-extensional-functional-definitions)

[2.6.3 Runtime Kind aggregation](#2.6.3-runtime-kind-aggregation)

[Subject Kind (SK)](#subject-kind-\(sk\))

[Predicate Kind (PK)](#predicate-kind-\(pk\))

[Object Kind (OK)](#object-kind-\(ok\))

[4\. Services Components Layout](#3.-services-components-layout)

[5\. Datasources Service Component](#4.-datasources-service-component)

[6\. Augmentation Orchestrator Agent](#5.-augmentation-orchestrator-agent)

[7\. Augmentation Service Agents](#6.-augmentation-service-agents)

[7.1 Data Layer Agent](#6.1-data-layer-agent)

[7.1.1 Data Layer Agent Domain Model](#6.1.1-data-layer-agent-domain-model)

[7.1.2 Data Layer Agent Aggregation](#6.1.2-data-layer-agent-aggregation)

[7.1.3 Data Layer Agent Alignment](#6.1.3-data-layer-agent-alignment)

[7.1.4 Data Layer Agent Activation](#6.1.4-data-layer-agent-activation)

[7.2 Information Layer Agent](#6.2-information-layer-agent)

[7.2.1 Information Layer Agent Domain Model](#6.2.1-information-layer-agent-domain-model)

[7.2.2 Information Layer Agent Aggregation](#6.2.2-information-layer-agent-aggregation)

[7.2.3 Information Layer Agent Alignment](#6.2.3-information-layer-agent-alignment)

[7.2.4 Information Layer Agent Activation](#6.2.4-information-layer-agent-activation)

[7.3 Knowledge Layer Agent](#6.3-knowledge-layer-agent)

[7.3.1 Knowledge Layer Agent Domain Model](#6.3.1-knowledge-layer-agent-domain-model)

[7.3.2 Knowledge Layer Agent Aggregation](#6.3.2-knowledge-layer-agent-aggregation)

[7.3.3 Knowledge Layer Agent Alignment](#6.3.3-knowledge-layer-agent-alignment)

[7.3.4 Knowledge Layer Agent Activation](#6.3.4-knowledge-layer-agent-activation)

[8\. Service Endpoint Component](#7.-service-endpoint-component)

[9\. Dynamic Facade API Browser](#8.-dynamic-facade-api-browser)

[10\. Formal Concept Analysis (FCA) Component](#10.-formal-concept-analysis-\(fca\)-component)

[10.1 Purpose](#10.1-purpose)

[10.2 Complementary formal contexts](#10.2-complementary-formal-contexts)

[10.3 Schema inference workflow](#10.3-schema-inference-workflow)

[10.4 Incremental FCA and safeguards](#10.4-incremental-fca-and-safeguards)

[10.5 Formal context](#10.5-formal-context)

[10.6 Formal concepts](#10.6-formal-concepts)

[10.7 Incremental FCA](#10.7-incremental-fca)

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

---

# 1\. Architectural vision {#1.-architectural-vision}

The architecture consists of a canonical Base Model repository, an Augmentation Orchestrator, three independent layer agents (Data, Information and Knowledge), a Datasources Service Component with datasource adapters configured and a Service Endpoint Component consuming layers activated resources and rendering services API dynamically over the ingested data, information and knowledge providing facilities for rendering dynamic facade endpoints and eventually a dynamic facade frontend. 

The layer signatures are:

- **Data — `(Instance, Attribute, Value)`:** source-level instances, attributes and values: (price, 15). Activation provides CRUD-relevant rendering resource structure.  
- **Information — `(Fact, Axis, AxisValue)`:** dimensional Facts, Axes, AxisValues, cross-source correspondences: ((date, yesterday), (price, 10)). Activation provides for hierarchical dimensional navigation paths rendering resource structures.  
- **Knowledge — `(Relationship, Player, State)`:** relationships, participating Resources or Occurrences, and observed or inferred states: ((price, tendency), (season, summer), rise). Activation provides for Use Case Instances Role assignments (Actors) and behaviors (transforms) rendering resource structures.

All three layers are **independent**. None is a mandatory upstream dependency of another. Each layer selects its own Statement stream and runs Aggregation, Alignment, and Activation using its own root and descendant patterns. They share the Base Model repository, stable Resource/Occurrence/Statement identities, and versioned Base Model Message streams. A layer MAY use Statements or derived evidence produced by another layer, but such use MUST be declared as an explicit, versioned dependency rather than assumed by architecture.

The three phases are cross-cutting:

1. `Augmentation::aggregate` classifies Statement Occurrences and computes accepted runtime Kinds.  
2. `Augmentation::align` matches or clusters compatible Resources, Occurrences, patterns, values, and relationships, and materializes only accepted correspondences.  
3. `Augmentation::activate` derives DCI-facing service Statements (Interaction, Role, Actor) and Context/navigation metadata from accepted layer results for consumption by the Service Endpoint Component.

Activation emits generic SPO Statements whose three Occurrences are Kind-populated as `(Interaction, Role, Actor)`. This is an Activation/API projection, not the Knowledge root schema.  
Data layer Activation Statements are CRUD oriented. Information layer Activation Statements are dimensional / hierarchical navigation oriented. Knowledge layer Activation Statements are behavior contexts and interactions oriented.

The **Service Endpoint Component** consumes these activated Statements and renders the Data, Information, and Knowledge service domains. It accepts client or agent invocations and translates them into generic Base Model Statement objects for validation and processing by the Orchestrator. It does not maintain a second semantic model or mutate the repository directly.

# 2\. Foundational SPO semantic model {#2.-foundational-spo-semantic-model}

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

## 2.1 Base entities {#2.1-base-entities}

The Augmentation Pipeline uses publish/subscribe messaging over the common Base Model entities and Statements. **N-Triples is the canonical RDF serialization for datasource interchange, repository export, snapshots, and deltas at the Orchestrator boundary.** Each N-Triples record has exactly the standard form `subject predicate object .`; there is no graph name. Source dataset/graph identity, where supplied by a datasource, MUST be retained as ordinary provenance metadata (for example, a `bm:sourceGraph` link or source-record descriptor), not as an N-Triples graph position.

A serialized semantic Statement is reified as an RDF Resource with `bm:subject`, `bm:predicate`, and `bm:object` links to Occurrences. Each Occurrence identifies the Resource it represents through `bm:player`, may identify the Statement in which it participates through `bm:context`, and may identify an optional hierarchical parent through `bm:parent`. This reification preserves Occurrence identity, hierarchy, and runtime classification inputs while keeping the RDF wire format strictly N-Triples.

The Data, Information, and Knowledge services consume and produce Base Model Messages containing generic reified SPO Statement instances selected by their bootstrap root Resources and descendant matching Statement patterns (Statement::match). Layer views are instance-data selections over the shared Base Model, not specialized object models. The cross-cutting Augmentation phases operate across all views. N-Triples is used at datasource and repository serialization boundaries; internal layer exchanges use Base Model Message encoding.

The persisted Base Object Model consists only of `Resource`, `Occurrence`, and `Statement`. Subject, Predicate, and Object projection classes, Kind classes, and runtime Occurrence role bindings are object-model views populated during Aggregation:

```
class Resource
  + ID : URI
  + primeID : BigInteger
  + occurrences : Occurrence[]       // runtime inverse index of Occurrence.player

class Occurrence extends Resource
  + player : Resource
  + context : Statement?             // statement in which this occurrence participates
  + parent : Occurrence?             // optional hierarchical parent link
  + role : Kind?                     // runtime-only; populated during Aggregation

class Statement extends Occurrence
  + subject : Occurrence
  + predicate : Occurrence
  + object : Occurrence
  + match(lhs : Statement, rhs : Statement) : Statements // Alignment / matching 

// Runtime positional projections; not serialized as RDF classes.
class Subject extends Resource       // All Resource Occurrences as a Statement Subject
class Predicate extends Resource     // All Resource Occurrences as a Statement Predicate
class Object extends Resource        // All Resource Occurrences as a Statement Object

abstract class Kind<PlayerType extends Resource, AttributeType extends Resource, ValueType extends Resource> extends Resource
  # players : Set<PlayerType>
  # attributes : Map<PlayerType, Set<AttributeType>>
  # values : Map<Pair<PlayerType, AttributeType>, Set<ValueType>>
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
```

A Resource is identified independently of any one role it plays. Its Occurrences record its participation in Statements. The same Resource MAY be referenced by multiple Occurrences in different Statements, SPO positions, domains, and times. `Resource::occurrences` is reconstructed as an inverse index over `Occurrence.player`; it is not a required serialized property. `Occurrence.role` is a runtime binding to a Kind computed from the relevant layer's pattern and the Occurrence's participation structure.

## 2.2 Resources {#2.2-resources}

Everything is a Resource identified by an URI, assigned a Prime Number ID, keeping track of its Occurrences and thus enabling the calculation of their CPPE (Prime Number Contextual Embedding) by means of the product of its Prime Number ID by the Prime Number IDs of the other Resources in their aggregated Occurrences contexts.

## 2.3 Occurrences {#2.3-occurrences}

An Occurrence represents a Resource participating in a Statement context and a SPO position or other semantic role. It retains its own URI identity, the player Resource it represents, the Statement/context in which it occurs, and an optional hierarchical `parent` Occurrence. Its positional projection and any Kind classification are runtime-only.

Raw datasource Statements enter the Base Model as Resource/Occurrence structures without persisted Kind assignments. The position of an Occurrence in its containing Statement remains explicit through the Statement's `subject`, `predicate`, or `object` link. `Augmentation::aggregate` computes supported runtime Kind classifications, preserving an unassigned or ambiguous runtime result when evidence is insufficient. It populates Occurrences role links.

Occurrences are hierarchical entities. A parent relationship is represented through the `parent : Occurrence` field and a parent-link Occurrence. In the hierarchical representation described here, the parent-link Occurrence's `player` identifies the parent Resource, its `context` identifies the child Occurrence being related, and its own optional `parent` link MAY continue the hierarchy. The relationship category (such as Containment, Composition, Ordering, Type, or State) is inferred as a runtime Kind from the source predicate, pattern constraints, ontology evidence, or validated structural evidence; it is not stored in a serialized `role` property. This permits a child to participate in different contextual or structural hierarchies without conflating those links with its player Resource or its SPO position.

### 2.3.1 Hierarchical Relationship Typing Kind Inference {#2.3.1-hierarchical-relationship-typing-kind-inference}

A parent link records a hierarchical connection; it does not, by itself, determine what kind of relationship the connection represents. The category is computed as a runtime Kind from explicit source semantics and surrounding Statement evidence.

The runtime Kind classification of a parent-link Occurrence SHOULD be inferred from explicit and versioned evidence in the following order:

1. **Explicit source semantics:** use an explicit source predicate, containment path, schema mapping, or declared relationship type when the datasource provides one. A configured mapping can associate predicates or source relationship classes with root pattern signatures such as `Containment`, `Composition`, `Ordering`, `Type`, or `State`.  
2. **Statement-pattern constraints:** match the child and parent Occurrences, their player Resources, contexts, and neighboring Statements against hierarchical Statement matching patterns. A pattern may constrain the expected parent class/Kind, child class/Kind, cardinality, context, direction, and relationship Kind.  
3. **Ontology entailment:** use declared RDFS/OWL subclass, subproperty, inverse-property, or property-chain axioms where the configured reasoner supports them. The inferred schema relation supplies evidence for the parent-link role; it does not silently replace application-level validation.  
4. **Repeated structural evidence:** use FCA commonality, CPPE contextual signatures, or ML ranking to propose a relationship Kind when direct evidence is incomplete. These mechanisms return candidates with confidence and provenance, not authoritative assignments.

For example, an explicit `contains` or `hasPart` mapping may support `Containment` or `Composition`; an explicit sequence index or `precedes` relation may support `Ordering`; a declared subclass or instance-of relation may support `Type`; and a validated previous/current/next transition relation may support `State`. The mapping distinguishes containment from composition, and structural co-occurrence alone MUST NOT be treated as proof of either.

The inferred relationship Kind is a runtime interpretation of the parent-link Occurrence and MUST be assigned only after the applicable pattern, shape, evidence, and policy checks pass. It MUST NOT be serialized as a `bm:role` link or a Kind instance. If several relationship Kinds remain plausible, preserve the candidate set and leave the runtime role unresolved rather than selecting one arbitrarily. Every accepted interpretation retains references to the source Statements, rule or mapping version, inference method, confidence where applicable, and derivation identifier; durable evidence, when needed, is represented using ordinary Resource, Occurrence, and Statement entities.

## 2.4 Subject, Predicate, Object runtime projections {#2.4-subject,-predicate,-object-runtime-projections}

Subject, Predicate, and Object are Resource subclasses but not persisted entity types. They are runtime positional projections over Occurrences linked by a generic Statement. The position is determined by the Statement property that references the Occurrence; no separate RDF type or role triple is needed. A Resource for a given URI instance have its `occurrences` field populated with all the Occurrences of that URI Resource in the given position.

The projections are:

- **Subject:** the Occurrences Resource referenced by `Statement.subject`;  
- **Predicate:** the Occurrences Resource referenced by `Statement.predicate`;  
- **Object:** the Occurrences Resource referenced by `Statement.object`.

An Occurrence may participate in different positions in different Statements through distinct Occurrence identities that reference the same player Resource. Runtime CSPO projections preserve those distinctions without creating additional persisted entities.

### 2.4.1 Subject {#2.4.1-subject}

The runtime Subject projection of a Statement is the Occurrence reached through its `bm:subject` link.

### 2.4.2 Predicate {#2.4.2-predicate}

The runtime Predicate projection of a Statement is the Occurrence reached through its `bm:predicate` link.

### 2.4.3 Object {#2.4.3-object}

The runtime Object projection of a Statement is the Occurrence reached through its `bm:object` link.

## 2.5 Statements {#2.5-statements}

A Statement is a reified semantic Occurrence whose Subject, Predicate, and Object positions each reference an Occurrence. A Statement is itself an Occurrence and Resource: it has a stable identity and inherits `player : Resource`, optional `context`, optional `parent`, and runtime `role : Kind` from Occurrence. Its `player` identifies the Resource the Statement is about. A Statement may itself appear as the Subject, Predicate, or Object Occurrence in another Statement and may participate in a hierarchy. These capabilities are independent and may coexist.

Serialized RDF triples, semantic Statements, and runtime projections are distinct. One N-Triples record is one RDF triple. A URI-identified semantic Statement is reconstructed from the set of records describing that Statement Resource, including its three SPO Occurrence links. A runtime Statement object is hydrated from those records; its Subject/Predicate/Object projections and Kind bindings are computed after hydration.

### 2.5.1 Statements are hierarchical Resource Occurrences {#2.5.1-statements-are-hierarchical-resource-occurrences}

Because `Statement extends Occurrence extends Resource`, a Statement may be used anywhere a Resource or Occurrence is expected. An Occurrence may identify the Statement as its `player`; a Statement may be nested in another Statement's SPO position; and an Occurrence may point to a Statement through its parent hierarchy. `context` identifies the containing Statement in which an Occurrence participates, while `parent` captures an optional hierarchical relationship. The links have distinct meanings and MUST NOT be conflated.

Hierarchical Statements can represent containment, composition, taxonomic/type membership, Axis parent/child structure, ordering, dependency, state progression, or another declared relationship. The relationship category is a runtime interpretation supported by source predicates, Statement matching constraints, ontology evidence, and validation—not a serialized Kind role. Distinct Occurrences MUST remain distinct even when they share the same player Resource.

A parent link records a hierarchical connection; it does not, by itself, determine what kind of relationship the connection represents. The category is computed as a runtime Kind from explicit source semantics and surrounding Statement evidence. The inference procedure SHOULD apply evidence in the following order:

### 2.5.2 Statements alignment matching {#2.5.2-statements-alignment-matching}

```
Statement::match(lhs : Statement, rhs : Statement) : Statement
```

Matches two Statements with the calling Statement as an "upper bound".

Matches positional SPO Occurrences Kinds, if they have role Kind assigned, or Occurrence Resources (by their URIs) otherwise. In the second case the comparison result is an Occurrence of the Resource if their URIs match, or null otherwise. If the context Statement in which match was called has an Occurrence without role Kind specified the comparison is a strict match of Occurrences Resources URIs

The positional Occurrences Kind comparison returns the Kind who is upper in the hierarchy (subset of the attributes) of the other Kind or a common ancestor, if there is any. The comparison traverses the hierarchies until reaching the topmost "upper bound" position Occurrence role Kind of the context Statement in which match was called .

If two arguments Occurrences have Kinds (maybe different) but are Occurrences of the same Resource the position matching return value is an Occurrence of the matching Resources comparison result.

In the context (Person, :worksAt, Business), for the Statements (:peter, :worksAt, :google), (:alice, :worksAt, :google) it returns (Employee, :worksAt, Employer) as the common Statement match if the current Kind instances apply.

### 2.5.3 Pattern evaluation contract {#2.5.3-pattern-evaluation-contract}

A pattern evaluation compares SPO position, Occurrence identity, player Resource, any existing Kind, `context`, optional parent hierarchy, descendant Statement matching, cardinality, datatype, value/state constraints, source mappings, ontology entailments, and provenance. The result includes matched pattern paths, exact/partial/no-match/ambiguous/invalid status, positional bindings, candidate Kind roles, unsatisfied constraints, evidence references, and a derivation identifier.

Pattern recognition does not itself create or overwrite an assertion. Aggregation accepts supported Kind assignments; Alignment accepts supported correspondences or links; Activation emits DCI projections from accepted layer results. Every accepted result is represented using generic Base Model entities with provenance. Retracted source or pattern evidence triggers recomputation or retraction of dependent results.

## 2.6 Kinds {#2.6-kinds}

A **Kind is a runtime classification abstraction**, not a persisted Base Model entity. It is computed by interpreting patterns of Resource Occurrences and their surrounding Statements. Kinds aggregate occurrences that share structural attributes and, where applicable, corresponding attribute values.

Kinds are a typing mechanism that performs aggregation by means of a Kind’s PlayerType parameter type instances sharing the same AttributeType parameter type instances (type aggregation) and sharing the corresponding AttributeValue parameter type instances for those AttributeType instances (state aggregation).

A Kind is derived by aggregating all of the Statements on which a Kind type Player type instance (Occurrence of the same Resource) occurs and aggregating by this Occurrence’s Attribute and Value roles type values into their corresponding Kind type instances.

So, Player type Occurrences sharing common Attributes (type) and common Attribute Values (state) are aggregated into the same Kinds. They are Resources, reifiable as Context, Subject, Predicate, Object Occurrence Resources. Kinds as Occurrences Resources have their corresponding Kind (Meta Kind) in turn.

The same player Resource MAY be represented by several Occurrences and receive different runtime Kind interpretations in different Statements, domains, and contexts. Occurrence identity MUST remain distinct even when those Occurrences share a player Resource.

Note: Being `Kind` a `Resource`, its Occurrences are the Statements where this Kind PlayerType, AttributeType and ValueType occurs, the Kind Statements definition set.

**Kinds hierarchies, basic inheritance:**

Subject Kind: If a Subject attribute set is the superset of another Subject attribute set, it can be regarded as an “extension” of the first Subject type. Idem for Context, Predicate, Object Kinds.

Leverage this with other inference mechanisms, FCA, for example, with SPO FCA Contexts, their corresponding objects and attributes and the lattice inferred formal concepts..

**Kinds ordering:**

A Subject “extended” (attributes subset) by another Subject attributes set can be regarded as being “before” the first Subject. This assumes the existence of a super type is necessary for the existence of a sub type.

### 2.6.1 Kind type and state {#2.6.1-kind-type-and-state}

The runtime Kind index distinguishes general structural type from a more specific state:

- A **type Kind** groups compatible Occurrences that share structural attributes without fixing every attribute value.  
- A **state Kind** specializes a type Kind by constraining one or more attribute values.

For example, repeated Subject-position Occurrences of people sharing employment-related attributes may be grouped at runtime as `Employee`; the subset whose employer value is Google may be interpreted as `GoogleEmployee`. Neither classification requires a persisted Kind entity. The supporting Resources, Occurrences, Statements, and pattern definitions remain the durable evidence.

Kind hierarchies MAY express generalization/specialization through attribute-set inclusion or explicit pattern hierarchy. The exact direction of a “before”, “super”, or “sub” relation MUST be defined consistently by the implementation and exposed explicitly; it MUST NOT be inferred from ambiguous naming alone. Any accepted hierarchy is a runtime relation over pattern and instance evidence, not a serialized Kind-to-Kind link.

### 2.6.2 Kinds as extensional functional definitions {#2.6.2-kinds-as-extensional-functional-definitions}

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

The durable inputs to these computations are the player Resource identities, Occurrence identities, Statement SPO links, parent relationships, source evidence, and versioned pattern Statements. Rebuilding the runtime Kind index from the same Base Model version and pattern versions SHOULD produce equivalent results.

### 2.6.3 Runtime Kind aggregation {#2.6.3-runtime-kind-aggregation}

`Augmentation::aggregate` computes Kinds by grouping compatible Resource Occurrences and their associated Statement evidence across the Data, Information, and Knowledge views. It evaluates common structural attributes (type evidence) and corresponding attribute values (state evidence) against the registered root and child Statement patterns.

The three families apply the same principle from different positional orientations:

#### Subject Kind (SK) {#subject-kind-(sk)}

**Runtime orientation:** Subject player Occurrences are grouped by common Predicate structures and corresponding Object values.

For example, repeated Subject Occurrences for people participating in `worksFor` Statements may support a runtime `Employee` type Kind. The subset whose employer Object is Acme may support a more specific runtime state classification such as `AcmeEmployee`. The persisted evidence remains the employee and employer Resources, their Occurrences, and their Statements.

#### Predicate Kind (PK) {#predicate-kind-(pk)}

**Runtime orientation:** Predicate player Occurrences are grouped by common Subject and Object participation patterns.

For example, repeated Predicate Occurrences whose player Resource is `:worksFor` and whose linked Subjects and Objects conform to person/employer patterns may support a runtime `WorkingRelationship` classification. A context-specific variant may be evaluated as a state specialization. Neither classification requires a persisted PredicateKind entity.

#### Object Kind (OK) {#object-kind-(ok)}

**Runtime orientation:** Object player Occurrences are grouped by common Predicate structures and corresponding Subject values.

For example, employer Resources appearing as Objects of `:worksFor` Statements may support a runtime `Employer` type classification. An employer associated with a particular employee or context may have a more specific runtime state interpretation. The employer Resource and its Object Occurrences remain the persisted entities; the ObjectKind is computed.

# 3\. Services Components Layout {#3.-services-components-layout}

# 4\. Datasources Service Component {#4.-datasources-service-component}

# 5\. Augmentation Orchestrator Agent {#5.-augmentation-orchestrator-agent}

# 6\. Augmentation Service Agents {#6.-augmentation-service-agents}

## 6.1 Data Layer Agent {#6.1-data-layer-agent}

### 6.1.1 Data Layer Agent Domain Model {#6.1.1-data-layer-agent-domain-model}

### 6.1.2 Data Layer Agent Aggregation {#6.1.2-data-layer-agent-aggregation}

### 6.1.3 Data Layer Agent Alignment {#6.1.3-data-layer-agent-alignment}

### 6.1.4 Data Layer Agent Activation {#6.1.4-data-layer-agent-activation}

## 6.2 Information Layer Agent {#6.2-information-layer-agent}

### 6.2.1 Information Layer Agent Domain Model {#6.2.1-information-layer-agent-domain-model}

### 6.2.2 Information Layer Agent Aggregation {#6.2.2-information-layer-agent-aggregation}

### 6.2.3 Information Layer Agent Alignment {#6.2.3-information-layer-agent-alignment}

### 6.2.4 Information Layer Agent Activation {#6.2.4-information-layer-agent-activation}

## 6.3 Knowledge Layer Agent {#6.3-knowledge-layer-agent}

### 6.3.1 Knowledge Layer Agent Domain Model {#6.3.1-knowledge-layer-agent-domain-model}

### 6.3.2 Knowledge Layer Agent Aggregation {#6.3.2-knowledge-layer-agent-aggregation}

### 6.3.3 Knowledge Layer Agent Alignment {#6.3.3-knowledge-layer-agent-alignment}

### 6.3.4 Knowledge Layer Agent Activation {#6.3.4-knowledge-layer-agent-activation}

# 7\. Service Endpoint Component {#7.-service-endpoint-component}

# 8\. Dynamic Facade API Browser {#8.-dynamic-facade-api-browser}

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
