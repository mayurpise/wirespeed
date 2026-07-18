§SECTION: purpose
`src/tester/types.ts` is the tester package’s shared type definitions module. Open this page when you need the structural types that measurement modules share, rather than a runtime entrypoint.

The graph surface for this module is minimal: it is a types-only leaf with no public runtime exports listed.

§SECTION: architecture
Resource is `src/tester/types.ts` alone. Context lists no public surface, members, callers, or tests—so this is a leaf type module, not a callable phase. Runtime behavior lives in download, upload, latency, pool, and http-client.

§SECTION: key_types
No public runtime surface is listed in context. Treat this as a type-declaration leaf for the tester package rather than a function API.

§SECTION: fit
No callers or blast-radius entries are listed—changes here matter only insofar as TypeScript consumers in the tester package import its types. Untested according to context.

§SECTION: search_question
where are tester shared TypeScript types defined
