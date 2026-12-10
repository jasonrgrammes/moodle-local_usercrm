# Existing CRM installations

The Marketplace component is now `local_usercrm`, installed as `local/usercrm`, with namespace `local_usercrm`, capabilities `local/usercrm:*`, and tables/config/file areas owned by this component. Its profile upload companion is `profilefield_usercrmdoc`. Company enrollment remains `enrol_companycrm` and now declares the renamed CRM dependency.

The previous component `local_studentcrm` is a different Moodle plugin. Renaming a ZIP does not migrate it. The new installer stops if that previous component is registered. Do not uninstall the previous plugin, rename its directory alone, or install both active plugins on production.

The existing ELDT installation is unchanged. No production migration is included or claimed as verified by this release. A migration must be rehearsed on a complete database/dataroot/code copy and preserve: primary keys and cross-table CRM references; config and trial/activation product identity; private files and file metadata; role capabilities and assignments; scheduled/queued task class names and payloads; profile-field datatype; company enrollment instances, cohort membership and course groups; Accountations references and other companion integrations; and all native enrollment/grades/SCORM/completion/certificates/TPR records. Test two companies sharing a course and existing user progress, including direct-link and export isolation, before rollout.

Only after the rehearsed migration is accepted should the old code and component registration be retired without invoking Moodle's destructive plugin uninstall path. Keep a coordinated database, dataroot and code rollback backup. Fresh sites may install the new component directly.
