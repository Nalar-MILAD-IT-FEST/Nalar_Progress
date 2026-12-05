# NALAR Backend API contract

Generated from `openapi.json` (NALAR Backend 0.1.0). 117 paths, 132 operations. The machine-readable source of truth is `openapi.json` in this folder.

Legend for the Params column: `q:` is a query parameter, `h:` is a header, and a trailing `?` marks it optional.

## admin

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| GET | `/api/v1/roster-imports/{import_id}` | Get Import |  |  | 200 RosterImportOut |
| GET | `/api/v1/roster-imports/{import_id}/errors.csv` | Import Errors |  |  | 200 (no body) |
| GET | `/api/v1/schools/{school_id}/academic-years` | Academic Years |  |  | 200 AcademicYearOut[] |
| GET | `/api/v1/schools/{school_id}/account-invitations` | List Invitations | q:cursor?, q:limit?, q:state? |  | 200 InvitationPageOut |
| POST | `/api/v1/schools/{school_id}/account-invitations` | Request Invitations |  | InvitationRequestIn (application/json) | 202 InvitationsQueuedOut |
| GET | `/api/v1/schools/{school_id}/roster-imports` | List Imports | q:academic_year_id?, q:cursor?, q:limit? |  | 200 RosterImportsPageOut |
| POST | `/api/v1/schools/{school_id}/roster-imports` | Upload Roster |  | Body_upload_roster_api_v1_schools__school_id__roster_imports_post (multipart/form-data) | 202 RosterQueuedOut |

## administration

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| POST | `/api/v1/knowledge-bases/{kb_id}/owner` | Transfer Kb |  | KbOwnerIn (application/json) | 204 (no body) |
| GET | `/api/v1/platform/curriculum-versions` | Curriculum Versions |  |  | 200 CurriculumVersionOut[] |
| POST | `/api/v1/platform/curriculum-versions` | Publish Curriculum | h:Idempotency-Key | CurriculumIn (application/json) | 201 CurriculumCreatedOut |
| GET | `/api/v1/platform/curriculum-versions/{version_id}` | Curriculum Version |  |  | 200 CurriculumDetailOut |
| GET | `/api/v1/platform/schools` | Schools | q:q?, q:cursor?, q:limit? |  | 200 SchoolsPageOut |
| POST | `/api/v1/platform/schools` | Create School | h:Idempotency-Key | SchoolIn (application/json) | 201 SchoolCreatedOut |
| POST | `/api/v1/platform/schools/{school_id}/admin` | School Admin | h:Idempotency-Key | AdminEmailIn (application/json) | 200 SchoolAdminOut |
| PATCH | `/api/v1/platform/schools/{school_id}/status` | School Status |  | SchoolStatusIn (application/json) | 204 (no body) |
| POST | `/api/v1/schools/{school_id}/academic-years` | Create Year | h:Idempotency-Key | AcademicYearIn (application/json) | 201 AcademicYearCreatedOut |
| GET | `/api/v1/schools/{school_id}/assignments` | Assignments | q:academic_year_id? |  | 200 SchoolAssignmentOut[] |
| PUT | `/api/v1/schools/{school_id}/assignments` | Assign Teacher |  | AssignmentIn (application/json) | 204 (no body) |
| GET | `/api/v1/schools/{school_id}/audit-log` | School Audit | q:limit?, q:cursor? |  | 200 AuditPageOut |
| GET | `/api/v1/schools/{school_id}/classes` | Classes | q:academic_year_id? |  | 200 ClassOut[] |
| POST | `/api/v1/schools/{school_id}/classes` | Create Class |  | ClassIn (application/json) | 201 ClassOut |
| PATCH | `/api/v1/schools/{school_id}/classes/{class_id}` | Edit Class |  | ClassPatchIn (application/json) | 200 ClassOut |
| POST | `/api/v1/schools/{school_id}/classes/{class_id}/students` | Place Students |  | StudentPlacementIn (application/json) | 204 (no body) |
| GET | `/api/v1/schools/{school_id}/curriculum-versions` | School Curriculum Versions |  |  | 200 SchoolCurriculumVersionOut[] |
| GET | `/api/v1/schools/{school_id}/curriculum-versions/{version_id}/subjects/{cp_subject_id}` | School Cp Subject |  |  | 200 SchoolCpSubjectOut |
| GET | `/api/v1/schools/{school_id}/people` | People | q:role?, q:q?, q:cursor?, q:limit? |  | 200 PeoplePageOut |
| POST | `/api/v1/schools/{school_id}/people` | Create Person | h:Idempotency-Key | PersonCreateIn (application/json) | 201 PersonCreatedOut |
| PATCH | `/api/v1/schools/{school_id}/people/{user_id}` | Edit Person |  | PersonEditIn (application/json) | 204 (no body) |
| POST | `/api/v1/schools/{school_id}/people/{user_id}/deactivate` | Deactivate Person |  |  | 204 (no body) |
| POST | `/api/v1/schools/{school_id}/people/{user_id}/reactivate` | Reactivate Person |  |  | 204 (no body) |
| GET | `/api/v1/schools/{school_id}/subjects` | Subjects |  |  | 200 SubjectOut[] |
| POST | `/api/v1/schools/{school_id}/subjects` | Create Subject | h:Idempotency-Key | SubjectCreateIn (application/json) | 201 SubjectCreatedOut |
| DELETE | `/api/v1/schools/{school_id}/subjects/{subject_id}` | Delete Subject |  |  | 204 (no body) |
| PUT | `/api/v1/schools/{school_id}/subjects/{subject_id}/curriculum` | Set Curriculum |  | CurriculumMappingIn (application/json) | 204 (no body) |

## auth

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| POST | `/api/v1/auth/activate` | Activate |  | ActivateIn (application/json) | 204 (no body) |
| POST | `/api/v1/auth/login` | Login |  | LoginIn (application/json) | 200 SessionOut |
| POST | `/api/v1/auth/logout` | Logout |  |  | 204 (no body) |
| POST | `/api/v1/auth/password` | Change Password |  | PasswordChangeIn (application/json) | 204 (no body) |
| POST | `/api/v1/auth/password-reset` | Request Password Reset |  | PasswordResetIn (application/json) | 202 (no body) |
| POST | `/api/v1/auth/password-reset/confirm` | Confirm Password Reset |  | PasswordResetConfirmIn (application/json) | 204 (no body) |
| POST | `/api/v1/auth/refresh` | Session |  |  | 200 SessionOut |
| GET | `/api/v1/auth/session` | Session |  |  | 200 SessionOut |

## config

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| GET | `/api/v1/config` | Config |  |  | 200 ConfigOut |

## health

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| GET | `/health` | Health |  |  | 200 object |
| GET | `/health/ready` | Ready |  |  | 200 application/json |

## identity

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| GET | `/api/v1/me` | Me |  |  | 200 MeOut |

## jobs

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| GET | `/api/v1/jobs/{job_id}` | Get Job |  |  | 200 JobOut |

## knowledge-base

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| PATCH | `/api/v1/concepts/{item_id}` | Patch Concept |  | ConceptPatchIn (application/json) | 200 ConceptOut |
| POST | `/api/v1/concepts/{item_id}/review` | Review Concept |  | ReviewIn (application/json) | 200 ReviewOut |
| DELETE | `/api/v1/knowledge-bases/{kb_id}` | Archive Kb |  |  | 204 (no body) |
| GET | `/api/v1/knowledge-bases/{kb_id}` | Get Kb |  |  | 200 KbDetailOut |
| POST | `/api/v1/knowledge-bases/{kb_id}/archive` | Archive Kb |  |  | 204 (no body) |
| POST | `/api/v1/knowledge-bases/{kb_id}/concepts` | Create Concept | h:Idempotency-Key | ConceptCreateIn (application/json) | 201 ConceptOut |
| POST | `/api/v1/knowledge-bases/{kb_id}/concepts/{concept_id}/archive` | Archive Concept |  |  | 204 (no body) |
| POST | `/api/v1/knowledge-bases/{kb_id}/concepts/{concept_id}/misconceptions` | Create Misconception | h:Idempotency-Key | MisconceptionCreateIn (application/json) | 201 MisconceptionOut |
| POST | `/api/v1/knowledge-bases/{kb_id}/materials` | Add Material | h:Idempotency-Key? | Body_add_material_api_v1_knowledge_bases__kb_id__materials_post (multipart/form-data) | 202 MaterialQueuedOut |
| DELETE | `/api/v1/knowledge-bases/{kb_id}/materials/{material_id}` | Delete Material |  |  | 204 (no body) |
| GET | `/api/v1/knowledge-bases/{kb_id}/materials/{material_id}/file` | Material File |  |  | 200 MaterialFileOut |
| POST | `/api/v1/knowledge-bases/{kb_id}/restore` | Restore Kb |  |  | 204 (no body) |
| GET | `/api/v1/knowledge-bases/{kb_id}/review-queue` | Review Queue |  |  | 200 ReviewQueueOut |
| GET | `/api/v1/knowledge-bases/{kb_id}/sections` | List Sections |  |  | 200 SectionsOut |
| POST | `/api/v1/knowledge-bases/{kb_id}/sections/{section_id}/build` | Build Section |  |  | 202 BuildQueuedOut |
| PATCH | `/api/v1/misconceptions/{item_id}` | Patch Misconception |  | MisconceptionPatchIn (application/json) | 200 MisconceptionOut |
| POST | `/api/v1/misconceptions/{item_id}/review` | Review Misconception |  | ReviewIn (application/json) | 200 ReviewOut |
| GET | `/api/v1/schools/{school_id}/knowledge-bases` | List Kbs | q:school_subject_id?, q:limit?, q:cursor?, q:q?, q:status? |  | 200 KbPageOut |
| POST | `/api/v1/schools/{school_id}/knowledge-bases` | Create Kb | h:Idempotency-Key? | Body_create_kb_api_v1_schools__school_id__knowledge_bases_post (multipart/form-data) | 202 MaterialQueuedOut |

