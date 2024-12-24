# Features by Edition

|   | Personal | Educator | Analyst | Business |
| -----: | :-----: | :-----: | :-----: | :-----: |
| Structures[🅿️](./drawio/phase1.png) | 5 | 50 | unlimited | unlimited |
| price[🖼️](./drawio/accountmgr.png) | free | $ | $$ | $$$|
| Collaborators[🖼️](./drawio/share.png)  |  | 500 | unlimited | unlimited |
| Viewers[🖼️](./drawio/share.png)  |  | unlimited | unlimited | unlimited |
| Storage & Transfer*[🖼️](./drawio/accountmanager.png) | 100 MiB | 1 GiB | 10 GiB | 100 GiB | 
| Visual structure map[🅿️](./drawio/phase1.png) | ✅ | ✅ | ✅ | ✅ | 
| Rich Text Annotation[🅿️](./drawio/phase1.png) | ✅ | ✅ | ✅ | ✅ |
| Import from Excel[🅿️](./drawio/phase1.png)  | ✅ | ✅ | ✅ | ✅ |
| Structure Backup/Restore[🅿️](./drawio/phase1.png) |  | ✅ | ✅ | ✅ |
| Passwordless login[🖼️](./drawio/login.png) | ✅ | ✅ | ✅ | ✅ |
| Email-Based Support  | ✅ | ✅ | ✅ | ✅ |
|**Record Editing**   |
| Math Typesetting (LaTeX)[🖼️](https://latex.js.org/playground.html)|  | ✅ | ✅ | ✅ |
| File/Image Hosting[🅿️](./drawio/phase1.png) |  |  | ✅ | ✅ |
| AI Assistant[🖼️](./drawio/genai.png) |  |  | ✅ | ✅ |
| Full Document Formatting[🖼️](./drawio/hugerte.png) |  |  | ✅ | ✅ | 
|**Structure Management**   |
| Export to html, md[🅿️](./drawio/phase1.png) | ✅ | ✅ | ✅ | ✅ |
| Object Tagging[🅿️](./drawio/phase1.png) |  |  | ✅ | ✅ |
| Element-level export[🖼️](./drawio/export.png)  |  |  | ✅ | ✅ |
| Export to docx, pdf, pptx[🖼️](./drawio/export.png) |  |  | ✅ | ✅ |
| Structure-level tags[🖼️](./drawio/structuretags.png) |  |  | ✅ | ✅ |
| Custom Templates[🖼️](./drawio/exporttemplate.png) |  |  |  | ✅ |
| Dynamic WBS[🅿️](./drawio/phase1.png) |  |  |  | ✅ |
|**Collaboration**   |
| Structure linking[🖼️](./drawio/structurelink.png)  |  |  |  | ✅ |
|**Platform Management &<br> Interoperability**   |
| API Access[🖼️](./drawio/apiaccess.png) |  |  | ✅ | ✅ |

# Non-Functional
## Supply Chain
TBD pending prototype retrospective

## DevOps Runbook
* Day 1
  * Operating Environment Preparation
  * Payment Service Integration
  * Authentication Service Integration
  * Email Service Integration
  * GenAI Service Integration
  * Environment validation and testing
* Day 2
  * Secret rotation
  * Per-account Usage Reports
    * Structures
    * Structure Element Count
    * Owners/Collaborators/Viewers (total unique by period)
    * Summarized by User
      * GiB Used (max by period)
      * GiB Transferred (total by period)
  * Backup instance
  * Restore instance
  * Issue triage

## Other nonfunctional
- Prohibit Embed
- No robots
- Unrestrictive license
- Feature Flagging
- User Behavioral Analytics
- [UAT Data](./phase1UAT.csv)