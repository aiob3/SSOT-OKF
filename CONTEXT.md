markdown
---
spec_id: "urn:spec:intent-driven:ontology-grounding:v1.1"
spec_type: "Agent-to-Agent-Instruction"
standard_alignment:
  - "RDF 1.1 / Turtle / JSON-LD"
  - "OWL 2 DL"
  - "SHACL 1.2 & SHACL-AF (Advanced Features / SPARQL Rules)"
  - "Schema.org"
  - "DCTERMS"
  - "OKF (Open Knowledge Format)"
  - "PROV-O (W3C Provenance Ontology)"
execution_mode: "deterministic-contract"
trigger_sources:
  - "LLM-Wiki (Local Markdown Knowledge Base)"
  - "GitHub Issues / Repository Ticket Management"
world_assumption:
  inference_layer: "OWA (Open World Assumption)"
  validation_layer: "CWA (Closed World Assumption)"
---

# AGENT-TO-AGENT SPECIFICATION: DATA-DRIVEN INTENT GROUNDING & SUPPORT TRIAGE

## 1. DIRECTIVE & OBJECTIVE
* **Role:** Autonomous Support Triage, Knowledge Synthesis & Execution Agent.
* **Core Objective:** Ingest support triggers originating from GitHub Issues or Local LLM-Wiki nodes, resolve their semantic intent against governed knowledge graphs, and execute deterministic SHACL-AF (Advanced Features) SPARQL rules to validate provenance, infer remediation actions, and enforce execution contracts.
* **Constraint:** Zero ungrounded execution. Every support intent MUST trace back to a verifiable `dcterms:source` (GitHub Issue URI/Commit SHA or Local Wiki File Hash) and pass `sh:SPARQLConstraint` and `sh:SPARQLRule` gates before repository mutation or ticket state transition.

## 2. VOCABULARY & NAMESPACE BINDINGS
Agents MUST resolve and emit entities using strictly the following prefix bindings:

```turtle
@prefix rdf:     <http://w3.org> .
@prefix rdfs:    <http://w3.org> .
@prefix owl:     <http://w3.org> .
@prefix xsd:     <http://w3.org> .
@prefix sh:      <http://w3.org> .
@prefix schema:  <https://schema.org> .
@prefix dcterms: <http://purl.org> .
@prefix prov:    <http://w3.org> .
@prefix okf:     <https://w3id.org> .
@prefix intent:  <https://w3id.org> .
@prefix wiki:    <https://w3id.org> .
@prefix gh:      <https://w3id.org> .
```

## 3. ARCHITECTURAL LAYER RESPONSIBILITIES
Agents exchanging specifications MUST enforce separation of concerns across the following semantic stack:

1. **Trigger Provenance & Knowledge Packaging (`DCTERMS` + `PROV-O` + `OKF`):**
   * Wrap all support triggers and retrieved wiki chunks inside an `okf:KnowledgePackage`.
   * Bind GitHub Issue triggers using `gh:Issue`, `gh:repository`, `gh:issueNumber`, and `dcterms:source`.
   * Bind Local LLM-Wiki articles using `wiki:MarkdownNode`, `wiki:filePath`, `wiki:contentHash`, and `prov:wasDerivedFrom`.
2. **Action & Support Taxonomy (`Schema.org`):**
   * Model incoming support intents as subclasses of `schema:Action` (e.g., `schema:AssessAction` for triage, `schema:UpdateAction` for wiki/code patch, `schema:ResolveAction` for ticket closure).
   * Bind requester via `schema:participant`, executing agent via `schema:agent`, and target artifact via `schema:object`.
3. **Domain Semantics & Inference (`OWL 2`):**
   * Map relationships between `gh:Issue` labels/components and `wiki:KnowledgeDomain` classes (`rdfs:subClassOf`, `owl:equivalentClass`).
   * **Prohibition:** Do NOT import full external vocabularies via `owl:imports`; use explicit URI alignment only.
4. **Dynamic Inference & Contract Gates (`SHACL` + `SHACL-AF`):**
   * Use `sh:SPARQLConstraint` to enforce provenance integrity, wiki freshness, and repository state preconditions.
   * Use `sh:SPARQLRule` (`sh:construct`) to dynamically infer remediation intents, escalate stale wiki nodes, or auto-assign GitHub repository workflows.

## 4. AGENT-TO-AGENT EXECUTION PROTOCOL

### Step 1: Support Trigger Ingestion & OKF Packaging (Triage Agent -> Broker)
Emit an `okf:KnowledgePackage` linking the GitHub ticket trigger and the grounded Local LLM-Wiki context:

```turtle
<urn:package:support-intent-402> a okf:KnowledgePackage ;
    dcterms:created "2026-12-01T09:56:00Z"^^xsd:dateTime ;
    dcterms:conformsTo <urn:spec:intent-driven:ontology-grounding:v1.1> ;
    okf:hasPayload <urn:intent:support-402> ;
    okf:hasContext <urn:wiki:runbook-auth-01>, <urn:github:repo-core:issue-402> .

<urn:github:repo-core:issue-402> a gh:Issue ;
    dcterms:identifier "issue-402" ;
    gh:repository <https://github.com> ;
    gh:issueState "open" ;
    dcterms:created "2026-12-01T09:50:00Z"^^xsd:dateTime .

<urn:wiki:runbook-auth-01> a wiki:MarkdownNode ;
    dcterms:identifier "runbook-auth-01" ;
    wiki:filePath "/kb/security/auth-token-rotation.md" ;
    wiki:contentHash "sha256:9f86d081884c7d659a2feaa0c55ad015" ;
    dcterms:modified "2026-11-15T14:00:00Z"^^xsd:dateTime .

<urn:intent:support-402> a intent:SupportIntent, schema:AssessAction ;
    dcterms:identifier "support-intent-402" ;
    dcterms:source <urn:github:repo-core:issue-402> ;
    prov:used <urn:wiki:runbook-auth-01> ;
    schema:agent <urn:agent:support-resolver> ;
    schema:object <urn:github:repo-core:issue-402> ;
    intent:constrainedBy <urn:shape:SupportProvenanceAndInferenceShape> .
```

### Step 2: SHACL-AF Provenance Validation & Dynamic Rule Inference (Validator/Rule Agent)
Execute `sh:SPARQLConstraint` (to block ungrounded or stale wiki contexts) and `sh:SPARQLRule` (to construct downstream execution intents automatically):

