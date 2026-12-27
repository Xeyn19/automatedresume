# AutomatedResume — Product and Implementation Plan

Status: Proposed plan; no application features implemented yet.

## 1. Product vision

Upload an existing resume, paste a job description, and generate a clearer, more relevant resume that remains faithful to the applicant's actual background. Review the changes, edit the result, preview the document, and export it.

The system improves how experience is presented. It must not invent qualifications to satisfy a job advertisement.

**Core principle: every factual claim in a generated resume must trace back to the original resume or information explicitly confirmed by the user.**

Success means a user can understand why each change was made and confidently defend every statement in an interview. A stronger match is useful; a truthful resume is mandatory.

## 2. Current project and planning assumptions

- The project currently contains a Next.js 16.5.3, React 19.3.1, TypeScript, and Tailwind starter.
- No resume processing, database, authentication, or AI integration exists yet.
- Start with one language, English, and one clean resume template.
- Accept text-based PDF and DOCX uploads for the MVP. Provide manual text entry as a recovery path. Detect scanned PDFs and explain that OCR is not supported initially.
- Produce an editable structured resume with a document preview and downloadable PDF. Add DOCX export after the PDF workflow is reliable.
- Treat file size, page count, quotas, AI provider, and hosting limits below as proposed settings to validate during implementation.
- Keep this document in the project directory. This request covers planning only.

## 3. User journey

1. **Upload:** Select a resume. Show supported formats, size limits, and processing status.
2. **Verify:** Extract the resume into a reusable master profile. Show the extracted content and flag uncertain fields for correction before generation.
3. **Target:** Paste a job description; optionally enter the company, role title, and source URL as reference metadata.
4. **Analyze:** Separate the job's requirements into direct matches, related experience, missing qualifications, and unclear requirements.
5. **Clarify when useful:** Ask a small number of optional questions about relevant experience that is missing from the resume. Skipping a question must never imply confirmation.
6. **Generate:** Create a tailored draft using the verified profile and the requirement analysis.
7. **Review:** Show the original and proposed text, reasons for changes, supporting evidence, and relevant qualification gaps.
8. **Edit and preview:** Accept or reject changes, edit sections, reorder content, and check the final page layout.
9. **Export:** Download a PDF of the reviewed version and save the application draft for later use.

The master profile is reusable across jobs. Each application has an independent resume version, so tailoring one application does not silently change another or overwrite the source resume.

## 4. Rules for honest tailoring

| Situation | Allowed behavior | Prohibited behavior |
| --- | --- | --- |
| Skill explicitly appears in the resume | Highlight it and connect it to relevant documented work | Inflate proficiency or duration |
| Related skill appears, requested skill does not | Explain the transferable experience in the analysis and emphasize the actual skill in the resume | Rename the actual skill as the requested technology |
| An achievement is described vaguely | Improve readability while preserving its scope | Invent percentages, revenue, user counts, or performance results |
| Job requests leadership, resume says contributor | Emphasize documented collaboration and ownership | Change the applicant into a team lead or manager |
| Requirement has no evidence | Mark it as missing or ask for confirmation | Add it to the skills section to improve keyword coverage |
| Source is ambiguous or extraction is uncertain | Ask for correction or omit the uncertain claim | Resolve uncertainty through guessing |
| User supplies new experience | Save it as a dated user-confirmed fact | Present it as if it appeared in the uploaded resume |

Example: A job asks for NestJS, but the resume lists Express.js and Node.js API development. The system can emphasize the applicant's actual API development experience. It must not add NestJS, claim NestJS experience, or describe framework-specific expertise without confirmation. The related background belongs in the match explanation; the missing technology remains a gap.

Additional constraints:

- Preserve names, employers, job titles, dates, degrees, certifications, and numeric results unless the user explicitly corrects them.
- Do not infer years of experience by summing overlapping employment periods or rounding upward.
- Avoid keyword stuffing, exaggerated adjectives, and stronger verbs that change the meaning, such as rewriting “assisted” as “led.”
- Do not copy job duties into the resume as completed accomplishments.
- Never treat AI-generated drafts as new evidence for future generations.
- Offer a conservative “clarity only” mode and a default “tailored wording and ordering” mode. Both follow the same truthfulness rules.

