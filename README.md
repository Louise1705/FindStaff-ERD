```mermaid
erDiagram
    %% ==========================================
    %% A. SAAS MULTI-TENANCY & EXTERNAL CONTEXT
    %% ==========================================
    AGENCY_WORKSPACE ||--o{ EMPLOYER_PROFILE : "manages"
    AGENCY_WORKSPACE ||--o{ User : "employs"
    AGENCY_WORKSPACE ||--o{ Department : "has"
    AGENCY_WORKSPACE ||--o{ AuditLog : "tracks"
    AGENCY_WORKSPACE ||--o{ Applicant : "recruits"
    AGENCY_WORKSPACE ||--o{ SystemConfig : "configures"

    AGENCY_WORKSPACE {
        int agency_id PK "Master Tenant Key"
        string agency_name
        string poea_license_no
        string workspace_url
        string workspace_status
        datetime created_at
    }

    Country ||--o{ EMPLOYER_PROFILE : "located_in"
    Country ||--o{ Applicant : "destination"
    Country ||--o{ ForecastRecord : "factors_in"
    
    Country {
        int country_id PK
        string country_name
        string region
    }

    EMPLOYER_PROFILE ||--o{ Applicant : "hires"
    EMPLOYER_PROFILE ||--o{ ForecastRecord : "influences_ETA"
    
    EMPLOYER_PROFILE {
        int employer_id PK
        int agency_id FK
        int country_id FK
        string company_name
        date accreditation_expiry
        int reputation_score "New: 1-5 Stars"
        float risk_index "New: AI Vetting"
        string compliance_status
    }

    %% ==========================================
    %% B. SECURITY, STAFF (RBAC), & DEPARTMENTS
    %% ==========================================
    Department ||--o{ User : "contains"
    Department ||--o{ DeploymentStage : "monitors"

    Department {
        int department_id PK
        int agency_id FK
        string department_name
        string description
    }

    User ||--o{ UserRole : "assigned"
    Role ||--o{ UserRole : "defines"
    User ||--o{ AuditLog : "performs"
    User ||--o{ WorkflowHistory : "changes"
    User ||--o{ FinancialRecord : "records"

    User {
        int user_id PK
        int agency_id FK
        int department_id FK
        boolean is_super_admin
        string full_name
        string email
        string password_hash
        int failed_login_attempts
        datetime lockout_until
        datetime last_login
    }

    Role {
        int role_id PK
        string role_name
        string description
    }

    UserRole {
        int mapping_id PK
        int user_id FK
        int role_id FK
    }

    AuditLog {
        int audit_log_id PK
        int agency_id FK
        int user_id FK
        string action
        string module
        string old_value
        string new_value
        datetime timestamp
    }

    %% ==========================================
    %% C. APPLICANT & BACKGROUND LEGITIMACY
    %% ==========================================
    Applicant ||--o{ APPLICANT_PAST_EMPLOYMENT : "has_history"
    Applicant ||--|| Examination : "takes"
    Applicant ||--|| Recommendation : "receives"
    Applicant ||--o{ ApplicantRequirement : "submits"
    Applicant ||--o{ WorkflowHistory : "undergoes"
    Applicant ||--o{ DeploymentStage : "progresses_through"
    Applicant ||--o{ ForecastRecord : "predicted_for"
    Applicant ||--o{ FinancialRecord : "incurs"
    Applicant ||--o{ CashAdvance : "requests"

    Applicant {
        int applicant_id PK
        int agency_id FK
        int country_id FK
        int employer_id FK
        string first_name
        string last_name
        date birth_date
        string passport_number
        string password_hash
        boolean is_deleted
    }

    APPLICANT_PAST_EMPLOYMENT {
        int past_employment_id PK
        int applicant_id FK
        string company_name
        string job_title
        int duration_months
        string reason_for_resignation
        string ai_risk_flag "New: E.g., Terminated"
        string verification_status
    }

    %% ==========================================
    %% D. SMART RECOMMENDER ENTITIES
    %% ==========================================
    Examination {
        int exam_id PK
        int applicant_id FK
        int iq_score
        int eq_score
        int skills_score
        int interview_score
        int overall_score
    }

    Recommendation {
        int recommendation_id PK
        int applicant_id FK
        string recommendation_status
        float recommendation_score
        float recommendation_weight
    }

    %% ==========================================
    %% E. COMPLIANCE, OCR, & DOCUMENT DISPOSAL
    %% ==========================================
    Requirement ||--o{ ApplicantRequirement : "defines"

    Requirement {
        int requirement_id PK
        string requirement_name
        int validity_period
    }

    ApplicantRequirement {
        int applicant_req_id PK
        int applicant_id FK
        int requirement_id FK
        string file_path
        string ocr_validation_status "New: OCR Flag"
        string validation_remarks
        date expiration_date
        date retention_expiry_date "New: DPA Scrub Date"
    }