## missions

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| POST | `/api/v1/missions` | Create Mission | h:Idempotency-Key? | MissionIn (application/json) | 201 MissionCreatedOut |
| POST | `/api/v1/missions/{mission_id}/archive` | Archive Mission |  |  | 204 (no body) |
| POST | `/api/v1/missions/{mission_id}/generate` | Generate Mission |  | MissionGenerateIn | null (application/json) | 202 MissionGenerationQueuedOut |
| POST | `/api/v1/missions/{mission_id}/restore` | Restore Mission |  |  | 204 (no body) |
| POST | `/api/v1/missions/{mission_id}/revise` | Revise Mission | h:Idempotency-Key | MissionRevisionIn (application/json) | 202 MissionRevisionQueuedOut |
| GET | `/api/v1/missions/{mission_id}/revisions/{job_id}` | Get Revision Request |  |  | 200 MissionRevisionRequestOut |
| GET | `/api/v1/missions/{mission_id}/versions` | List Versions |  |  | 200 VersionHistoryOut[] |
| POST | `/api/v1/missions/{mission_id}/versions` | Create Version |  | VersionIn (application/json) | 201 VersionCreatedOut |
| GET | `/api/v1/missions/{mission_id}/versions/{number}` | Get Version |  |  | 200 VersionOut |
| POST | `/api/v1/missions/{mission_id}/versions/{number}/review` | Review Version |  |  | 200 VersionReviewedOut |
| GET | `/api/v1/schools/{school_id}/missions` | List Missions | q:school_subject_id?, q:limit?, q:cursor?, q:q?, q:status? |  | 200 MissionPageOut |

## national-references

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| POST | `/api/v1/knowledge-bases/{kb_id}/national-references/{document_id}` | Adopt | h:Idempotency-Key |  | 202 MaterialQueuedOut |
| GET | `/api/v1/platform/references` | List Platform |  |  | 200 ReferenceSummaryOut[] |
| POST | `/api/v1/platform/references` | Upload | h:Idempotency-Key | Body_upload_api_v1_platform_references_post (multipart/form-data) | 202 ReferenceQueuedOut |
| GET | `/api/v1/platform/references/{document_id}` | Detail |  |  | 200 ReferenceDetailOut |
| POST | `/api/v1/platform/references/{document_id}/draft` | Request Draft | h:Idempotency-Key |  | 202 ReferenceDraftQueuedOut |
| GET | `/api/v1/platform/references/{document_id}/file` | Source File |  |  | 200 (no body) |
| POST | `/api/v1/platform/references/{document_id}/publish` | Publish | h:Idempotency-Key | ReferenceRevisionIn (application/json) | 202 ReferenceQueuedOut |
| POST | `/api/v1/platform/references/{document_id}/retry` | Retry | h:Idempotency-Key | ReferenceRevisionIn (application/json) | 202 ReferenceQueuedOut |
| PUT | `/api/v1/platform/references/{document_id}/review` | Review |  | ReferenceReviewIn (application/json) | 200 ReferenceRevisionOut |
| GET | `/api/v1/schools/{school_id}/national-references` | List Teacher |  |  | 200 ReferenceSummaryOut[] |

## notifications

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| GET | `/api/v1/notifications` | Notifications | q:limit?, q:cursor? |  | 200 NotificationsOut |
| POST | `/api/v1/notifications/{notification_id}/read` | Read Notification |  |  | 204 (no body) |

## platform

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| GET | `/api/v1/platform/ai-usage` | Ai Usage | q:from, q:to |  | 200 AiUsageOut[] |
| GET | `/api/v1/platform/audit-log` | Platform Audit | q:limit?, q:cursor? |  | 200 AuditPageOut |
| GET | `/api/v1/platform/schools/{school_id}` | School Detail |  |  | 200 SchoolOut |
| PATCH | `/api/v1/platform/schools/{school_id}` | Edit School |  | SchoolPatchIn (application/json) | 200 SchoolOut |

## results

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| POST | `/api/v1/flags/{flag_id}/review` | Review Flag |  | FlagReviewIn (application/json) | 200 FlagReviewOut |
| GET | `/api/v1/publications/{publication_id}/class-map` | Class Map |  |  | 200 ClassMapOut |
| GET | `/api/v1/publications/{publication_id}/mgmp-package` | Mgmp Package | q:format? |  | 200 text/csv |
| GET | `/api/v1/publications/{publication_id}/misconception-trail` | Misconception Trail | q:from_publication_id? |  | 200 MisconceptionTrailOut |
| GET | `/api/v1/publications/{publication_id}/monitor` | Monitor | h:If-None-Match? |  | 200 MonitorOut |
| POST | `/api/v1/publications/{publication_id}/teaching-plans` | Request Teaching Plan |  | TeachingPlanRequestIn (application/json) | 202 TeachingPlanQueuedOut |
| POST | `/api/v1/scores/{score_id}/overrides` | Override Score |  | OverrideIn (application/json) | 200 OverrideResultOut |
| GET | `/api/v1/sessions/{session_id}/report` | Report |  |  | 200 ReportOut |
| POST | `/api/v1/sessions/{session_id}/safety-actions` | Safety Action |  | SafetyActionIn (application/json) | 200 SafetyActionOut |

## runs

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| POST | `/api/v1/runs/{run_id}/close` | Close |  |  | 200 ClosedOut |
| POST | `/api/v1/runs/{run_id}/open-lobby` | Open Lobby |  |  | 200 LobbyOut |
| POST | `/api/v1/runs/{run_id}/start` | Start |  |  | 200 StartedOut |

## student

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| GET | `/api/v1/student/missions` | Missions |  |  | 200 StudentMissionsOut |
| POST | `/api/v1/student/publications/{publication_id}/window-session` | Window Session |  | WindowStartIn | null (application/json) | 201 WindowSessionOut |
| GET | `/api/v1/student/reflections` | Reflections | q:limit?, q:cursor? |  | 200 StudentReflectionsOut |
| POST | `/api/v1/student/runs/join` | Join |  | JoinIn (application/json) | 200 JoinOut |
| POST | `/api/v1/student/runs/{run_id}/leave` | Leave Lobby |  |  | 204 (no body) |
| GET | `/api/v1/student/runs/{run_id}/lobby` | Lobby | h:If-None-Match? |  | 200 StudentLobbyOut |
| PUT | `/api/v1/student/runs/{run_id}/warmup-choice` | Warmup Choice |  | nalar__presentation__api__schemas__student__WarmupChoiceIn (application/json) | 200 WarmupSavedOut |
| POST | `/api/v1/student/sessions/{session_id}/answers` | Submit Answer |  | AnswerIn (application/json) | 202 AnswerAccepted |
| GET | `/api/v1/student/sessions/{session_id}/reflection` | Reflection |  |  | 200 ReflectionOut |
| GET | `/api/v1/student/sessions/{session_id}/state` | Session State | h:If-None-Match? |  | 200 StateOut |
| POST | `/api/v1/student/sessions/{session_id}/telemetry` | Telemetry |  | TelemetryIn (application/json) | 200 TelemetryAccepted |

## teacher

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| POST | `/api/v1/publications` | Publish | h:Idempotency-Key? | PublishIn (application/json) | 201 PublishOut |
| GET | `/api/v1/publications/{publication_id}` | Publication Detail |  |  | 200 PublicationDetailOut |
| PATCH | `/api/v1/publications/{publication_id}` | Edit Publication |  | PublicationWindowIn (application/json) | 204 (no body) |
| POST | `/api/v1/publications/{publication_id}/attempt-grants` | Grant Attempt | h:Idempotency-Key | AttemptGrantIn (application/json) | 201 AttemptGrantOut |
| POST | `/api/v1/publications/{publication_id}/cancel` | Cancel Publication |  |  | 204 (no body) |
| GET | `/api/v1/publications/{publication_id}/export` | Export Publication | q:format? |  | 200 text/csv |
| POST | `/api/v1/runs/{run_id}/participants/{participant_id}/remove` | Remove Participant |  |  | 204 (no body) |
| POST | `/api/v1/sessions/{session_id}/end` | End Session |  |  | 204 (no body) |
| GET | `/api/v1/sessions/{session_id}/report/export` | Export Report | q:format? |  | 200 text/csv |
| GET | `/api/v1/teacher/assignments` | Assignments |  |  | 200 AssignmentsOut |
| GET | `/api/v1/teacher/attention` | Attention | q:school_id, q:limit?, q:cursor? |  | 200 AttentionPageOut |
| GET | `/api/v1/teacher/classes/{class_id}/students` | Class Students | q:publication_id? |  | 200 ClassStudentsOut |
| GET | `/api/v1/teacher/dashboard` | Dashboard | q:school_id |  | 200 TeacherDashboardOut |
| GET | `/api/v1/teacher/publications` | Publications | q:class_id?, q:limit?, q:cursor?, q:q?, q:status?, q:school_subject_id? |  | 200 PublicationsPageOut |
| GET | `/api/v1/teacher/students/{student_id}/history` | Student History | q:limit?, q:cursor? |  | 200 StudentHistoryOut |