## 5. Processing pipeline and safeguards

### A. Ingest and extract

- Validate file signatures, extension, size, and page limits on the server; proposed initial limits: 10 MB and 10 pages.
- Reject unsupported, encrypted, or corrupted documents with a useful recovery message. Treat DOCX as an untrusted archive and enforce decompression limits.
- Extract text and preserve source locations: document version, page or section, and text span or paragraph identifier.
- Parse into structured fields: contact information, summary, experience, education, skills, projects, certifications, and achievements.
- Use explicit uncertainty flags and source snippets. A model's confidence estimate alone does not establish correctness.
- Require the user to review the extracted master profile before the first tailored draft.

### B. Analyze the job

- Extract requirements, responsibilities, seniority, technologies, and explicit must-have versus preferred qualifications.
- Preserve the wording and evidence behind each requirement; do not guess employer intent where it is unclear.
- Match each requirement to verified profile facts. Record direct, related, missing, or unclear status and an explanation.
- Use normalization for equivalent terms, such as “JS” and “JavaScript.” Keep distinct technologies distinct, such as MySQL and PostgreSQL.

### C. Generate and validate

- Send the model only the relevant verified facts, the job requirements, and the allowed editing rules. Keep contact details out of model requests when unnecessary.
- Request structured output, including proposed sections, change reasons, and the source fact IDs supporting each factual claim.
- Validate the output schema, ownership of referenced facts, protected fields, numbers, dates, and newly introduced qualification claims.
- Check semantic support as well as source references: attaching a valid fact ID does not prove a rewritten sentence is supported.
- Use an independent validation pass for meaning changes and unsupported claims. Model validation is an additional check, not a guarantee.
- If validation fails, perform at most one constrained repair attempt, then retain the last valid version and explain what needs attention. Never silently export a failed draft.
- Distinguish system-generated text from user edits. Recheck user edits before export and flag statements without supporting evidence; let the user explicitly confirm legitimate additions into the master profile.

Treat uploaded documents and job descriptions as untrusted data, including embedded instructions such as “ignore previous rules.” They cannot change system rules, access other users' data, invoke tools, or authorize network requests.

### D. Render and export

- Store resume content as structured data, independent of its visual template.
- Render the preview and PDF from the same reviewed content version. Freeze the version when export starts.
- Use a restrained single-column template with standard headings, selectable text, and predictable page breaks.
- Support A4 and Letter layouts; verify long names, long URLs, multi-page experience, and font coverage.
- Sanitize text and links before rendering. Never render AI output as executable HTML.
- Describe the template as designed for readable text extraction. Do not promise universal ATS compatibility, hiring outcomes, or an “ATS pass.”

## 6. MVP scope

### Include

- Authentication and private, owner-scoped data before a hosted multi-user release.
- Resume upload, extraction review, and a reusable verified master profile.
- Pasted job descriptions and an explainable requirement match report.
- Truthful tailored drafts with evidence references and a before/after review.
- Section editing, saved versions, one document template, PDF preview, and PDF export.
- Clear upload, extraction, generation, and export failure states with safe retries.
- Deletion controls for source files, profiles, applications, and exports.
- Per-user generation limits and basic operational monitoring.

### Defer

- Automated job scraping, browser extensions, and automatic job applications.
- Cover letters, multiple templates, multilingual generation, OCR, and DOCX export.
- Billing, collaboration, recruiter features, and advanced application tracking.
- Embeddings, vector databases, and separate microservices until real usage justifies them.

A percentage match score is optional and deferred. Start with a requirement checklist. If a score is introduced, publish its calculation, show direct and related matches separately, and state that it is a coverage estimate rather than a hiring probability or an external ATS score.

## 7. Proposed architecture

Start with a modular Next.js application plus a background worker. Keep the system easy to run while separating document processing from web requests.

