# GEMS call audit runner

Runs the call audit's nightly jobs (Exotel sync, Groq transcription, publish) on free public-repo Actions minutes.
All code and data live in the private repo `gemseducationindia/gems-call-audit-data`; nothing from it is stored here,
and the job logs show counts only.

Secrets: CRM_TOKEN, EXOTEL_TOKEN, GROQ_API_KEY, AUDIT_KEYS, SITE_TOKEN, DATA_TOKEN (write access to gems-call-audit-data).