## telemetry

| Method | Path | Summary | Params | Body | Success |
|---|---|---|---|---|---|
| POST | `/api/v1/client-events` | Client Events |  | ClientEventsIn (application/json) | 202 ClientEventsOut |

## Schemas

**AcademicYearCreatedOut**

| Field | Type | Required |
|---|---|---|
| `academic_year_id` | string | yes |

**AcademicYearIn**

| Field | Type | Required |
|---|---|---|
| `copy_classes_from` | string | null |  |
| `ends_on` | string | yes |
| `name` | Name | yes |
| `starts_on` | string | yes |

**AcademicYearOut**

| Field | Type | Required |
|---|---|---|
| `ends_on` | string | yes |
| `id` | string | yes |
| `is_current` | boolean | yes |
| `name` | string | yes |
| `starts_on` | string | yes |

**ActivateIn**

| Field | Type | Required |
|---|---|---|
| `activation_id` | string | yes |
| `password` | string | yes |
| `token_hash` | string | yes |

**AdminEmailIn**

| Field | Type | Required |
|---|---|---|
| `email` | string | yes |

**AiUsageOut**

| Field | Type | Required |
|---|---|---|
| `calls` | integer | yes |
| `cost_usd` | number | yes |
| `day` | string | yes |
| `failed_calls` | integer | yes |
| `input_tokens` | integer | yes |
| `model` | string | yes |
| `output_tokens` | integer | yes |
| `purpose` | string | yes |
| `school_id` | string | null | yes |

**AnswerAccepted**

| Field | Type | Required |
|---|---|---|
| `next_prompt_url` | string | yes |
| `status` | string |  |

**AnswerIn**

| Field | Type | Required |
|---|---|---|
| `answer_text` | string | yes |
| `client_submission_id` | string | yes |
| `turn_index` | integer | yes |

**AssignmentIn**

| Field | Type | Required |
|---|---|---|
| `class_id` | string | yes |
| `school_subject_id` | string | yes |
| `teacher_id` | string | null | yes |

**AssignmentOut**

| Field | Type | Required |
|---|---|---|
| `class_id` | string | yes |
| `class_name` | string | yes |
| `grade_level` | integer | yes |
| `school_id` | string | yes |
| `school_subject_id` | string | yes |
| `subject_name` | string | yes |

**AssignmentsOut**

| Field | Type | Required |
|---|---|---|
| `items` | AssignmentOut[] | yes |

**AttemptGrantIn**

| Field | Type | Required |
|---|---|---|
| `closes_at` | string | null |  |
| `opens_at` | string | null |  |
| `reason` | string | yes |
| `student_id` | string | yes |

**AttemptGrantOut**

| Field | Type | Required |
|---|---|---|
| `grant_id` | string | yes |
| `run_id` | string | yes |

**AttentionCountsOut**

| Field | Type | Required |
|---|---|---|
| `flag` | integer | yes |
| `kb_review` | integer | yes |
| `safety` | integer | yes |
| `total` | integer | yes |

**AttentionPageOut**

| Field | Type | Required |
|---|---|---|
| `counts` | AttentionCountsOut | yes |
| `items` | [] | yes |
| `next_cursor` | string | null | yes |

**AuditItemOut**

| Field | Type | Required |
|---|---|---|
| `action` | string | yes |
| `actor_id` | string | null | yes |
| `created_at` | string | yes |
| `entity_id` | string | null | yes |
| `entity_table` | string | yes |
| `id` | integer | yes |
| `school_id` | string | null | yes |

**AuditPageOut**

| Field | Type | Required |
|---|---|---|
| `items` | AuditItemOut[] | yes |
| `next_cursor` | integer | null | yes |

**BankQuestionIn**

| Field | Type | Required |
|---|---|---|
| `concept_id` | string | yes |
| `id` | string | yes |
| `misconception_id` | string | null |  |
| `move` | string | yes |
| `text` | string | yes |

**Body_add_material_api_v1_knowledge_bases__kb_id__materials_post**

| Field | Type | Required |
|---|---|---|
| `file` | string | yes |

**Body_create_kb_api_v1_schools__school_id__knowledge_bases_post**

| Field | Type | Required |
|---|---|---|
| `file` | string | yes |
| `school_subject_id` | string | yes |
| `topic_title` | string | yes |

**Body_upload_api_v1_platform_references_post**

| Field | Type | Required |
|---|---|---|
| `file` | string | yes |
| `issuer` | string | yes |
| `kind` | string | yes |
| `source_url` | string | yes |
| `title` | string | yes |

**Body_upload_roster_api_v1_schools__school_id__roster_imports_post**

| Field | Type | Required |
|---|---|---|
| `academic_year_id` | string | yes |
| `file` | string | yes |

**BuildQueuedOut**

| Field | Type | Required |
|---|---|---|
| `job_id` | string | yes |
| `section_id` | string | yes |
| `status` | string |  |

**ChangedMisconceptionOut**

| Field | Type | Required |
|---|---|---|
| `held` | integer | yes |
| `misconception_id` | string | yes |
| `resolved` | integer | yes |
| `statement` | string | yes |

**ClassIn**

| Field | Type | Required |
|---|---|---|
| `academic_year_id` | string | yes |
| `grade_level` | integer | yes |
| `homeroom_teacher_id` | string | null |  |
| `name` | Name | yes |

**ClassMapEdgeOut**

| Field | Type | Required |
|---|---|---|
| `concept_id` | string | yes |
| `prerequisite_id` | string | yes |

**ClassMapOut**

| Field | Type | Required |
|---|---|---|
| `concepts` | ConceptCountOut[] | yes |
| `denominator` | integer | yes |
| `incomplete_count` | integer | yes |
| `insight` | InsightOut | null |  |
| `prerequisites` | ClassMapEdgeOut[] |  |

**ClassOut**

| Field | Type | Required |
|---|---|---|
| `academic_year_id` | string | yes |
| `archived_at` | string | null | yes |
| `class_id` | string | yes |
| `grade_level` | integer | yes |
| `homeroom_teacher_id` | string | null | yes |
| `name` | string | yes |
| `student_count` | integer | yes |

**ClassPatchIn**

| Field | Type | Required |
|---|---|---|
| `academic_year_id` | string | null |  |
| `grade_level` | integer | null |  |
| `homeroom_teacher_id` | string | null |  |
| `name` | Name | null |  |

**ClassStudentOut**

| Field | Type | Required |
|---|---|---|
| `completed_at` | string | null | yes |
| `concept_counts` | StudentConceptCountsOut | yes |
| `evaluation_status` | string | null | yes |
| `full_name` | string | yes |
| `open_flag_count` | integer | yes |
| `session_id` | string | null | yes |
| `status` | string | null | yes |
| `student_id` | string | yes |

**ClassStudentsOut**

| Field | Type | Required |
|---|---|---|
| `items` | ClassStudentOut[] | yes |
| `publication_id` | string | null | yes |

**ClientEventIn**

| Field | Type | Required |
|---|---|---|
| `code` | string | yes |
| `event_id` | string | yes |
| `kind` | string | yes |
| `occurred_at` | string | yes |
| `route` | string | yes |
| `value` | number | null |  |

**ClientEventsIn**

| Field | Type | Required |
|---|---|---|
| `events` | ClientEventIn[] | yes |

**ClientEventsOut**

| Field | Type | Required |
|---|---|---|
| `accepted` | integer | yes |

**ClosedOut**

| Field | Type | Required |
|---|---|---|
| `closed_at` | string | yes |
| `status` | string | yes |

**Component** (enum): `anchor_problem`, `reference_reasoning`, `rubric`, `bank`

**ConceptCountOut**

| Field | Type | Required |
|---|---|---|
| `concept_id` | string | yes |
| `developing_count` | integer | yes |
| `mastered_count` | integer | yes |
| `misconceptions` | MisconceptionCountOut[] | yes |
| `name` | string | yes |
| `not_observed_count` | integer | yes |

**ConceptCreateIn**

| Field | Type | Required |
|---|---|---|
| `description` | ItemText | null |  |
| `name` | string | yes |
| `source_chunk_ids` | string[] |  |

**ConceptOut**

| Field | Type | Required |
|---|---|---|
| `cp_learning_outcome_id` | string | null | yes |
| `description` | string | null | yes |
| `id` | string | yes |
| `name` | string | yes |
| `review_status` | string | yes |
| `source_chunk_ids` | string[] | yes |
| `sources` | PageSourceOut[] | yes |

**ConceptPatchIn**

| Field | Type | Required |
|---|---|---|
| `description` | string | null |  |
| `name` | string | null |  |

**ConfigOut**

| Field | Type | Required |
|---|---|---|
| `account_email_enabled` | boolean | yes |
| `password_reset_enabled` | boolean | yes |

**ConnectionEvent**

| Field | Type | Required |
|---|---|---|
| `at` | string | yes |
| `type` | string | yes |

**CountsOut**

| Field | Type | Required |
|---|---|---|
| `completed` | integer | yes |
| `evaluated` | integer | yes |
| `started` | integer | yes |
| `timed_out` | integer | yes |

