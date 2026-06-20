Azure DevOps Study Plan: Understanding the CI/CD Pipeline Machinery

Perspective: I am a developer. I already know how to build apps (Spring Boot, React, etc.).
What I want to understand: What happens behind the scenes after I push my code.

My known flow as a developer:
 - I write code (Spring Boot app)
 - I commit and push to Git
 - Something triggers a pipeline
 - SonarQube runs, tests run, build passes or fails
 - Somehow my code ends up running on a server
 - The "somehow" part is the mystery I want to solve


POC 1: How Pipelines Actually Work (The Execution Engine)

 - Objective: Understand what physically happens when a pipeline runs. Where does it run? What is an agent? How do stages, jobs, and steps execute?

 - What you are solving: When you click "Run Pipeline" or push code, Azure DevOps does not run your build on its own servers. It dispatches work to an Agent. Understanding this is the foundation.

 - Plan of Action:
  - Step 1: Create a bare-bones azure-pipelines.yml with a single step that prints "Hello World". Trigger it. Observe the logs to see:
   - Which agent pool was selected
   - How the agent checks out your source code
   - The working directory structure on the agent machine
   - How long the agent took to spin up (queue time vs run time)
  - Step 2: Add multiple stages (Build, Test, Deploy) with dependsOn. Observe:
   - Each stage runs on a fresh agent (the file system is wiped between stages)
   - How artifacts must be explicitly passed between stages (nothing is shared automatically)
  - Step 3: Add parallel jobs using a matrix strategy. Observe how Azure DevOps spins up multiple agents simultaneously.
  - Step 4: Add conditions (e.g., run Deploy only if the branch is main). Observe how conditions are evaluated before the stage even starts.
  - Step 5: Extract common steps into a YAML template file. Observe that templates are expanded at compile time (before the pipeline runs), not at runtime.

 - Key Concepts You Will Understand:
  - Agent: A machine (VM or container) that Azure DevOps dispatches work to. Microsoft-hosted agents are ephemeral VMs that are destroyed after each job.
  - Stage: A logical grouping of jobs. Stages run sequentially by default.
  - Job: A unit of work that runs on one agent. Jobs within a stage can run in parallel.
  - Step/Task: A single command or script within a job.
  - The agent checks out your repo, runs your steps, and then is destroyed. Nothing persists.

 - Acceptance Criteria:
  - You can explain what an agent is and where your code physically runs.
  - You can explain why a file created in the Build stage is not available in the Deploy stage.
  - You can read a pipeline YAML and predict the execution order.
  - You intentionally fail the Test stage and confirm Deploy is skipped.


POC 2: The CI Pipeline Deep Dive (What Happens During "Build")

 - Objective: Understand every step that happens between "git push" and "build artifact is ready". This is where quality gates, scanning, and artifact creation happen.

 - What you are solving: You know SonarQube runs and tests run. But how does the pipeline know to run them? How are results reported back? What is a "quality gate" technically? What happens to the compiled output?

 - Plan of Action:
  - Step 1 - Triggers: Configure different trigger types and observe when each fires:
   - CI trigger (trigger on push to main)
   - PR trigger (trigger on pull request creation/update)
   - Scheduled trigger (cron-based)
   - Pipeline trigger (one pipeline triggers another)
   - Observe: the PR trigger runs on a merge-commit (a temporary merge of your branch into the target) not on your branch alone.
  - Step 2 - Build & Compile: Add a build step (e.g., mvn package for Spring Boot). Observe:
   - The agent has pre-installed tools (JDK, Maven, Node, etc.)
   - The build output lands in a directory like $(Build.ArtifactStagingDirectory)
   - Predefined variables: $(Build.BuildId), $(Build.SourceBranch), $(System.PullRequest.TargetBranch)
  - Step 3 - Unit Tests: Add mvn test or dotnet test. Observe:
   - Test results can be published to Azure DevOps using the PublishTestResults task
   - Azure DevOps renders test results in the pipeline run UI (pass/fail counts, individual test details)
   - You can set the pipeline to fail if any test fails
  - Step 4 - Code Quality (SonarQube): Integrate SonarQube/SonarCloud analysis. Observe:
   - The SonarQube task runs analysis and uploads results to the SonarQube server
   - A "Quality Gate" is a set of rules on the SonarQube server (e.g., code coverage > 80%, zero critical bugs)
   - The pipeline can poll the Quality Gate status and fail the build if the gate fails
   - This is how "merge rules" work: the PR pipeline fails -> the branch policy blocks the merge
  - Step 5 - Vulnerability Scanning: Add dependency scanning (e.g., OWASP Dependency-Check, Snyk, or WhiteSource Bolt). Observe:
   - The scanner reads your pom.xml / package.json and checks each dependency version against a CVE database
   - Results are published as a pipeline artifact or reported inline
   - You can set a threshold: fail the build if any Critical/High CVE is found
  - Step 6 - Publish Artifacts: Use the PublishBuildArtifacts or PublishPipelineArtifact task. Observe:
   - This takes your compiled output (jar, zip, docker image tag) and uploads it to Azure DevOps storage
   - This is how the output survives beyond the agent's lifetime
   - The artifact gets a name (e.g., "drop") and is downloadable from the pipeline run UI
   - Later stages (CD) download this artifact to deploy it

 - Key Concepts You Will Understand:
  - Trigger: The event that starts a pipeline. Different triggers serve different purposes (PR validation vs production deployment).
  - Quality Gate: A pass/fail decision made by an external tool (SonarQube). The pipeline queries the result and acts on it.
  - Artifact: The packaged output of a build. It is stored in Azure DevOps and passed to the deployment stages. Without publishing an artifact, the build output dies with the agent.
  - Branch Policy: A rule on the repo that says "this branch cannot be merged into unless pipeline X passes". This is how SonarQube results block a bad merge.

 - Acceptance Criteria:
  - You can trace a single git push through: trigger -> agent allocation -> checkout -> build -> test -> scan -> artifact publish.
  - You can explain where the artifact lives after the build agent is destroyed.
  - You break SonarQube rules intentionally and observe the Quality Gate failing and blocking the PR merge.
  - You introduce a dependency with a known CVE and see the vulnerability scanner catch it.


