[[_TOC_]]

---
This is more test that has been added to the end of the file
message: 'Append from Release - $(Release.ReleaseName)'Header
---
**Build Number**: 13146
**Build Trigger PR Number**: 

# Global list of WI (0)

# Global list of CS (7)
### Associated commits  (only shown if CS) 
* ** IDe80a1d589eb23db33786a49e6e9693697663297c**
  -  **Message:** Enhance WikiUpdaterTask add Node24 support (#2316)

* Enhance WikiUpdaterTask configuration and update pipeline tasks

- Added support for Node24 in task.json for GitWikiTask.
- Upgraded replacetokens task version from 6 to 7 in azure-pipelines-build.yml for both WikiUpdaterTask and WikiFolderUpdaterTask.
- Replaced TfxInstaller and package extension tasks with a template for better maintainability and clarity in the build pipeline.

* Refactor code structure for improved readability and maintainability
  -  **Commited by:** rfennell

* ** ID47125f248117d6a9684da69e0268214d9daf4c5e**
  -  **Message:** Add support for Node24 in YamlGeneratorTask  (#2315)

* Add support for Node24 in YamlGeneratorTask and update Azure Pipelines build configuration

- Added Node24 configuration to YamlGeneratorTask for generating YAML documentation.
- Refactored Azure Pipelines build YAML to use a template for packaging and publishing the extension, improving maintainability.

* Update replacetokens task version to 7 in YamlGenerator build configuration
  -  **Commited by:** rfennell

* ** ID2c3ec62bf254d8c4400d764513f5fb1e2875b011**
  -  **Message:** Add support for Node.js 24 and update task version in Azure Pipelines (#2312)

- Added Node24 target in task.json for ArtifactDescriptionTask.
- Updated the version of the replacetokens task from 6 to 7 in azure-pipelines.yml.
- Replaced the TfxInstaller and package extension steps with a template for better maintainability.
  -  **Commited by:** rfennell

* ** ID9aa9f8b623b74a0bd92abdc1ebb309b3780d38e5**
  -  **Message:** Add support for Node 24 in XplatGenerateReleaseNotes task (#2311)

* Add support for Node 24 in XplatGenerateReleaseNotes task
* Upgrade TfxInstaller and packaging tasks to version 5 in build configurations
* Refactor extension packaging and publishing tasks to use AzureCLI and PowerShell scripts
* Refactor Azure DevOps extension packaging script and update build configuration
* Update replacetokens task version to 7 in azure-pipelines-build.yml
* Update NPM packages
  -  **Commited by:** rfennell

* ** IDe892c6b17c36ceb553ffe844bd80f13c39e58dea**
  -  **Message:** Swap the means by which a GitHub encrichment is triggered to support named GHEC instances (#2237)

#2226
  -  **Commited by:** rfennell

* ** ID4177c583e46cf9936f7084f180e8e5064384e3b0**
  -  **Message:** Update NPM Packages (#2170)
  -  **Commited by:** rfennell

* ** ID0a9d2648833e007fc24b53b190082bff27b001f7**
  -  **Message:** NPM package update (#2169)
  -  **Commited by:** rfennell

---
Footer---
This is more test that has been added to the end of the file
message: 'Append from Release - $(Release.ReleaseName)'