**CrossStudentSimilarityEvidenceOut**

| Field | Type | Required |
|---|---|---|
| `kind` | string |  |
| `similarity_score` | number | yes |

**CurriculumCreatedOut**

| Field | Type | Required |
|---|---|---|
| `curriculum_version_id` | string | yes |

**CurriculumDetailOut**

| Field | Type | Required |
|---|---|---|
| `decree_code` | string | yes |
| `effective_on` | string | yes |
| `id` | string | yes |
| `is_current` | boolean | yes |
| `name` | string | yes |
| `published_at` | string | null | yes |
| `school_count` | integer | yes |
| `status` | string | yes |
| `subjects` | CurriculumSubjectOut[] | yes |

**CurriculumIn**

| Field | Type | Required |
|---|---|---|
| `decree_code` | Name | yes |
| `effective_on` | string | yes |
| `is_current` | boolean |  |
| `name` | Name | yes |
| `subjects` | CurriculumSubjectIn[] | yes |

**CurriculumMappingIn**

| Field | Type | Required |
|---|---|---|
| `cp_subject_id` | string | null |  |
| `cp_version_id` | string | yes |

**CurriculumSubjectChoiceOut**

| Field | Type | Required |
|---|---|---|
| `id` | string | yes |
| `name` | string | yes |
| `phase` | string | yes |

**CurriculumSubjectIn**

| Field | Type | Required |
|---|---|---|
| `learning_outcomes` | LearningOutcomeIn[] | yes |
| `name` | Name | yes |
| `phase` | string | yes |

**CurriculumSubjectOut**

| Field | Type | Required |
|---|---|---|
| `id` | string | yes |
| `learning_outcomes` | LearningOutcomeOut[] | yes |
| `name` | string | yes |
| `phase` | string | yes |

**CurriculumVersionOut**

| Field | Type | Required |
|---|---|---|
| `decree_code` | string | yes |
| `effective_on` | string | yes |
| `id` | string | yes |
| `is_current` | boolean | yes |
| `name` | string | yes |
| `published_at` | string | null | yes |
| `school_count` | integer | yes |
| `status` | string | yes |

**DashboardTrendOut**

| Field | Type | Required |
|---|---|---|
| `developing` | integer | yes |
| `mastered` | integer | yes |
| `misconception` | integer | yes |
| `week_start` | string | yes |

**DashboardWeekOut**

| Field | Type | Required |
|---|---|---|
| `active_misconceptions` | integer | yes |
| `changed_mind_rate` | number | null | yes |
| `concepts_with_misconceptions` | integer | yes |
| `open_flags` | integer | yes |
| `sessions_completed` | integer | yes |
| `students` | integer | yes |
| `week_end` | string | yes |
| `week_start` | string | yes |

**DisconnectPatternEvidenceOut**

| Field | Type | Required |
|---|---|---|
| `disconnect_count` | integer | yes |
| `kind` | string |  |
| `quality_jump` | integer | yes |

**DraftCurriculumOut**

| Field | Type | Required |
|---|---|---|
| `decree_code` | string | null | yes |
| `effective_on` | string | null | yes |
| `is_current` | boolean | yes |
| `name` | string | yes |
| `subjects` | ReferenceSubjectIn[] | yes |

**DraftRejectionOut**

| Field | Type | Required |
|---|---|---|
| `kind` | string | yes |
| `page_end` | integer | yes |
| `page_start` | integer | yes |
| `reason` | string | yes |
| `text` | string | yes |

**EvidenceOut**

| Field | Type | Required |
|---|---|---|
| `quote` | string | yes |
| `turn_id` | string | yes |

**FlagAttentionOut**

| Field | Type | Required |
|---|---|---|
| `created_at` | string | yes |
| `flag_id` | string | yes |
| `flag_type` | string | yes |
| `item_id` | string | yes |
| `kind` | string | yes |
| `publication_id` | string | yes |
| `session_id` | string | yes |
| `severity` | string | yes |
| `student_name` | string | yes |

**FlagReviewIn**

| Field | Type | Required |
|---|---|---|
| `decision` | string | yes |
| `note` | string | null |  |

**FlagReviewOut**

| Field | Type | Required |
|---|---|---|
| `reviewed_at` | string | yes |
| `status` | string | yes |

**HTTPValidationError**

| Field | Type | Required |
|---|---|---|
| `detail` | ValidationError[] |  |

**HelpSignalOut**

| Field | Type | Required |
|---|---|---|
| `misconception_statement` | string | null | yes |
| `rank` | integer | yes |
| `reason` | string | yes |
| `suggestion` | string | yes |
| `turn_index` | integer | yes |

**HiddenEvent**

| Field | Type | Required |
|---|---|---|
| `at` | string | yes |
| `type` | string | yes |
| `value` | integer | yes |

**HistoryScoreOut**

| Field | Type | Required |
|---|---|---|
| `dimension` | string | yes |
| `final_level` | integer | yes |

**InconsistencyGapEvidenceOut**

| Field | Type | Required |
|---|---|---|
| `kind` | string |  |
| `quality_levels` | integer[] | yes |

**InsightOut**

| Field | Type | Required |
|---|---|---|
| `generated_at` | string | yes |
| `narrative` | string | yes |
| `suggestions` | string[] |  |

**InvitationAdmissionOut**

| Field | Type | Required |
|---|---|---|
| `notification_id` | string | null | yes |
| `queued` | boolean | yes |
| `reason` | string | yes |
| `user_id` | string | yes |

**InvitationPageOut**

| Field | Type | Required |
|---|---|---|
| `counts` | object | yes |
| `items` | InvitationStatusOut[] | yes |
| `next_cursor` | string | null | yes |
| `total` | integer | yes |

**InvitationRequestIn**

| Field | Type | Required |
|---|---|---|
| `resend` | boolean |  |
| `user_ids` | string[] | yes |

**InvitationStatusOut**

| Field | Type | Required |
|---|---|---|
| `created_at` | string | null | yes |
| `expires_at` | string | null | yes |
| `full_name` | string | yes |
| `notification_id` | string | null | yes |
| `reason` | string | null | yes |
| `role` | string | yes |
| `sent_at` | string | null | yes |
| `state` | string | yes |
| `user_id` | string | yes |

**InvitationsQueuedOut**

| Field | Type | Required |
|---|---|---|
| `items` | InvitationAdmissionOut[] | yes |
| `notification_ids` | string[] | yes |
| `queued` | integer | yes |
| `skipped` | integer | yes |

**Issue** (enum): `too_long`, `too_difficult`, `unfamiliar_context`, `unclear_levels`, `repetitive`, `gives_hint`, `science_concern`, `other`

**JobOut**

| Field | Type | Required |
|---|---|---|
| `entity_id` | string | yes |
| `entity_type` | string | yes |
| `error_code` | string | null | yes |
| `generation_result` | MissionGenerationResultOut | null |  |
| `id` | string | yes |
| `kind` | string | yes |
| `status` | string | yes |
| `updated_at` | string | yes |

**JoinIn**

| Field | Type | Required |
|---|---|---|
| `join_code` | string | yes |

**JoinOut**

| Field | Type | Required |
|---|---|---|
| `deadline_at` | string | null | yes |
| `mission_title` | string | yes |
| `participant_id` | string | yes |
| `publication_id` | string | yes |
| `run_id` | string | yes |
| `run_status` | string | yes |
| `session_id` | string | null | yes |
| `warmup` | WarmupOut | null | yes |

**KbDetailOut**

| Field | Type | Required |
|---|---|---|
| `archived_at` | string | null | yes |
| `can_edit` | boolean | yes |
| `concepts` | ConceptOut[] | yes |
| `id` | string | yes |
| `materials` | MaterialOut[] | yes |
| `misconceptions` | MisconceptionOut[] | yes |
| `owner_teacher_id` | string | yes |
| `prerequisites` | PrerequisiteOut[] | yes |
| `topic_title` | string | yes |

**KbOwnerIn**

| Field | Type | Required |
|---|---|---|
| `teacher_id` | string | yes |

**KbPageOut**

| Field | Type | Required |
|---|---|---|
| `items` | KbSummaryOut[] | yes |
| `next_cursor` | string | null | yes |

**KbReviewAttentionOut**

| Field | Type | Required |
|---|---|---|
| `created_at` | string | yes |
| `item_id` | string | yes |
| `kind` | string | yes |
| `knowledge_base_id` | string | yes |
| `pending_concepts` | integer | yes |
| `pending_misconceptions` | integer | yes |
| `topic_title` | string | yes |

**KbSummaryOut**

| Field | Type | Required |
|---|---|---|
| `approved_concept_count` | integer | yes |
| `archived_at` | string | null | yes |
| `built_section_count` | integer | yes |
| `can_edit` | boolean | yes |
| `id` | string | yes |
| `material_count` | integer | yes |
| `owner_name` | string | null | yes |
| `owner_teacher_id` | string | yes |
| `pending_count` | integer | yes |
| `school_subject_id` | string | yes |
| `topic_key` | string | yes |
| `topic_title` | string | yes |

**LargePasteEvidenceOut**

| Field | Type | Required |
|---|---|---|
| `answer_chars` | integer | yes |
| `kind` | string |  |
| `paste_chars` | integer | yes |

**LearningOutcomeIn**

