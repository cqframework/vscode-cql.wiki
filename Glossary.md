# Glossary

Brief definitions for domain terms used across this wiki.

| Term | Definition |
|------|------------|
| **CQL** | Clinical Quality Language — an HL7 standard for expressing clinical logic in quality measures and decision support rules. |
| **ELM** | Expression Logical Model — the compiled, XML/JSON representation of CQL produced by the CQL-to-ELM translator. |
| **FHIR** | Fast Healthcare Interoperability Resources — the HL7 standard for exchanging healthcare data. |
| **IG** | Implementation Guide — a FHIR artifact that packages profiles, value sets, and CQL for a specific use case. |
| **ValueSet** | A FHIR resource that defines a set of coded values from one or more code systems (e.g. ICD-10 codes for a condition). |
| **LSP** | Language Server Protocol — the JSON-RPC protocol (from Microsoft) that the extension uses to talk to the language server for features like hover, diagnostics, and go-to-definition. |
| **DAP** | Debug Adapter Protocol — the JSON-RPC protocol used between VS Code and the CQL debugger. |
| **HAPI** | HL7 API — the Java library used for parsing and working with FHIR resources on the server side. |
| **SNAPSHOT** | A Maven versioning concept: a version ending in `-SNAPSHOT` is a development build, not a stable release. SNAPSHOT builds are re-resolved on every use. |
| **Fat JAR** | A JAR file bundled with all of its runtime dependencies, produced by `maven-shade-plugin`. The language server ships as a fat JAR so it can be launched with a single `java -jar` command. |
| **KMP** | Kotlin Multiplatform — a Kotlin feature that allows sharing code across JVM, JS, and Native targets. The long-term goal is to compile the language server to JS so no Java installation is required. |
| **TrackBack** | A CQL compiler feature that maps ELM nodes back to source CQL positions. Used by the language server for hover, go-to-definition, and call graph. TrackBack positions are 1-indexed; LSP positions are 0-indexed. |
