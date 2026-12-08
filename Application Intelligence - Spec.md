# **Application Intelligence**

## Semantic Streams Augmentation

2026 Sebastián Samaruga. [https\://sebxama.blogspot.com](https://sebxama.blogspot.com)

This work is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

**Table of contents:**

[Application Intelligence](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.x59orcqa13te)

[Semantic Streams Augmentation](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.nsmb87so79vb)

[Document conventions](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.fpix7zqylil4)

[1\. Purpose and scope](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.w4atousvxgn1)

[1.1 Purpose](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.ju0qzqq3bo5z)

[1.2 Architectural vision](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.bxv7mvczvdkd)

[1.3 In scope](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.7nqznua3ljuy)

[1.4 Out of scope unless separately specified](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.nlmgsju7wy81)

[1.5 Summary](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.uww0c65pyy90)

[1.5.1 Infer Intra and Inter Application Use Cases](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.7jp2f6orf45q)

[1.5.2 Features Exposing the Unified Systems Facade](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.usk5o3iyn4hn)

[1.6 Central architectural principle](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.a37f6f843c6f)

[1.7 Architectural flow](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.59lctpwbnhvf)

[2\. Core concepts and terminology](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.e843plzao192)

[3\. Foundational CSPO semantic model](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.nqieaq77py8g)

[3.1 Base entities](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.o5pyin2lt0w1)

[3.1.1 Common Base Model Representation Statements](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.q7ro8w8m5hki)

[3.1.1.1 Base Model primitive entity object model](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.bsdhucdedsw9)

[3.1.2 Resources](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.eoaswkai2xaz)

[3.1.3 Occurrences](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.izaua225z83g)

[3.1.4 Context, Subject, Predicate, Object Resources](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.9811jthqm64)

[3.1.4.1 Context](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.uxbg4c1ajdwy)

[3.1.4.2 Subject](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.vcqj21wpmj90)

[3.1.4.3 Predicate](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.ykywfbykdnds)

[3.1.4.4 Object](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.tisvouk5p5vr)

[3.2 Statements](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.4e6d2o17vnls)

[3.2.1 Raw Statements Interpretation](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.j6zxbxjr18s4)

[3.2.2 Hierarchical Statements Interpretation](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.rr4rom45h1rh)

[3.2.3 Schema Definition Statements Interpretation](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.q45l9b22t4lc)

[3.2.4 Statements Reification](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.k1lbajzebghk)

[3.3 Resource and occurrence semantics](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.m5yulqdayu1l)

[3.4 Kinds](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.ksa54qcjiq27)

[3.4.1 Kind type and state](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.2cdbdwhsb1wq)

[3.4.1.1 Kinds type and state Statements model](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.odtppg1nw6cw)

[3.5 Kinds as extensional functional definitions](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.v9dxm158j3du)

[3.6 Kinds Statements Reification](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.feuekkt9xaax)

[3.7 Kinds Aggregation](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.llb2688j76zk)

[3.7.1 Context Kind](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.c2ap8nrxo06)

[3.7.2 Subject Kind](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.7fvzengd3lwi)

[3.7.3 Predicate Kind](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.ggzr0q3nt2zn)

[3.7.4 Object Kind](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.tet0qe1uypdp)

[3.8 Kinds as Grammatical and Functional Entities](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.4q597x44j1o)

[4\. Hierarchical Statements and contextual axes](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.mzn59x5ntp98)

[4.1 Purpose](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.pddjurhzt2cp)

[4.2 Hierarchical structure](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.cyf9yp311qjq)

[4.3 Context and ContextKind](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.r5xjagd00top)

[4.4 Containment and ordering](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.l9w89b2v297m)

[4.4.1 Containment](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.f9j83ofvjht0)

[4.4.2 Ordering](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.qzdadhkmcbg)

[4.5 Type and state hierarchies](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.8sstfo6ow6sp)

[4.6 Containment axis](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.nr42fbr75j5n)

[4.7 Ordering axis](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.z2yroy1eagqk)

[4.8 Type hierarchy](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.yxt6meq0hohq)

[4.9 State hierarchy](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.qyjdea8scbk0)

[4.10 Recursive hierarchical composition](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.6c62nyupwyvq)

[17\. Application Intelligence Augmentation pipeline](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.9cxfdb6z791p)

[17.1 Three layers](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.9x2z5dq0cpbb)

[17.1.1 Unified Underlying Base Model](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.xs6vijxlvyx9)

[17.1.2 Streaming Agents Augmentation Pipeline](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.i4orpwxjd2jw)

[17.2 Layers Apply, Fold, Merge, and Unfold](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.erfqc92ruaaf)

[17.3 Resources Activation](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.9j89aetwmiqh)

[17.3.1 Functional State IO](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.wetwarpq3izx)

[17.3.1.1 Homoiconic Approach](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.4i3123kpzjo7)

[17.4 Layer-specific upper grammars](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.fspi71t7065a)

[17..4.1 Aggregation upper grammar](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.bjc95pw2rhxw)

[17.4.2 Alignment upper grammar](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.ole90bs4v75b)

[17.4.3 Activation upper grammar](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.10xfztuauljz)

[17.8 Augmentation Layers Agents](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.flfcj1rmkmai)

[17.8.1 Augmentation Orchestrator Service Agent](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.yji7m7pmrywb)

[17.8.2 Aggregation Layer Service Agent](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.ejstmclh8ahv)

[17.8.2.1 Aggregation Layer Apply](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.alio7wqzukgd)

[17.8.2.2 Aggregation Layer Fold](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.g2sdkukw5l7c)

[17.8.2.3 Aggregation Layer Merge](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.cy33sw7kzyzx)

[17.8.2.4 Aggregation Layer Unfold](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.9muvdsc3p48r)

[17.8.3 Alignment Service Agent](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.6nc8meozbsnv)

[17.8.3.1 Alignment Layer Apply](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.ieejgahewfm1)

[17.8.3.2 Alignment Layer Fold](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.f2pehopl7axo)

[17.8.3.3 Alignment Layer Merge](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.z1je99a44n0b)

[17.8.3.4 Alignment Layer Unfold](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.64e0o6t5gb3n)

[17.8.4 Activation Service Agent](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.lnppo5jcxpqs)

[17.8.4.1 Activation Layer Apply](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.78bnbe2qgfqh)

[17.8.4.2 Activation Layer Fold](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.f3iartipryfd)

[17.8.4.3 Activation Layer Merge](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.izb00dch23zr)

[17.8.4.4 Activation Layer Unfold](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.qqo4mbxck2pj)

[17.8.5 Helper Services](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.dh9rhgomaqd9)

[17.8.5.1 Registry Service](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.4cml0c3v518i)

[17.8.5.2 Naming Service](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.l2p6c1gck0eh)

[17.8.5.3 Index Service](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.5zup5gbwccxq)

[27\. Messaging and streaming infrastructure](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.uhad3nmyjbzi)

[27.1 Messaging model](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.dwrdg9dve8sa)

[27.2 Stream topics and agents](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.pag4si33jy3f)

[27.3 Reliability requirements](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.nqbwvg4lsh3r)

[27.4 Messaging Pipeline](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.6t0h6dh9dih7)

[27.4.1 Base Model Messages Format Representation](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.jdft3hs9359h)

[18\. Functional Merge Components Approaches](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.sbn1dyv3f8bl)

[18.1 Semantic Grammar Engine Component driven functional merge](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.xqhkw03yjuvh)

[18.1.1 Inputs and outputs](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.f3cshl7j49tn)

[18.2 FCA Component driven functional merge](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.5rywtdxwjsp9)

[18.2.1 Inputs and outputs](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.19abc7ihlbsk)

[18.3 CPPE Component driven functional merge](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.vju9jilo63os)

[18.3.1 Inputs and outputs](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.1ie1mmbikz6s)

[18.4 ML Component driven functional merge](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.v3jjbnmobbst)

[18.3.1 Inputs and outputs](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.qzdb4l7qz3b6)

[28\. Datasources](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.st2prxg1fwos)

[28.1 Datasource adapters](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.qsdk0bwhfsb6)

[28.1.1 State / IO Functional Monadic Approach](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.y5uyjiocaha6)

[29\. Unified API facade and agent integration](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.sardwqfy0fam)

[29.1 Dynamic Contexts and Interactions API](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.lns9w2dqbmhl)

[29.2 Resource representation and navigational state](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.8js21ne8ly17)

[29.3 MCP binding](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.803ezekegbby)

[29.4 Distributed identity and endpoint discovery](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.exz9u5tpn9m4)

[29.5 Dynamic API Endpoints](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.ldkf3rc12ixt)

[29.5.1 Resource Representation and Navigational State](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.tai214mekb2s)

[29.5.2 State / IO Functional Monadic Approach](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.8ozveqttmwjz)

[29.6 Dynamic API Endpoints Dynamic Frontend](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.b77m3wwd2z0i)

[19\. Semantic Grammar Engine](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.sw1og0j1tjfg)

[1\. Purpose and scope](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.xcyw38g74lax)

[2\. Semantic grammar model](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.iev9kaofu3dw)

[3\. Kinds, productions, and semantic resolution](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.alh086xdrg8s)

[3.1 Kinds as nonterminals and resolvers](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.82dsovu9spup)

[3.2 Productions as semantic objects](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.klqskecmxebv)

[3.3 Polymorphism and progressive completeness](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.nfxl9wqdgbl2)

[4\. Statement foundation and self-description](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.1cfbzmr93u6k)

[4.1 CSPO graph model](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.ez2nlztny9bk)

[4.2 Grammar represented in the semantic model](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.vk657h5gsmp8)

[5\. Levels of grammatical inference](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.i6xbn6sw6vj1)

[6\. Descriptive grammar and generative grammar](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.5v8re7salzwq)

[6.1 Descriptive grammar](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.istwloh14d6u)

[6.2 Generative grammar](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.ayh4mrklkc83)

[7\. Grammar induction and repository lifecycle](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.r5cunllf0l4s)

[7.1 Induction evidence](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.evbbkq1pot8l)

[7.2 Induction process](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.r1fqx2hgrei1)

[7.3 Candidate production operations](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.ad3txaaeiem5)

[7.4 Grammar repository and evolution](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.49n3f4u6le2k)

[8\. Parsing, interpretation, and validation](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.l85fd0y2ctfb)

[8.1 Recognition and derivation are separate](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.l4u8mx5jzw04)

[8.2 Dynamic graph parsing](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.85lht7e41hlb)

[8.3 Anomalies and grammar mismatch](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.pwlwxir11mc)

[9\. Layer-specific upper grammars](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.585tkyy8tlf1)

[9.1 Aggregation](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.vgjcq4deu209)

[9.2 Alignment](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.5h6xgj12dbqw)

[9.3 Activation](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.wflkoadl7tbv)

[10\. Semantic derivation and transformation](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.vk25y2guonu1)

[11\. Parser object models and runtime contract](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.p686pwjnoi85)

[12\. Provenance, reproducibility, and truth maintenance](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.r40oiwnhrn2a)

[13\. Core SGE responsibilities](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.jitcezt7710r)

[14\. Governing invariants](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.wvq89zy63rbc)

[20\. Formal Concept Analysis (FCA) Component](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.o726k1w80lop)

[20.1 Purpose](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.wpuyzc5rpm0w)

[20.2 Complementary formal contexts](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.mdxv4bicpo18)

[20.3 Schema inference workflow](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.6glou4kwgq3d)

[20.4 Incremental FCA and safeguards](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.z4jjg8x2gx6i)

[20.5 Formal context](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.7dhxb1agykvi)

[20.6 Formal concepts](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.99x7b2y7xvx)

[20.7 FCA-driven grammar induction](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.heiaj3lb7pfs)

[20.8 FCA-driven merge](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.6kqsp2eabht9)

[20.9 Incremental FCA](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.lvsbp9piiw0e)

[21\. Contextual Prime Product Embeddings (CPPE) Component](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.5wtu52h2pih4)

[21.1 Purpose](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.igo9s3qh0s7z)

[21.2 Relational Context Vector](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.u4630stazvwe)

[21.3 Proposed operators](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.w2krletxxyd3)

[21.4 Role and constraints](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.r43ffrp422rp)

[21.5 FCA and CPPE cooperation](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.2orka8l6tolc)

[FCA-based Relational Schema Inference](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.u6oqooff2u3)

[Leverage CPPE](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.vl7uor6dlrje)

[Algebraic Semantic Embeddings (CPPE):](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.2yq7do41sc5o)

[Prime Numbers Identifiers:](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.gc1ge8eikwx6)

[Prime ID Embeddings:](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.tj6icdkk1wfj)

[CPPE. FCA-based Embeddings: A Deterministic Approach:](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.z2j2wh564y0r)

[Relational Context Vectors](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.ir5h5qmyb4da)

[Schema Archetypes:](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.6wdrtikjiit)

[Subsumption:](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.hpvmeg9ycn35)

[Property Chains](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.or5a603o5e5q)

[Querying and Traversal by Numerical Properties:](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.yav37b78nnkg)

[Graph Pipeline Specification: CPPE Algebra for Pipeline Stream Actions:](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.12bbepnoy6lo)

[1\. Algebraic Definitions](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.y483lfrdgbbm)

> > > [The Prime Product Rule:](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.tjcev61kd3w)

[2\. Pipeline Stream Operators (The CPPE Monad)](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.x48wv41e2q6z)

> > > [A. The "Contains" Operator (Sub-graph Filtering):](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.t6paevjt626d)

> > > [B. The "Intersection" Operator (Aggregation):](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.emwujd5v1tkx)

> > > [C. The "Axis Shift" Operator (Alignment):](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.g6re8qln7c5)

[3\. Pipeline Stages Revisited via CPPE:](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.xknc57jtj8t7)

> > > [3.1 Aggregation (Algebraic Type Inference):](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.36qy6jv2kh4c)

> > > [3.2 Alignment (Vector/Prime Space Prediction):](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.g0jaqk14qxef)

> > > [3.3 Activation (State Transition Product):](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.uj6lvbdvjp73)

[22\. Machine Learning (ML) Component](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.oinamyq4uz5d)

[21.1 Purpose](https://docs.google.com/document/d/1TyifIMlHzrnHbu8L-J0INO046bGBAzPnrGbVwxnqsyM/edit?pli=1&tab=t.0#heading=h.67rlil1qcayg)

---

## Document conventions

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** express requirement strength.

This specification consolidates the two source documents. Repeated proposals have been unified; compatible concepts have been retained; implementation-dependent proposals are identified as design choices or validation items rather than asserted as proven properties. The framework is an inferred semantic integration and execution layer over existing applications, not a replacement canonical database or a CRUD schema merger.

# 1\. Purpose and scope

## 1.1 Purpose

The framework ingests semantic graph data exported from heterogeneous application backends, represents it in a common Context–Subject–Predicate–Object (CSPO) model, and progressively derives:

1. Resource and occurrence classifications;  
2. reusable structural and semantic Kinds;  
3. dimensional and cross-source correspondences;  
4. hierarchical semantic productions and grammars;  
5. unified resource views and application relationships;  
6. contextual roles, actors, interactions, and behavior definitions;  
7. executable interaction boundaries and materialized state transitions.

The framework exposes the resulting integrated model through discoverable APIs and agent-facing interfaces while preserving links to source data, provenance, rules, and derivations.

## 1.2 Architectural vision

The framework is a semantic augmentation layer operating alongside existing applications. It reverse-engineers relevant parts of their data and behavior into an executable semantic model. It can expose intra-application and inter-application use cases without requiring the underlying applications to be replaced.

The unified facade is semantic rather than CRUD-oriented:

- **Resource views** expose integrated read models;  
- **Contexts and Interactions** expose contextual operations and state transitions;  
- **Roles and Actors** describe participation in interactions;  
- **Derivations and provenance** connect inferred results to source Statements, grammar versions, rules, and application resources.

## 1.3 In scope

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

## 1.4 Out of scope unless separately specified

- Replacing source application databases;  
- assuming every datasource supports transactional write-back;  
- treating inferred equivalence as permission to merge or overwrite source records;  
- authorizing business operations merely because a grammar recognizes them;  
- claiming causal relationships from structural co-occurrence alone;  
- prescribing a specific programming language, RDF store, stream broker, FCA library, or parser implementation.

## 1.5 Summary

This document describes a semantic RDF based data integration and intelligence framework proposal. By means of an Aggregation, Alignment and Activation Augmentation pipeline layers graphs stream processing in the form of Context, Subject, Predicate, Object Quad Statements inputs: Infer graph Resource types, Occurrence Roles (Aggregation Augmentation Pipeline Layer). Merge / cluster equivalent entities, complete missing attributes / links / relationships (Alignment Augmentation Pipeline Layer). Infer Use Case types: Contexts / Roles, and Use Case executions: Interactions / Actors (Activation Augmentation PIpeline layer).

From raw source graph data in the form of RDF Statements, from any backend / datasource capable of being exported into an (RDF) graph, obtain an executable representation of the underlying models: integrated applications backends / datasources graph representations. Intra and inter integrated applications Use Cases will be discovered and exposed through an unified Contexts and Interactions API Facade.

The underlying integrated applications backends / datasources are kept in sync with this framework inferences and Context(s) Interaction(s) data and state flows and transforms. The integrated applications keep working, reflecting changes made via these integration mechanisms, while this framework behaves as an interaction integration “agent”, capable of viewing and exposing an unified integration view of all the underlying integrated applications for further development of inter / intra application integration use cases.

A unified integration facade is generated from the semantic Contexts and Interactions inferred over the integrated datasource graph. Resource views expose the resulting integrated state; Interaction endpoints expose executable Contexts and state transitions; and each facade operation remains connected to the underlying Statements, Rules and application resources from which it was inferred.

The integrated facade is not a canonical CRUD API generated from a merged database schema. It is a semantic interaction facade generated from inferred Resources, Kinds, Relationships, Contexts, Roles, Actors and Interactions. Resource views provide unified read access, while Activation provides contextual operations whose execution may span multiple underlying applications.

This can be regarded as “reverse engineering” of business applications rendering them in an executable semantic model, which can run in parallel with original business applications, thus providing means for outlining potential inter-applications integration use cases.

### 1.5.1 Infer Intra and Inter Application Use Cases

* **Intra-Application Schema and Type Discovery (Data Aggregation)**: Raw RDF graph statements exported from individual backend data sources can be processed to infer hidden object types, property definitions, and relational schemas. For example, analyzing raw triple statements like (:dev1, :worksOn, :projA) allows the framework to infer a structural DeveloperWorksOnProject schema with defined domain (Developer) and range (Project) types.  
    
* **Inter-Application Entity and Identity Resolution (Information Alignment)**: Equivalent entities and relationships across disparate backend streams can be merged, filling in missing attributes or cross-system links. This includes discovering structural analogies across different domain contexts, such as recognizing that Employee is to Employer in a corporate backend as Student is to School in an academic backend.  
    
* **State Transition and Event Flow Tracking (Information Alignment)**: Sequential data updates within or across applications can be mapped into ordered state networks. For instance, tracking previous, current, and next (PCN) states allows systems to infer behavioral paths like (Single, Marriage, Married) or employment cycles like (Unemployed, Employment, Employee). This knowledge is dimensionally aggregated by means of the Alignment Dimensional Facts Model View.  
    
* **Cross-System DCI Contexts and Role Executions (Knowledge Activation)**: Inter-application interactions are mapped into executable Data-Context-Interaction (DCI) contexts. Multi-department operational scenarios—such as linking employee role definitions, position timelines, and departmental interactions—are unified into an executable context statement like (EmploymentContextCK, EmploymentInteractionSK, EmploymentPositionRolePK, EmploymentEmployeeActorOK).  
    
* The framework infers Use Case types by modeling them as Contexts and Roles.  
    
* The framework infers Use Case executions by modeling them as Interactions and Actors.  
    
* By utilizing FCA / CPPE (deterministic), Machine Learning and LLMs, the system can estimate or infer state transitions and interaction outcomes directly from contextual information.  
    
* Using Alignment layer Dimensional Features, the framework infers types and instances of state transition networks (Previous, Current, Next) based on events, enabling the system to recognize structural hierarchies and contextual behaviors.  
    
* Through FCA (Formal Concept Analysis)  and CPPE, the framework infers relational schemas and upper-level ontology structures from observed statement patterns, providing the semantic vocabulary for roles and interactions.

### 1.5.2 Features Exposing the Unified Systems Facade

* **Augmentation and Augmentation layers domain models**: Augmentation orchestrator agent holds a representation of the state of the entire pipeline in a common unified Base Model representation. Each layer is responsible for the interpretation of those graph statements into its own domain view model, merging and publishing the results back “unfolded” into the Augmentation Base Model representation.  
* **Dynamic Contexts and Interactions API**: A HAL-like / Representational (Conversation) State Transfer (REST) discoverable API layer that renders user interfaces and execution boundaries directly over activated knowledge statements. It exposes both system states (nouns/properties) and role behaviors (verbs) to represent interactive workflows dynamically. The framework exposes HAL-like or REST discoverable behavior APIs over activated knowledge statements, rendering message-driven interfaces for context interaction instances and role executions.  
* **Reactive Stream Augmentation Pipeline**: An asynchronous messaging pipeline operating across Aggregation, Alignment, and Activation layers by a shared Augmentation topic (blackboard) that processes source data through fold, merge and unfold stream operations. This keeps underlying backends in sync with inferred context and state changes while exposing a unified integration view.  
* **Model Context Protocol (MCP) Binding**: An interface layer that exposes discovered domain resources, alignment tools, and executable DCI interactions as context-aware tool endpoints for external AI agents and LLMs. This feature exposes the discovered semantic resources, contexts, and executable interactions as discoverable tool interfaces, allowing external AI agents and LLMs to dynamically inspect and trigger behaviors exposed by the unified API.  
* **Distributed DID Registry and Endpoint Discovery**: A W3C Decentralized Identifier (DID) and DID Document registry layer that manages global resource identities, tracks data provenance, and advertises system service capabilities across administrative boundaries. DIDs establish cross-boundary identity and act as a distributed semantic registry, allowing the framework to advertise semantic business capabilities, synchronize graph states, and discover service endpoints across independently managed data sources.  
* **CPPE Numerical Index and Query Engine**: An \$O(1)\$ arithmetic query mechanism that uses Contextual Prime Product Embeddings to execute sub-graph filtering (via prime divisibility/remainder), similarity matching (via Greatest Common Divisor), and instant type subsumption without performing expensive graph joins. This feature uses deterministic prime number mathematics for instant type checking and reactive stream filtering, triggering activations (like webhooks or UI changes) when a calculated state transition product matches a pre-calculated "Success Pattern".  
* **Formal Grammars:** The system utilizes dynamic inferred grammatical production rules to formalize stream processing, evaluating rules and parsing raw statements to dynamically generate prompts, contextual rules, and interaction executions. This is the core of the “merge” operation of Augmentation Pipeline Layers, parameterized with an “upper” grammar for each Augmentation Layer (Aggregation, Alignment, Activation layers grammars / domain view models).  
* **RDF, RDFS, OWL, and SPARQL:** These standardized graph infrastructures guarantee universal interoperability, allowing the facade to ingest, match, and query raw data streams from any legacy backend capable of exporting an RDF graph. Augmentation Base Model state and Aggregation, Alignment and Activation domain views state are persisted and retrieved from compatible Triple (Quad) stores with reads / writes wrapped into a functional monadic State / IO fashion.

Based on the provided specification, intra- and inter-application use cases are inferred primarily through the "Activation" (Knowledge) phase of the framework's Augmentation semantic stream processing pipeline, while multiple specific implementation techniques are leveraged to expose these as a unified systems facade.

The pipeline integrates source system data through three sequential stream processing stages:

* **Aggregation (Data Layer):** The framework ingests raw Context, Subject, Predicate, Object (CSPO) RDF Resource statements from the source systems and infers foundational types and roles (Kinds). In the employment example, raw data is aggregated into production properties like EmploymentContextKind, EmployeeSubjectKind, EmploymentRelationshipPredicateKind, and EmployerObjectKind.  
* **Alignment (Information Layer):** The pipeline aligns these aggregated properties to establish dimensional facts rules, ontology matches, and links. It builds dimensional facts statements by aggregating elements such as an EmploymentDimension (Context), an EmployeePositionFact (Subject), EmployeeDepartmentAxis (Predicate) and DepartmentAxisValue (Object). The actual Alignment layer process is leveraged by the Semantic Grammars execution engine.  
* **Activation (Knowledge Layer):** The framework materializes the aligned rules into executable / executed use case roles, and interaction actors. For example, it translates the HR domain example rules into active contexts, producing statements that define the :anEmployment (DCI Interaction), Employment (DCI Context), EmployeeRole (Role), and :anEmployee (Actor). The actual behavior execution models, the state transitions statements materialization is leveraged by the Semantic Grammars execution engine.

By folding, merging and unfolding these statement streams, the pipeline infers resource types, matches equivalent entities across disparate datasources, and completes missing attributes to expose the resulting behaviors as a unified, executable Activation domain model.

**Folding:** Convert Base Model graph representations into layers domain specific views of the model.

**Merge:** Apply Semantic Grammar execution engine to folded graph representation parameterized by the layers specific domain view “upper” grammar.

**Unfold:** Convert merged folded graph representation back into Augmentation Base Model schema for publishing.

### 1.6 Central architectural principle

The CSPO Base Model is both:

1. The semantic substrate being interpreted.  
2. The recursive representation of grammars, productions, recognitions, and derivations used to interpret it.

Each Augmentation Pipeline layer supplies an upper grammar derived from its folded domain-view schema. That grammar governs recognition, resolution, validation, and semantic merging appropriate to the layer's responsibilities.

The Semantic Grammar Engine (SGE) implements these operations as functional, monadic, reactive computations over Statement streams.

### 1.7 Architectural flow

The overall flow is:

1. CSPO Base Model.  
2. Resource Occurrence discovery.  
3. Kind retrieval and resolution.  
4. Hierarchical Statement recognition.  
5. Grammar induction and/or selection.  
6. Dynamic parsing.  
7. Semantic resolution and derivation.  
8. Grammar-driven layer merge.  
9. Unfolding and domain-view projection.  
10. Provenance publication.

The implementation should favor immutable semantic values, pure transformations, explicit computational state, and controlled effects.

# 2\. Core concepts and terminology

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

# 3\. Foundational CSPO semantic model

The original Resource → Occurrence → Statement → Kind conceptual hierarchy remains foundational.

The engine distinguishes:

- Resource identity.  
- Resource Occurrence.  
- Statement identity and assertion.  
- Kind classification and semantic interpretation.

Resource Occurrences are important entry points from which candidate Kinds can be retrieved.

Kinds remain representable within the Base Model rather than existing exclusively as parser-specific symbols.

## 3.1 Base entities

The Augmentation Pipeline is responsible for a publish / subscribe event mechanism over the common Base Model entities and Statements. The Base Model is a semantic RDF graph, and **RDF/XML is its standard interchange and message serialization**. RDF is the graph model; RDF/XML is the XML serialization of that graph. The XML element order, namespace prefixes, whitespace, and document layout MUST NOT be treated as semantic identity or ordering.

The Aggregation, Alignment, and Activation layers consume Base Model messages, fold their reified CSPO Statements into their respective domain views, perform layer-specific semantic processing through the Semantic Grammar Engine, and unfold accepted domain-view results back into Base Model RDF/XML Statements. Both the common Base Model and each layer's domain-view graph are represented as RDF and exchanged in RDF/XML. A layer's vocabulary and upper grammar determine its domain semantics; RDF/XML provides the common graph serialization mechanism.

The Base Model is the shared semantic integration representation. Layer graphs are accumulated domain views over it, not competing canonical models. Each layer MUST retain references to the Base Model Resources, Occurrences, Statements, and provenance from which a domain-view structure was derived.

The base model consists of:

```
class Resource
+ ID : URI
+ primeID : BigInteger
+ occurrences : Occurrence[]
+ apply(res: Resource[]) : Resource[]

class Occurrence extends Resource
+ player : Resource
+ context : Statement
+ role : Kind

class Statement extends Occurrence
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
getPlayers : PlayerType[]
getAttributes(player : PlayerType) : AttributeType[]
getValues(player : PlayerType, attribute : AttributeType) : ValueType[]
getKindStatements() : Statement[]
getOccurrences() : Occurrence[]

// Positional Kind families are generic over the layer-specific grammar types
// occupying their player, attribute, and value roles.
abstract class ContextKind<PlayerType extends Resource,
          AttributeType extends Resource,
          ValueType extends Resource>
    extends Kind<PlayerType, AttributeType, ValueType>

abstract class SubjectKind<PlayerType extends Resource,
          AttributeType extends Resource,
          ValueType extends Resource>
    extends Kind<PlayerType, AttributeType, ValueType>

abstract class PredicateKind<PlayerType extends Resource,
          AttributeType extends Resource,
          ValueType extends Resource>
    extends Kind<PlayerType, AttributeType, ValueType>

abstract class ObjectKind<PlayerType extends Resource,
          AttributeType extends Resource,
          ValueType extends Resource>
    extends Kind<PlayerType, AttributeType, ValueType>

// Base Model primitive specializations retain the original CSPO contracts.
type BaseContextKind  = ContextKind<SubjectKind, PredicateKind, ObjectKind>
type BaseSubjectKind  = SubjectKind<Subject, Predicate, Object>
type BasePredicateKind = PredicateKind<Predicate, Subject, Object>
type BaseObjectKind   = ObjectKind<Object, Predicate, Subject>
```

A Resource is identified independently of any one role it plays. Its Occurrences record its participation in Statements. The same Resource MAY occur in different CSPO positions and therefore participate through different role Kinds.

The Context, Subject, Predicate, and Object abstractions are positional views over Resource occurrences; they are not necessarily four disjoint kinds of underlying entity.

### 3.1.1 Common Base Model Representation Statements

**Base Model Statements:**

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

The common Base Model Statements above are serialized as URI-identified, reified RDF resources. A Base Model Statement MUST retain its own stable URI and expose its four CSPO positions through links to the corresponding Occurrence resources. Each Occurrence in turn identifies the participating Resource (`player`), its role Kind, and its occurrence Context. This makes the Statement itself addressable for provenance, hierarchy, ordering, derivation, retraction, and references from other Statements.

The following RDF/XML is illustrative. The `bm` namespace is a specification namespace placeholder; the deployed namespace URI MUST be stable and versioned. The four links point to Occurrence resources, not directly to the participating player Resources:

```xml
<rdf:RDF
    xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
    xmlns:bm="https://example.org/augmentation/base-model#">
  <rdf:Description rdf:about="urn:statement:employment:001">
    <rdf:type rdf:resource="https://example.org/augmentation/base-model#Statement"/>
    <bm:contextOccurrence rdf:resource="urn:occurrence:context:001"/>
    <bm:subjectOccurrence rdf:resource="urn:occurrence:subject:001"/>
    <bm:predicateOccurrence rdf:resource="urn:occurrence:predicate:001"/>
    <bm:objectOccurrence rdf:resource="urn:occurrence:object:001"/>
    <bm:assertionStatus>observed</bm:assertionStatus>
  </rdf:Description>

  <rdf:Description rdf:about="urn:occurrence:subject:001">
    <rdf:type rdf:resource="https://example.org/augmentation/base-model#Occurrence"/>
    <bm:player rdf:resource="urn:resource:employee:42"/>
    <bm:roleKind rdf:resource="urn:kind:SubjectKind:Employee"/>
    <bm:occurrenceContext rdf:resource="urn:statement:employment:001"/>
  </rdf:Description>
</rdf:RDF>
```

The example shows the reified CSPO structure and one of its Occurrences; a complete message MUST include or reference all four Occurrences and the Resources, Kinds, and supporting Statements required to interpret them. Where a conventional RDF triple projection is also exposed, standard RDF reification properties MAY be supplied as a compatibility projection. They MUST NOT replace the canonical four-position CSPO links or the Statement URI.

The serialization profile MUST preserve URI identity, datatype and language information for literal-valued source data, source and graph context, Occurrence role Kind, Statement status, derivation links, and provenance. A source blank node that must survive beyond one import scope MUST be assigned a stable scoped identifier before it is referenced across messages. The CSPO Context is a semantic position in the Base Model; it MUST NOT be assumed to be identical to an RDF named-graph boundary.

RDF/XML is graph-based: RDF statement order is not semantic order. Any ordering or containment required by the model MUST be represented by explicit reified Statements and hierarchical relationships, not by XML sibling order. Producers SHOULD emit the canonical RDF/XML profile used by the XSLT mappings. Consumers MUST resolve RDF namespace URIs and Resource URIs rather than relying on chosen prefixes, serialization order, or whitespace.

### 3.1.1.1 Base Model primitive entity object model

The Base Model parser MUST construct a typed, graph-preserving `BaseModelObjectModel` from validated RDF/XML Base Model Statements. This object model is the primitive entity representation used by the Orchestrator and by every augmentation layer. It is the common semantic substrate on which the Aggregation, Alignment, and Activation grammars build their own domain Kinds, productions, and typed object models. RDF/XML remains the interchange and persistence representation. The object model MUST NOT introduce a second identity system or replace the reified Statement graph.

The Base Model is defined by a fixed primitive entity vocabulary and structural profile, not by a layer-style set of grammar root Kinds. Its primitive entities and positional concepts include:

- **Resource:** the identity-bearing semantic entity, addressed by URI and optionally associated with a prime ID;  
- **Occurrence:** a distinct participation of a Resource in a Statement, retaining its player Resource, occurrence Context, CSPO position / role Kind, and applicable provenance;  
- **Statement:** an identifiable, reified semantic occurrence whose Context, Subject, Predicate, and Object positions reference Occurrences;  
- **Kind:** the primitive semantic entity used to represent classifications and domain-level Kind definitions;  
- **Context, Subject, Predicate, and Object:** the four positional projections over Resource Occurrences, not disjoint Resource identity spaces;  
- **ContextKind, SubjectKind, PredicateKind, and ObjectKind:** the primitive CSPO role-Kind families used to type participation in the four positions.

These Base Model entities and role families are primitive metamodel concepts. The Base Model has no layer-style upper grammar and no Base Model `RootKindSet`. In particular, `ContextKind`, `SubjectKind`, `PredicateKind`, and `ObjectKind` describe the primitive CSPO role system; they are not the root Kinds of Aggregation, Alignment, or Activation.

The conceptual object model contains URI-keyed collections or indexes for:

- **Resource objects:** identity-bearing Resources, including their URI, optional prime ID, and references to their Occurrences;  
- **Occurrence objects:** each distinct participation of a Resource in a Statement, retaining its player Resource, Statement context, CSPO position / role Kind, and applicable provenance;  
- **Statement objects:** each reified Statement occurrence, retaining its own identity and references to its Context, Subject, Predicate, and Object Occurrences;  
- **Kind objects:** the primitive Kind entity and all domain-specific Kind Resources represented in the graph, together with their reified definitions, hierarchy, and functional-resolution references.

A Statement object MUST preserve the four CSPO references as distinct Occurrence references. An Occurrence object MUST remain distinct from the Resource that it references. Context, Subject, Predicate, and Object are positional projections over Occurrences and MUST NOT be treated as disjoint Resource identity spaces. A Resource participating in several Statements or CSPO positions MUST therefore remain one Resource with the corresponding distinct Occurrence objects.

Layer-defined Kinds such as `Class`, `Instance`, `Attribute`, `Value`, `Dimension`, `Fact`, `Axis, AxisValue, Context`, `Interaction`, `Role`, and `Actor` are represented as Base Model Resources / Kind entities and are defined through reified Base Model Statements. Their meaning as root Kinds, however, is established only within the corresponding layer's versioned upper grammar. The Base Model object model stores and links these Kind Resources without assigning them to a Base Model root-Kind registry.

The primitive parser MUST retain source Statement identity, source context, assertion / derivation status, temporal and version metadata where available, and provenance links. It MUST preserve nested or hierarchical Statement references and ordering / containment relationships as graph relationships rather than flattening them into an ordered object tree. Unresolved references, incomplete structures, and ambiguous layer-level interpretations MUST remain explicitly represented; the parser MUST NOT discard unmatched or ambiguous input Statements to obtain a convenient object graph.

The `BaseModelObjectModel` is a typed object projection of the RDF graph, not a replacement for the graph. Its serialization back to RDF/XML MUST be semantically round-trippable for all declared invariant fields. It provides the primitive object references and structural guarantees required by every layer parser, while each layer's upper grammar supplies the additional domain semantics.

### 3.1.2 Resources

Everything is a Resource identified by an URI, assigned a Prime Number ID, keeping track of its Occurrences and thus enabling the calculation of their CPPE (Prime Number Contextual Embedding) by means of the product of its Prime Number ID by the Prime Number IDs of the other Resources in their aggregated Occurrences contexts.

### 3.1.3 Occurrences

Participation of a Resource in an Statement occurrence playing a given role Kind in a given occurrence context (Statement) CSPO role. Occurrence role Kinds are of their corresponding CSPO Kinds counterparts (ContextKind, SubjectKind, PredicateKind, ObjectKind) respectively.

### 3.1.4 Context, Subject, Predicate, Object Resources

Context, Subject, Predicate and Object are the positional roles of a Resource Occurrence instance in a Statement occurring context.

The role of a Resource Occurrence in a Statement is typed by its Statement Occurrence position and its Occurrence role type (Kind). A Resource can occur in more than one role Kind or occurrence position type (CSPO) in different Statements with its corresponding occurrence position role Kind type. The type of the role (Kind) of the Resource Occurrence is determined by the type of the position it plays in a given Statement (ContextKind, SubjectKind, PredicateKind, ObjectKind).

Context, Subject, Predicate and Object Resource classes are a “view” of those Resource Occurrences in those given occurrences positions typing Resources by its Statement occurrences position role (CSPO).

#### 3.1.4.1 Context

Resource (URI) whose Occurrences are the Statements in which this Resource URI occurs as a Statement Context.

#### 3.1.4.2 Subject

Resource (URI) whose Occurrences are the Statements in which this Resource URI occurs as a Statement Subject.

#### 3.1.4.3 Predicate

Resource (URI) whose Occurrences are the Statements in which this Resource URI occurs as a Statement Predicate.

#### 3.1.4.4 Object

Resource (URI) whose Occurrences are the Statements in which this Resource URI occurs as a Statement Object.

## 3.2 Statements

A Statement is represented as a tuple:

\<C, S, P, O\>

where (C) is Context, (S) is Subject, (P) is Predicate, and (O) is Object Occurrence objects.

The Context identifies the semantic or source context in which the assertion occurs. The remaining positions express the assertion's subject, relation, and value/entity.

A Statement MUST retain identity as an occurrence where reification, provenance, hierarchy, or references to the Statement itself are required.

### 3.2.1 Raw Statements Interpretation

(Context, Subject, Predicate, Object),

Statement CSPO are considered as Occurrences of instance Resources.

### 3.2.2 Hierarchical Statements Interpretation

Context : (Context, Subject, Predicate, Object),

Statements are considered as Occurrences of a hierarchical parent Statement who is the Statement’s Context Occurrence Resource.

Statements who are Occurrences of Statement Context Resources. Multiple Statements can be Occurrences of the same Statement Occurrence Resource.

Hierarchical Statements Types:

* ContextKind Statements,  
* SubjectKind Statements,  
* PredicateKind Statements,  
* ObjectKind Statements,  
* Aggregation Layer Class Statements (DOM Classes / Instances),  
* Alignment Layer Dimensional Statements (Dimensional Facts),  
* Activation Layer Interaction Statements (DCI Contexts Interactions)

A hierarchical reified Statement's Context Occurrence points to its parent (containing) Statement: the Context Occurrence's `player` resolves to that parent Statement. The same Context Occurrence's `roleKind` resolves to a hierarchy-specific Base Model `ContextKind`, which identifies the relation type / axis (for example, containment, ordering, composition (relationship roles), type hierarchy, or state hierarchy).

Hierarchical Statements encode “order”, “containment”, and other explicitly modeled structural relationships between Statements. The parent Statement and hierarchy axis MUST be represented by the Context Occurrence's player and ContextKind respectively. They MUST NOT be reconstructed from RDF/XML order or inferred solely from the child Statement's Subject, Predicate, or Object.

Subject, Predicate, and Object Kinds describe the typed content of the hierarchical Statement. Where an ordering axis requires position or comparison attributes, those details MAY be carried by the typed statement attributes and graph edges, while the axis identity remains the Context Occurrence's ContextKind.

Statement Context Occurrence role Kind: a hierarchy-specific `ContextKind` identifying the axis / relationship type.

### 3.2.3 Schema Definition Statements Interpretation

(ContextKind, SubjectKind, PredicateKind, ObjectKind),

Statements CSPO are considered by their Occurrence Role Kind or their Occurrence Resource being an instance of a Kind.

### 3.2.4 Statements Reification

Being a Statement an instance of Occurrence, it can play the Occurrence role in an Statement, being it an Statement Context, Subject, Predicate or Object Occurrence. This is the case in which Kind Statements and Hierarchical Statements have a Statement in their Context Occurrence role.

Context, Subject, Predicate, Object (CSPO) Statement Occurrences have a role (Kind) in their given Statement occurring Context.

Kinds: ContextKind, SubjectKind, PredicateKind, ObjectKind (CK, SK, PK, OK) are themselves reifiable as CSPOs (they are Resources) and can participate in a Statement Context as CSPO Occurrences Resources.

## 3.3 Resource and occurrence semantics

An Occurrence represents a Resource's participation in a Statement, including:

- the participating Resource (`player`);  
- the Statement occurrence context;  
- the CSPO position or role Kind;  
- links to the relevant Statement and provenance.

Occurrence identity is distinct from Resource identity. Multiple occurrences may refer to the same Resource while representing different roles, contexts, or times.

## 3.4 Kinds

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

### 3.4.1 Kind type and state

The model distinguishes general structural type from a more specific state:

- A **type Kind** describes shared attributes across occurrences, without fixing every attribute value.  
- A **state Kind** specializes a type Kind by constraining one or more attribute values.

For example, `Employee` may be a SubjectKind under `Person`; `GoogleEmployee` may specialize `Employee` by constraining the employer value to Google.

Kind hierarchies MAY express generalization/specialization through attribute-set inclusion. The exact direction of a “before”, “super”, or “sub” relation MUST be defined consistently by the implementation and exposed explicitly; it MUST NOT be inferred from ambiguous naming alone.

#### 3.4.1.1 Kinds type and state Statements model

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

## 3.5 Kinds as extensional functional definitions

A Kind can be interpreted as an extensional function over its player, attribute, and value sets. Its occurrences supply the mappings between players and attribute/value pairs.

Conceptually:

- CK: `ContextKind(SubjectKind, PredicateKind) -> ObjectKind`  
- SK: `SubjectKind(Subject, Predicate) -> Object`  
- PK: `PredicateKind(Predicate, Subject) -> Object`  
- OK: `ObjectKind(Object, Predicate) -> Subject`

This functional view supports lookup and resolution. It does not imply that all such functions are total or single-valued; cardinality and ambiguity are governed by the relevant grammar and constraints.

## 3.6 Kinds Statements Reification

**ContextKind, SubjectKind, PredicateKind, ObjectKind Statements:**

Kinds are reified as materialized Hierarchical Statements.

Kinds Hierarchical Statements Contexts references the “super” or “previous” Kind in relation to the Kind Statement Occurrence.

Kind Statement Structure:  
Kind : (ParentKind, PlayerTypeOccurrence, AttributeTypeOccurrence, AttributeValueOccurrence).

Kind Statements are Occurrences of Kind Statement ParentKind Resources.

**Context Kind Statement**

ContexttKind : (ContextKind, SubjectKindOccurrence,  PredicateKindOccurrence, ObjectKindOccurrence);  
CK: (CK, SK, PK, OK)

**Subject Kind Statements:**

SubjectKind : (SubjectKindParentContext,  SubjectPlayerTypeOccurrence, PredicateAttributeTypeOccurrence, ObjectAttributeValueOccurrence);  
SK : (SK, S, P, O)

**Predicate Kind Statements:**

PredicateKind : (PredicateKindParentContext, PredicatePlayerTypeOccurrence, SubjectAttributeTypeOccurrence, ObjectAttributeValueOccurrence);  
PK : (PK, P, S, O)

**Object Kind Statements:**

ObjectKind : (ObjectKindParentContext, ObjectPlayerTypeOccurrence, PredicateAttributeTypeOccurrence, SubjectAttributeValueOccurrence)  
OK : (OK, O, P, S)

## 3.7 Kinds Aggregation

Occurrences Kinds are aggregated / resolved by, for example, Subjects (players) sharing the same Predicates (attributes, types) and Subject’s aggregated Predicates (attributes) sharing the same Objects (attribute values, state) for a SubjectKind.

Resulting types / states are merged into the matching type / state Kinds (Statements) and their Attributes and Attribute values are merged, or inferred if not available. This by means of Class, Instance, Attribute and Values equivalence measurements until the case where two entities are deemed of being “equals” (same as). Methods: Class, Instance, Attribute, Value Matching Inference.

### 3.7.1 Context Kind

PlayerType: SubjectKind  
AttributeType: PredicateKind  
ValueType: ObjectKind

The Statement Context Occurrence ContextKind role Kind type aggregates the S, P, O occurrences role Kinds Player, Attribute and Values instead of the occurrences Resources. The aggregation process is the same as that of other Kind types: find / group by shared attributes: Predicate Kind (type aggregation), find / group by shared attribute values: Object Kind (state aggregation).

For example, for an Statement whose SPO Occurrences role Kinds are: (Employee, WorkingRelationship, Employee), a “dimensional” ContextKind “Employment” can be aggregated.

### 3.7.2 Subject Kind

PlayerType: Subject  
AttributeType: Predicate  
ValueType: Object

Aggregates a set of Statements Occurrences whose Subjects share common Predicates and those Predicates share common Objects.

For example, for an Statement whose SPO Occurrences Resources are: (:Peter, :worksFor, :someEnterprise), a SubjectKind “Employee” (type) / “SomeEnterpriseEmployee” (state) can be aggregated.

### 3.7.3 Predicate Kind

PlayerType: Predicate  
AttributeType: Subject  
ValueType: Object

Aggregates a set of Statements Occurrences whose Predicates share common Subjects and those Subjects share common Objects.

For example, for an Statement whose SPO Occurrences Resources are: (:Peter, :worksFor, :someEnterprise), a PredicateKind “WorkingRelationship” (type) / “WorkingRelationshipAtSomeEnterprise” (state) can be aggregated.

### 3.7.4 Object Kind

PlayerType: Object  
AttributeType: Predicate  
ValueType: Subject

Aggregates a set of Statements Occurrences whose Objects share common Predicates and those Predicates share common Subjects.

### 3.8 Kinds as Grammatical and Functional Entities

For example, for an Statement whose SPO Occurrences Resources are: (:Peter, :worksFor, :someEnterprise), a ObjectKind “Employer” (type) / “PeterEmployer” (state) can be aggregated.  
In a conventional formal grammar, a nonterminal represents an abstract syntactic category. For example:

\\\[ Person \\rightarrow Name\\;Age\\;Address \\\]

In the Unified Model, `Person` may be represented by a Kind.

A Kind therefore has at least two complementary interpretations:

- **Grammatical interpretation:** identifies a category of structures that can be recognized through production rules. Kinds as Non terminals.  
- **Functional interpretation:** resolves what a recognized structure represents or what role it fulfills in a larger semantic or operational context. Kinds as extensional functional definitions.

# 4\. Hierarchical Statements and contextual axes

Hierarchical Statements provide a structural mechanism for representing production composition and parsed structures.

Rather than representing a production's right-hand side exclusively as an external sequence of grammar symbols, the model may represent its members and their relationships through hierarchical Statement relationships.

## 4.1 Purpose

Hierarchical Statements provide the compositional representation used by grammars, parse structures, production definitions, production occurrences, dimensional structures, and interaction models.  
Hierarchical Statements represent relationships among Statements and support at least four distinct axes:

1. **Containment:** structural inclusion, composition, aggregation, or ownership.  
2. **Ordering:** sequence, precedence, or relative position.  
3. **Type hierarchy:** specialization and generalization among Kinds.  
4. **State hierarchy:** classification and refinement of states.

These axes are complementary but must not be conflated.

Containment MUST NOT imply ordering. Ordering MUST be represented explicitly whenever sequence matters.

## 4.2 Hierarchical structure

A hierarchical structure can be modeled as:

Context : (Context, Subject, Predicate, Object)

Statements are considered as Occurrences of a hierarchical parent Statement who is the Statement’s Context Occurrence Resource.

Statements who are Occurrences of Statement Context Resources. Multiple Statements can be Occurrences of the same Statement Occurrence Resource.

For a hierarchical Statement `H`, its `contextOccurrence` is the authoritative parent link: the Resource played by that Context Occurrence MUST resolve to the parent / containing Statement. The `roleKind` of that same Context Occurrence MUST resolve to a Base Model `ContextKind` specialization that identifies the hierarchy relation type / axis. Thus, the parent is carried by the Context Occurrence's `player`; the hierarchy axis is carried by that Context Occurrence's `ContextKind`. These are separate semantics and MUST NOT be conflated.

The standard axis specializations include containment, ordering, type hierarchy, and state hierarchy. A grammar MAY define more specific ContextKinds under those axes. Subject, Predicate, and Object Kinds continue to describe the typed content of the hierarchical Statement; they do not replace the Context Occurrence's parent-and-axis contract.

## 4.3 Context and ContextKind

A ContextKind aggregates the SubjectKind, PredicateKind, and ObjectKind pattern of a Statement context. It can therefore describe a recurring semantic situation or domain context.

For example, a contextual pattern involving an Employee, a WorkingRelationship, and an Employer may contribute to an `Employment` ContextKind.

For a hierarchical Statement, the Context Occurrence's `player` identifies the parent Statement, and the Context Occurrence's `roleKind` is a `ContextKind` identifying the hierarchy relation type / axis. For example, `ContainmentContextKind`, `OrderingContextKind`, `TypeHierarchyContextKind`, and `StateHierarchyContextKind` distinguish the corresponding relationship semantics while the Context Occurrence continues to point to the parent Statement.

Context and ContextKind participate in determining the interpretation of hierarchical Statements. The axis MUST be obtained from the Context Occurrence's role Kind, not guessed from the parent's content or from the child Statement's serialization order.

- A **Context** identifies the scope in which a Statement or relationship is interpreted.  
- A **ContextKind** identifies the semantic nature of that context.  
- A **Kind** identifies semantic classifications and functional resolution entities.

The exact CSPO serialization must reuse the original model's definitions.

The parser considers Context and ContextKind when selecting candidate productions.

## 4.4 Containment and ordering

Examples:

```
PersonDescription
  ├── IdentityStatement
  ├── NameStatement
  └── AgeStatement
```

```
Behavior
  ├── 1. InputSpecification
  ├── 2. Preconditions
  ├── 3. Transformation
  ├── 4. OutputSpecification
  └── 5. Postconditions
```

The first expresses containment. The second expresses both containment and an explicit order.

### **4.4.1 Containment**

Containment expresses that a Statement or production contains other Statements or production instances.

```
PersonDescription
 ├── IdentityStatement
 ├── NameStatement
 └── AgeStatement
```

Containment establishes structural composition. It does not, by itself, establish an order among the contained elements.

### **4.4.2 Ordering**

Ordering expresses sequence, precedence, or execution order where the semantics of a structure require it.

```
Behavior
 ├── 1. InputSpecification
 ├── 2. Preconditions
 ├── 3. Transformation
 ├── 4. OutputSpecification
 └── 5. Postconditions
```

Containment and ordering must be represented independently. In particular, containment must not be interpreted as implying sequence.

This distinction is necessary because RDF graphs are fundamentally unordered. Any meaningful order must be explicitly represented.

## 4.5 Type and state hierarchies

Hierarchical axes can express type generalization and state progression. A state network may record Previous, Current, and Next states (PCN), including event/time context.

The system MUST distinguish:

- a type hierarchy (classification and subsumption);  
- a state hierarchy (possible or observed states);  
- an event sequence (ordered occurrences);  
- a causal transition (a transition supported by execution provenance or an explicit causal relation).

Structural ordering alone MUST NOT be treated as proof of causation.

## 4.6 Containment axis

Containment establishes structural inclusion, composition, aggregation, or ownership. It provides evidence for:

- Production boundaries.  
- Parent-child relationships.  
- Constituent membership.  
- Recursive production structures.  
- Aggregate recognition.

Containment is distinct from ordering.

## 4.7 Ordering axis

Ordering establishes sequence, precedence, or relative position among Statements.

Ordering is significant where the grammar defines an ordered production or where an execution sequence is explicitly represented. The parser must not infer semantic ordering solely from incidental Statement arrival order.

## 4.8 Type hierarchy

Type hierarchies describe specialization and generalization relationships among Kinds.

Example:

```
Resource
└── Person
    └── Employee
        └── Manager
```

Type hierarchy relationships constrain Kind compatibility and production selection.

## 4.9 State hierarchy

State hierarchies describe classifications and refinements of states.

Example:

```
EmploymentState
├── Active
│   ├── Probationary
│   └── Permanent
└── Inactive
    ├── Suspended
    └── Terminated
```

State classification is not automatically a temporal state transition. A transition requires an explicit behavioral or transformation production.

## 4.10 Recursive hierarchical composition

Hierarchical relationships may be recursive. A Statement may contain other Statements, which may themselves contain further Statements.

```
EmployeeDescription
 ├── PersonDescription
 │    ├── IdentityStatement
 │    ├── NameStatement
 │    └── AgeStatement
 └── EmploymentDescription
      ├── EmployerStatement
      ├── PositionStatement
      └── SalaryStatement
```

A generalized composition may be expressed as:

\\\[ S \\rightarrow K(S\_1,S\_2,\\ldots,S\_n) \\\]

where \\(K\\) is the Kind that resolves the composition of its constituent Statements.

A hierarchical Statement structure may serve different ontological roles, including:

- An actual parse tree.  
- A production definition.  
- An occurrence of a production.

These roles may share an underlying representation mechanism, but they must remain distinguishable through their semantic classification and functional roles.

# 17\. Application Intelligence Augmentation pipeline

A sequential message driven execution model, the Augmentation Pipeline performs, by means of message exchange streams processing, the Semantic Streams Augmentation of raw RDF CSPO URIs Quads input Statements (from configurable Datasources, by means of appropriate system Statements) into executable Augmentation “views”, models of knowledge gathered by means of (1) Aggregation, (2) Alignment and (3) Activation of Statements (messages) Augmentation layers pipeline phases encoded as corresponding layers domain models Statement types structures.

Augmentation “orchestration” Agent has the responsibility of managing an unified underlying base model of which Aggregation, Alignment and Augmentation Agents have domain “views” of the underlying unified base model in respect to their own domain's responsibilities. Each Augmentation layer Agent is responsible for translating to each Augmentation layer “view” (domain model) Messages to Agents for processing (merge) and from Agents models to Augmentation Base Model for consumption and synchronization of the underlying base model.

Augmentation and Augmentation layers Agents hold “state” (graphs) of previously acquired knowledge given its past message exchange inputs in their corresponding level domain of abstraction. Each layer is considered to be a “lower level” representation of an upper / following layer level of domain knowledge, from raw Statements to executable models. The previous state is used for Aggregation, Alignment and Activation of current input knowledge.

This “blackboard” approach is intended to be implemented in a reactive functional streams pipeline manner where each agent consumes and produces knowledge asynchronously and in parallel.

Leverage Resource Content Types, JAF: JavaBeans Activation Framework, for implementing the DCI / DDD Design Pattern in the Activation layer. Resources Content Types and their corresponding verbs / operations determined by Activation contextual interaction roles.

## 17.1 Three layers

The augmentation pipeline consists of three sequential but asynchronously coordinated layers:

| Layer | Domain view | Primary responsibility | Typical inference |
| :---- | :---- | :---- | :---- |
| Aggregation | Class, Instance, Attribute, Value; Resource/Occurrence/Kind | Infer intra-source types, roles, and structural patterns. | Kind and schema discovery. |
| Alignment | Dimension, Fact, Axis, AxisValue | Match and align entities, schemas, relations, dimensions, and state networks across sources. | Equivalence, compatibility, completion, and translation. |
| Activation | Interaction, Context, Role, Actor | Materialize executable contexts, role behaviors, interactions, and state transitions. | Use-case and behavior recognition/execution. |

Each layer is a domain-model view over the same unified underlying Base Model. The layers MUST NOT create disconnected competing sources of semantic truth.

### 17.1.1 Unified Underlying Base Model

The Augmentation Orchestration Agent manages the unified underlying Base Model graph and exposes it as a publish / subscribe endpoint. The graph is stored and exchanged as RDF, with RDF/XML as the standard serialized representation of snapshots, event payloads, and deltas. The orchestrator sends Base Model RDF/XML messages to Aggregation, Alignment, and Activation and receives RDF/XML messages back from each of those layers. The exchange is bidirectional: the orchestrator fans out source and previously accepted derived Statements; each layer returns its accepted results after unfolding them into Base Model Statements.

The Base Model is a **primitive entity object model**, not a fourth augmentation-layer upper grammar and not a collection of grammar root Kinds. Its primitive semantic substrate consists of Resource, Occurrence, Statement, and Kind entities, together with the Context, Subject, Predicate, and Object positional projections and the ContextKind, SubjectKind, PredicateKind, and ObjectKind role families. These concepts define how graph identity, participation, reified assertions, and CSPO positions are represented. They are parsed by the Base Model primitive parser into `BaseModelObjectModel`.

The Aggregation, Alignment, and Activation grammars build upon these primitives. Their domain Kinds are represented as Resource / Kind entities in the Base Model; their domain-view definition Statements are themselves reified Base Model Statements; and their runtime objects preserve links to the underlying Base Model Resources, Occurrences, and Statements. The Base Model supplies the common identity and structural model, while each layer upper grammar supplies its own semantic categories, productions, constraints, and resolution rules.

Each layer owns a persistent domain-view graph and a declarative upper ontology / grammar for that view. Its domain graph is also represented as RDF and serialized as RDF/XML, using the layer's vocabulary and reified view-Statement resources where a view assertion must be identified, referenced, or traced. Aggregation uses Class, Instance, Attribute, and Value structures; Alignment uses Dimension, Fact, Axis, and Value structures (with `AxisValue` permitted as an explicitly mapped API label); Activation uses Interaction, Context, Role, and Actor structures. These are different semantic views over the same underlying Resources and evidence, not separate authoritative identity stores.

Every layer MUST be supplied with a versioned Base-Model-to-domain-view XSLT transformation and a corresponding domain-view-to-Base-Model XSLT transformation. The inbound transformation consumes the canonical Base Model RDF/XML message and emits that layer's domain-view RDF/XML Statements. After the layer's SGE processing and merge, the outbound transformation consumes the accepted merged domain-view RDF/XML and emits a Base Model RDF/XML delta. The orchestrator validates and applies that delta to the unified Base Model, then publishes the resulting event to the layers whose declared dependencies or subscriptions make them relevant.

The upper ontology / grammar defines the semantic mapping and admissible structures; XSLT performs the deterministic representation projection between RDF/XML vocabularies. XSLT MUST NOT be treated as a substitute for grammar induction, recognition, semantic resolution, or generative merge, which remain responsibilities of the SGE. Mapping and stylesheet versions MUST be recorded with each transformation result.

Message and graph IO, XSLT invocation, repository reads and writes, broker publication, and state synchronization MUST be managed behind explicit functional State / IO boundaries. Semantic transformations SHOULD be pure and deterministic for a fixed input graph, stylesheet version, mapping version, and parameters. The State / IO boundary records the sequence and outcome of external effects so that processing can be replayed and audited.

**Base Model primitive entity signatures:**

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

These signatures define the primitive Base Model entities and their structural relationships. They do not constitute a `RootKindSet_Base`; the Base Model has no layer-style upper grammar. The Base Model primitive parser uses them as the fixed structural profile for decoding and validating RDF/XML Statements. The Kind Resources named in layer domain-view definitions are stored in this primitive model; their status as grammar root Kinds is scoped to their owning layer upper grammar.

### 17.1.2 Streaming Agents Augmentation Pipeline

The core of the framework is the Augmentation pipeline. It orchestrates Aggregation, Alignment, and Activation of input Resources in a streaming fashion through RDF/XML messages. The orchestrator is the exchange boundary and shared Base Model authority: it publishes Base Model snapshots or deltas to the relevant layer input streams and consumes the Base Model deltas returned by each layer after that layer has unfolded its accepted domain-view result.

Each pipeline Agent Service holds state derived from its previous interactions. A layer's state is an RDF graph of known domain-view Statements at that layer's level of abstraction, together with references to the Base Model version, source Statements, grammar version, mapping version, and transformation version from which the view was produced. The layer MUST be able to rebuild or reconcile its view from a Base Model snapshot plus subsequent deltas.

## 17.2 Layers Apply, Fold, Merge, and Unfold

Each augmentation agent implements a common processing pattern. The message crossing the orchestrator/layer boundary is a Base Model RDF/XML message whose semantic payload consists of URI-identified, reified CSPO Statements. The layer's internal domain-view graph is also RDF/XML, but uses that layer's vocabulary and upper grammar.

- **Apply:** accept or select relevant Base Model RDF/XML events, check routing and dependency scope, retrieve the current domain-view state, and coordinate the layer's event processing.  
- **Fold:** first transform the incoming Base Model RDF/XML Statements into the layer's domain-view RDF/XML Statements using that layer's versioned XSLT stylesheet and mapping. Then perform grammar induction/refinement and recognition over the folded view using the SGE.  
- **Merge:** perform layer-specific inference, matching, aggregation, alignment, or activation over the folded RDF graph; apply the layer's upper grammar for bounded generative derivation, validation, and materialization.  
- **Unfold:** transform the accepted merged domain-view RDF/XML Statements back into reified Base Model RDF/XML Statements using the corresponding versioned XSLT stylesheet; validate and publish the resulting Base Model delta to the Orchestrator.

The Fold and Unfold XSLT transformations MUST preserve stable Resource, Occurrence, Statement, and Context identities wherever the mapping is identity-preserving. They MUST also preserve source references, assertion status, derivation provenance, and grammar/mapping versions. A generated domain-view construct that has no direct Base Model counterpart MUST be represented on Unfold as an explicitly derived Base Model Statement with its own stable identity and provenance; it MUST NOT be silently substituted for an observed source Statement.

The general sequence is:

1. The Orchestrator validates incoming Base Model RDF/XML and parses its reified CSPO Statements with the Base Model primitive parser into the `BaseModelObjectModel`; it publishes the corresponding RDF/XML snapshot or delta to the relevant layer.  
2. The layer validates the message and resolves its Base Model, schema, ontology, mapping, XSLT, root-Kind registry, and grammar versions.  
3. The Base-to-layer XSLT transforms the reified CSPO input Statements into the layer's RDF/XML domain view.  
4. The layer's grammar-level parser dispatches the folded Statements against the root Kinds declared by the layer's domain-view definition Statements and parses them into its typed `ObjectModel_L`, retaining the defining root-Kind references, Statement definitions, occurrence references, parse forest, validation status, and provenance.  
5. The SGE performs induction/refinement and recognition over that object model. The Merge stream consumes the typed model as an immutable functional / monadic value and returns an updated model plus candidate or accepted derived Statements.  
6. Derived or materially revised domain-view Statements are parsed through the same layer parser and incorporated into the typed model only after the applicable grammar and validation rules succeed.  
7. The accepted merged object model is serialized losslessly into the layer's RDF/XML domain-view representation. The layer-to-Base XSLT transforms that representation into a Base Model RDF/XML delta.  
8. The Orchestrator parses the returned delta with the Base Model primitive parser, validates and applies it to the unified graph / object model, records the derivation, and redistributes the accepted delta as appropriate.

| Phase | Representation and transformation | Semantic responsibility |
| :---- | :---- | :---- |
| **Fold** | Base Model RDF/XML → layer domain-view RDF/XML by XSLT → typed `ObjectModel_L` by the layer parser | SGE grammar induction/refinement and recognition in the layer view |
| **Merge** | `ObjectModel_L` → updated `MergedModel_L` and parsed derived Statements | Apply upper grammar, bounded derivation, semantic validation, and materialization as functional stream computations |
| **Unfold** | `MergedModel_L` → layer domain-view RDF/XML → Base Model RDF/XML delta by XSLT | Preserve identity/provenance and project accepted results for publication |

XSLT is the representation-mapping mechanism, not the source of semantic truth. The SGE and the layer upper grammar remain responsible for deciding what the folded structures mean and which merged results are accepted. The pipeline orchestrator coordinates the agents, maintains the unified underlying model, and prevents a layer's output from being mistaken for an already accepted Base Model update. Each layer consumes and publishes RDF/XML Base Model messages through the unified endpoint.

## 17.3 Resources Activation

Resource Activation is performed in the Activation Augmentation Pipeline layer merge phase. Consumed (Augmentation listened) Augmentation Underlying Base Model Statements are “folded” into Activation domain view model (Interaction, Context, Role, Actor) Statements, for example, and “merged” by means of Interactions, Contexts, Roles and Actors aggregation.

Leverage Resource Content Types, JAF: JavaBeans Activation Framework, for implementing the DCI / DDD Design Pattern in the Activation layer. Resources Content Types and their corresponding verbs / operations determined by Activation contextual interaction roles.

## 17.3.1 Functional State IO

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

The `MergedModel_L` MUST contain the accepted updated domain-view object model and the corresponding derived / revised Statement references. Candidate and rejected structures MAY remain available as separately classified results, but MUST NOT be confused with accepted model state. The accepted model is serialized to its layer RDF/XML view only at the explicit Unfold boundary; XSLT then projects that RDF/XML into Base Model RDF/XML. The parser and Merge core MUST NOT perform broker publication or repository mutation as hidden effects. Those operations remain explicit IO actions managed by the State / IO runtime, with checkpoint, replay, idempotency, and provenance metadata.

### 17.3.1.1 Homoiconic Approach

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

## 17.4 Layer-specific upper grammars

The Base Model is the shared primitive entity representation on which the three augmentation-layer upper grammars build. It provides the Resource, Occurrence, Statement, and Kind primitives, the CSPO positional model, and the structural profile used to parse reified RDF/XML Statements. It is not treated as a fourth layer upper grammar and has no Base Model `RootKindSet`.

Each augmentation layer MUST have its own upper grammar describing its domain-view schema, permitted structures, constraints, and derivation semantics. The Aggregation, Alignment, and Activation upper grammars are built upon the Base Model primitives: their root Kinds are declared by the distinct components of their own domain-view definition Statements, and their definitions and runtime view Statements are represented through Base Model Resources, Occurrences, and reified Statements.

The layer's domain-view definition Statements are the schema-level foundation of that layer's grammar. The distinct components named by those definition Statements are the root Kinds of the corresponding layer upper grammar. These root Kinds are layer-scoped semantic categories represented as Base Model Kind / Resource entities. The upper grammar is therefore not bootstrapped from arbitrary observed instance data alone: its root semantic categories are established by the explicit domain-view definitions, while productions and refinements MAY additionally be induced from observed and derived data.

The layer's folded domain-view schema Statements constitute the source of that grammar:

\[ `\Gamma`{=tex}\_L \= Interpret(FoldedSchema\_L, BaseModelObjectModel, RootKinds\_L) \]

The upper grammar governs recognizable structures, its layer-scoped root Kinds and their specializations, productions, containment and ordering, constraints, attributes, dimensional requirements, semantic resolution, and merge policies. It MUST use the Base Model primitive object model for identity, Statement / Occurrence references, and provenance, but MUST NOT redefine the primitive entities or treat them as its root Kind set. Root Kinds are semantic grammar symbols, not necessarily exclusive object classes, and a layer grammar MAY have multiple root Kinds rather than one synthetic start symbol.

### 17..4.1 Aggregation upper grammar

The Aggregation upper grammar describes:

- Composition.  
- Containment.  
- Aggregate membership.  
- Structural grouping.  
- Recursive semantic structures.  
- Cardinality.  
- Ordering where relevant.

Example:

```
Organization
    -> OrganizationIdentity
       Department+

Department
    -> DepartmentIdentity
       Employee*
```

Describes Resource, Occurrence, Class/Instance, Attribute/Value, and Kind patterns. It supports structural classification, shared-property detection, and candidate Kind/production induction from raw Statements.

Aggregation Grammar Hierarchical Schema Statement:

```
Class : (Class, Instance, Attribute, Value)
```

The distinct components `Class`, `Instance`, `Attribute`, and `Value` are the Aggregation upper grammar's root Kinds. Each line identifies one production and its one canonical reified CSPO Statement type. The same type is used for induction, recognition, and generation; an alternative tuple is a different production, not another variant of the same production.

### 17.4.2 Alignment upper grammar

Describes Dimensions, Facts, Axes, AxisValues, correspondences, compatibility, and transformations. It supports cross-source matching, dimensional projection, ordering, state networks, and semantic translation.

The Alignment upper grammar describes:

- Kind correspondence.  
- Structural equivalence.  
- Specialization and generalization.  
- Attribute correspondence.  
- Dimensional facts.  
- Contextual compatibility.  
- Translation.  
- Confidence and evidence.  
- Unresolved mappings.

Alignment  Grammar Hierarchical Schema Statement:

```
Dimension : (Dimension, Fact, Axis, Value)
```

The distinct components `Dimension`, `Fact`, `Axis`, and `Value` are the Alignment upper grammar's root Kinds. Each line identifies one production and its one canonical reified CSPO Statement type. The same type is used for induction, recognition, and generation; an alternative tuple is a different production, not another variant of the same production. `Value` is the grammar-defined root Kind in these Statements; `AxisValue` is a domain-view label or API alias only where an explicit mapping preserves the same `Value` role and does not change the grammar Statement definition.

### 17.4.3 Activation upper grammar

Describes Contexts, Interactions, Roles, Actors, behavior definitions, behavior occurrences, execution context, preconditions, transformations, outputs, and postconditions.

The Activation grammar describes:

- Behavior definitions.  
- Behavior invocations.  
- Input and output structures.  
- Preconditions.  
- Transformations.  
- Postconditions.  
- State assignments.  
- Execution context.  
- State-transition provenance.

Activation Grammar Hierarchical Schema Statement:

```
Interaction : (Interaction, Context, Role, Actor)
```

The distinct components `Interaction`, `Context`, `Role`, and `Actor` are the Activation upper grammar's root Kinds. Each line identifies one production and its one canonical reified CSPO Statement type. The same type is used for induction, recognition, and generation; an alternative tuple is a different production, not another variant of the same production. They establish the semantic entry points through which behavior definitions, invocations, role participation, and actor participation are recognized and derived.

## 17.8 Augmentation Layers Agents

What layers consume / produce and how apply, fold, merge and unfold performs on each layer state graph.

### 17.8.1 Augmentation Orchestrator Service Agent

The Augmentation Orchestrator Service Agent is the bidirectional messaging coordinator and repository-facing owner of the unified Base Model representation. It maintains or coordinates access to the common RDF graph, exposes its snapshots and deltas as RDF/XML messages, and communicates to and from the Aggregation, Alignment, and Activation layer agents. The orchestrator does not perform the layers' domain-specific merge logic; it routes, validates, versions, applies, and republishes their Base Model messages.

The Orchestrator MUST:

1. Accept source-adapter events and normalize them into URI-identified, reified Base Model CSPO Statements serialized as RDF/XML.  
2. Maintain the current Base Model graph/version and the event history needed for incremental processing, checkpointing, and replay.  
3. Publish full snapshots or scoped Base Model deltas to each relevant layer input stream. Messages MUST identify the target layer, Base Model version, event type, schema version, and correlation/causation identifiers.  
4. Receive each layer's unfolded Base Model RDF/XML result, validate the RDF/XML syntax and Base Model structure, and verify the referenced source Statements, Resource identities, provenance, and transformation metadata.  
5. Apply accepted layer deltas to the unified graph without overwriting source assertions or collapsing distinct Resource identities merely because a layer derived a correspondence.  
6. Record the producing layer, source event, layer-view version, upper-grammar version, XSLT stylesheet and mapping versions, derivation identifiers, and resulting Base Model version.  
7. Redistribute accepted deltas to dependent layers and subscribers according to declared layer dependencies, subscriptions, and routing policy.  
8. Detect replayed or cyclic publications using message IDs, idempotency keys, correlation/causation chains, producer identity, and Base Model versioning.  
9. Support snapshot/replay, retry, dead-letter routing, backpressure, and observable delivery outcomes.

The normal exchange is mediated by the Orchestrator: `Orchestrator → Layer` carries Base Model RDF/XML snapshots/deltas for folding; `Layer → Orchestrator` carries the unfolded Base Model RDF/XML delta and result metadata. A layer MAY expose its domain-view graph for diagnostics or persistence, but that view is not accepted as a Base Model update until its Unfold transformation has produced and validated the canonical Base Model representation.

The Orchestrator MUST distinguish an event received from a source adapter, an event sent to a layer, a layer result received, and a Base Model delta accepted for publication. Receipt of a layer message alone MUST NOT be interpreted as successful application of its delta. Publication and repository mutation remain explicit IO effects governed by the functional State / IO boundary.

### 17.8.2 Aggregation Layer Service Agent

The Aggregation Layer is responsible for transforming source-level Base Model Statements into structurally classified and semantically enriched representations. Its primary purpose is to discover and infer the underlying Resource, Occurrence, Kind, Class, Instance, Attribute, and Value structures that characterize the entities and relationships represented by the incoming data.

The Aggregation Layer operates through its domain-model view, expressed by the Aggregation upper grammar:

```
Class : (Class, Instance, Attribute, Value)
```

The Semantic Grammar Engine (SGE) supports this process through grammar induction, hierarchical Statement recognition, Kind resolution, structural unification, constraint evaluation, and generative semantic derivation.

#### 17.8.2.1 Aggregation Layer Apply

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

#### 17.8.2.2 Aggregation Layer Fold

The Fold operation translates the incoming unified Base Model representation into the Aggregation domain-model view.

The Aggregation Agent MUST begin Fold by applying its versioned Base-Model-to-Aggregation XSLT stylesheet to the incoming Base Model RDF/XML message. The stylesheet maps reified CSPO Statements, Resource Occurrences, Kinds, and source contexts into Aggregation RDF/XML view Statements. Its output MUST use the Aggregation vocabulary and retain links to the original Base Model Statement and Occurrence URIs. The resulting folded structures are expressed through the Class, Instance, Attribute, and Value model.

The XSLT mapping MUST be selected against the message's declared Base Model schema version and the active Aggregation mapping version. The XSLT transformation MUST be deterministic for the same RDF graph, stylesheet, and parameters. It MUST NOT infer that similarly shaped Resources are identical; identity resolution and structural classification remain SGE responsibilities during recognition and merge.

The Aggregation parser MUST parse the resulting Aggregation RDF/XML view Statements against the Aggregation upper grammar and its root-Kind set `{Class, Instance, Attribute, Value}`, then materialize an `AggregationObjectModel`. Each `Class`, `Instance`, `Attribute`, and `Value` object MUST preserve its exact grammar-defined tuple positions, resolved root-Kind identity, reified view-Statement URI, links to source Base Model Statements / Occurrences, hierarchy, and observed-versus-derived status. The parser's model and parse-result envelope are the input to Aggregation Merge; the XSLT output document alone is not the Merge object model.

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

#### 17.8.2.3 Aggregation Layer Merge

The Merge operation applies the Aggregation upper grammar to derive new semantic structures from the recognized and resolved folded Statements. Its input is the immutable `AggregationObjectModel` emitted by the Aggregation parser, delivered through the Aggregation Merge reactive stream. Merge MUST operate on the typed Class / Instance / Attribute / Value objects, each resolved against the Aggregation root-Kind set, and their retained Statement / Occurrence references rather than treating raw RDF/XML as its domain object model. Accepted derived Aggregation Statements MUST be parsed through the Aggregation parser and reflected in the returned `MergedAggregationObjectModel` before that model is made available to subsequent merge operations.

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

#### 17.8.2.4 Aggregation Layer Unfold 

The Unfold operation transforms the resulting Aggregation domain view back into the unified Base Model representation.

The Aggregation Agent MUST begin Unfold by applying its versioned Aggregation-to-Base-Model XSLT stylesheet to the accepted merged Aggregation RDF/XML view. The stylesheet translates accepted Class, Instance, Attribute, Value, Kind, and hierarchical structures into corresponding reified CSPO Base Model Statements and Resource Occurrence relationships. It MUST reuse original Resource and Statement URIs when the result refers to the same semantic entities/assertions, and MUST allocate stable new URIs for genuinely derived Resources, Occurrences, and Statements according to the Registry/Naming policy.

The output MUST be a Base Model RDF/XML delta, not an untyped Aggregation document. The delta MUST be validated against the Base Model schema and carry the Aggregation grammar, mapping, XSLT, input snapshot, and derivation identifiers before publication to the Orchestrator.

The unfolding transformation MUST preserve:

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

### 17.8.3 Alignment Service Agent

The Alignment Layer is responsible for establishing semantic correspondences and relationships between structures represented in the Aggregation domain view and structures originating from different sources or domain models.

Its main purpose is to align entities, Kinds, attributes, relationships, and dimensional structures, enabling the framework to recognize equivalent or compatible concepts, complete supported semantic relationships, and derive coherent cross-source representations.

The Alignment Layer operates through its domain-model view, expressed by the Alignment upper grammar:

```
Dimension : (Dimension, Fact, Axis, Value)
```

The Alignment Agent uses this representation to express N-ary dimensional relationships and to compare semantic structures whose original representations may differ.

#### 17.8.3.1 Alignment Layer Apply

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

#### 17.8.3.2 Alignment Layer Fold

The Fold operation translates incoming Base Model and Aggregation Statements into the Alignment domain view.

The Alignment Agent MUST begin Fold by applying its versioned Base-Model-to-Alignment XSLT stylesheet to the incoming Base Model RDF/XML message. The stylesheet maps relevant reified source and Aggregation-derived Statements into Alignment RDF/XML view Statements, converting the structures into dimensional facts, dimensions, axes, and axis values. Each generated dimensional fact and axis value MUST retain references to the Base Model Statements and, where applicable, the Aggregation-derived Statements from which it was projected.

The transform MUST preserve source and target Resource identities and distinguish an asserted source fact from a derived dimensional representation. The XSLT mapping establishes the representational projection; correspondence recognition, dimensional compatibility, and semantic translation remain SGE responsibilities.

The Alignment parser MUST parse the resulting Alignment RDF/XML view Statements against the Alignment upper grammar and its root-Kind set `{Dimension, Fact, Axis, Value}`, then materialize an `AlignmentObjectModel`. Each `Dimension`, `Fact`, `Axis`, and grammar-defined `Value` object MUST preserve its exact tuple positions, resolved root-Kind identity, reified view-Statement URI, references to the source Base Model and Aggregation Statements, axis/value relationships, correspondence classification, and unresolved / ambiguous status. The parser's model and parse-result envelope are the input to Alignment Merge; the XSLT output document alone is not the Merge object model.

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

- Dimension, Fact, Axis, and Value patterns.  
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

#### 17.8.3.3 Alignment Layer Merge

The Merge operation applies the Alignment upper grammar to derive semantic correspondences and aligned structures from recognized and dimensionally represented input Statements. Its input is the immutable `AlignmentObjectModel` emitted by the Alignment parser, delivered through the Alignment Merge reactive stream. Merge MUST operate on the typed Dimension / Fact / Axis / Value objects, each resolved against the Alignment root-Kind set, and their retained Statement / Occurrence references. Accepted derived dimensional facts, correspondences, mappings, and transformations MUST be parsed through the Alignment parser and reflected in the returned `MergedAlignmentObjectModel` before that model is made available to subsequent merge operations.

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

#### 17.8.3.4 Alignment Layer Unfold

The Unfold operation transforms the accepted Alignment domain-view structures into the unified Base Model representation.

The Alignment Agent MUST apply its versioned Alignment-to-Base-Model XSLT stylesheet to the accepted merged Alignment RDF/XML view. The stylesheet converts dimensional facts, dimensions, axes, axis values, Kinds correspondences, mappings, and transformations into reified Base Model CSPO Statements and associated Resource Occurrence structures. The resulting Base Model RDF/XML delta MUST retain both sides of each correspondence and its classification; it MUST NOT replace distinct source identities with a single identity unless an explicit identity-resolution policy has accepted that operation.

The output delta MUST preserve the Alignment grammar, mapping, XSLT, input Base Model version, dimensional fact identities, and derivation provenance. It MUST be validated as Base Model RDF/XML before it is published to the Orchestrator.

The transformation MUST preserve:

- The identities of the original source and target Resources.  
- References to the source Statements and Aggregation-derived structures.  
- Dimensional fact, dimension, axis, and value identities.  
- Alignment classifications and correspondence types.  
- Mapping and transformation definitions.  
- Supporting evidence and confidence information.  
- Grammar versions and derivation provenance.  
- Unresolved or ambiguous correspondence status.

Unfolding MUST publish explicit alignment Statements rather than silently rewriting the original source structures into a common representation.

The resulting semantic delta MAY include accepted correspondences, dimensional facts, axis and value mappings, completed relationships, and explicit transformation definitions.

The delta is published to the unified Base Model endpoint and made available to downstream layers, particularly Activation, which may use the aligned facts and relationships to derive behavioral contexts, interactions, roles, actors, and state transitions.

The Alignment Agent MUST preserve the distinction between a correspondence proposal, a validated mapping, and an authoritative identity resolution. Destructive source updates or external write-back require explicit authorization and datasource transaction policies.

### 17.8.4 Activation Service Agent

The Activation Layer is responsible for interpreting the aligned semantic structures as executable domain knowledge. Its principal purpose is to identify and derive application use cases, interaction contexts, roles, actors, behavioral definitions, behavioral occurrences, and state transitions.

The Activation Layer uses the DCI domain-model view, expressed by the Activation upper grammar:

```
Interaction : (Interaction, Context, Role, Actor)
```

The Activation Layer consumes aligned and dimensionally structured knowledge and derives behavioral structures from applicable productions. It distinguishes the description of a behavior from a particular invocation or execution of that behavior.

#### 17.8.4.1 Activation Layer Apply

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

#### 17.8.4.2 Activation Layer Fold

The Fold operation transforms incoming Base Model and Alignment Statements into the Activation domain-model view.

The Activation Agent MUST begin Fold by applying its versioned Base-Model-to-Activation XSLT stylesheet to the incoming Base Model RDF/XML message. The stylesheet projects relevant reified Base Model and Alignment Statements into Activation RDF/XML view Statements. The input structures typically include aligned entities, dimensional facts, relationships, attributes, values, and state/event ordering information. The resulting Activation view is expressed through Interaction, Context, Role, and Actor structures.

The transformation MUST preserve the identities and provenance of the aligned facts, participating Resources, and state/event records. It MUST maintain the distinction between behavior definitions, candidate invocations, predictions, and observed executions. Recognition of a behavior, authorization, and execution remain separate operations governed by the Activation upper grammar and policy boundaries; they are not effects of the XSLT transformation.

The Activation parser MUST parse the resulting Activation RDF/XML view Statements against the Activation upper grammar and its root-Kind set `{Interaction, Context, Role, Actor}`, then materialize an `ActivationObjectModel`. Each `Interaction`, `Context`, `Role`, and `Actor` object MUST preserve its exact tuple positions, resolved root-Kind identity, reified view-Statement URI, aligned fact and Base Model source references, behavioral-definition versus invocation classification, and predicted / executed / committed status. The parser's model and parse-result envelope are the input to Activation Merge; the XSLT output document alone is not the Merge object model.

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

#### 17.8.4.3 Activation Layer Merge

The Merge operation applies the Activation upper grammar to derive possible behavioral invocations, Interaction structures, and state transitions from recognized and aligned semantic structures. Its input is the immutable `ActivationObjectModel` emitted by the Activation parser, delivered through the Activation Merge reactive stream. Merge MUST operate on typed Interaction / Context / Role / Actor objects, each resolved against the Activation root-Kind set, and their retained Statement / Occurrence references. Accepted derived behavioral definitions, invocations, and transition Statements MUST be parsed through the Activation parser and reflected in the returned `MergedActivationObjectModel`, retaining the distinction between candidate, validated, predicted, executed, and committed outcomes.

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

#### 17.8.4.4 Activation Layer Unfold

The Unfold operation transforms the accepted Activation domain-view results into the unified Base Model representation.

The Activation Agent MUST apply its versioned Activation-to-Base-Model XSLT stylesheet to the accepted merged Activation RDF/XML view. The stylesheet converts Contexts, Interactions, Roles, Actors, behavioral definitions, invocations, transitions, and associated provenance into reified Base Model CSPO Statements and hierarchical Statement structures. It MUST retain the distinction between a behavior definition, a candidate invocation, a predicted transition, an executed transition, and a committed state change.

The result MUST be a Base Model RDF/XML delta. In particular, Unfold MUST NOT encode a predicted or hypothetical transition as an observed execution or committed state update. The delta MUST identify the Activation grammar, mapping, XSLT, input Base Model version, policy/authorization outcome where applicable, and derivation provenance; the Orchestrator validates it before applying or redistributing it.

The unfolding transformation MUST preserve:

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

### 17.8.5 Helper Services

Functional Helpers for Reactive Streams Processing.

#### 17.8.5.1 Registry Service

Define Registry Helper API Functional Definitions.

#### 17.8.5.2 Naming Service

Define Naming Helper API Functional Definitions.

#### 17.8.5.3 Index Service

Define Index Helper API FCA / CPPE / Sets / Functional Definitions.

# 27\. Messaging and streaming infrastructure

## 27.1 Messaging model

The pipeline uses asynchronous publish/subscribe messaging for Base Model events. The canonical semantic payload is an RDF graph serialized as RDF/XML. The payload consists of URI-identified, reified Base Model Statements and the Resource, Occurrence, Kind, Context, and provenance resources needed to interpret them. Message envelope metadata is also represented as RDF resources and properties in the RDF/XML document; it MUST NOT be carried solely in an opaque JSON or broker-specific body that cannot be replayed with the graph.

Messages flow in both directions between the Orchestrator and each of the three augmentation layers:

- **Orchestrator to layer:** a Base Model RDF/XML snapshot or delta, addressed to Aggregation, Alignment, or Activation, for Apply and Fold.  
- **Layer to Orchestrator:** the accepted result after Merge and Unfold, serialized as a Base Model RDF/XML delta, together with references to the layer-view result and the versions/provenance needed to audit it.  
- **Orchestrator to dependent layers:** after validating and applying a layer's unfolded delta, the Orchestrator publishes the accepted Base Model changes to other subscribed layers according to dependency and routing policy.

The Orchestrator is the shared exchange boundary. Layers do not need to publish private domain-view syntax directly to other layers. A layer's RDF/XML domain view MAY be retained or exposed for diagnostics, but the cross-layer semantic publication contract is the unfolded Base Model RDF/XML representation.

A message SHOULD include the following RDF properties or equivalent reified metadata Statements:

```
messageId                 stable identifier for this message
messageType               snapshot, delta, layer input, layer result, retraction, etc.
eventType                 assertion, update, retraction, grammar change, derivation result, etc.
producer                  datasource, orchestrator, or layer agent
consumer / targetLayer    intended recipient or layer
payloadStatement          one or more reified Base Model Statement resources
payloadReference          optional immutable RDF/XML payload location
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
xsltVersion                stylesheet identifier/version/checksum
transformationDirection    Base-to-layer or layer-to-Base
provenance                 source, derivation, and evidence references
assertionStatus            observed, inferred, candidate, validated, retracted, etc.
```

The RDF/XML document MUST identify its media type as `application/rdf+xml` at the transport boundary and MUST identify the Base Model/message schema version in the RDF graph. A broker may carry a small set of duplicated transport headers for routing, partitioning, or delivery, but the RDF/XML envelope and payload remain the replayable semantic record. If a payload is stored externally, its reference MUST resolve to an immutable, content-addressed or versioned RDF/XML document.

A representative envelope is:

```xml
<rdf:RDF
    xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
    xmlns:bm="https://example.org/augmentation/base-model#">
  <rdf:Description rdf:about="urn:message:layer-input:00042">
    <rdf:type rdf:resource="https://example.org/augmentation/base-model#Message"/>
    <bm:messageType>LayerInput</bm:messageType>
    <bm:eventType>BaseModelDelta</bm:eventType>
    <bm:producer rdf:resource="urn:agent:augmentation-orchestrator"/>
    <bm:targetLayer rdf:resource="urn:layer:aggregation"/>
    <bm:payloadStatement rdf:resource="urn:statement:employment:001"/>
    <bm:baseModelVersion>bm:version:104</bm:baseModelVersion>
    <bm:correlationId>urn:correlation:operation:991</bm:correlationId>
    <bm:causationId>urn:message:datasource:00017</bm:causationId>
    <bm:schemaVersion>1</bm:schemaVersion>
    <bm:xsltVersion>aggregation-base-fold:3</bm:xsltVersion>
  </rdf:Description>
  <!-- The referenced reified Statement and its Occurrences/Resources are
       included in this RDF graph or resolved from the declared snapshot. -->
</rdf:RDF>
```

The message envelope does not replace the Base Model Statement identity. Each payload Statement MUST remain independently addressable, and a message MAY carry multiple Statements that form one atomic or logically related delta. Retractions MUST identify the Statement or Resource relationship being retracted and the scope/version to which the retraction applies; they MUST NOT erase provenance or the historical event record.

## 27.2 Stream topics and agents

The Orchestrator manages the unified Base Model and coordinates Aggregation, Alignment, and Activation agents. Logical stream names MAY be mapped to the selected broker, but the implementation SHOULD provide distinct logical channels for:

- source-adapter events entering the Orchestrator;  
- Orchestrator-to-Aggregation, Orchestrator-to-Alignment, and Orchestrator-to-Activation layer inputs;  
- Aggregation-to-Orchestrator, Alignment-to-Orchestrator, and Activation-to-Orchestrator layer results;  
- accepted Base Model deltas and snapshots published by the Orchestrator to downstream subscribers;  
- grammar, mapping, stylesheet, and schema lifecycle events.

Each layer input message MUST identify whether it is a full snapshot, incremental delta, replay event, or explicit reprocessing request. Each layer result MUST identify the input message(s) it consumed, the source Base Model version, the layer-view version, the grammar/mapping/XSLT versions, and the resulting unfolded Base Model delta. The layer result MAY also reference the merged domain-view graph for inspection, but the Orchestrator applies only a validated Base Model representation.

The Orchestrator SHOULD route updates based on declared dependencies. Aggregation results may be forwarded to Alignment; accepted Alignment results may be forwarded to Activation; all layers MAY receive relevant Base Model changes directly when their declared subscriptions require them. This sequencing is dependency-aware rather than a requirement that all messages pass through every layer in a fixed synchronous chain. Layer agents MAY process independent partitions concurrently, subject to identity, context, and ordering constraints.

To prevent feedback loops, a layer MUST identify itself as producer of its unfolded delta and carry the causation/correlation chain of the input message. The Orchestrator MUST distinguish a newly derived Base Model Statement from a message echoing an already applied Statement. Re-publication of an accepted result MUST be idempotent and MUST NOT cause indefinite re-folding and re-publication without a new semantic delta or explicit reprocessing instruction.

## 27.3 Reliability requirements

The stream layer MUST define delivery semantics, retry behavior, idempotency keys, dead-letter handling, ordering guarantees, backpressure, and snapshot/replay behavior.

At-least-once delivery MAY be used if consumers are idempotent. Exactly-once effects require explicit transactional or deduplication mechanisms and MUST NOT be assumed from the broker alone. Message acknowledgement MUST be separated from semantic acceptance: a broker delivery may be acknowledged after durable receipt, while application of the delta remains contingent on RDF/XML validation, Base Model validation, transformation-version checks, semantic policy, and repository commit.

The implementation MUST address:

- **Ordering and partitioning:** preserve ordering where required for a Resource, Statement, Context, source stream, or derivation dependency; do not infer global ordering from broker arrival time.  
- **Idempotency:** use message IDs and idempotency keys, together with the target Base Model version, to avoid applying the same delta twice.  
- **Retry and dead letters:** distinguish transient transport/processor failures from malformed RDF/XML, unsupported schema versions, invalid reification, failed XSLT mappings, semantic conflicts, and policy rejection. Non-retryable messages MUST be quarantined with diagnostic provenance.  
- **Backpressure and bounded work:** prevent a slow layer or downstream repository from causing unbounded buffering; expose lag and rejection metrics.  
- **Snapshots and replay:** rebuild a layer view from a Base Model snapshot plus ordered deltas using the exact schema, XSLT, mapping, and grammar versions recorded for the replay.  
- **Atomicity and publication:** apply a multi-Statement delta atomically when its statements are declared interdependent; otherwise declare partial-acceptance behavior explicitly. Publish the accepted result only after the Base Model update is committed.  
- **Auditability:** preserve the original RDF/XML message or its immutable content hash, transformation outcome, validation diagnostics, and resulting graph version.

A failed Fold or Unfold transformation MUST NOT silently drop unmatched Statements or properties. It MUST produce an explicit transformation error or an unmapped-item record, with the affected Resource/Statement URI and stylesheet version, and route the message according to the configured retry/quarantine policy.

## 27.4 Messaging Pipeline

The logical endpoint flow is bidirectional between the Orchestrator and each layer:

```
Datasource Adapter
    -- Base Model RDF/XML Statements -->
Augmentation Orchestrator / Base Model Repository
    <--> Aggregation Agent
         Base Model RDF/XML input / unfolded Base Model RDF/XML result
    <--> Alignment Agent
         Base Model RDF/XML input / unfolded Base Model RDF/XML result
    <--> Activation Agent
         Base Model RDF/XML input / unfolded Base Model RDF/XML result
Augmentation Orchestrator / Base Model Repository
    -- accepted snapshots/deltas --> API Endpoints and datasource subscribers
```

The three bidirectional exchanges are independently routed according to subscriptions and declared dependencies. Aggregation outputs commonly provide input to Alignment, and Alignment outputs commonly provide input to Activation, but this dependency ordering is realized through Orchestrator publication rather than direct peer-to-peer message authority.

The arrows represent logical publications, not necessarily synchronous request/response calls. A correlation ID connects the input message, layer processing, and returned result. The Orchestrator applies the layer's returned delta, advances the Base Model version, and republishes the accepted change to dependent subscribers. A layer MUST NOT assume that its output is accepted merely because the message was delivered to the Orchestrator.

Datasource and APIEndpoint adapters are IO boundaries (State / IO Monad). They exchange RDF/XML Base Model messages with the Orchestrator; transformations to or from a datasource's native format remain the responsibility of the relevant adapter and are distinct from the layer-specific Base Model/domain-view XSLT transformations.

### 27.4.1 Base Model Messages Format Representation

All messages carrying Base Model entities, Statements, snapshots, or deltas MUST use RDF/XML as the standard interchange format. The payload MUST represent fully reified Base Model CSPO Statements, defined by the Base Model RDF Schema / ontology. The message envelope MUST also be RDF/XML and MUST refer to the payload Statement URIs. RDF/XML is the common mechanism for the Base Model and all three layer domain-view representations; the layer-specific ontology determines the meaning of each view.

Each layer MUST provide two versioned XSLT transformations:

| Layer | Fold stylesheet (input → output) | Unfold stylesheet (input → output) |
| :---- | :---- | :---- |
| Aggregation | Base Model RDF/XML → Aggregation RDF/XML | Aggregation RDF/XML → Base Model RDF/XML |
| Alignment | Base Model RDF/XML → Alignment RDF/XML | Alignment RDF/XML → Base Model RDF/XML |
| Activation | Base Model RDF/XML → Activation RDF/XML | Activation RDF/XML → Base Model RDF/XML |

The stylesheet and its mapping metadata MUST declare the accepted Base Model schema version, source and target layer ontology versions, transform direction, parameters, and a stable version/checksum. A layer MUST select the stylesheet compatible with the message versions; it MUST reject, quarantine, or explicitly migrate unsupported versions rather than applying a best-effort transform silently.

Because RDF is graph-based while XSLT operates over an XML information set, the producer MUST emit the agreed canonical RDF/XML serialization profile or the consumer MUST normalize the RDF/XML into that profile before applying XSLT. Templates MUST match namespace URIs and RDF properties, not literal prefixes, arbitrary element order, or whitespace. URI identity and explicit reified Statement links MUST be used to associate graph nodes. The transform MUST NOT infer semantic ordering from document order.

The Fold XSLT MUST project incoming Base Model reified Statements and Occurrences into the layer's own RDF/XML domain-view vocabulary. The layer then performs grammar induction/refinement and recognition over that folded graph. Merge operates on the layer-view graph using the layer's upper grammar. The Unfold XSLT MUST project only accepted merged results back into Base Model RDF/XML Statements and produce a delta suitable for publication by the Orchestrator.

For every Fold/Unfold cycle, the implementation MUST preserve all identity and provenance fields that are declared round-trip invariant. At minimum these include Base Model Resource and Statement URIs, Occurrence-to-player and Occurrence-to-role links, CSPO position, Context, source identity, source Statement references, assertion/derivation status, and applicable temporal/version metadata. Derived structures MUST be represented as new reified Base Model Statements with explicit `derivedFrom` / provenance links. If a view cannot be losslessly mapped to the Base Model, the transformation MUST expose the loss or unmapped construct explicitly; it MUST NOT discard it or present a lossy projection as a faithful inverse.

XSLT performs deterministic structural and vocabulary projection. It does not decide identity equivalence, semantic alignment, behavioral authorization, or whether a generated candidate is accepted. Those decisions remain with the SGE, the relevant layer upper grammar, and the governance rules. Successful Unfold output is still a candidate publication until the Orchestrator validates and commits the Base Model delta.

# 18\. Functional Merge Components Approaches

Augmentation Pipeline Layers merge process MAY rely on this components / approaches into its functional streaming pipelines to perform merge according to its layers responsibilities.  

## 18.1 Semantic Grammar Engine Component driven functional merge

Merge is the layer runtime that interprets folded domain-view structures using the layer's upper grammar. It is not simply a physical database merge.

### 18.1.1 Inputs and outputs

Inputs include:

- the layer's parsed `ObjectModel_L` snapshot stream and immutable object-model delta stream;  
- incoming Base Model Statement events and the corresponding folded / parsed layer-view updates;  
- the applicable layer grammar and version, with its one-Statement-type-per-production bindings;  
- candidate Kinds and productions;  
- FCA / CPPE / index evidence;  
- merge filters, generation bounds, merge policies, and provenance.

Outputs include:

- matched or unified semantic structures and updated object-model snapshots / deltas;  
- newly inferred Kinds and productions (as candidates or validated results);  
- generative candidate Statements and hierarchical Statement structures;  
- alignment or activation derivations;  
- added, updated, retracted, or unresolved Statements;  
- conflicts, confidence, provenance, validation results, and dependency deltas.

## 18.2 FCA Component driven functional merge

Merge is the layer runtime that interprets folded domain-view structures using the layer's upper grammar. It is not simply a physical database merge.

### 18.2.1 Inputs and outputs

TODO

## 18.3 CPPE Component driven functional merge

Merge is the layer runtime that interprets folded domain-view structures using the layer's upper grammar. It is not simply a physical database merge.

### 18.3.1 Inputs and outputs

TODO

## 18.4 ML Component driven functional merge

Merge is the layer runtime that interprets folded domain-view structures using the layer's upper grammar. It is not simply a physical database merge.

### 18.3.1 Inputs and outputs

TODO

# 28\. Datasources

## 28.1 Datasource adapters

Special kind of Augmentation Pipeline Layer (publishes / subscribes).

Raw RDF CSPO URIs Quad Statement Messages Endpoint. Configured to produce configured datasource data and to consume updated Statements synchronizing state.

Adapters ingest graph exports or query endpoints from source applications. They SHOULD support RDF triples/quads, SPARQL endpoints, and other formats through transformation into the Base Model.

Each adapter MUST preserve source identifiers, source context, timestamps/version information where available, and provenance. Write-back is optional and separately governed.

Example Datasource Adapters backend implementations:  
R2RML / RML  
D2RQ  
Apache Any23  
Apache UIMA

### 28.1.1 State / IO Functional Monadic Approach

TODO

# 29\. Unified API facade and agent integration

## 29.1 Dynamic Contexts and Interactions API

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

## 29.2 Resource representation and navigational state

Resource views expose the integrated semantic state and navigation affordances. Interaction endpoints expose available operations and their required input/context. Responses SHOULD include links to relevant Contexts, Interactions, Roles, Actors, and related Resources.

## 29.3 MCP binding

The framework MAY expose discovered Resources, alignment tools, grammar inspection, and executable DCI interactions through Model Context Protocol (MCP) servers. Tool descriptions MUST communicate input requirements, side effects, authorization boundaries, and result semantics. External agents MUST NOT bypass Activation policies by invoking internal derivation functions directly.

## 29.4 Distributed identity and endpoint discovery

The framework MAY use W3C Decentralized Identifiers (DIDs) and DID Documents for cross-boundary identity and service endpoint discovery. DID resolution and endpoint trust policies MUST be explicit. DIDs complement, rather than replace, Resource identity and provenance.

## 29.5 Dynamic API Endpoints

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

### 29.5.1 Resource Representation and Navigational State

TODO.

### 29.5.2 State / IO Functional Monadic Approach

TODO.

## 29.6 Dynamic API Endpoints Dynamic Frontend

A dynamic frontend should be provided that leverages Dynamic API Endpoints REST / HAL / Conversational dynamic natures of the APIs protocols and render a functional user interface for an user facing Activation Contexts discovery and navigation and Activation Contexts Interactions navigation and instantiation of current / previous executions.

# 19\. Semantic Grammar Engine

## 1\. Purpose and scope

The **Semantic Grammar Engine (SGE)** is the shared semantic grammar, recognition, resolution, induction, and derivation capability of the Unified Model. It interprets RDF CSPO Statement occurrences as graph-structured semantic patterns, learns reusable productions from observed structures, resolves recognized structures through Kinds, and derives bounded candidate structures under explicit grammar, context, and policy constraints.

The SGE is an evolving semantic system rather than a one-time grammar compiler. It uses the Base Model as its identity and occurrence foundation and applies versioned, layer-specific upper grammars to the semantic responsibilities of Aggregation, Alignment, and Activation. It preserves the distinction between observed assertions, inferred patterns, generated hypotheses, validated derivations, and committed effects.

## 2\. Semantic grammar model

A semantic grammar is a versioned model:

\[ \\Gamma \= (N, T, P, A, C, R, V) \]

where:

- **N — Nonterminals:** principally semantic Kinds.  
- **T — Terminals:** primitive Statements and other directly matched semantic elements.  
- **P — Productions:** reusable specifications for composing and interpreting structures.  
- **A — Attributes:** semantic properties and their propagation or evaluation rules.  
- **C — Constraints:** structural, semantic, contextual, dimensional, and policy conditions.  
- **R — Resolution rules:** functional interpretation of recognized structures.  
- **V — Version metadata:** grammar identity, version, status, and evolution history.

The grammar is graph-oriented. It may accommodate formal-language, context-free and context-sensitive, attributed, typed graph, graph-transformation, constraint-based, and description-logic-informed approaches, together with unification, anti-unification, and grammar induction. These are compatible foundations; the specification does not mandate one parsing algorithm or implementation technology.

## 3\. Kinds, productions, and semantic resolution

### 3.1 Kinds as nonterminals and resolvers

A **Kind** has two inseparable roles:

1. **Grammatical role:** it identifies a semantic category that can act as a nonterminal and be expanded into hierarchical Statement structures.  
2. **Functional role:** it resolves a recognized structure into a semantic entity, role, relation, context, or other functional interpretation through associated attributes, constraints, and contextual relationships.

Kinds are retrieved from Base Model Resource Occurrences rather than assumed to exist only in a separately maintained parser symbol table. Candidate discovery may use explicit Kind references, occurrence relationships, Kind-defining Statements, type hierarchies, contextual relationships, production participation, and previously validated resolutions.

Kind retrieval and Kind resolution are separate operations. Retrieval returns possible Kinds; resolution evaluates their applicability to the structure, grammar, and Context. A Kind index may be maintained as a derived performance projection of the Base Model.

A structure may have multiple candidate Kind resolutions. The SGE MUST preserve ambiguity, partial resolution, context-dependent interpretations, unresolved candidates, and conflicts until an applicable resolution policy and sufficient evidence determine the outcome. It MUST NOT select an arbitrary definitive Kind.

### 3.2 Productions as semantic objects

A production is a first-class, reusable semantic specification. Conceptually:

\[ P \= \\langle K, H, C, F \\rangle \]

where **K** is the root Kind, **H** is the hierarchical composition of members, **C** is the set of grammatical and semantic constraints, and **F** is the functional resolution semantics.

A production definition is distinct from a production occurrence. The definition describes a reusable structure; an occurrence is a particular recognized or generated instance. Each production occurrence MUST identify the production definition and grammar version that produced or recognized it, together with its matched Statements, Kind resolution, alternatives considered, validation outcome, and provenance.

For the Aggregation, Alignment, and Activation upper grammars, each production MUST declare exactly one canonical reified CSPO Statement type. Induction, recognition, and generation MUST use that same type for the production. A structurally different alternative requires a distinct production identity and Statement type, or an explicitly versioned grammar change. Optionality, repetition, cardinality, and partial recognition may be expressed through attributes, graph relationships, and constraints without changing the production's canonical Statement type.

### 3.3 Polymorphism and progressive completeness

A Kind may resolve multiple productions that represent different structural completeness levels or context-dependent alternatives. The parser may recognize partial structures and progressively enrich their interpretation as additional Statements become available. The applicable production and resolution status MUST make completeness explicit; partial recognition does not automatically imply invalidity.

## 4\. Statement foundation and self-description

### 4.1 CSPO graph model

The primitive assertion structure is a reified RDF CSPO Statement:

\[ Q \= \\langle C, S, P, O \\rangle \]

where **C** is Context, **S** is Subject, **P** is Predicate, and **O** is Object. A single Statement supplies component-level structure; a corpus of Statements supplies evidence of recurring subject-predicate-object categories, datatype patterns, contextual constraints, co-occurrence, containment, dependency, and recursive composition.

These regularities are candidate grammatical evidence, not automatically universal rules. Their scope, support, provenance, and validation status MUST be retained. A graph pattern does not imply an ordering unless ordering is explicitly represented by semantic structure or constraints.

### 4.2 Grammar represented in the semantic model

Grammar symbols, Kinds, production definitions, hierarchical members, constraints, derivations, parsing results, and validation outcomes are represented as semantic resources and reified Statement occurrences in the same Base Model environment that the SGE interprets. This makes the grammar self-describing without conflating grammar schema with runtime domain data.

The Base Model production linkage is expressed conceptually as:

`Production : (Production, RHSKind, Occurrence, Resource)`

The positions retain their Base Model CSPO meaning. The `RHSKind` Subject position is a first-class Occurrence whose player references the relevant Kind Resource; it is not a direct Resource link. The Predicate position identifies the participating Occurrence, and the Object identifies the referenced Resource. Resource and Occurrence identities, positional roles, and provenance MUST be preserved; implementations MUST NOT collapse a Kind or Statement Resource into its player Resource or replace Base Model identities with layer-local identifiers.

Grammar-definition Statements, runtime production occurrences, and generated candidates remain distinguishable through grammar scope, status, and provenance.

## 5\. Levels of grammatical inference

The SGE distinguishes five levels of inference. They describe increasing semantic scope and are not a mandatory sequential pipeline:

1. **Quad-level grammar:** valid or recurring component configurations within an individual CSPO Statement, including component categories, datatype restrictions, Context constraints, and positional compatibility.  
2. **Statement-pattern grammar:** recurring combinations of Statements, such as entity descriptions, relationships, classifications, and ownership structures.  
3. **Structural grammar:** nested and recursive compositions, dependencies, cardinalities, optional or required components, and ordering where ordering is semantically defined.  
4. **Semantic grammar:** mappings from recognized structures to semantic roles, relations, events, creations, assignments, associations, or state transitions. A frequent structural pattern alone does not establish its semantic interpretation.  
5. **Generative grammar:** productions and constraints used to propose structures that need not have previously occurred. Generated structures remain candidates until validated.

The terminal/nonterminal distinction is relative to the grammar level: an atomic Statement may be terminal at one level and a composite structure may function as a nonterminal at another.

## 6\. Descriptive grammar and generative grammar

### 6.1 Descriptive grammar

The descriptive grammar records structures directly observed or inferred from Statement occurrences. It captures recurring patterns and the evidence supporting generalizations. Each production MUST carry an epistemic status, including distinctions such as `observed`, `inferred`, `hypothesized`, and `validated`.

Induced productions MUST retain their supporting occurrences, provenance, confidence or evidence assessment, scope, and status. An inferred pattern does not establish that every instance must contain all observed components, nor that graph members have an ordering that the source does not express.

### 6.2 Generative grammar

The generative grammar uses permitted productions to derive possible Statement structures and hierarchical compositions. Generation is a proposal mechanism: a generated structure is not an observed fact, and its existence as a derivation does not establish that its represented event or state has occurred.

Generation MUST be governed by the selected layer's domain-model view and upper grammar, applicable Context and ContextKind, candidate Kind resolutions, functional constraints, evidence requirements, and generation policy. A production valid in one layer is not automatically valid in another.

Generation MUST be bounded. Relevant bounds include grammar version and production status, layer and domain scope, structural depth and cardinality, recursion and cycle detection, Contextual and dimensional constraints, evidence requirements, alternative branches, derivation steps, and computational resources. Reaching a bound MUST be reported as a bounded or incomplete result, not as proof that no further derivation exists.

Generated candidates MUST be evaluated against the applicable grammar and semantic constraints. Only candidates satisfying the relevant validation and materialization policy may be materialized as derived Statements. They MUST remain distinguishable from asserted or observed Statements and MUST NOT silently change authoritative state.

## 7\. Grammar induction and repository lifecycle

### 7.1 Induction evidence

Induction draws on Base Model Resource Occurrences, observed CSPO Statements, recurring hierarchical structures, Kind and type/state hierarchies, folded domain-view schemas, ontology axioms, dimensional structures, formal concept analysis (FCA), contextual pattern evidence (CPPE), validated derivations, and behavior definitions or histories.

### 7.2 Induction process

The iterative induction process:

1. observes Statement occurrences and relevant model snapshots;  
2. extracts component types, predicate-object relationships, Context associations, datatype and cardinality features, co-occurrence, dependencies, containment, and recursive references;  
3. discovers recurring patterns through graph/subgraph discovery, similarity analysis, clustering, co-occurrence, and semantic configuration analysis;  
4. retrieves candidate Kinds and identifies terminals, nonterminals, production boundaries, and hierarchical members;  
5. infers attributes, cardinalities, constraints, contextual conditions, and recursive rules;  
6. generalizes patterns into candidate productions;  
7. validates structural consistency, semantic compatibility, ambiguity, evidence, and policy conditions; and  
8. registers accepted candidates in the versioned grammar repository.

Induction is distinct from grammar execution. Parsing results, anomalies, generated candidates, and new observations feed back into evaluation and subsequent induction. New evidence may support, refine, qualify, or conflict with existing productions.

### 7.3 Candidate production operations

Candidate productions may be proposed through composition, generalization, specialization, substitution, recursion, unification, and abduction of missing structures. Candidate scoring may consider occurrence frequency, structural consistency, semantic compatibility, and validation against existing knowledge. Any scoring method, calibration, and weights remain configuration choices and MUST be recorded when used; a score alone is not proof of equivalence or validity.

### 7.4 Grammar repository and evolution

The repository stores grammar symbols, productions, constraints, layer scope, versions, evidence, status, and provenance. The evolution lifecycle comprises observation, analysis, induction, registration, application, evaluation, revision, and versioning.

Grammar evolution MUST support conflicting-production detection, compatibility analysis, deprecation and supersession, dependency tracking, selective invalidation and recomputation, revalidation, backward-compatible parsing where feasible, and rollback to prior versions. Prior production occurrences and derivations retain the grammar version that recognized or generated them. Policies for promotion, deprecation, conflict resolution, and compatibility are explicit governance concerns.

## 8\. Parsing, interpretation, and validation

### 8.1 Recognition and derivation are separate

Recognition determines whether an input Statement or Statement collection matches a production under its constraints. Semantic derivation interprets the match through Kind resolution, attributes, Context, and functional rules. A recognized structure may still be incomplete, ambiguous, conflicting, invalid under a particular grammar version, or contextually inadmissible.

### 8.2 Dynamic graph parsing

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

### 8.3 Anomalies and grammar mismatch

An occurrence not explained by the current productions may be invalid under the selected grammar, represent a previously unmodeled datatype or structural variant, evidence a new production, or support an alternative interpretation. A mismatch MUST NOT automatically be treated as proof of invalidity in the wider Unified Model. Results distinguish nonconformance with a particular grammar version from general semantic invalidity.

## 9\. Layer-specific upper grammars

The SGE provides shared recognition, Kind retrieval and resolution, production matching, unification, constraint evaluation, provenance, and derivation. Each augmentation layer supplies its own domain-view schema, root-Kind registry, upper grammar, Context, and policies. Grammar scope and root Kind identity are URI- and version-based; matching local names do not make layer Kinds interchangeable.

The specified layer profiles use the following root-Kind productions. Every signature is in **Context, Subject, Predicate, Object** order:

| Layer | Production root Kind | Canonical CSPO signature |
| :---- | :---- | :---- |
| Aggregation | Class | `(Class, Instance, Attribute, Value)` |
| Aggregation | Instance | `(Instance, Class, Attribute, Value)` |
| Aggregation | Attribute | `(Attribute, Value, Class, Instance)` |
| Aggregation | Value | `(Value, Class, Instance, Attribute)` |
| Alignment | Dimension | `(Dimension, Fact, Axis, Value)` |
| Alignment | Fact | `(Fact, Dimension, Axis, Value)` |
| Alignment | Axis | `(Axis, Value, Dimension, Fact)` |
| Alignment | Value | `(Value, Dimension, Fact, Axis)` |
| Activation | Interaction | `(Interaction, Context, Role, Actor)` |
| Activation | Context | `(Context, Interaction, Role, Actor)` |
| Activation | Role | `(Role, Actor, Interaction, Context)` |
| Activation | Actor | `(Actor, Interaction, Context, Role)` |

Each root Kind has its own layer-scoped meaning. For example, the Alignment `Value` Kind is not assumed to be the Aggregation `Value` Kind merely because their names match. The Activation layer's semantic `Context` is distinct from the primitive Base Model Context CSPO position. Layer-specific tuple definitions preserve their exact positional meanings.

### 9.1 Aggregation

The Aggregation upper grammar supports Kind aggregation and the composition of Statements and Resource Occurrences into groupings, hierarchies, and higher-level semantic objects. Its domain-view root Kinds are Class, Instance, Attribute, and Value. Its grammar determines the valid compositional patterns and their semantic interpretation.

### 9.2 Alignment

The Alignment upper grammar supports ontology matching, semantic and dimensional alignment, correspondence discovery, and translation between domain models. Matching is recursive and structural, not merely lexical. It compares Kind identity and labels, production hierarchies, relationships, datatype/cardinality/Context constraints, functional resolution, instance evidence, ontology axioms, and explicit mappings.

Alignment outcomes distinguish equivalence, compatibility, subsumption, specialization, generalization, partial correspondence, contextual correspondence, translation without strict equivalence, unresolved ambiguity, and incompatibility. Similarity scores rank candidates but do not establish equivalence. Translation is separate from matching, preserves source identity and provenance, records lossy or partial mappings, and validates the result against the target grammar. An alignment MUST NOT silently assert that differently identified Resources are identical.

### 9.3 Activation

The Activation upper grammar supports behavior definitions, interaction recognition, behavior invocations, and state-transition derivation. A behavior definition is a semantic production with an input schema, preconditions, transformation, output schema, postconditions, execution Context, and declared effects. A behavior definition is distinct from its invocation, execution, and state-transition materialization.

A transition identifies its prior state, triggering event or behavior occurrence, resulting state, affected Resources and Occurrences, Context and Role, precondition and postcondition evaluations, and provenance. Materialization preserves the historical event and before/after state; it does not erase original source assertions.

The Activation model distinguishes asserted, observed, intended or possible, executed, derived, hypothetical, and committed state or transition results. Recognition is not execution; execution is not necessarily successful commitment. Authorization and side-effect permissions are evaluated separately. Behavioral transformations may use typed attributed graph-rewrite semantics, with explicit preserved, created, removed, and superseded structures, precondition validation, postcondition validation, and an auditable transition record.

## 10\. Semantic derivation and transformation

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

## 11\. Parser object models and runtime contract

The parser produces typed, immutable semantic object models; matching a Statement to a production alone is not a complete parse result. The object model is the graph-preserving semantic value consumed by subsequent derivation and merge operations.

The runtime distinguishes:

- **BaseModelObjectModel:** the primitive graph of Resources, Occurrences, Statements, Kinds, CSPO positional references, and provenance. It is decoded against the fixed Base Model primitive structural profile and has no Base Model root-Kind set.  
- **Layer object models:** typed domain projections (`AggregationObjectModel`, `AlignmentObjectModel`, and `ActivationObjectModel`) parsed against their own compiled, versioned upper grammars and root-Kind registries.

Grammar-definition Statements are first parsed as ordinary Base Model Statements and then interpreted as layer schema. They are not runtime domain instances. Conversely, primitive Base Model entities are not promoted into layer root Kinds unless the layer's own definitions explicitly declare that role.

Object models MUST preserve stable Resource, Occurrence, Statement, and Kind identities; distinct Occurrences of a Resource; original CSPO positions and links; Context and explicit hierarchical/ordering relationships; layer and grammar scope; source Statement bindings; production and derivation references; evidence, confidence, validation and epistemic status; and partial, ambiguous, unresolved, or invalid results. Typed properties and navigation are projections over the source graph, not replacements for its identities or tuple positions. The graph may contain shared nodes, multiple parents on different axes, cycles where allowed, and partial structures; a tree view must not discard these properties.

Published object-model snapshots are immutable. Updates produce new snapshots or explicit immutable deltas. Read and traversal operations are observational; validation reports findings without silently repairing or discarding evidence; persistence and publication remain outside the pure parser computation.

The Base Model primitive parser and layer parsers use explicit functional processing contracts: parser state, evidence/diagnostics, and success or failure are returned as values. The parser core uses immutable inputs and outputs; external IO is handled by an effectful boundary. Newly generated or materially revised Statements MUST be parsed or validated at the representation level whose structural profile defines them before admission to that level's object model. Re-parsing is limited to the emitted delta and affected dependencies to avoid unbounded self-republication. Layer Merge operations consume parsed models or immutable object-model deltas, not repeated ad hoc decoding of raw RDF/XML.

## 12\. Provenance, reproducibility, and truth maintenance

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

## 13\. Core SGE responsibilities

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

## 14\. Governing invariants

1. **One production, one canonical signature:** each Aggregation, Alignment, or Activation production has one canonical reified CSPO Statement type; alternative structures have separate production identities or an explicit grammar-version change.  
2. **Kind is grammar and semantics:** Kinds serve as nonterminals and as functional resolution entities.  
3. **Retrieval is not resolution:** candidate Kinds are discovered from Base Model occurrences and resolved only under grammar, Context, constraints, and policy.  
4. **Preserve ambiguity and incompleteness:** partial or alternative parses are represented explicitly; arbitrary resolution is prohibited.  
5. **Observed is not inferred; generated is not factual:** epistemic and lifecycle statuses remain distinct.  
6. **Layer scope is binding:** each layer applies its own versioned upper grammar and root-Kind registry; productions do not transfer validity automatically across layers.  
7. **Recognition is not derivation or execution:** semantic derivation, persistence, external effects, and commitment are separate controlled steps.  
8. **Identity and provenance are preserved:** CSPO positions, Resource and Occurrence identities, evidence, derivation paths, and grammar versions remain traceable.  
9. **Results are validated and bounded:** candidate generation is constrained; materialization requires the applicable validation policy.  
10. **Grammar and derived models evolve explicitly:** versioning, dependency tracking, invalidation, recomputation, revalidation, and replay are supported.

# 20\. Formal Concept Analysis (FCA) Component

## 20.1 Purpose

FCA is an inference technique for discovering shared attributes, formal concepts, Kinds, and relational schemas from observed Base Model structures. It operates over incidence relations derived from reified Statements.

FCA is integrated into grammar induction and functional merge to discover common semantic structures and generalizations.

FCA is a supporting inference mechanism, not an independent semantic authority.

## 20.2 Complementary formal contexts

The model defines three complementary perspectives:

| FCA context | FCA objects | FCA attributes | Interpretation |
| :---- | :---- | :---- | :---- |
| Subject-as-context | Statement Predicates | Statement Objects | Relationships and values associated with a Subject. |
| Predicate-as-context | Statement Subjects | Statement Objects | Subject/object patterns associated with a Predicate. |
| Object-as-context | Statement Subjects | Statement Predicates | Relationships through which an Object participates. |

For a selected context, FCA computes formal concepts consisting of an extent and intent. These concepts can provide evidence for candidate Kinds or relational schema productions.

## 20.3 Schema inference workflow

1. Select a Resource or predicate/context perspective.  
2. Construct the formal context from observed Statements.  
3. Compute the concept lattice.  
4. identify extents/intents and recurring patterns;  
5. map candidate concepts to Kinds or production structures;  
6. validate against existing grammar constraints and source evidence;  
7. materialize accepted schema/Kind Statements with provenance.

For example, repeated `worksOn` Statements may support a candidate `DeveloperWorksOnProject` relational schema with Developer and Project domain/range Kinds. The candidate is not automatically authoritative; it must be validated and versioned.

## 20.4 Incremental FCA and safeguards

The implementation SHOULD support incremental lattice updates where practical. It MUST record the input snapshot and algorithm/version used.

FCA identifies formal commonality; it does not independently establish identity, causality, business meaning, or authorization. FCA-derived concepts are evidence for semantic inference, not a substitute for validation.

## 20.5 Formal context

An FCA context is:

\[ K \= (G, M, I) \]

where:

- (G): objects.  
- (M): attributes.  
- (I): incidence relation.

Objects may include Resources, Resource Occurrences, Statements, hierarchical structures, and production occurrences.

Attributes may include Kinds, ContextKinds, dimensions, hierarchical relationships, production participation, and semantic constraints.

## 20.6 Formal concepts

A formal concept is a pair ((A,B)):

- (A): objects sharing attributes.  
- (B): maximal common attributes.

The resulting concept lattice can reveal:

- Semantic generalizations.  
- Specializations.  
- Candidate Kinds.  
- Candidate productions.  
- Attribute implications.  
- Structural similarities.  
- Schema correspondences.

## 20.7 FCA-driven grammar induction

FCA supports:

1. Candidate nonterminal discovery.  
2. Production generalization.  
3. Production specialization.  
4. Attribute discovery.  
5. Schema comparison.  
6. Structural redundancy detection.  
7. Missing constraint discovery.

Inferred productions must be validated before publication.

## 20.8 FCA-driven merge

During merge, FCA can:

1. Construct a formal context from existing and incoming structures.  
2. Compute relevant concepts.  
3. Identify common semantic attributes.  
4. Suggest generalizations or specializations.  
5. Supply candidate unifications.  
6. Contribute evidence to semantic derivation.

FCA does not directly overwrite or merge source Statements.

## 20.9 Incremental FCA

The implementation should update affected incidence relationships and concepts incrementally as new Statements arrive.

# 21\. Contextual Prime Product Embeddings (CPPE) Component

## 21.1 Purpose

CPPE is a deterministic numerical indexing and comparison proposal based on assigning prime identifiers to Resources and calculating products that encode selected occurrence contexts.

Each Resource may be assigned a unique prime ID by the Registry/Index services. A contextual embedding is derived from the Resource's prime ID and the prime IDs of selected related resources in a defined context.

CPPE provides contextual pattern representation and evaluation during grammar recognition, Kind resolution, and functional merge.

## 21.2 Relational Context Vector

For a reified Statement, the proposed Relational Context Vector is:

\[ RCV(statement)=(S,P,O) \]

where each component is a CPPE calculated from the corresponding Subject-, Predicate-, or Object-as-context perspective. The Index Service may cache these values.

Schema archetypes may be computed from instance vectors using component-wise least common multiples (LCM), while common factors/GCDs can be used to inspect shared prime factors.

## 21.3 Proposed operators

- **Contains:** divisibility/remainder tests for contextual pattern containment;  
- **Intersection:** GCD-based common-factor extraction;  
- **Axis Shift:** reprojection between contextual perspectives using a defined ratio or factor transformation;  
- **Composition:** multiplication-based combination of selected relational signatures.

## 21.4 Role and constraints

CPPE SHOULD be used as an index and candidate-selection/evidence mechanism, alongside explicit graph/grammar validation. It MUST NOT be treated as the sole proof of semantic equivalence or correctness.

The original proposal describes some operations as O(1). Actual cost depends on BigInteger operand size, factor growth, indexing strategy, and update frequency; performance claims MUST be benchmarked at realistic graph sizes. Prime-product encodings can grow rapidly and MUST have documented bounds, caching, overflow-free arithmetic, and migration strategies.

Any CPPE inference formula used for property chains or state transitions MUST be formally specified and tested before it can materialize authoritative Statements. The implementation MUST retain a graph-level explanation of each numerical result.

## 21.5 FCA and CPPE cooperation

FCA discovers recurring attribute structures and generalizations.

CPPE evaluates contextual patterns and relational compatibility.

The SGE combines both with hierarchical evidence, Kind compatibility, dimensional evidence, and grammar constraints.

Neither FCA nor CPPE independently commits a semantic merge.  
FCA discovers concept structure from incidence data; CPPE provides deterministic contextual signatures and candidate filtering. Their outputs are complementary evidence channels. A combined result MUST preserve which evidence came from FCA, CPPE, exact graph matching, ontology axioms, or probabilistic models.

Formal Concept Analysis for classification, types and attributes inference.

**Lattice-Based Schema Inference**: Constructs formal contexts across three perspectives (*Predicate-as-Context*, *Subject-as-Context*, and *Object-as-Context*) to build concept lattices.

**Contribution to Framework Objective**: Automates structural classification and type inference in **Aggregation**, while materializing relational schemas and upper-level ontology structures in **Alignment** directly from observed statement patterns.

**Purpose**

Derive concepts, types, attributes, shared properties and relational schemas from the Base Model.

**End-to-end contribution**

**Aggregation**

* infer SubjectKinds, PredicateKinds, ObjectKinds,  
* identify common attribute/value structures.

**Alignment**

* merge formal contexts,  
* discover shared conceptual structures,  
* derive relational schemas,  
* establish higher-level mappings.

**Activation**

* use inferred concepts and relations as the semantic vocabulary for contexts, roles and interactions.

**Materialization**

The important architectural step is:

**FCA observation → formal concept → inferred Kind/schema → Statement materialization → downstream pipeline**

**Subjects as Contexts:**  
Objects: Statement Predicates  
Attributes: Statement Objects

**Predicates as Contexts:**  
Objects: Statement Subjects  
Attributes: Statement Objects

**Objects as Contexts:**  
Objects: Statement Subjects  
Attributes: Statement Predicates

Formal Concept Analysis (FCA) can be used as an inference model over the Base Model to derive classifications, types, attributes and shared properties from the Resource/Occurrence/Statement structures. FCA should operate on the graph structures exposed by the TMRM layer, treating the reified Statements as the source of object–attribute incidence relations rather than introducing a separate representation.

The three FCA contexts defined above provide complementary inference views:

* **Subject context:** Subjects are FCA contexts, Statement Predicates are objects, and Statement Objects are attributes. This allows the system to infer concepts representing groups of Subjects sharing predicate/object characteristics.  
* **Predicate context:** Predicates are contexts, Statement Subjects are objects, and Statement Objects are attributes. This can infer common domains, ranges and behavioral/property patterns for predicates.  
* **Object context:** Objects are contexts, Statement Subjects are objects, and Statement Predicates are attributes. This can infer classifications of objects based on the predicates through which they occur.

### FCA-based Relational Schema Inference

The system can infer relational schemas (rules or "upper concepts") from the structure of the data itself using FCA.

* **FCA Contexts for Relational Analysis:** We use three types of FCA contexts to analyze relationships from different perspectives:  
  1. **Predicate-as-Context:** (FCA Objects: Statement Subjects, FCA Attributes: Statement Objects, FCA Context: Statement Predicate). This context reveals which types of subjects relate to which types of objects for a given predicate.  
  2. **Subject-as-Context:** (FCA Objects: Statement Predicates, FCA Attributes: Statement Objects, FCA Context: Statement Subjects). This reveals all the relationships and objects associated with a given subject, defining its role.  
  3. **Object-as-Context:** (FCA Objects: Statement Subjects, FCA Attributes: Statements Predicates, FCA Context: Statement Objects). This reveals all the subjects and actions that affect a given object.  
* **Algorithm: Inferring Relational Schema:**  
  1. **Select Context:** For a given predicate P (e.g., :worksOn), the Alignment Service constructs the Predicate-as-Context.  
  2. **Build Lattice:** It uses an FCA library (e.g., fcalib) to compute the concept lattice from this context.  
  3. **Identify Formal Concepts:** Each node in the lattice is a formal concept (A, B), where A is a set of subjects (the "extent") and B is the set of objects they all share (the "intent").  
  4. Materialize Schema: Each formal concept represents an inferred relational schema or "upper concept". The system creates a new RDF class for this concept. For a concept where the extent is {dev1, dev2} (both :Developers) and the intent is {projA, projB} (both :Projects), the system can materialize a schema:  
     :DeveloperWorksOnProject a rdfs:Class, :RelationalSchema ;  
     :hasDomain :Developer ;  
     :hasRange :Project .

### Leverage CPPE

Algebraic inference by means of numerical prime numbers IDs embeddings.

**Purpose**

Encode contextual graph structure numerically using Prime IDs and products.

**End-to-end contribution**

**Aggregation:** algebraic type inference.  
**Alignment:** similarity, ratios, GCD / LCM-based structural comparison.  
**Activation:** state-transition/product matching.

CPPE pipeline operators are:

* **Contains** → contextual/subgraph filtering.  
* **Intersection** → Aggregation/commonality.  
* **Axis Shift** → Alignment/reprojection.

**Algebraic Semantic Embeddings**: Assigns unique prime number IDs to Resources and calculates triadic products (\$S,P,O\$ Relational Context Vectors). Uses algebraic operators (GCD for intersection, Prime Ratios for axis shifts, Prime Products for state transitions).

**Contribution to Framework Objective**: Replaces expensive vector search and graph joins with \$O(1)\$ CPU-native arithmetic (modulo, GCD, LCM). Enables instant type checking, deterministic similarity matching, and reactive stream filtering across all pipeline stages.

**Contextual Representation:**

A contextual representation may capture:

- Resource Occurrences.  
- Statements.  
- Kinds.  
- Contexts and ContextKinds.  
- Hierarchical relationships.  
- Dimensional facts.  
- Production structures.  
- Existing correspondences.

Conceptually:

\[ CV(x,C) \= (c\_1, c\_2, `\ldots`{=tex}, c\_n) \]

The representation may be symbolic, relational, numerical, sparse, or hybrid. It must retain references to underlying semantic evidence.

**11.3 CPPE responsibilities:**

CPPE should support contextual comparisons between:

- Incoming and existing structures.  
- Candidate productions.  
- Candidate Kind resolutions.  
- Ontology structures.  
- Behavioral definitions and invocations.  
- Dimensional facts.

It contributes contextual compatibility evidence to candidate production selection.

### Algebraic Semantic Embeddings (CPPE):

#### Prime Numbers Identifiers:

Every Resource is assigned a unique Prime Number ID (sequence) associated with its URI (via Registry Helper Service API).

#### Prime ID Embeddings:

Each Resource is assigned an unique incremental Prime Number Identifier.

For a given Resource occurrence in a given Statement context its Prime ID Embedding is calculated as the product of this occurrence Resource Prime ID Embedding with the Prime ID Embeddings of the other two parts of the Statement occurrences.

For example: given an object occurrences its Prime ID Embedding is the product of its Prime ID (Embedding) by the Prime ID (Embedding) of the other occurrences components.

Augmentation Layers. Stream Pipelines:  
Aggregation, Alignment, Activation steps. Leverage Prime ID Embeddings for reactive functional composition.

#### CPPE. FCA-based Embeddings: A Deterministic Approach:

Resource Embeddings are calculated by the product of the Resource's Prime ID by the product of the Resource's Occurrences Attributes and Values Prime IDs.

We will replace LLM-based embeddings with deterministic, structural embeddings derived from FCA contexts and prime number products. This provides explainable similarity based on shared roles and relationships.

* **Contextual Prime Product Embedding (CPPE):** For any Occurrence (i.e., a resource in a specific statement), we can calculate an embedding based on its relational context.  
  1. **Define FCA Contexts:** For a given relation (predicate), we can form an FCA context. Example: For the predicate :worksFor:  
     * **Objects (G):** The set of all subjects of :worksFor statements (e.g., {id:Alice, id:Bob}).  
     * **Attributes (M):** The set of all objects of :worksFor statements (e.g., {id:Google, id:StartupX}).  
  2. **Calculate Prime Product:** The CPPE for id:Google within the :worksFor context is the product of the primeIDs of all employees who work there. CPPE(Google, worksFor) \= primeID(Alice) \* primeID(Bob) \* ...  
* **Similarity Calculation & Inference:**  
  * **Similarity:** The similarity between two entities in the same context is the Greatest Common Divisor (GCD) of their CPPEs. GCD(CPPE(Google), CPPE(StartupX)) reveals the primeID product of their shared employees, giving a measure of personnel overlap.  
  * **Relational Inference:** We can infer complex relationships. Consider the goal of finding an "uncle".  
    1. Calculate the CPPE for "Person A" in the :brotherOf context (the product of their siblings' primes).  
    2. Calculate the CPPE for "Person B" in the :fatherOf context (the product of their children's primes).  
    3. If GCD(CPPE\_brotherOf(A), CPPE\_fatherOf(B)) \> 1, it means A is the brother of B's father. The system can then materialize a new triple: (A, :uncleOf, ChildOfB). This inference is stored and queryable.

##### Relational Context Vectors

The core of this approach is the Relational Context Vector (RCV). For any given statement (a reified triple), we compute a vector of three BigInteger values, (S, P, O). Each component is a CPPE calculated from one of the three FCA context perspectives, providing a holistic numerical signature of the statement's role in the graph.

* **RCV Definition:** RCV(statement) \= (S, P, O)  
  * **S (Subject Context Embedding):** The CPPE of the statement's subject from the Subject-as-Context perspective. This number encodes everything the subject does. S \= calculateCPPE(statement.subject, SubjectAsContext)  
  * **P (Predicate Context Embedding):** The CPPE of the statement's predicate from the Predicate-as-Context perspective. This number encodes every subject-object pair the predicate connects. P \= calculateCPPE(statement.predicate, PredicateAsContext)  
  * **O (Object Context Embedding):** The CPPE of the statement's object from the Object-as-Context perspective. This number encodes everything that happens to the object. O \= calculateCPPE(statement.object, ObjectAsContext)  
* **Implementation:** A Java record RCV(BigInteger s, BigInteger p, BigInteger o). The Index Service is responsible for calculating and caching the RCV for every reified statement in the graph.

##### Schema Archetypes:

This dual representation is key to performing inference.

* **Instance RCV:** The RCV calculated for a specific, concrete statement (e.g., stmt\_123: (dev:Alice, :worksOn, proj:Orion)) is its unique numerical signature. It represents a single data point.  
* **Schema RCV (Archetype):** The RCV for a relational schema (e.g., the :DeveloperWorksOnProject schema) is an "archetype" vector. It is calculated by finding the Least Common Multiple (LCM) of the corresponding components of all instance RCVs that belong to that schema.  
  * **Algorithm: calculateSchemaRCV(schemaURI)**  
    1. Find all instance statements s\_i where s\_i rdf:type schemaURI.  
    2. For each instance s\_i, retrieve its cached RCV\_i \= (S\_i, P\_i, O\_i).  
    3. Calculate the schema RCV components:  
       * S\_schema \= LCM(S\_1, S\_2, ..., S\_n)  
       * P\_schema \= LCM(P\_1, P\_2, ..., P\_n)  
       * O\_schema \= LCM(O\_1, O\_2, ..., O\_n)  
    4. The result (S\_schema, P\_schema, O\_schema) is the numerical archetype for the schema. The LCM ensures that the schema's numerical signature is "divisible" by all of its instances.

##### Subsumption:

**Subsumption / Instance Checking (rdf:type):**

* **Concept:** An instance belongs to a schema if the instance's RCV "divides into" the schema's RCV.  
* **Algorithm: isInstanceOf(instanceRCV, schemaRCV)**  
  1. Perform a component-wise modulo operation.  
  2. boolean isS \= schemaRCV.s.mod(instanceRCV.s).equals(BigInteger.ZERO);  
  3. boolean isP \= schemaRCV.p.mod(instanceRCV.p).equals(BigInteger.ZERO);  
  4. boolean isO \= schemaRCV.o.mod(instanceRCV.o).equals(BigInteger.ZERO);  
  5. Return isS && isP && isO.  
* **Use Case:** This is a high-speed, purely numerical method for checking type constraints, which can be performed in memory without a complex graph query.

##### Property Chains

Define composed relations (e.g., knowsLanguage) and leverage reasoners for closure. This section details the specific numerical algorithm for the (:Developer)-\[:worksOn\]-\>(:Project) and (:Project)-\[:usesLanguage\]-\>(:Language) \==\> (:Developer)-\[:knowsLanguage\]-\>(:Language) inference.

* Step 1: Define the Composition Operator  
  compose(RCV1, RCV2)  
  * **Inferred Subject (S\_inferred):** S\_inferred \= RCV1.s \* RCV2.o  
  * **Inferred Object (O\_inferred):** O\_inferred \= RCV1.s \* RCV2.o  
  * **Inferred Predicate (P\_inferred):** P\_inferred \= RCV1.p \* RCV2.p  
* **Step 2: Calculate Schema Archetypes**  
  * The Index Service calculates archetypal RCVs for source schemas:  
    * RCV\_worksOn\_schema \= (S\_wo, P\_wo, O\_wo)  
    * RCV\_usesLang\_schema \= (S\_ul, P\_ul, O\_ul)  
  * It then calculates the archetypal RCV for the inferred schema (knowsLanguage):  
    * S\_kl \= S\_wo \* O\_ul  
    * P\_kl \= P\_wo \* P\_ul  
    * O\_kl \= S\_wo \* O\_ul  
  * This resulting RCV\_knowsLang\_schema \= (S\_kl, P\_kl, O\_kl) is stored.  
* Step 3: The Inference Algorithm at Query Time  
  A user asks: "Does dev:Alice know lang:Java?"  
  1. **Retrieve Instance RCVs:** Retrieve RCV1 for (dev:Alice, :worksOn, proj:Orion) and RCV2 for (proj:Orion, :usesLanguage, lang:Java).  
  2. **Calculate Hypothetical Instance RCV:** RCV\_hypothetical \= compose(RCV1, RCV2).  
  3. **Retrieve Schema Archetype:** Retrieve RCV\_knowsLang\_schema.  
  4. **Perform Numerical Check:** boolean knows \= isInstanceOf(RCV\_hypothetical, RCV\_knowsLang\_schema).  
  5. **Result:** If knows is true, the inference is validated.

##### Querying and Traversal by Numerical Properties:

* **Find by Relational Role:** "Find all entities that have acted as a :Developer".  
  * The query becomes: "Find all statements whose instanceRCV.s component divides RCV\_dev\_schema.s."  
* **Traversal by Numerical Similarity:**  
  * Start at stmt\_A with RCV\_A.  
  * The next step: "Find stmt\_B whose RCV\_B has the highest GCD with RCV\_A."  
  * Allows traversal based on numerically similar relational contexts.

##### Graph Pipeline Specification: CPPE Algebra for Pipeline Stream Actions:

The **Contextual Prime Product Embedding (CPPE)** algebra treats every node in the graph not as a string or a pointer, but as a unique prime number. By leveraging the **Fundamental Theorem of Arithmetic**, relationships and sets are represented as products. This allows the Reactive Stream Pipeline to perform complex graph "joins" and "path traversals" using simple CPU-native arithmetic.

##### 1\. Algebraic Definitions

Let ![][image1] be the set of unique Prime IDs assigned to Resource URIs.

For any ContextPoint ![][image2]:

* ![][image3] (The singleton identity).  
* ![][image4] (The cumulative embedding).

###### *The Prime Product Rule:*

The embedding of a triadic occurrence ![][image5]—where ![][image6] is Context, ![][image7] is Object, and ![][image8] is Attribute—is defined as the product of their respective recursive embeddings:![][image9]

Because every factor is a prime (or a product of primes), the result is a unique "coordinate" in the integer space that encodes the entire lineage of the relationship.

##### 2\. Pipeline Stream Operators (The CPPE Monad)

In a reactive stream (e.g., Flux\<FCAContextPoint\>), the following algebraic operators are used for "Stream Action":

###### *A. The "Contains" Operator (Sub-graph Filtering):*

To check if a stream of Objects belongs to a certain Context ![][image10] or possesses an Attribute ![][image11]:

* **Logic**: ![][image12]  
* **Reactive Implementation**:  
  // Filter objects that are part of the 'Accounting' context  
  objectStream.filter(obj \-\> obj.getPrimeIDEmbedding().remainder(accountingID).equals(BigInteger.ZERO));

###### *B. The "Intersection" Operator (Aggregation):*

To find commonalities between two streams (finding the "Type" or "Concept"):

* **Logic**: ![][image13]  
* **Stream Action**: The Greatest Common Divisor (GCD) of the embeddings of two nodes represents their shared FCA attributes/contexts.  
* **Aggregation Use Case**: When the stream encounters multiple SPO triples, it calculates the "running GCD" of the attributes to infer the Schema (the most specific common super-type).

###### *C. The "Axis Shift" Operator (Alignment):*

Alignment predicts a value for a new context by calculating the "Ratio" of change between existing embeddings.

* **Logic**: ![][image14]  
* **Stream Action**: By dividing by the "Old Axis" prime and multiplying by the "New Axis" prime, we re-project the object into a new coordinate.

##### 3\. Pipeline Stages Revisited via CPPE:

###### *3.1 Aggregation (Algebraic Type Inference):*

The Aggregation pipeline consumes raw SPO streams and produces **"Type Tensors"**.

1. **Input**: Stream of rotated triples ![][image15].  
2. **Action**: For all ![][image2] sharing attribute ![][image8], calculate the product ![][image16].  
3. **Inference**: If ![][image4] is divisible by the product of a set of attribute primes, ![][image2] is classified into that Type.  
4. **Complexity**: ![][image17] lookup via modulo instead of ![][image18] graph search.

###### *3.2 Alignment (Vector/Prime Space Prediction):*

Alignment uses the **Prime Ratio** to detect structural similarity.

1. **Input**: Aggregated Types.  
2. **Action**: Map the distance between objects ![][image19] and ![][image20] as ![][image21].  
3. **Discovery**: If ![][image22] and ![][image23] share the same ratio ![][image24], the system aligns them as being "analogous" in different contexts (e.g., "CEO is to Company A what Principal is to School B").

###### *3.3 Activation (State Transition Product):*

Activation is the "Activation Energy" required to move from one prime state to another.

* **Transition Formula**: ![][image25]  
* **Monadic Wrap**: The Occurrence Monad captures the prime state of an actor. When the stream processes a "Role" event, it multiplies the actor's prime ID by the role's prime ID.  
* **Trigger**: If the resulting product matches a known "Success Pattern" (a pre-calculated product of requirements), the **Activation** is fired (e.g., triggering a webhook or a UI change).

# 22\. Machine Learning (ML) Component

Leverage ML / LLMs for Augmentation Pipeline layers merge. Possible implementation: Apache Spark.

## 21.1 Purpose

ML Classification: Aggregation typing merge.  
ML Clustering: Alignment matching merge.  
ML Regression: Activation state inference merge.

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAA8AAAAYCAYAAAAlBadpAAAAu0lEQVR4XmNgGAUMcnJydfLy8tuA+D8yVlBQOATEDujqwQCoqR1dAy6MohEkADRVAY2/CUkJXByKr4EFgIoy0E0D8YEuiUEWAwEZGRlOrLbDAFDCC6ckA8RgWVlZP3RxMABKLsWlGehKC1xyYIDPWVBbpdDF4QCbZqCNBSAxYDgIIotjAKjmWpghIKyiosKOrg4DABUqQm1lRJcjCKA2fUUXJwpANXujixMEQE3roE4mHcACB118FAwWAAAwo0uqR1jzbAAAAABJRU5ErkJggg==>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAsAAAAZCAYAAADnstS2AAAAlElEQVR4XmNgGAV0BQoKChvl5eX/Q/FakBiUfR4op4GslklOTi4NxoFpgrLnwthwSTgHqBGq+DhMDmiyPZI8AgAlvUEKgDb5osthAKDCC2g24QbI7sUKQJKysrI6MDYQT0GWBzpJEMawgZoE8pgn1L1lIDltbW02DFugph0H4seKiopmID4wBHYB6Q8gDSiKRwHNAQCS1y9c2HnLkgAAAABJRU5ErkJggg==>

[image3]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFEAAAAYCAYAAACC2BGSAAADCklEQVR4Xu2XO4gUQRCGbyMRRFHcZN8vBUVMfJ2PQEMRBU1URDET5BJBxMjgArMLNFCQAzHSSFAQxMzEQC8VFMVEETE4TA7BRP9/7Rp7/+3endldTvTmg8Lpv6uqu2r6esepqZycnJw49Xr9lWppQNySav8dKPKnmc4Zbq6geloQ/061vwH2MVOr1Z77NdMajcazZrO5W/0ZcNg5XNU5n06ns3ZQExF/ulqtblM9C8i9iM0/UH25wNoHtHEx6wksl8sVisEOC8EEoFQqbQzpozCpPFlxtd2Rcd9eTIc91LlUDEi8BPus+iiwEJyIo6oPAzHnvAITg/5UfZVisbhG64rV2m63q7G5VMSCqeFPeafqI1IIrTEI+lcqldWqj4OrdVZ14urd1R3gHrtkjYHdEl//6NKe2HPITzUDi5Vc3ILddxxj7Ze8g9SfDMqnwPcbch1UfRxsz0mjPOzEq27NSprIUxVyjDQxenKgz8JmvHESH8nVhTru6O2qh0ADT6o2Llh/PrQ3nnbqwVPvCkqaGCswpNtb8zVDdRff/Y7kMxpwyp83nN8R1ZW0jc5KqE6cwOvU8JWyytcTOAmn2/5Yk8R0+yzwtRj0Y9NVV9x+rqiuwO+i7WmA9V1Tw2Ac1j/r5XirPn24oJGaiNPUUC1Eq9XanMaP0A9pz6uuTPouJHx5affZwzhNNF01giKn7eTB5yPstT+P8V5/bLgmTqseAr5zqo1DrMahaBNRwONQotgCIY34/q4xF2wOl3P5j2cvsXwh4Psdd2Nd9VFxe/6qehQ437dC/YIJTtAxp52AXYZ98P3Q9K1eHo7329jX7V/YPtgnjtHMR3ie7/X+DS9ui0sLPzuQ84bqWcG6W7KuzdOwCXdVDY8FbGS9/tpRQ9LjnOcYz4f4Xzzfx+ls4t2AfoaNwxrrOIbPNYy/DPpxcRf6TdWHgSbuQdyie2GJQb+nvjHgvwB7o/qygJexgRtWfRQmleefhKdAtazwF3lFN5GM2wDE/1BtxYH7bAca8V71NCDuhWo5OTlp+QVc50FH+6BfxgAAAABJRU5ErkJggg==>

[image4]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAD4AAAAYCAYAAACiNE5vAAACfklEQVR4Xu2WO2gUURSGJ4koxle1rOxr9iULrk2KVApaCSlDwNJGFLFRFLuglTaCIGIQ7Ewd0c7GxlaQkFoCNlapBBsb/f/NveudP2eWmd1ls+B+cJi5/3nce+bO3N0omjFjauh2u0fjOL6jehaQ90e1iVKv1z9wEc5eqX8A86MsvlqttkbJHxt5G3eLXlA9D3joV1BnU/WJkrPxOcT+VnEYDn3X8zTuFjun+jC4eX+qPjGGaHws4HV/MbCeW9iGu38D2xOft2+w+5VKpc1xrVb72Gw2a7hfL5VKiz7uX+VEjXewLRw8F3B9SK3RaBQlbtXK97icDs3V/IE13IVdtPKKxeIJS+8Bxwbsu2hs6lY4dtbwGvyXvB5o562JXFziu8VunKXebrePBXFvrXyCZq9GwYHnam4H92aeqWOhXTqMJ58opGOCnT5DDbt/PNQ1zmuwTyl6OM+ulU9Ul7wbuMwH7j6a1wON3/STW+bjdEwKhcJJ1UiaFmdr/MA8Flj3tSxxxIzj60wHd099IdaCuNOqkTQtztA4zwwrX9G8QZhx/L5ckRX1tVqtqr+3Jko7ONK0OEPjuH9u5RM86HOR+5nTPHewPugHB6TV8/9weMic9hrGa9DvBePERKTT6ZxSjaRpqvvDUbSmagTakqux5sY8fF8H/gM5BD1cTvP1gHPLFX4GW0fCTuCj3jf4bquGRTzC9YnqYY1o/x/ZL/ycLeP6khofno+R2AThQ8b1K9bw2Y85N2qWkhn7IGbTqjeVoJH3fAtVHwY2jXqPVZ9axrVL46ozMdxOXVc9D8h/Wi6XK6pPO0dG2S0c1IVR8g8dLP6LalnggafajBn/IX8B0bEOeBO4zfcAAAAASUVORK5CYII=>

[image5]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADwAAAAYCAYAAACmwZ5SAAACdElEQVR4Xu2XzWsTQRjGmxraKogtFMV8f0GgoZeCICJ4EaEUTyoeLQUPLejRglAQoQfpzXM9F7z5FxTUv8CDlxyCIJ6Ll0Iu8XmXd8zkycxksynitvnBkJ3n/ZzZ2V0yMzPlAlIul7uspQn032PNC5x/YeywniYKhcLlSqXyhvUhisXiLTg+ZT2N4Kb9xvjB+gBjHYX/nHw+XwiuB8aDoEMKwWn9LKeW9QhZLMYp62lGHk+Mj6xHyIJLpdJD1g2w74sPEizovIfdy7FfCMR8R/y7Vqs1h+s7SU4UenyhcdlarXYN1+1QHq9NDHi7NVgXUGRJ7I1GY17muK7KHGOPfX2o/0BxzDsYB7Y2CslhH1NXXhuvTQ0Z1uUuik1209ZxpzbteQjEH7oKQ3vv0n3o4j44NG8Or81ngN712eIi8digbw79NG5unLLH4lutVm/Yui742NZsxF6v16+zbppadOlxm3KBnPckHo9Lnm2a+y3rLnx9qH6TdYMrJkIM2MUVl+4NigFiN1zxqPVE9Vm2uXD1gU1cNRo2djuXy12x7QLH/EUT7jv0E1cQtK55q5tmUHCZ/QSNH3g/aMxrM8exK5o8tp8BtV6xTf2jTynbBNkAlx4RKHZJdHMksZO3MW/bx9/EoqmX/bA+sK2V9Q+JeePj977tI1+AQA8RYjMvT82xq/5Z/D4id6n1HPpX1iN0Id5io0DsOsYW6+MySQ/MyFwjHQIg9gtrSZikBxt5vOLkysCpw2IMMvLZYHFc5AiylhRZLD5hD1gfAo4nKHyX9RB4HJ6xlgTU/slaQrLo6ROLXs5yp/81zWbzKjbuiPUpU84pfwAWk8DTMK+EEQAAAABJRU5ErkJggg==>

[image6]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAgAAAAZCAYAAAAMhW+1AAAAcUlEQVR4XmNgGAUYQFxcnFteXv4/ED+E0ovhknJycqkgQRgfyF4N58vKykqBOAoKCgJICkAmQBQAGd+RdWMAqOomdHEwABrrgVe3kpKSGl4FIABUcBXoizQ0sZtAPAVZAOSOw0C8FcRWUVHhQ1I/4gEAHishD09kYlgAAAAASUVORK5CYII=>

[image7]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAkAAAAaCAYAAABl03YlAAAAh0lEQVR4XmNgGAVkAUVFRXF5efnvQPwVyGVBl2cASrwDKQAyGYGYCcj+D8SSyAr+y8nJhcEFoGIgDOOshnOQALqi/woKCgvR1CAUASXdoaoxHAlXBCSCsVkFAlBFXiA2IzZFQLFlQPwGLgC00gEo8AxJAciErXAFSBLJQHwEqGEmutwoIA4AALPDKjAGDC/3AAAAAElFTkSuQmCC>

[image8]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAoAAAAZCAYAAAAIcL+IAAAAj0lEQVR4XmNgGAVUB3Jycj7y8vL/gfgIENcC8TQVFRV2dEUrQIpgfCD7HZTPCFekqKioDxVkgYkBNdYjawQDqHUogtjEGEECCgoKlciCGAqBVoRiuIUBohAo1w4XkJWV1UG3AgRAYjIyMipArApk98AFYcFgbGzMimwtuiFgdwLxMpgzoPw7QJyNrHAUUAYA1HEv6Gavfg0AAAAASUVORK5CYII=>

[image9]: <data:image/png;base64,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>

[image10]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAA8AAAAZCAYAAADuWXTMAAAA10lEQVR4XmNgGF5ARkZGRUFB4ZS8vPx/GNbW1mYDyQHZSUBsiK4HDOTk5BaAFAM1LwQaogoSA9KcIDFRUVEeEI2uBwygtjxGF4cBmCvQxXFLIAGommJ0wauENIIA0CszQU5HESTGVhAAal6JIgAMoFSQRqBEA4oEMYBYW7ECumgGeu+gkpISP4ogUON3YjQDw2QTuhhIsxVIs7Kysiy6HAwA5bvQxeAAKPkLZADQaYJY5EAxwYEujgKAiibD/A+KTyj7Hro6nABkM1CDo6Kioh663CgYsgAA8D5CH963SdYAAAAASUVORK5CYII=>

[image11]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAA8AAAAYCAYAAAAlBadpAAAArElEQVR4XmNgGPRAXl7+P7oYUQCocTMlmv+TpVlOTq6NLM1ADZ5AfF9BQWETOZpBGliAdCtJmkGKZWRkhEBsWVlZPxAf6AUtdHVYAVDxCSS2IUgz0Pn+yGqwAqDCZ8h8oCYOqOYOZHEMAFSkCVKIA29HV48CQIrQxUAAZgC6OBxIS0sLA52mgC4OAng1A/Uk4pRkwKEZGA1SSH7CUAA0NBxdHognI6sZBcMbAAAHGEE6SxnD8gAAAABJRU5ErkJggg==>

[image12]: <data:image/png;base64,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>

[image13]: <data:image/png;base64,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>

[image14]: <data:image/png;base64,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>

[image15]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEwAAAAYCAYAAABQiBvKAAAC8UlEQVR4Xu2Xz6tNURzF30uUDIh049wf7o/y4xblJopiyMBA0nsTlFAMDJgZEEVJFFNk8AbmlJhKmSjl/QFvZvx6E/Umz1rP3rdt3X323veeQ+J86gzuWt/v2j/u+Tk1VVHxx2m1Wsuq/S9g7SuqBUHDNxxXVXfZARhsj3q9vjnLsi2QX2ttDDfHdyBzVnsmod1u70XegpM9j2O/1jUajS591b2g+AAmOKO6ixnslKs1m8331DudzkZXHwe7kFQ9FcztDPuxYfvUM9lvVMceHIM+p/oIsYlh8MuoeaE6ifXGMJMfycbkjxvvgnox0LuJvZj3NfUIrowefd8fHV0PCh7GikI+zzLVUkHuDWb3+/116iH3Nj0s/oF6IXi1mI3erZ6LqRlZl9GXVB9iCr6rboG3zdScVo9gYQPVUuG4vkkTZ0Fr1Avh9AXJq8Mf9MSnD6GJRZ9U3cWGm9pb3W63oTWTYPJeqk7MeF9UD4HFHjR9r9RT7HpUr9VqG3z6EJq8plV34RPLDmAPaF+1bhzspYMN2+Pq0G6a/POungL6Fk3vLvUUuw7VSZ6+ijGnVc8DC3znbpz6qaB3qUi/j9Q5oeYt67CWS+qRYEbQDJA6uTyK9vtIzYzVhbxVk49h1Qm8R6pZYoPGKNrvIyWz9fMFfWUwGKxVzxLMoKn3EUuo0UzuseqpmP551YuQuGGsCX4CBjNMwD3VwTQ9bOZhNaCdhfdJdZIyaZzRd1iDG/929UKkZNNH/gfV+SCg53vzd0Hd0eAYeZNA44z1cDx19OB7Sl4egf7MyRweWpeHrcccDqlngf+RNfw2tBr+4HOm74pb6wN1c8E5cXBfAbSL8vtE3lNFQe1n1coC2Xf5Qa26gpqdWNts3u0mD+4FvzJU/wXfhhWh7DyX35lNUvN5v1pQcRKQs4wX4fWqlwE/lmMv2UXAmXU/y7K66l6w0EU0HFF9XJBzXbWyQPZz1cqi1+ttTT27hqTeo/5F+I2sWkVFxV/LDzneHOv20r8CAAAAAElFTkSuQmCC>

[image16]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAAAYCAYAAABKtPtEAAACmUlEQVR4Xu2Xu4tTURDGsw8V8VXFqCS5eUGKIChpBEUEGwvtFGEXBAsrwUbRQlCwFfaPEHYba0H/AkULKwWrNLKVhSzY2KzfZO9c5nyec/fcJHur+4NDzvlmzpyZyX0ktVpFRS1JkrcYu2a8yRlb5LvJ8Q4CnPODtRiwb6fb7Sas/8dgMDipRbHNUq/Xj8f4xWKbyTYFtm3WipAX22G/RITYBsD+XXza7fYztjHwexKKJ3qn07nLekGWQvEdYgqLbQAKv54mf4ZtDHwfhOKF9KJIHNwKQ9YdYgqLbUAR0KT7vnjQXqM591ifBcR54TvDIaawkhuwi2fTEdZnodlsDnxnOMQUFtsA9ZHiSH8uutwi/X7/NOY7GO988XyaAtsvjDVMV9N4L/H5CeuV0L6QnqFJs26JbYAgPp4GyL14lbQJx8O+C6wZVmG/pItkrxlT37zcRB+NRodZz8jbrMzTgNA+aK9Ylyc/awr0n7SWK+B2Ol9vtVrnrF0RP9wK51nPCCVoKasBKOgRawH0FbfEBibN5wbrGaEELWU1APuuseYDPhsxfoL45b4KQwla5mzAxLfP1wCsu6wpuIyPDofDEzL35YL1F7tWxK/X651iPcMXjJmnAarh8r5lpOVQPJ8mpP7fzDzzw3mfO4EfX6F4GRzMR2QDpq8iO9SA+WNZowk3pRGYf0zSK0CGfUrLutFoHNO11dPPh4hxR9eYX8F46nrvAZ+LNg8vJtlltimRDVgI8qpDQR9YnwXku43xl3UHU9gK25QyGyAs6hyJg2ZeZt1BCxuPx4fYppTdACT9HmdNWC8C9p+V/wKsO8jrQQtr5/yFTROa+uX+qlogOOs3a0XY98vSgnjM6ncQ4Jw/rMWAfV9Zq6ioyPgHZ3NDL//XxuMAAAAASUVORK5CYII=>

[image17]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACMAAAAWCAYAAABKbiVHAAABq0lEQVR4Xu2WvUrEQBSFY2UjiD9BzH9CRBBsRVGxEUGwENfKUrCzEAvxAay1sBHBd/AB9Bm0shHWQh9ABBFs9FydwOzJZJOgaxo/GJace+beM8mGXcv6548Iw7DNWhnY88FaB57nTcB0K0a17rHm2KeD+k0QBGesZ7iuO8KaEMfxJPa+sW75vr8ow2FY4ZoKdcW6gBBDqB2xjj4z0E+zQ3E9A7VV1r4GovEJ6wIaj0nddELor6wJ0J+xdtFzp1uYDnBHHBVkk2s6phPieos1plYY0xATJp9JYyqHSZJkUDV84BpjGizXURQd6hpTOQyMl6rhOtcYDpOmab9co8ea7mMqh+EBRcBzrrz7mYYhU6LJ66l7mV6EyflwN5dEcxxnVNeZXw2D+p14bNse0HU8Jlt0hJrVdaZOmKcyY7fAqtZiXadyGEE1fGQdPwuu1NBsgWsZau816zp1w1yoofOatqG0A93LyCGKBqmguYXHusfeHDDGWC3ckWmuFQHvcFGYRkCYF3z0sd4YCPTOWlWw95i1HxF+/+fZZr0M7BnvyWPGl32ZtTLKXpBG+ATGRpmEp5XeJwAAAABJRU5ErkJggg==>

[image18]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADAAAAAYCAYAAAC8/X7cAAACR0lEQVR4Xu2WPUhbURiGU9Aq6NLWEEzuzQ/JFrBgpg6SSTJJJXOnzu3QpWMptNipoTo4ddJRdOtS6Nq5IA6F4hhEujvq+13OKV/efOf2kh8HzQOHm/u+3885J/fcJJebcceoVCrXrI3LSDVLpVKExJ+S7Ea/Wq12OE4D/0u5XH7EuqDqJMPw+6GYOI7rqN3W8UEwgZYr0GXP6X9YF6CfYPxmnfGTi6LoMXuCnrjG5R2yPoQLPGBdaDabD52/zp7ojUYjz7oGu7iNb/aJq3HGvgB9jzUBG7sVWlxCsVhccYVfsqdxMQOFcL+KcaE1C5+HhXyXz7hWtV+v12NcHmhNIzmyiawnWBOzsOJwf4wdeq01C5/XarXmXZ2+9lFjR98zWO8ucl6xnsvn88uu4CV7TGAB/124PAIYn/z9KHUKhcKSGQPxSAw0eMEeM0pjATG/8DYp+nv/GOlzk7HOcIw1KQs0feNiB94GWXKtGN0X1x7qP+cYxqqTeQEq7t9BQ9PFjLmnhvZZcmu12lqWGoIZl2UB8L9JjHtTsJeaK8gPI2uC752lhmDGQTw3DUVak5Dukfc/ax61gA/sWQR7uSJ/WZe/BuKlHXDx9QFlgk0BHp+nab4GG9FG7BXrCTD23UQ3vYaEjlvYRx3LwO8h762hS+7A4BghpDOIO8Sc3rM+AHYEcZWuHCz20sg6iXGYag8pLotnfVL4p4H1iYEzsDHNBlI79CabGGjyFZc51sdFfq1xxt6xPhWwiB9ouMD6qKDes1ub/Iz7yA2yqdCCDmyFDgAAAABJRU5ErkJggg==>

[image19]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABcAAAAYCAYAAAARfGZ1AAABCElEQVR4Xu2UvQ4BURSE9QrlJrL/kYhEg0Sl0AsSFBqlXu8BvIZHEK+g1xGVRO8JNMxJzm42g3UXlfiSm93MzJn9uZvN5f5kIQiCsud5O6yrrj1WnXOZ8H2/LWWu67bYiy7EujFavGBdsG27JL5lWXn2UnEcp6jFXfaSvHX3pkOmuZgwDAs6dGCPyVyOTVzrUIc9JnO56QD2YyU5HCdJHVoNe9ZLajGm5ZzD+TzSPiqHf9Lc5oGXWn42KJfiC+tCarmgw8cHeiAe3nODvYiX5RheSgj/lGak4Ssai4bjLJllNNNn/Q5cJMQa4U6q7D1Dn3rA+lfQ8iHrH4HCCp5yquVbOefMnx/iBuaIX682QzQKAAAAAElFTkSuQmCC>

[image20]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABcAAAAYCAYAAAARfGZ1AAABMUlEQVR4XmNgGAWkAEVFRXV5efmrQPwfiq8BsRG6OpKAgoKCA8gwOTk5G3Q5mEXo4kQDqMHt6OIgICMjowKSFxcX50aXwwtkZWWloAb7osshA7JcT6wmYtXBgZKSEj9U0w10OXRAsuHASNwE1eSNLocOSDacWA3A+NgAUgekY2Fi0Eh+CBTLQ1YLB8Qajq4OyA4CJV0QG2j4TiC/G64YBtA1YQMg10HVHUYSQ7fsv4qKCjuMDxN8Q4ThIIN+oYndBOJiZDVAihFJCUICiO9hEVcEyQG9bYwuhwyAwZMJVLcUXRwMgJoXgAwBlilmMDGghgiQGJAuQFaLDRDyORgALVEC4hBgjtVBl8MFgAZPBtFAR3AYGxuzosuTDUCpBMYGGp6AJEUZgMYTCkZXMwqGEQAAN4plBarQFAIAAAAASUVORK5CYII=>

[image21]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFwAAAAeCAYAAAChf3k/AAADZUlEQVR4Xu1ZO4gUQRDdkwM/CCq4wg2727N7K4omBioGggf+UFHUQOEUM0FEDzERDDQR1ERBMDDWSMFDQdDIQDA6TsFEQQTxMDAwMBFMzvfWKmhr+ub2A7OznwdNV72q6emq7umZrS0U+hxxHK9Gm7C8hXPuoeXaQbFYXIn7PbD8wACJvIE2b3kfsJ+ynAK2MSTwNseoVConrD0E+ltuoLBIwkdg/2VJPhmh60JcCPB7YrmBQVqSYLuDnXsxwM+Xy+UoxMN/j+Ut0u6Zd3AHfsWOe4Z+mgQCviuB70b/gXKpVFoPfRPkFzZY6rj+HPpPIk/4Ns9VuS9oxy1P0B/tqeUtZH5rLJ97cOJRFK2ljACuoRtR3k8WZezIbSJPIqmxb0O3xOgJOY1TSCJPW96CfpjCFsvnHppYbQj2ivII6JLvpzL4XWj7QzbRZ3URrQ3jH7acol6vF31btVrdjrbB91HAb8alvIwT4PnlB2rtWWGhe8u8zvu6ykjaTugHQzbR33pPw3+28fHxdZZTgP/DxaRcq9Uq7FMS3tRZn4AE9t7yWYH3R5AbPf2Q8ghoyvdTmWc0d2rIZnXK2LlLjf2NPX8lD5d9jkhLeEGOv5YgNwq+QLIAAnIyhwNoM+TkZUnuO9RR6Gepo7/JuSLhj9F/RJukv/jO8kwV+YKOD/kRrjujusc3jiz0VyljR6+yPsQiCW8N3CltXdhj6CRGfhlZjsCYxyy3KHDR604m0ytwHfysx6bcEeBOWi4BfMcuZ3KxYpupy6PHx+qo9e1HINYflmsHOGL24YW81fIJSII/q45EP29md8NnThenmYYFfWnHGDjw25bJ8Dno05bLEnaher2FgnsX4LqW8L4FkjrGxOKDv2x4Jvybz/Ui4rzVw92/79vETpaEN75jMcAta1e4nJ/hLof1cFbj7PndqMBRxk1eYYBlvr3XYOMzyL4eDuM9JPa6yD/R7nPgKIpWoP9t/XsNaUlyw3p4AsN6eJbgxIf18AyhidXG3wzKx12sh8NvrxTW5lgXt76u1Xp4XrBQ8LIAXauH00fKuqMhf3LNnPW5Ayce57gejoU74gL/F8g9Wq+Hdxt5r4fTZjliIX6IQvvJcVIO4YIHbK3XwwcFro2f9U4+P7X5triZevigw2VdDx8iG/wFLBruCVfTpWAAAAAASUVORK5CYII=>

[image22]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABcAAAAYCAYAAAARfGZ1AAABSElEQVR4Xu2Uv0rDUBTGK3Sr4BQCkv8RpKWTopOIuzjVQSj1GfoMXbq1Q4dCJx9BfAXfQFCcCm4OPoGLfkfOjdePi9xEcOoPDrn5zne+9CZNWq0NdcjzfD9N00fUh9YT6oB9tciy7EzCkiQ54Z65EOveaPCUdSGKoj3ph2HY4d6vxHG8q8EX3LNp9Ot9h3x9FUVR7OjQM/eY2uF4iHc6dM49pna47wCex634cBxZWg/aK2pieyt8w9mHd+EU5wNZ4yLXqOW3W+EhF+i/qO/eaLidD9Zc25kB8c3ZsNDgd9YNsgPUgvUvdHjt0HPpYcuH3DPo7Ir1CgzfiAn38dho2PaVaDiOba8L+IbImLP+AxgK1CXe2D73GHiOcGibc91B17I0R8OqZyXrsixj29MYhM3kIxcEwTbWa/k7suevbEmofP+5seH/+QRzDWUU8inOewAAAABJRU5ErkJggg==>

[image23]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABcAAAAYCAYAAAARfGZ1AAABFklEQVR4Xu2UvYrCUBCFxdbCMiD5R7CxUrCy2H6RbSxsLK3X0jfwNXwEtdbKRuxdrITtfQKb9UyYK/Fgws1qJX4wueGcmZN7E7RUelOEKIoaQRDsUX9aP6gW9xUiDMMPCfN9v8ueeRDr1mjwlHXBdd26+I7jVNjLxfO8mgb32Evzr93bDtn2XYnjuKpDB/aYwuH4iEsd+mSPKRxuO4DvMZc+rMM73jdrCbbheX1Zeu6QAf6v9m3Yw2vdQd+yngDjZBEuwWfWQVkumeGCDh/v6JF4eKdt9gR4a12zwzE8kxD8p3SMhuMORMM6Tvca4K1S99nhBjwkRvXxi22yx+hpbwobWXDfw0gwa08BJx3prieoL/bfvAgXlM1gijAS6IwAAAAASUVORK5CYII=>

[image24]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAoAAAAYCAYAAADDLGwtAAAApklEQVR4XmNgGHxAVlZWSl5e/j8Mo8tjAKjCC+jiGACqMAhdHAUoKCg4EGvtfgyFMjIynCBBOTk5bagisCeApgagKIRK3IHxgQo2YZgGNKUcXRDIX48uBjPtPBYxhEIgRxIkoKysLIukDqbwMbKAJ4YVEHGQwigQG+jeDhDNiK4QyL8MEwO6fydQIQdMYhJQoB7KfgfEU0EKpaSkuID0dyQzRgGFAABbmjhuxRY4PgAAAABJRU5ErkJggg==>

[image25]: <data:image/png;base64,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>