| Field | Type | Required |
|---|---|---|
| `description` | string | yes |
| `element` | Name | null |  |
| `ordinal` | integer |  |

**LearningOutcomeOut**

| Field | Type | Required |
|---|---|---|
| `description` | string | yes |
| `element` | string | null | yes |
| `id` | string | yes |
| `ordinal` | integer | yes |

**LiveWarmupIn**

| Field | Type | Required |
|---|---|---|
| `choices` | nalar__presentation__api__schemas__missions__WarmupChoiceIn[] | yes |
| `prompt` | string | yes |

**LobbyOut**

| Field | Type | Required |
|---|---|---|
| `join_code` | string | yes |
| `lobby_opened_at` | string | yes |
| `status` | string | yes |

**LoginIn**

| Field | Type | Required |
|---|---|---|
| `email` | string | yes |
| `password` | string | yes |

**MaterialFileOut**

| Field | Type | Required |
|---|---|---|
| `expires_in` | integer | yes |
| `url` | string | yes |

**MaterialOut**

| Field | Type | Required |
|---|---|---|
| `archived_at` | string | null | yes |
| `id` | string | yes |
| `page_count` | integer | null | yes |
| `pages_without_text` | integer[] | yes |
| `title` | string | yes |

**MaterialQueuedOut**

| Field | Type | Required |
|---|---|---|
| `job_id` | string | yes |
| `knowledge_base_id` | string | yes |
| `material_id` | string | yes |
| `status` | string |  |

**MeOut**

| Field | Type | Required |
|---|---|---|
| `email` | string | null |  |
| `full_name` | string | yes |
| `is_platform_admin` | boolean | yes |
| `roles` | RoleOut[] | yes |
| `user_id` | string | yes |

**MisconceptionCountOut**

| Field | Type | Required |
|---|---|---|
| `citations` | string[] | yes |
| `correct_understanding` | string | yes |
| `count` | integer | yes |
| `counter_examples` | string[] | yes |
| `detection_cues` | string[] | yes |
| `misconception_id` | string | yes |
| `resolved_count` | integer | yes |
| `source` | string | yes |
| `statement` | string | yes |
| `student_ids` | string[] | yes |
| `students` | MisconceptionStudentOut[] | yes |
| `teaching_plan` | TeachingPlanOut | null |  |

**MisconceptionCreateIn**

| Field | Type | Required |
|---|---|---|
| `correct_understanding` | ItemText | yes |
| `counter_examples` | ItemText[] |  |
| `detection_cues` | ItemText[] |  |
| `source_chunk_ids` | string[] |  |
| `statement` | ItemText | yes |

**MisconceptionOut**

| Field | Type | Required |
|---|---|---|
| `concept_id` | string | yes |
| `correct_understanding` | string | yes |
| `counter_examples` | string[] | yes |
| `detection_cues` | string[] | yes |
| `id` | string | yes |
| `review_status` | string | yes |
| `source_chunk_ids` | string[] | yes |
| `sources` | PageSourceOut[] | yes |
| `statement` | string | yes |

**MisconceptionPatchIn**

| Field | Type | Required |
|---|---|---|
| `correct_understanding` | string | null |  |
| `counter_examples` | string[] | null |  |
| `detection_cues` | string[] | null |  |
| `statement` | string | null |  |

**MisconceptionStudentOut**

| Field | Type | Required |
|---|---|---|
| `name` | string | yes |
| `session_id` | string | yes |
| `student_id` | string | yes |

**MisconceptionTrailOut**

| Field | Type | Required |
|---|---|---|
| `from` | TrailEarlierOut | null | yes |
| `items` | TrailItemOut[] | yes |
| `not_retested` | TrailNotRetestedOut[] | yes |
| `to` | TrailLaterOut | yes |

**MissionCardOut**

| Field | Type | Required |
|---|---|---|
| `attempt_number` | integer | yes |
| `attempt_status` | string | yes |
| `closes_at` | string | null | yes |
| `is_granted_attempt` | boolean | yes |
| `max_duration_minutes` | integer | yes |
| `mission_title` | string | yes |
| `mode` | string | yes |
| `opens_at` | string | null | yes |
| `publication_id` | string | yes |
| `run_id` | string | yes |
| `run_status` | string | yes |
| `session_id` | string | null | yes |
| `subject_name` | string | yes |
| `target_duration_minutes` | integer |  |

**MissionCreatedOut**

| Field | Type | Required |
|---|---|---|
| `mission_id` | string | yes |

**MissionGenerateIn**

| Field | Type | Required |
|---|---|---|
| `follow_up_of_publication_id` | string | null |  |

**MissionGenerationQueuedOut**

| Field | Type | Required |
|---|---|---|
| `job_id` | string | yes |
| `status` | string |  |

**MissionGenerationResultOut**

| Field | Type | Required |
|---|---|---|
| `ungrounded_concept_ids` | string[] | yes |
| `version_id` | string | yes |
| `version_number` | integer | yes |

**MissionIn**

| Field | Type | Required |
|---|---|---|
| `knowledge_base_id` | string | yes |
| `learning_objective` | string | yes |
| `title` | string | yes |

**MissionPageOut**

| Field | Type | Required |
|---|---|---|
| `items` | MissionSummaryOut[] | yes |
| `next_cursor` | string | null | yes |

**MissionRevisionIn**

| Field | Type | Required |
|---|---|---|
| `base_version_id` | string | yes |
| `expected_latest_version_id` | string | yes |
| `feedback` | RevisionFeedback[] |  |
| `learning_objective` | string | null |  |
| `target_concept_ids` | string[] | null |  |
| `title` | string | null |  |

**MissionRevisionQueuedOut**

| Field | Type | Required |
|---|---|---|
| `base_version_id` | string | yes |
| `effective_scope` | string[] | yes |
| `job_id` | string | yes |
| `status` | string |  |

**MissionRevisionRequestOut**

| Field | Type | Required |
|---|---|---|
| `effective_scope` | string[] | yes |
| `intent` | MissionRevisionIn | yes |
| `job_id` | string | yes |
| `status` | string | yes |

**MissionSummaryOut**

| Field | Type | Required |
|---|---|---|
| `archived_at` | string | null | yes |
| `can_edit` | boolean | yes |
| `created_by` | string | yes |
| `created_by_name` | string | null | yes |
| `id` | string | yes |
| `knowledge_base_id` | string | yes |
| `latest_version` | VersionSummaryOut | null | yes |
| `title` | string | yes |

**MonitorFlagOut**

| Field | Type | Required |
|---|---|---|
| `created_at` | string | yes |
| `flag_type` | string | yes |
| `id` | string | yes |
| `severity` | string | yes |
| `turn_index` | integer | null | yes |

**MonitorOut**

| Field | Type | Required |
|---|---|---|
| `run` | MonitorRunOut | yes |
| `server_now` | string | yes |
| `students` | MonitorStudentOut[] | yes |
| `waiting_count` | integer | yes |

**MonitorRunOut**

| Field | Type | Required |
|---|---|---|
| `id` | string | yes |
| `join_code` | string | null | yes |
| `mode` | string | yes |
| `started_at` | string | null | yes |
| `status` | string | yes |

**MonitorStudentOut**

| Field | Type | Required |
|---|---|---|
| `current_turn_index` | integer | null | yes |
| `deadline_at` | string | null | yes |
| `help_signal` | HelpSignalOut | null |  |
| `max_turns` | integer | yes |
| `name` | string | yes |
| `open_flag_count` | integer | yes |
| `open_flags` | MonitorFlagOut[] |  |
| `participant_id` | string | null | yes |
| `safety_paused` | boolean | yes |
| `session_id` | string | null | yes |
| `status` | string | yes |
| `student_id` | string | yes |

**NotificationOut**

| Field | Type | Required |
|---|---|---|
| `created_at` | string | yes |
| `id` | string | yes |
| `read_at` | string | null | yes |
| `type` | string | yes |

**NotificationsOut**

| Field | Type | Required |
|---|---|---|
| `items` | NotificationOut[] | yes |
| `next_cursor` | string | null | yes |
| `unread_count` | integer | yes |

**OpeningGuessOut**

| Field | Type | Required |
|---|---|---|
| `choice_id` | string | yes |
| `text` | string | yes |

**OverrideIn**

| Field | Type | Required |
|---|---|---|
| `final_level` | integer | yes |
| `reason` | string | yes |

**OverrideOut**

| Field | Type | Required |
|---|---|---|
| `created_at` | string | yes |
| `new_level` | integer | yes |
| `previous_level` | integer | yes |
| `reason` | string | yes |

**OverrideResultOut**

| Field | Type | Required |
|---|---|---|
| `ai_level` | integer | yes |
| `final_level` | integer | yes |
| `overridden_at` | string | yes |
| `score_id` | string | yes |

**PageSourceOut**

| Field | Type | Required |
|---|---|---|
| `page_end` | integer | yes |
| `page_start` | integer | yes |

**PasswordChangeIn**

| Field | Type | Required |
|---|---|---|
| `current_password` | string | yes |
| `new_password` | string | yes |

**PasswordResetConfirmIn**

| Field | Type | Required |
|---|---|---|
| `password` | string | yes |
| `reset_id` | string | yes |
| `token_hash` | string | yes |

**PasswordResetIn**

| Field | Type | Required |
|---|---|---|
| `email` | string | yes |

**PasteEvent**

| Field | Type | Required |
|---|---|---|
| `at` | string | yes |
| `type` | string | yes |
| `value` | integer | yes |