POC 3: Variables, Secrets & Environment Configuration (The Injection Mystery)

 - Objective: Understand how the same pipeline deploys to dev, staging, and production with different configurations and secrets, without hardcoding anything.

 - What you are solving: You know secrets get injected per environment. But how? Where are they stored? When do they get resolved? How does the pipeline know which set of secrets to use?

 - Plan of Action:
  - Step 1 - Pipeline Variables: Define variables inline in the YAML. Observe:
   - Variables are string substitutions: $(variableName) gets replaced at runtime
   - Variables can be scoped to a stage, job, or the entire pipeline
   - Variables set in one job are NOT available in another job (unless you use output variables)
  - Step 2 - Variable Groups: Create a Variable Group in Azure DevOps Library. Observe:
   - A Variable Group is a named collection of key-value pairs stored in Azure DevOps
   - You can create separate groups per environment: "dev-config", "staging-config", "prod-config"
   - The pipeline imports a group using the group keyword
   - You can use a parameter or condition to select which group to import based on the target environment
  - Step 3 - Secret Variables: Mark a variable as "secret" in the Variable Group. Observe:
   - Secret values are masked in logs (replaced with ***)
   - Secrets cannot be read in script output (echo will show ***)
   - Secrets are injected as environment variables at runtime, not baked into the artifact
  - Step 4 - Azure Key Vault Integration: Link a Variable Group to Azure Key Vault. Observe:
   - Key Vault secrets are fetched at pipeline runtime (not stored in Azure DevOps)
   - The pipeline's Service Connection must have "Get" and "List" permissions on the Key Vault
   - Secrets from Key Vault behave exactly like secret variables (masked, available as env vars)
   - This is the production pattern: all DB passwords, API keys, connection strings live in Key Vault
  - Step 5 - Runtime vs Compile Time: Understand when variables resolve:
   - Template expressions ${{ }} resolve at compile time (before the pipeline runs)
   - Macro syntax $() resolves at runtime (when the step executes)
   - Runtime expressions $[ ] resolve at runtime but can be used in conditions
   - This distinction matters: template expressions can control pipeline structure, runtime expressions cannot

 - Key Concepts You Will Understand:
  - The pipeline YAML is the same for all environments. The environment-specific values come from Variable Groups or Key Vault.
  - Secrets are never stored in code or YAML files. They are fetched at runtime from Azure DevOps Library or Key Vault.
  - The injection happens as environment variables on the agent machine. Your app reads them like any other env var.

 - Acceptance Criteria:
  - You deploy the same pipeline to two environments with different configs and verify each environment gets its own values.
  - You confirm secrets are masked in pipeline logs.
  - You fetch a Key Vault secret in a pipeline step and use it to connect to a database.
  - You can explain the difference between ${{ }}, $(), and $[ ] and when each resolves.