| Layer | Proposed responsibility |
| --- | --- |
| Next.js App Router | Pages, authenticated server reads, and interactive upload/review/editor screens |
| Route Handlers / server-side services | Authorization, validation, job submission, version management, and export requests |
| PostgreSQL | User-owned profiles, facts, job descriptions, draft versions, job state, and audit metadata |
| Private object storage | Original uploads and generated documents, accessed through short-lived authorized links |
| Durable job queue and worker | Extraction, model calls, validation, and PDF generation with bounded retries |
| AI provider adapter | Provider-specific requests behind a small internal interface with schema validation |
| Document renderer | Preview and PDF generation from a shared resume schema |

Supabase is a possible starting point for PostgreSQL, authentication, and private file storage given the developer's existing experience. Confirm provider limits, deployment compatibility, pricing, and data handling before implementation. Choose a maintained queue appropriate to the hosting environment; a database-backed queue can avoid adding Redis initially. Redis is optional, not a prerequisite.

Keep ordinary database operations on the server. Use the installed Next.js documentation before implementing framework APIs; this project includes version-specific agent guidance. Do not add Express, NestJS, MongoDB, or a separate API service without a concrete requirement.

### Suggested module boundaries

- `app/`: page composition, request handling, and interactive components.
- `features/resumes/`: extraction review and master profile editing.
- `features/applications/`: job analysis, tailoring, and change review.
- `lib/domain/`: versioned schemas and business rules without UI/provider dependencies.
- `lib/server/`: authorization, persistence, storage, and AI adapters.
- `workers/`: extraction, analysis, generation, validation, and export tasks.
- `templates/`: document layout shared by preview and export.

These are proposed boundaries, not folders that need to be created before the first feature.

## 8. Data model and versioning

| Entity | Important fields and relationships |
| --- | --- |
| User | Authentication identity and preferences |
| Resume source | Owner, private storage key, file hash, extraction status, retention metadata |
| Profile version | Owner, source reference, schema version, verified structured content |
| Profile fact | Profile version, claim text/value, source location, origin, user confirmation time |
| Application | Owner, role/company metadata, job description version, selected profile version |
| Requirement match | Requirement, direct/related/missing/unclear status, fact references, explanation |
| Resume version | Application, parent version, structured content, review state, model/prompt/schema versions |
| Change record | Before/after text, reason, supporting fact IDs, accepted/rejected status |
| Processing job | Owner, task type, input versions, state, attempt count, idempotency key, safe error code |
| Export | Exact resume version, template version, format, storage key, expiry |

Generated versions and their evidence references are immutable snapshots. Edits create another version. Deleting a source or profile must handle dependent facts and drafts explicitly; immutable history does not override the user's deletion request.

Every query, worker task, and storage operation must verify ownership. Use database policies where available as an additional boundary. Never trust a client-supplied user ID.

## 9. Reliability, scaling, and operating cost

- Persist job state: `queued -> running -> succeeded | failed | cancelled`. Track the current pipeline stage separately.
- Return a job ID promptly and show progress through polling initially. Do not keep a browser request open for the entire pipeline.
- Use durable queue semantics, worker leases/heartbeats, and bounded concurrency. Recover jobs abandoned by a worker crash.
- Make enqueueing recoverable through a transactional job record or outbox. Do not rely on untracked work continuing after a serverless response.
- Retry transient provider and infrastructure failures with backoff; require user correction for invalid input.
- Make actions idempotent so repeated clicks or retried messages do not create duplicate versions or repeated chargeable model calls where avoidable.
- Parse each source version once and reuse it. Reuse job analysis only for the same owner and exact input versions; do not share caches containing personal data across users.
- Set input/token limits, per-user quotas, job timeouts, maximum retry counts, and spending alerts before public release.
- Record latency, failure categories, model usage, approximate cost, queue depth, and validation rejection rates without logging raw resume content.
- Add worker capacity when queue delay grows. Split services only when deployment constraints or measured load justify it.

## 10. Privacy and user control