**PeoplePageOut**

| Field | Type | Required |
|---|---|---|
| `items` | PersonOut[] | yes |
| `next_cursor` | string | null | yes |
| `total` | integer | yes |

**PersonCreateIn**

| Field | Type | Required |
|---|---|---|
| `class_id` | string | null |  |
| `email` | string | null |  |
| `full_name` | Name | yes |
| `invite` | boolean |  |
| `nisn` | string | null |  |
| `role` | string | yes |

**PersonCreatedOut**

| Field | Type | Required |
|---|---|---|
| `user_id` | string | yes |

**PersonEditIn**

| Field | Type | Required |
|---|---|---|
| `class_id` | string | null |  |
| `full_name` | Name | null |  |

**PersonOut**

| Field | Type | Required |
|---|---|---|
| `account_state` | string | yes |
| `class_name` | string | null | yes |
| `email` | string | null | yes |
| `full_name` | string | yes |
| `nisn` | string | null | yes |
| `role` | Role | yes |
| `roles` | Role[] | yes |
| `user_id` | string | yes |

**PrerequisiteOut**

| Field | Type | Required |
|---|---|---|
| `concept_id` | string | yes |
| `prerequisite_concept_id` | string | yes |

**PromptOut**

| Field | Type | Required |
|---|---|---|
| `kind` | string | yes |
| `text` | string | yes |
| `turn_index` | integer | yes |

**PublicationDetailOut**

| Field | Type | Required |
|---|---|---|
| `cancelled_at` | string | null | yes |
| `class_id` | string | yes |
| `class_name` | string | yes |
| `created_at` | string | yes |
| `id` | string | yes |
| `knowledge_base_id` | string | yes |
| `mission_id` | string | yes |
| `mission_title` | string | yes |
| `mission_version_id` | string | yes |
| `published_by` | string | yes |
| `runs` | PublicationRunDetailOut[] | yes |
| `school_id` | string | yes |
| `version_number` | integer | yes |

**PublicationOut**

| Field | Type | Required |
|---|---|---|
| `class_id` | string | yes |
| `class_name` | string | yes |
| `counts` | CountsOut | yes |
| `id` | string | yes |
| `mission_id` | string | null |  |
| `mission_title` | string | yes |
| `mission_version` | integer | null |  |
| `run` | RunSummaryOut | yes |
| `subject_name` | string |  |

**PublicationRunDetailOut**

| Field | Type | Required |
|---|---|---|
| `closes_at` | string | null | yes |
| `id` | string | yes |
| `join_code` | string | null | yes |
| `kind` | string | yes |
| `mode` | string | yes |
| `opens_at` | string | null | yes |
| `status` | string | yes |

**PublicationWindowIn**

| Field | Type | Required |
|---|---|---|
| `closes_at` | string | yes |
| `opens_at` | string | yes |

**PublicationsPageOut**

| Field | Type | Required |
|---|---|---|
| `items` | PublicationOut[] | yes |
| `next_cursor` | string | null | yes |

**PublishIn**

| Field | Type | Required |
|---|---|---|
| `class_id` | string | yes |
| `mission_version_id` | string | yes |
| `run` | RunIn | yes |

**PublishOut**

| Field | Type | Required |
|---|---|---|
| `publication_id` | string | yes |
| `run_id` | string | yes |
| `run_status` | string | yes |

**ReferenceAiDraftOut**

| Field | Type | Required |
|---|---|---|
| `curriculum` | DraftCurriculumOut | yes |
| `selected_pages` | integer[] | yes |

**ReferenceCurriculumIn**

| Field | Type | Required |
|---|---|---|
| `decree_code` | Label | yes |
| `effective_on` | string | yes |
| `is_current` | boolean |  |
| `name` | Label | yes |
| `subjects` | ReferenceSubjectIn[] | yes |

**ReferenceDetailOut**

| Field | Type | Required |
|---|---|---|
| `created_at` | string | yes |
| `curriculum_version_id` | string | null | yes |
| `draft` | ReferenceAiDraftOut | null | yes |
| `draft_error` | string | null | yes |
| `draft_report` | ReferenceDraftReportOut | null | yes |
| `draft_status` | string | null | yes |
| `error_code` | string | null | yes |
| `id` | string | yes |
| `issuer` | string | yes |
| `job_id` | string | null | yes |
| `kind` | string | yes |
| `pages` | ReferencePageOut[] | yes |
| `published_at` | string | null | yes |
| `review` | ReferenceReviewDraft | null | yes |
| `revision` | integer | yes |
| `sha256` | string | yes |
| `source_url` | string | yes |
| `status` | string | yes |
| `title` | string | yes |

**ReferenceDraftQueuedOut**

| Field | Type | Required |
|---|---|---|
| `document_id` | string | yes |
| `job_id` | string | yes |

**ReferenceDraftReportOut**

| Field | Type | Required |
|---|---|---|
| `accepted_statements` | integer | yes |
| `pages_considered` | integer | yes |
| `rejected` | DraftRejectionOut[] | yes |
| `windows` | integer | yes |

**ReferencePageOut**

| Field | Type | Required |
|---|---|---|
| `page_number` | integer | yes |
| `text` | string | yes |

**ReferenceQueuedOut**

| Field | Type | Required |
|---|---|---|
| `document_id` | string | yes |
| `job_id` | string | yes |
| `status` | string | yes |

**ReferenceReviewDraft**

| Field | Type | Required |
|---|---|---|
| `curriculum` | ReferenceCurriculumIn | null |  |
| `selected_pages` | integer[] |  |

**ReferenceReviewIn**

| Field | Type | Required |
|---|---|---|
| `base_revision` | integer | yes |
| `curriculum` | ReferenceCurriculumIn | null |  |
| `selected_pages` | integer[] |  |

**ReferenceRevisionIn**

| Field | Type | Required |
|---|---|---|
| `base_revision` | integer | yes |

**ReferenceRevisionOut**

| Field | Type | Required |
|---|---|---|
| `revision` | integer | yes |

**ReferenceSubjectIn**

| Field | Type | Required |
|---|---|---|
| `elements` | SourceElementIn[] | yes |
| `name` | Label | yes |
| `phase` | string | yes |

**ReferenceSummaryOut**

| Field | Type | Required |
|---|---|---|
| `created_at` | string | yes |
| `curriculum_version_id` | string | null | yes |
| `error_code` | string | null | yes |
| `id` | string | yes |
| `issuer` | string | yes |
| `job_id` | string | null | yes |
| `kind` | string | yes |
| `published_at` | string | null | yes |
| `revision` | integer | yes |
| `sha256` | string | yes |
| `source_url` | string | yes |
| `status` | string | yes |
| `title` | string | yes |

**ReflectionOut**

| Field | Type | Required |
|---|---|---|
| `completed_at` | string | null | yes |
| `content` | string | yes |
| `mission_title` | string | yes |
| `opening_guess` | OpeningGuessOut | null | yes |
| `subject_name` | string |  |

**ReportActivityOut**

| Field | Type | Required |
|---|---|---|
| `away_seconds` | number | yes |
| `paste_chars` | integer | yes |
| `typing_ms` | integer | yes |

**ReportConceptResultOut**

| Field | Type | Required |
|---|---|---|
| `concept_id` | string | yes |
| `misconception_id` | string | null | yes |
| `outcome` | string | yes |
| `resolved_in_session` | boolean | yes |

**ReportEvaluationOut**

| Field | Type | Required |
|---|---|---|
| `status` | string | yes |
| `summary` | string | null | yes |

**ReportFlagOut**

| Field | Type | Required |
|---|---|---|
| `created_at` | string | yes |
| `evidence` |  | null |  |
| `flag_type` | string | yes |
| `id` | string | yes |
| `severity` | string | yes |
| `status` | string | yes |
| `turn_index` | integer | null |  |

**ReportMissionOut**

| Field | Type | Required |
|---|---|---|
| `mission_id` | string | yes |
| `title` | string | yes |
| `version_number` | integer | yes |

**ReportOut**

| Field | Type | Required |
|---|---|---|
| `concept_results` | ReportConceptResultOut[] | yes |
| `evaluation` | ReportEvaluationOut | null | yes |
| `flags` | ReportFlagOut[] | yes |
| `mission` | ReportMissionOut | yes |
| `rubric` | ReportRubricOut | yes |
| `scores` | ReportScoreOut[] | yes |
| `session` | ReportSessionOut | yes |
| `student` | ReportStudentOut | yes |
| `turns` | ReportTurnOut[] | yes |

**ReportRubricOut**

| Field | Type | Required |
|---|---|---|
| `claim` | string[] | yes |
| `evidence` | string[] | yes |
| `mechanism` | string[] | yes |
| `transfer` | string[] | yes |

**ReportScoreOut**

| Field | Type | Required |
|---|---|---|
| `ai_level` | integer | yes |
| `dimension` | string | yes |
| `evidence` | EvidenceOut[] | yes |
| `final_level` | integer | yes |
| `overrides` | OverrideOut[] | yes |
| `rationale` | string | null | yes |
| `score_id` | string | yes |

**ReportSessionOut**

| Field | Type | Required |
|---|---|---|
| `attempt_number` | integer | yes |
| `end_reason` | string | null | yes |
| `ended_at` | string | null | yes |
| `started_at` | string | yes |
| `status` | string | yes |