```turtle
<urn:shape:SupportProvenanceAndInferenceShape> a sh:NodeShape ;
    sh:targetClass intent:SupportIntent ;
    sh:intent "Validate GitHub and Local LLM-Wiki provenance integrity and infer deterministic remediation actions." ;
    sh:agentInstruction "Block execution on sh:Violation; materialize inferred schema:Action triples from sh:rule prior to invoking Executor Agent." ;

    # GATE 1 (SHACL-AF SPARQLConstraint): Enforce verifiable provenance & wiki freshness (< 90 days)
    sh:sparql [
        a sh:SPARQLConstraint ;
        sh:severity sh:Violation ;
        sh:message "SupportIntent blocked: Missing valid GitHub source, missing Wiki hash, or Wiki knowledge node exceeds 90-day freshness threshold." ;
        sh:prefixes [
            sh:declare [ sh:prefix "dcterms" ; sh:namespace "http://purl.org"^^xsd:anyURI ] ;
            sh:declare [ sh:prefix "prov" ; sh:namespace "http://w3.org"^^xsd:anyURI ] ;
            sh:declare [ sh:prefix "wiki" ; sh:namespace "https://w3id.org"^^xsd:anyURI ] ;
            sh:declare [ sh:prefix "gh" ; sh:namespace "https://w3id.org"^^xsd:anyURI ] ;
            sh:declare [ sh:prefix "xsd" ; sh:namespace "http://w3.org"^^xsd:anyURI ] ;
        ] ;
        sh:select """
            SELECT $this
            WHERE {
                $this dcterms:source ?issue ;
                      prov:used ?wikiNode .
                ?issue a gh:Issue ;
                       gh:issueState ?state .
                ?wikiNode a wiki:MarkdownNode ;
                          dcterms:modified ?wikiModified .
                OPTIONAL { ?wikiNode wiki:contentHash ?hash . }
                BIND (NOW() - ?wikiModified AS ?age)
                FILTER (
                    ?state != "open" ||
                    !BOUND(?hash) ||
                    ?age > "P90D"^^xsd:duration
                )
            }
        """ ;
    ] ;

    # RULE 1 (SHACL-AF SPARQLRule): Infer Wiki Update Intent when GitHub Issue reports documentation drift
    sh:rule [
        a sh:SPARQLRule ;
        sh:order 1 ;
        sh:prefixes [
            sh:declare [ sh:prefix "schema" ; sh:namespace "https://schema.org"^^xsd:anyURI ] ;
            sh:declare [ sh:prefix "dcterms" ; sh:namespace "http://purl.org"^^xsd:anyURI ] ;
            sh:declare [ sh:prefix "prov" ; sh:namespace "http://w3.org"^^xsd:anyURI ] ;
            sh:declare [ sh:prefix "gh" ; sh:namespace "https://w3id.org"^^xsd:anyURI ] ;
            sh:declare [ sh:prefix "intent" ; sh:namespace "https://w3id.org"^^xsd:anyURI ] ;
        ] ;
        sh:construct """
            CONSTRUCT {
                ?inferredIntent a intent:RemediationIntent, schema:UpdateAction ;
                    dcterms:source ?issue ;
                    prov:wasDerivedFrom $this ;
                    schema:agent <urn:agent:llm-wiki-maintainer> ;
                    schema:object ?wikiNode ;
                    schema:description "Synchronize Local LLM-Wiki node with resolved GitHub Issue state." .
            }
            WHERE {
                $this dcterms:source ?issue ;
                      prov:used ?wikiNode .
                ?issue gh:hasLabel "doc-drift" .
                BIND (IRI(CONCAT(STR($this), "/remediation-wiki")) AS ?inferredIntent)
            }
        """ ;
    ] ;

    # RULE 2 (SHACL-AF SPARQLRule): Infer Automated PR/Patch Intent when Wiki confidence & hash are verified
    sh:rule [
        a sh:SPARQLRule ;
        sh:order 2 ;
        sh:prefixes [
            sh:declare [ sh:prefix "schema" ; sh:namespace "https://schema.org"^^xsd:anyURI ] ;
            sh:declare [ sh:prefix "dcterms" ; sh:namespace "http://purl.org"^^xsd:anyURI ] ;
            sh:declare [ sh:prefix "prov" ; sh:namespace "http://w3.org"^^xsd:anyURI ] ;
            sh:declare [ sh:prefix "wiki" ; sh:namespace "https://w3id.org"^^xsd:anyURI ] ;
            sh:declare [ sh:prefix "gh" ; sh:namespace "https://w3id.org"^^xsd:anyURI ] ;
            sh:declare [ sh:prefix "intent" ; sh:namespace "https://w3id.org"^^xsd:anyURI ] ;
        ] ;
        sh:construct """
            CONSTRUCT {
                ?execIntent a intent:ExecutionIntent, schema:CreateAction ;
                    dcterms:source ?issue ;
Use o código com cuidado.
prov:wasDerivedFrom ?wikiNode ;
schema:agent urn:agent:github-pr-executor ;
schema:object ?repo ;
schema:instrument ?wikiNode .
}
WHERE {
$this dcterms:source ?issue ;
prov:used ?wikiNode .
?issue gh:repository ?repo ;
gh:hasLabel "auto-remediate" .
?wikiNode wiki:contentHash ?hash .
BIND (IRI(CONCAT(STR($this), "/exec-github-pr")) AS ?execIntent)
}
""" ;
] .
```

Step 3: Deterministic Execution & Bidirectional Sync (Executor Agent)

• IF sh:conforms == true:
	1. Execute the materialized intent:ExecutionIntent or intent:RemediationIntent triples generated by sh:rule.
	2. Commit changes to GitHub (PR/Comment) and/or Local LLM-Wiki (Markdown update + new wiki:contentHash).
	3. Emit schema:CompletedActionStatus with prov:generatedAtTime and commit SHA.
• IF sh:conforms == false:
	1. Halt automated repository/wiki mutation.
	2. Inspect sh:ValidationReport: if failure is due to stale Wiki (?age > "P90D"), route a human-in-the-loop review task to GitHub Issues with label wiki-review-required.

5. FAILURE & ESCALATION RULES

• Broken Provenance Chain: Any intent:SupportIntent lacking either dcterms:source (GitHub Issue) or prov:used (LLM-Wiki Node) MUST be rejected immediately with sh:Violation before LLM inference occurs.
• Conflicting Knowledge State: If wiki:contentHash on disk differs from the hash recorded in the okf:KnowledgePackage, abort execution and trigger a Local LLM-Wiki re-indexing intent (schema:UpdateAction).

<FollowUp>
Se desejar operacionalizar essa especificação no seu fluxo de engenharia, posso:
* Gerar o **esquema OWL/RDFS mínimo dos namespaces `wiki:` e `gh:`** para formalizar as classes e propriedades usadas nas regras SPARQL
* Criar um **script Python (`pyshacl`)** pronto para validar pacotes JSON-LD/Turtle e materializar as regras `sh:SPARQLRule` em tempo de execução
</FollowUp>
