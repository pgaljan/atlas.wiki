# Features

| Edition[🖼️](./drawio/accountmgr_phase1.png)  | Personal | Educator | Analyst | Business |
| -----: | :-----: | :-----: | :-----: | :-----: |
| Structures[🖼️](./drawio/structureinventory.png) | 5 | 50 | unlimited | unlimited |
| Interactive structure map[🖼️](./drawio/structuremap.png) | ✅ | ✅ | ✅ | ✅ | 
| Rich Text Records[🖼️](./drawio/quill.png)| ✅ | ✅ | ✅ | ✅ |
| Import from Excel[🖼️](./drawio/kickstarter.png)  | ✅ | ✅ | ✅ | ✅ |
| Export to html, md[🖼️](./drawio/structureexport_phase1.png) | ✅ | ✅ | ✅ | ✅ |
| Structure Backup/Restore[🖼️](./drawio/structurebackup.png) |  | ✅ | ✅ | ✅ |
| Record Tagging[🖼️](./drawio/tagging.png) |  |  | ✅ | ✅ |
| Dynamic WBS[🖼️](./drawio/wbs.png) |  |  |  | ✅ |

# Mockup
![mockup](./drawio/phase1.png)

# Functional

- Structure Map
  - Zoom to node on search
  - Filter map by level
  - Toggle WBS numbering
  - Element CRU
    - Create element in map
    - Rename element in map
    - Drag & drop re-parenting
    - Copy Structure Map GUID

- Record CRUD
  - Rich text editor
  - Link support
  - Picture Support
  - Self-hosted images
  - Copy Record GUID
  - Delete Element Action/Modals

- Structure Actions
  - Export 
  - Backup (zip)
  - Restore
  - Append Structure (element level)
    - Import from AtlasKickstarter template
    - Import from Backup

# Non-Functional
## Supply Chain
This is an imagined supply chain to deliver the prototype.  More efficient options may be substituted with functional and license review.

- [Markmap](https://github.com/markmap/markmap)
- [SQLite](https://github.com/sqlite/sqlite) or [Postgres](https://github.com/postgres/postgres) backend
- [Python/Flask](https://github.com/pallets/flask) (or similar) frontend/business logic
- [flagd](https://github.com/open-feature/flagd) (or similar) feature flagging
- Other container/orchestration tools as determined by architecture
- [Quill](https://github.com/slab/quill) [demo](https://cloudmappr.github.io/atlas/quillBusiness.html)

```
const quill = new Quill('#editor', {
modules: {
toolbar: [
[{ header: [1, 2, false] }],
['bold', 'italic'],
[{'list': 'bullet'}],
[{ 'indent': '-1'}, { 'indent': '+1' }],
[ 'link','image'],
['clean']
],
},
placeholder: 'Add a note...',
theme: 'snow',
});
</script>
```

## Runbook
* Deploy to Windows, Mac, Linux, AWS Lightsail
* User CRUD
* Backup instance
* Restore Instance

## Other nonfunctional
- Prohibit Embed
- No robots
- Feature Flagging
- Unrestrictive license
- [UAT Data](./phase1UAT.csv)