**ReportStudentOut**

| Field | Type | Required |
|---|---|---|
| `id` | string | yes |
| `name` | string | yes |

**ReportTurnOut**

| Field | Type | Required |
|---|---|---|
| `activity` | ReportActivityOut | yes |
| `answer` | string | null | yes |
| `answer_state` | string | null | yes |
| `guard_result` | string | null | yes |
| `kind` | string | yes |
| `move` | string | null | yes |
| `move_source` | string | null | yes |
| `prompt` | string | yes |
| `reason` | string | null | yes |
| `reason_code` | string | null | yes |
| `safety_paused` | boolean | yes |
| `turn_id` | string | yes |
| `turn_index` | integer | yes |

**ResolvedBreakdownOut**

| Field | Type | Required |
|---|---|---|
| `developing` | integer | yes |
| `mastered` | integer | yes |
| `other_misconception` | integer | yes |

**ReviewIn**

| Field | Type | Required |
|---|---|---|
| `review_status` | string | yes |

**ReviewOut**

| Field | Type | Required |
|---|---|---|
| `id` | string | yes |
| `review_status` | string | yes |
| `reviewed_at` | string | yes |

**ReviewQueueOut**

| Field | Type | Required |
|---|---|---|
| `knowledge_base_id` | string | yes |
| `pending_concepts` | integer | yes |
| `pending_misconceptions` | integer | yes |

**RevisionFeedback**

| Field | Type | Required |
|---|---|---|
| `component` | Component | yes |
| `desired_change` | string | yes |
| `id` | string | yes |
| `issue` | Issue | yes |
| `question_ids` | string[] | null |  |

**Role** (enum): `school_admin`, `teacher`, `student`

**RoleOut**

| Field | Type | Required |
|---|---|---|
| `role` | string | yes |
| `school_id` | string | yes |
| `school_name` | string | yes |

**RosterImportOut**

| Field | Type | Required |
|---|---|---|
| `errors` | RowErrorOut[] | yes |
| `rows_failed` | integer | null | yes |
| `rows_succeeded` | integer | null | yes |
| `rows_total` | integer | null | yes |
| `status` | string | yes |

**RosterImportSummaryOut**

| Field | Type | Required |
|---|---|---|
| `academic_year_id` | string | yes |
| `completed_at` | string | null | yes |
| `created_at` | string | yes |
| `import_id` | string | yes |
| `rows_failed` | integer | null | yes |
| `rows_succeeded` | integer | null | yes |
| `rows_total` | integer | null | yes |
| `status` | string | yes |

**RosterImportsPageOut**

| Field | Type | Required |
|---|---|---|
| `items` | RosterImportSummaryOut[] | yes |
| `next_cursor` | string | null | yes |
| `total` | integer | yes |

**RosterQueuedOut**

| Field | Type | Required |
|---|---|---|
| `import_id` | string | yes |
| `job_id` | string | yes |
| `status` | string |  |

**RowErrorOut**

| Field | Type | Required |
|---|---|---|
| `field` | string | yes |
| `message` | string | yes |
| `row_number` | integer | yes |

**RubricIn**

| Field | Type | Required |
|---|---|---|
| `claim` | string[] | yes |
| `evidence` | string[] | yes |
| `mechanism` | string[] | yes |
| `transfer` | string[] | yes |

**RunIn**

| Field | Type | Required |
|---|---|---|
| `closes_at` | string | null |  |
| `mode` | string | yes |
| `opens_at` | string | null |  |
| `planner_mode` | string | null |  |

**RunSummaryOut**

| Field | Type | Required |
|---|---|---|
| `closes_at` | string | null | yes |
| `id` | string | yes |
| `join_code` | string | null | yes |
| `mode` | string | yes |
| `opens_at` | string | null | yes |
| `status` | string | yes |

**SafetyActionIn**

| Field | Type | Required |
|---|---|---|
| `action` | string | yes |
| `note` | string | null |  |

**SafetyActionOut**

| Field | Type | Required |
|---|---|---|
| `acted_at` | string | yes |
| `session_id` | string | yes |
| `status` | string | yes |

**SafetyAttentionOut**

| Field | Type | Required |
|---|---|---|
| `created_at` | string | yes |
| `item_id` | string | yes |
| `kind` | string | yes |
| `paused_at` | string | null | yes |
| `publication_id` | string | yes |
| `session_id` | string | yes |
| `student_name` | string | yes |

**SchoolAdminOut**

| Field | Type | Required |
|---|---|---|
| `pending_activation` | boolean | yes |
| `user_id` | string | yes |

**SchoolAssignmentOut**

| Field | Type | Required |
|---|---|---|
| `academic_year_id` | string | yes |
| `class_id` | string | yes |
| `class_name` | string | yes |
| `school_subject_id` | string | yes |
| `subject_name` | string | yes |
| `teacher_id` | string | null | yes |
| `teacher_name` | string | yes |

**SchoolCpSubjectOut**

| Field | Type | Required |
|---|---|---|
| `id` | string | yes |
| `learning_outcomes` | LearningOutcomeOut[] | yes |
| `name` | string | yes |
| `phase` | string | yes |
| `version_id` | string | yes |

**SchoolCreatedOut**

| Field | Type | Required |
|---|---|---|
| `pending_activation` | boolean | yes |
| `school_id` | string | yes |

**SchoolCurriculumVersionOut**

| Field | Type | Required |
|---|---|---|
| `decree_code` | string | yes |
| `effective_on` | string | yes |
| `id` | string | yes |
| `is_current` | boolean | yes |
| `name` | string | yes |
| `published_at` | string | null | yes |
| `subjects` | CurriculumSubjectChoiceOut[] | yes |

**SchoolIn**

| Field | Type | Required |
|---|---|---|
| `admin_email` | string | yes |
| `city` | Name | yes |
| `name` | Name | yes |
| `npsn` | string | yes |

**SchoolOut**

| Field | Type | Required |
|---|---|---|
| `admin_name` | string | null | yes |
| `city` | string | null | yes |
| `id` | string | yes |
| `name` | string | yes |
| `npsn` | string | null | yes |
| `status` | string | yes |
| `user_count` | integer | yes |

**SchoolPatchIn**

| Field | Type | Required |
|---|---|---|
| `city` | string | null |  |
| `name` | string | null |  |
| `npsn` | string | null |  |

**SchoolStatusIn**

| Field | Type | Required |
|---|---|---|
| `status` | string | yes |

**SchoolsPageOut**

| Field | Type | Required |
|---|---|---|
| `counts` | object | yes |
| `items` | SchoolOut[] | yes |
| `next_cursor` | string | null | yes |
| `total` | integer | yes |

**SectionItemOut**

| Field | Type | Required |
|---|---|---|
| `build_status` | string | yes |
| `built_at` | string | null | yes |
| `id` | string | yes |
| `level` | integer | yes |
| `material_id` | string | yes |
| `ordinal` | integer | yes |
| `page_end` | integer | yes |
| `page_start` | integer | yes |
| `parent_section_id` | string | null | yes |
| `suggested` | boolean | yes |
| `title` | string | yes |

**SectionsOut**

| Field | Type | Required |
|---|---|---|
| `items` | SectionItemOut[] | yes |

**SessionOut**

| Field | Type | Required |
|---|---|---|
| `expires_at` | integer | yes |
| `user_id` | string | yes |

**SourceElementIn**

| Field | Type | Required |
|---|---|---|
| `description` | Text | yes |
| `element` | Label | yes |
| `page_end` | integer | yes |
| `page_start` | integer | yes |
| `statements` | SourceStatementIn[] | yes |

**SourceStatementIn**

| Field | Type | Required |
|---|---|---|
| `description` | Text | yes |
| `page_end` | integer | yes |
| `page_start` | integer | yes |

**StartedOut**

| Field | Type | Required |
|---|---|---|
| `started_at` | string | yes |
| `started_count` | integer | yes |
| `status` | string | yes |

**StateOut**

| Field | Type | Required |
|---|---|---|
| `activity_notices` | StudentActivityNoticeOut[] |  |
| `deadline_at` | string | yes |
| `probe_number` | integer | yes |
| `probe_total` | integer | yes |
| `prompt` | PromptOut | null | yes |
| `reflection_ready` | boolean | yes |
| `safety_message` | string | null | yes |
| `server_now` | string | yes |
| `started_at` | string | yes |
| `status` | string | yes |
| `turn_index` | integer | yes |

**StudentActivityNoticeOut**

| Field | Type | Required |
|---|---|---|
| `created_at` | string | yes |
| `id` | string | yes |
| `kind` | string | yes |
| `message` | string | yes |

**StudentConceptCountsOut**

| Field | Type | Required |
|---|---|---|
| `developing` | integer | yes |
| `mastered` | integer | yes |
| `misconception` | integer | yes |

**StudentHistoryItemOut**

| Field | Type | Required |
|---|---|---|
| `academic_year_id` | string | yes |
| `academic_year_name` | string | yes |
| `attempt_number` | integer | yes |
| `class_name` | string | yes |
| `ended_at` | string | null | yes |
| `evaluation_status` | string | null | yes |
| `mission_title` | string | yes |
| `publication_id` | string | yes |
| `scores` | HistoryScoreOut[] | yes |
| `session_id` | string | yes |
| `started_at` | string | yes |
| `status` | string | yes |
| `subject_name` | string | yes |

**StudentHistoryOut**