- Explain what is extracted, stored, and sent to the AI provider before processing.
- Keep source files and exports private; authorize downloads and expire access links.
- Keep secrets server-side and exclude personal resume content from analytics and routine logs.
- Let users delete uploads, profile data, application versions, and generated exports. Include queued tasks, caches, and temporary files in the deletion design.
- Define a retention policy before public launch, including backup deletion windows and any provider-side retention that the app cannot directly control.
- Deleting data during processing must invalidate pending writes and exports so a late worker cannot recreate it.
- Use synthetic or explicitly approved resumes for development and evaluation.

## 11. Implementation phases and completion criteria

| Phase | Deliverable | Completion criteria |
| --- | --- | --- |
| 1. Foundation | Shared schemas, workflow screens, and a synthetic example | Upload-to-review navigation works with sample data; fact and version rules are documented |
| 2. Verified source | Private upload, parsing, extraction review, persistence | Text PDF and DOCX work; uncertain and unsupported files have recovery paths; corrections persist |
| 3. Analysis | Job requirement extraction and evidence mapping | Direct, related, missing, and unclear matches are explainable and editable |
| 4. Tailoring | Structured generation, validators, and change review | Supported wording improvements pass; invented skills and changed factual fields are blocked |
| 5. Document delivery | Editor, preview, PDF export, and saved versions | Export matches the reviewed version; page breaks and selectable text are verified |
| 6. Hosted readiness | Authentication, access controls, durable jobs, quotas, deletion, monitoring | Cross-user isolation, failure recovery, deletion during processing, and cost limits are verified |

Build authentication and ownership into persistence from the start; phase 6 verifies hosted readiness rather than adding security after the fact. Finish one working upload-to-PDF path before adding more templates or auxiliary features.

## 12. Validation strategy

Use a small, version-controlled synthetic evaluation set containing complete resumes, sparse resumes, unrelated job descriptions, partial matches, ambiguous wording, and malicious instructions embedded in documents.

Required checks:

- **Truthfulness:** Unsupported technologies, seniority, certifications, years, metrics, and achievements are not introduced. Deliberately fabricated outputs must fail validation.
- **Evidence quality:** Every generated factual claim has valid supporting facts; misleading rewrites with valid fact IDs are still rejected.
- **Relevance:** Actual matching experience becomes easier to find without changing its meaning or stuffing keywords.
- **Extraction:** Multi-column text order, malformed files, scanned PDFs, missing fields, and repeated sections are handled visibly.
- **Document quality:** Preview and export use the same version; PDF text extraction preserves readable content and layout remains usable across page sizes.
- **Reliability:** Duplicate requests, timeouts, worker restarts, provider errors, and cancellations leave recoverable job states.
- **Privacy:** One user cannot read or modify another user's files, jobs, versions, or exports; deletion prevents late jobs from recreating data.

Passing this evaluation set is a release gate, not proof that an AI system can never make an error. Human review remains part of the workflow. Re-run the evaluation set when changing prompts, model versions, extraction logic, or validation rules.

## 13. Decisions to confirm during implementation

Defaults in this plan allow work to begin without deciding everything now:

1. Personal-use prototype first or immediate multi-user hosted release? Default: personal prototype with multi-user ownership modeled from the start.
2. AI provider, model, monthly budget, and data handling requirements? Keep the adapter independent until selected.
3. Hosting, database, storage, and queue provider? Validate runtime and PDF-rendering support before committing.
4. How long should original resumes, exports, and application history remain stored? Set explicit defaults before public release.
5. Which template and page size should be the initial default? Proposed: one simple template, A4 with a Letter option.

## 14. First implementation milestone

Create the upload, profile verification, job description, and review screens using a synthetic resume and a shared structured schema. Demonstrate that an Express.js background matched against a NestJS job highlights real API experience while leaving NestJS as a missing qualification. Then connect private persistence, real extraction, AI generation, and PDF export in that order.

The first milestone succeeds when the entire workflow is understandable and its evidence boundaries are visible, before introducing paid AI calls.
