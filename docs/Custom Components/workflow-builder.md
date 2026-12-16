---
title: Workflow Builder
excerpt: Generate a GitHub Actions workflow for your ReadMe project.
deprecated: false
hidden: false
icon: fad fa-code-branch
metadata:
  robots: noindex
table_of_contents: false
---
Choose a template and edit the Orbit examples to see the YAML change. Everything runs in your browser. This demo never connects to GitHub or publishes to ReadMe.

<WorkflowBuilder />

<Accordion title="Which template should I use?">
  **Sync OpenAPI** and **Publish guides** use `rdme` for one-way uploads from GitHub. For example, you can keep the Orbit API definition in your engineering repository while writers edit guides in ReadMe.

  **Check pull requests** uses `@readme/cli` for a docs repository connected to ReadMe through Git Connection. It checks pages and API definitions. Your normal merge process handles publishing.
</Accordion>