POC 4: The CD Pipeline Deep Dive (What Happens During "Deploy" — The Mystery)

 - Objective: Understand what physically happens when a pipeline "deploys" your application. How does a jar/zip/docker image actually end up running on a server?

 - What you are solving: This is the core mystery. CI produces an artifact. But how does that artifact become a running application? What does "deploy to App Service" or "deploy to a VM" actually do under the hood?

 - Plan of Action:
  - Step 1 - Download Artifact: In the Deploy stage, use the DownloadPipelineArtifact task. Observe:
   - The CD stage runs on a NEW agent (clean machine, no files from the CI stage)
   - The task downloads the artifact published in CI to the agent's local filesystem
   - Now the agent has your jar/zip/image-tag and can do something with it
  - Step 2 - Deploy to Azure App Service: Use the AzureWebApp task. Observe what it actually does:
   - It authenticates to Azure using the Service Connection (OIDC or Service Principal)
   - It uploads your artifact (jar/zip) to the App Service via the Kudu deployment API (a REST API on the App Service)
   - App Service receives the package, extracts it, and restarts the application process
   - The old version stops, the new version starts
   - This is the simplest deployment: stop old, start new (there IS brief downtime)
  - Step 3 - Deploy with Slots (Zero Downtime): Use deployment slots. Observe:
   - App Service has a "production" slot and you create a "staging" slot
   - The pipeline deploys to the staging slot (production keeps running untouched)
   - A "swap" operation switches the routing: staging becomes production, production becomes staging
   - The swap is near-instant (it swaps the virtual IP/network routes, not files)
   - If the new version is broken, you swap back
   - This is how zero-downtime deployment works in App Service
  - Step 4 - Deploy a Docker Container: Use the AzureWebAppContainer or Container Apps task. Observe:
   - The pipeline does NOT upload files. It tells the target service "pull image X:tag from ACR"
   - The target service (App Service for Containers / Container Apps) pulls the image and starts a new container
   - The old container is drained (existing requests finish) before being stopped
   - This is a different deployment model: push artifact to registry (CI) -> tell target to pull (CD)
  - Step 5 - Deploy to a VM (the raw approach): Use a Deployment Group or SSH task. Observe:
   - The pipeline SSHs into the VM (using credentials from the Service Connection)
   - It copies the artifact to the VM filesystem
   - It runs a script to stop the old process, replace the files, and start the new process
   - This is the most manual approach and shows what all the higher-level tasks abstract away
  - Step 6 - Database Deployment (Liquibase): Before deploying the app, run the database migration. Observe:
   - The pipeline downloads the Liquibase changelog artifact
   - It runs: liquibase --url=<jdbc-url> --changeLogFile=changelog.xml update
   - Liquibase connects to the database, reads the DATABASECHANGELOG table to see which changesets already ran, and applies only the new ones
   - If a changeset fails, Liquibase stops and the pipeline fails (app is NOT deployed)
   - The order matters: database first, then application (because the new app code expects the new schema)

 - Key Concepts You Will Understand:
  - "Deploy" is not magic. It is: authenticate to the target -> transfer the artifact -> restart the application.
  - Different targets have different mechanisms (Kudu API for App Service, image pull for containers, SSH+SCP for VMs).
  - Deployment slots and container revisions solve the downtime problem by running old and new side-by-side and swapping traffic.
  - Database migrations MUST run before the application deploys, because the new code depends on the new schema.

 - Acceptance Criteria:
  - You can explain step-by-step what the AzureWebApp task does under the hood.
  - You deploy with slots: push to staging slot, verify it works, swap to production, verify zero downtime.
  - You deploy a Docker container and observe the "pull from registry" model vs the "push files" model.
  - You run a Liquibase migration in the pipeline and observe the DATABASECHANGELOG table to see which changesets were applied.
  - Failure Criteria: Deploy a broken version to a slot. Verify production is unaffected. Swap back and confirm rollback works.


