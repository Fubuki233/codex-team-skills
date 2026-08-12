# Project Profile Template

Fill only the fields relevant to the task. Discover values from product requirements and existing Figma evidence before asking the user.

```yaml
project:
  name: ""
  platform: "desktop | mobile | responsive | multi-platform"
  target_file: ""
  target_page: ""
  scope: ""
  task_mode: "plan | audit | build | repair | validate | full"

design_system:
  source: "existing | external-library | new"
  reference_screens: []
  component_sources: []
  font: ""
  density: ""
  viewport: ""

information_architecture:
  primary_navigation: ""
  secondary_navigation: ""
  flow_grouping: "user-goal | actor | business-area | other"
  role_visibility_rules: []

interaction_policy:
  primary_navigation_behavior: ""
  secondary_navigation_behavior: ""
  tab_behavior: "local-state | routed-navigation | mixed-by-definition"
  page_button_navigation_allowed: true
  details_pattern: "page | drawer | modal | by-complexity"
  selector_pattern: "menu | popover | modal | by-platform"
  pagination_behavior: "local-data-state"
  overlay_dismissal: "close-and-cancel | explicit-only | by-risk"
  destructive_confirmation: "required | by-risk"

reuse_policy:
  reuse_existing_first: true
  prefer_variants_for_state: true
  prefer_properties_for_content: true
  shared_overlays: true
  duplicate_full_pages_for_local_state: false

required_state_policy:
  default: true
  loading: "when-applicable"
  empty: "when-applicable"
  validation_error: "when-applicable"
  permission_denied: "when-applicable"
  success: "when-applicable"
  failure: "when-applicable"
  disabled_or_terminal: "when-applicable"
  draft_resume_retry: "when-applicable"

content_policy:
  realistic_data_required: true
  placeholder_feedback_forbidden: true
  localization: ""
  terminology_source: "requirements | existing-product | supplied-glossary"

verification:
  inspect_nodes_after_each_batch: true
  render_screenshots_after_each_batch: true
  structural_audit_required: true
  visual_audit_required: true
  report_node_links: true
```

Treat this profile as a working contract, not a mandatory deliverable. Record it only when it improves consistency across a multi-step task or team handoff.
