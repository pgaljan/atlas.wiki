### Mock Data Set
Mock data for these and a variety of structures are provided in the atlas [kickstarter](./AtlasKickstarter.xlsx)

- **uatDataSet**:  User acceptance data - the platform is expected to calculate the numerically accurate structure for each named dataset, along with an [RFC9562](https://datatracker.ietf.org/doc/html/rfc9562)-compliant **version 4** UUID for each record, populating the results into an appropriate persistent data store to generate backmatter and allow the user to enrich the data.

- **wbs2markmap**: Allows users to create their own numerically accurate structures with guids, customize the base url and iconography.
- **markmap2wbs**:   Converts hash-annotated markmap into a numerically accurate structure with guids.
- **import**: future use for import into the Atlas platform

# Proof of Concept
The [PoC](./sim/zip) is built on, but not dependent on, [Markmap](https://github.com/markmap/markmap) (MIT License), a typescript mindmap renderer leveraging YAML-like markup for structure, resulting in simple. human-readable backmatter.  It is tolerant of raw markdown, with intelligent parsing of headers and bullets while ignoring tables and base text, along with support for CSS.  Support for initial fold status at the node level allows for primitive zoom-to based on search parameters, and it has built in navigation controls, so it's an ideal candidate for initial exploration of the concept. While Markmap does not render unstructured datasets, the backend data can be rendered by alternative renderers.


# Renderer
<html>
<table border="0">
 <tr>
    <td> 
    <img src="./sim/img/image-3.png" alt="markmap frontmatter"> 
    </td>
    <td>
    <img src="./sim/img/image-2.png" alt="markmap backmatter"> 
 </tr>
</table>
</html>

The backend is logically separated from the renderer, maintaining UUIDs and annotated, so markmap can and will co-exist and interoperate with alternative renderers such as [drawio](https://github.com/jgraph/drawio) (Apache License) or [mermaid](https://github.com/mermaid-js/mermaid) (MIT License) to address tree, workflow, state , gantt, network, and C4 diagrams, as well as arbitrary (canvas) structures.