POC 5: Infrastructure as Code (How Servers Get Created)

 - Objective: Understand how the target infrastructure (App Service, SQL Database, Key Vault, etc.) is created and managed through the pipeline, not through portal clicks.

 - What you are solving: Before you can deploy, the target must exist. In production, you do not create servers manually. Terraform/Bicep define what resources should exist, and the pipeline creates/updates them.

 - Plan of Action:
  - Step 1 - Service Connection & Authentication: Create a Service Connection. Observe:
   - A Service Connection stores credentials that allow the pipeline to talk to Azure
   - Traditional: Service Principal (client ID + client secret stored in Azure DevOps)
   - Modern: Workload Identity Federation (OIDC) — Azure DevOps gets a temporary token from Azure AD, no secrets stored
  - Step 2 - Write Terraform/Bicep: Define the infrastructure for your app (Resource Group, App Service Plan, App Service, SQL Server, SQL Database, Key Vault). Observe:
   - The IaC files are version-controlled in the same repo as your application code (or a separate infra repo)
   - Terraform maintains a "state file" that records what resources currently exist
   - The state file is stored remotely in Azure Blob Storage (not locally) so multiple pipeline runs do not conflict
  - Step 3 - Plan vs Apply: Configure the pipeline to run "plan" on PRs and "apply" on merge. Observe:
   - terraform plan: compares your .tf files against the state file and shows what will change (create, update, delete)
   - terraform apply: actually makes the changes in Azure
   - This is the same concept as a database migration "dry run" vs "execute"
   - The PR shows the plan output as a comment, so reviewers can see what infrastructure changes the code will trigger
  - Step 4 - Static Analysis: Add checkov or tfsec to scan the IaC. Observe:
   - These tools check your infrastructure definitions for security misconfigurations (e.g., database publicly accessible, no encryption, no firewall rules)
   - The pipeline fails if critical issues are found, preventing insecure infrastructure from being provisioned

 - Key Concepts You Will Understand:
  - Infrastructure is code. Servers, databases, and networking are defined in files and deployed via pipelines, just like application code.
  - State management is critical: Terraform must know what already exists to calculate what to change.
  - The pipeline authenticates to Azure using a Service Connection (Service Principal or OIDC).

 - Acceptance Criteria:
  - You provision all resources for your app via pipeline (zero portal clicks).
  - You can explain what terraform plan does vs terraform apply.
  - You modify a Terraform file (e.g., change App Service SKU), observe the plan shows "update", and apply executes it.
  - IaC scanner catches a misconfiguration (e.g., SQL firewall open to 0.0.0.0) and fails the pipeline.


POC 6: Environments, Approvals & Branch Policies (Production Guardrails)

 - Objective: Understand how Azure DevOps controls who can deploy where, and how to prevent bad code from reaching production.

 - What you are solving: In a real team, you cannot just push to main and deploy to production. There are gates: code reviews, automated checks, manual approvals, health checks. How are these configured and enforced?

 - Plan of Action:
  - Step 1 - Branch Policies: Configure a branch policy on main. Observe:
   - Require at least one reviewer on every PR
   - Require a linked work item
   - Require the PR pipeline to pass (this is how SonarQube/tests block a merge)
   - Direct pushes to main are blocked; all changes must go through a PR
  - Step 2 - Environments: Create environments (Dev, Staging, Production) in Azure DevOps. Observe:
   - An environment is a named target that your pipeline deploys to
   - Deployment history is tracked per environment (you can see what version is running where)
   - The pipeline references the environment with the environment keyword in the YAML
  - Step 3 - Approval Gates: Add a manual approval check on the Production environment. Observe:
   - When the pipeline reaches the Production stage, it pauses
   - An email/Teams notification is sent to the approver
   - The pipeline waits until someone approves or rejects
   - If rejected, the pipeline stops and production is untouched
  - Step 4 - Automated Checks: Add an Azure Monitor check on the Production environment. Observe:
   - Before deploying, Azure DevOps queries Azure Monitor for active alerts
   - If there are firing alerts (e.g., high error rate on the current production version), deployment is blocked
   - This prevents deploying new code on top of an already-broken production
  - Step 5 - Pipeline Permissions: Restrict who can edit pipelines and who can approve production deployments. Observe:
   - Pipeline permissions control who can modify the pipeline YAML
   - Environment permissions control who can approve deployments
   - Service Connection permissions control which pipelines can use which Azure credentials

 - Key Concepts You Will Understand:
  - Branch policies enforce code quality BEFORE code reaches main.
  - Environments enforce deployment safety AFTER code is built.
  - Approvals are the human checkpoint between staging and production.
  - The combination of branch policies + quality gates + environment approvals creates a production-safe pipeline.

 - Acceptance Criteria:
  - You cannot merge to main without passing the PR pipeline.
  - Production deployment pauses and waits for your approval.
  - You reject an approval and confirm production is untouched.
  - You can explain the full chain: PR created -> pipeline runs -> reviewer approves -> merged to main -> CI runs -> deploy to staging -> manual approval -> deploy to production.