| Field | Type | Required |
|---|---|---|
| `items` | StudentHistoryItemOut[] | yes |
| `next_cursor` | string | null | yes |

**StudentLobbyOut**

| Field | Type | Required |
|---|---|---|
| `deadline_at` | string | null | yes |
| `participant_status` | string | yes |
| `run_status` | string | yes |
| `server_now` | string | yes |
| `session_id` | string | null | yes |
| `started_at` | string | null | yes |
| `warmup_choice_id` | string | null | yes |

**StudentMissionsOut**

| Field | Type | Required |
|---|---|---|
| `completed` | MissionCardOut[] | yes |
| `open` | MissionCardOut[] | yes |
| `upcoming` | MissionCardOut[] | yes |

**StudentPlacementIn**

| Field | Type | Required |
|---|---|---|
| `user_ids` | string[] | yes |

**StudentReflectionOut**

| Field | Type | Required |
|---|---|---|
| `completed_at` | string | yes |
| `content` | string | yes |
| `mission_title` | string | yes |
| `session_id` | string | yes |
| `subject_name` | string |  |

**StudentReflectionsOut**

| Field | Type | Required |
|---|---|---|
| `items` | StudentReflectionOut[] | yes |
| `next_cursor` | string | null | yes |

**SubjectCreateIn**

| Field | Type | Required |
|---|---|---|
| `cp_subject_id` | string | null |  |
| `cp_version_id` | string | yes |
| `name` | string | yes |

**SubjectCreatedOut**

| Field | Type | Required |
|---|---|---|
| `school_subject_id` | string | yes |

**SubjectKnowledgeBaseOut**

| Field | Type | Required |
|---|---|---|
| `knowledge_base_id` | string | yes |
| `owner_name` | string | null | yes |
| `owner_teacher_id` | string | yes |
| `status` | string | yes |
| `topic_title` | string | yes |

**SubjectOut**

| Field | Type | Required |
|---|---|---|
| `cp_subject_id` | string | null | yes |
| `cp_version_id` | string | null | yes |
| `kb_owner_name` | string | null | yes |
| `knowledge_bases` | SubjectKnowledgeBaseOut[] | yes |
| `name` | string | yes |
| `school_subject_id` | string | yes |

**TabAwaySecondsOut**

| Field | Type | Required |
|---|---|---|
| `seconds` | number | yes |
| `turn_index` | integer | yes |

**TabSwitchingEvidenceOut**

| Field | Type | Required |
|---|---|---|
| `away_events` | integer | yes |
| `away_seconds_by_turn` | TabAwaySecondsOut[] | yes |
| `kind` | string |  |
| `turn_indices` | integer[] | yes |

**TeacherDashboardOut**

| Field | Type | Required |
|---|---|---|
| `as_of` | string | yes |
| `last_week` | DashboardWeekOut | yes |
| `this_week` | DashboardWeekOut | yes |
| `timezone` | string | yes |
| `top_changed` | ChangedMisconceptionOut[] | yes |
| `trend` | DashboardTrendOut[] | yes |

**TeachingPlanOut**

| Field | Type | Required |
|---|---|---|
| `check_question` | string | yes |
| `counter_example` | string | null | yes |
| `look_for` | string | yes |
| `objective` | string | yes |
| `steps` | TeachingPlanStepOut[] | yes |

**TeachingPlanQueuedOut**

| Field | Type | Required |
|---|---|---|
| `job_id` | string | null | yes |

**TeachingPlanRequestIn**

| Field | Type | Required |
|---|---|---|
| `misconception_id` | string | yes |

**TeachingPlanStepOut**

| Field | Type | Required |
|---|---|---|
| `ask` | string | yes |
| `phase` | string | yes |
| `teacher_action` | string | yes |

**TelemetryAccepted**

| Field | Type | Required |
|---|---|---|
| `accepted_client_seq` | integer | yes |

**TelemetryIn**

| Field | Type | Required |
|---|---|---|
| `client_sent_at` | string | null |  |
| `client_seq` | integer | yes |
| `events` | [] | yes |
| `turn_index` | integer | null |  |

**TrailEarlierOut**

| Field | Type | Required |
|---|---|---|
| `denominator` | integer | yes |
| `mission_title` | string | yes |
| `mission_version` | integer | yes |
| `publication_id` | string | yes |

**TrailItemOut**

| Field | Type | Required |
|---|---|---|
| `concept_id` | string | yes |
| `concept_name` | string | yes |
| `held_count` | integer | yes |
| `misconception_id` | string | yes |
| `not_observed_count` | integer | yes |
| `resolved_breakdown` | ResolvedBreakdownOut | yes |
| `resolved_count` | integer | yes |
| `statement` | string | yes |
| `still_held_count` | integer | yes |
| `students_still_holding` | MisconceptionStudentOut[] | yes |

**TrailLaterOut**

| Field | Type | Required |
|---|---|---|
| `class_name` | string | yes |
| `denominator` | integer | yes |
| `mission_title` | string | yes |
| `mission_version` | integer | yes |
| `publication_id` | string | yes |

**TrailNotRetestedOut**

| Field | Type | Required |
|---|---|---|
| `concept_id` | string | yes |
| `held_count` | integer | yes |
| `misconception_id` | string | yes |
| `statement` | string | yes |

**TypingEvent**

| Field | Type | Required |
|---|---|---|
| `at` | string | yes |
| `type` | string | yes |
| `value` | TypingValue | yes |

**TypingValue**

| Field | Type | Required |
|---|---|---|
| `chars` | integer | yes |
| `duration_ms` | integer | yes |

**ValidationError**

| Field | Type | Required |
|---|---|---|
| `ctx` | object |  |
| `input` | any |  |
| `loc` | string | integer[] | yes |
| `msg` | string | yes |
| `type` | string | yes |

**VersionCreatedOut**

| Field | Type | Required |
|---|---|---|
| `status` | string |  |
| `version_id` | string | yes |
| `version_number` | integer | yes |

**VersionHistoryOut**

| Field | Type | Required |
|---|---|---|
| `created_at` | string | yes |
| `created_by_name` | string | null | yes |
| `locked_at` | string | null | yes |
| `reviewed_at` | string | null | yes |
| `status` | string | yes |
| `version_number` | integer | yes |

**VersionIn**

| Field | Type | Required |
|---|---|---|
| `anchor_problem` | string | yes |
| `answer_terms` | string[] | yes |
| `base_version_id` | string | null |  |
| `live_warmup` | LiveWarmupIn | null |  |
| `max_duration_minutes` | integer |  |
| `max_turns` | integer | yes |
| `misconception_ids` | string[] |  |
| `question_bank` | BankQuestionIn[] | yes |
| `reference_reasoning` | string | yes |
| `rubric` | RubricIn | yes |
| `source_chunk_ids` | string[] |  |
| `target_concept_ids` | string[] | yes |

**VersionOut**

| Field | Type | Required |
|---|---|---|
| `anchor_problem` | string | yes |
| `answer_terms` | string[] | yes |
| `archived_at` | string | null | yes |
| `base_version_id` | string | null | yes |
| `base_version_number` | integer | null | yes |
| `can_edit` | boolean | yes |
| `can_revise_with_ai` | boolean | yes |
| `id` | string | yes |
| `learning_objective` | string | yes |
| `live_warmup` | object | null | yes |
| `max_duration_minutes` | integer | yes |
| `max_turns` | integer | yes |
| `misconception_ids` | string[] | yes |
| `question_bank` | object[] | yes |
| `reference_reasoning` | string | yes |
| `revision_changed_fields` | string[] | yes |
| `revision_feedback` | RevisionFeedback[] | yes |
| `revision_job_id` | string | null | yes |
| `rubric` | object | yes |
| `source_chunk_ids` | string[] | yes |
| `status` | string | yes |
| `target_concept_ids` | string[] | yes |
| `title` | string | yes |
| `version_number` | integer | yes |

**VersionReviewedOut**

| Field | Type | Required |
|---|---|---|
| `reviewed_at` | string | yes |
| `status` | string |  |
| `version_id` | string | yes |

**VersionSummaryOut**

| Field | Type | Required |
|---|---|---|
| `id` | string | yes |
| `status` | string | yes |
| `version_number` | integer | yes |

**WarmupChoiceOut**

| Field | Type | Required |
|---|---|---|
| `id` | string | yes |
| `text` | string | yes |

**WarmupOut**

| Field | Type | Required |
|---|---|---|
| `choices` | WarmupChoiceOut[] | yes |
| `prompt` | string | yes |

**WarmupSavedOut**

| Field | Type | Required |
|---|---|---|
| `choice_id` | string | yes |
| `scored` | boolean |  |
| `submitted_at` | string | yes |

**WindowSessionOut**

| Field | Type | Required |
|---|---|---|
| `deadline_at` | string | yes |
| `prompt` | PromptOut | yes |
| `session_id` | string | yes |
| `started_at` | string | yes |
| `status` | string | yes |

**WindowStartIn**

| Field | Type | Required |
|---|---|---|
| `run_id` | string | null |  |

**nalar__presentation__api__schemas__missions__WarmupChoiceIn**

| Field | Type | Required |
|---|---|---|
| `id` | string | yes |
| `text` | string | yes |

**nalar__presentation__api__schemas__student__WarmupChoiceIn**

| Field | Type | Required |
|---|---|---|
| `choice_id` | string | yes |