POC 7: Custom Agents, Monitoring & Pipeline Operations

 - Objective: Understand how to run builds on your own infrastructure, monitor deployed applications, and manage pipeline operations at scale.

 - What you are solving: Microsoft-hosted agents are convenient but limited (6 hours max, no persistent tools, no private network access). How do you run builds on your own machines? And after deployment, how do you know the app is healthy?

 - Plan of Action:
  - Step 1 - Self-Hosted Agent: Build a custom agent in Docker. Observe:
   - You install the Azure DevOps agent software on a machine/container
   - The agent registers itself in an Agent Pool in Azure DevOps
   - Your pipeline targets this pool instead of the Microsoft-hosted pool
   - The agent runs on your network, so it can access private resources (internal databases, on-prem systems)
  - Step 2 - Agent Scaling (KEDA): Deploy agents on Kubernetes with KEDA auto-scaling. Observe:
   - KEDA monitors the Azure DevOps job queue
   - When jobs are waiting, KEDA scales up agent pods
   - When the queue is empty, KEDA scales down to zero
  - Step 3 - Post-Deploy Monitoring: Set up Application Insights for the deployed app. Observe:
   - Request traces, dependency calls (SQL queries), and exceptions are automatically captured
   - You can see how long each API call takes and which SQL queries are slow
   - Alerts fire when error rate or latency exceeds thresholds
  - Step 4 - Pipeline Dashboards & Notifications: Configure pipeline run dashboards and notifications. Observe:
   - Dashboards show build success rate, average build time, test pass rates
   - Notifications go to Teams/email on failure, approval requests, and successful production deploys
  - Step 5 - Automating Project Setup with Terraform: Use the Azure DevOps Terraform provider to create projects, repos, and pipelines as code. Observe:
   - Even your Azure DevOps project configuration can be version-controlled
   - This is useful when spinning up new microservices that each need their own repo and pipeline

 - Acceptance Criteria:
  - Your pipeline runs on a self-hosted agent and you can see agent logs on your machine.
  - You can explain when you would use a self-hosted agent vs Microsoft-hosted.
  - Application Insights shows live telemetry from your deployed app.
  - You receive a Teams/email notification when a pipeline fails.


The Complete Picture: What Happens After "git push"

Step-by-step trace of a single commit flowing through the entire pipeline:

1. Developer pushes to feature branch
2. Developer creates a Pull Request to main
3. Branch policy triggers the PR validation pipeline
4. Agent spins up (Microsoft-hosted or self-hosted)
5. Agent checks out the source code (the merge-commit of feature branch + main)
6. Build step: mvn package / npm build compiles the code on the agent
7. Test step: unit tests run, results published to Azure DevOps UI
8. Quality gate: SonarQube analyzes code, reports pass/fail
9. Vulnerability scan: dependencies checked against CVE database
10. If any step fails -> pipeline fails -> PR is blocked from merging
11. If all pass -> PR is mergeable (still needs reviewer approval)
12. Reviewer approves -> PR is merged to main
13. CI trigger fires on the main branch push
14. Full CI pipeline runs: build -> test -> scan -> publish artifact to Azure DevOps storage
15. Artifact (jar/zip/docker image) is now stored and versioned
16. CD stage begins: Terraform apply provisions/updates infrastructure
17. CD stage: Download artifact onto a fresh deploy agent
18. CD stage: Fetch secrets (DB password, API keys) from Azure Key Vault
19. CD stage: Run Liquibase migration against staging database
20. CD stage: Deploy artifact to staging (via Kudu API / image pull / SSH)
21. CD stage: Run smoke tests / E2E tests against staging
22. Pipeline pauses: manual approval required for production
23. Approver reviews staging results and approves
24. CD stage: Run Liquibase migration against production database
25. CD stage: Deploy to production slot (staging slot), warm up
26. CD stage: Swap staging slot to production (zero downtime)
27. CD stage: Run post-deploy health check
28. If health check fails -> swap back to old version (automatic rollback)
29. If healthy -> done. Application Insights starts collecting live telemetry
30. Pipeline sends success notification to the team
