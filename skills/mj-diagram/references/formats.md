# mj-diagram format reference

These are copy-ready templates and notation mappings. Replace the sample content (OrderHub, FinCore, Sales, Finance) with model content. Keep the model IDs on every node and edge.

Sample names in this file are fictional placeholders for illustration only.

## 1. Notation mapping

| Model type | Mermaid | PlantUML | draw.io style hint | BPMN 2.0 | ArchiMate 3.x (`xsi:type`) | C4 |
|---|---|---|---|---|---|---|
| application (APP) | node `["Name<br/>APP-0001"]` | `component` / C4 `System` | `rounded=1` | n/a (use lane or data store annotation) | `ApplicationComponent` | Software System or Container |
| integration (INT) | labelled edge | arrow with label | edge | n/a | `Flow` relationship (or `ApplicationInterface` element if modelled as an interface) | `Rel` |
| capability (CAP) | mindmap node | rectangle | `rounded=1;container=1` for parents | n/a | `Capability` | n/a |
| process (PRC) | `subgraph` | activity diagram | container | `process` / `participant` | `BusinessProcess` | n/a |
| process_step (STP) | node | `:Activity;` | `rounded=1` | `task` / `userTask` / `serviceTask` (only if the evidence says it is manual or system-performed) | `BusinessProcess` or `BusinessFunction` | n/a |
| decision | `{Question?}` | `if (...) then` | `rhombus` | `exclusiveGateway` | `Junction` (or) | n/a |
| actor (ACT) / stakeholder (STK) | node | `actor` / C4 `Person` | `shape=umlActor` | `lane` | `BusinessActor` / `BusinessRole` / `Stakeholder` | `Person` |
| data_object (DAT) | `[(Name)]` | `entity` / class | `shape=cylinder3` for stores | `dataObjectReference` | `DataObject` / `BusinessObject` | n/a |
| technology (TEC) | node | `node` (deployment) | `shape=cube` | n/a | `Node` / `SystemSoftware` | Deployment Node |
| objective (OBJ) | node | note | `shape=ellipse` | n/a | `Goal` / `Outcome` | n/a |
| requirement (REQ) | node | note | `shape=note` | n/a | `Requirement` | n/a |

Relationship mapping to ArchiMate:

| Model relationship | ArchiMate relationship |
|---|---|
| `integrates_with` | `Flow` |
| `realizes` | `Realization` |
| `supports` | `Serving` |
| `flows_to` | `Triggering` |
| `performs` | `Assignment` |
| `reads` / `writes` | `Access` |
| `decomposes` | `Composition` (or `Aggregation` if the evidence implies shared parts) |
| `runs_on` | `Realization` from `SystemSoftware`/`Node` artifact, or `Serving` |
| `constrains` | `Influence` |
| `owns` | `Assignment` |

ArchiMate permits only certain relationships between certain element types. Check the relationship table in the ArchiMate specification, or import the file into an ArchiMate tool and fix any relationship the tool rejects. Report these as unverified until the file has been imported.

## 2. Mermaid (`.mmd`)

```mermaid
---
title: Integration landscape - generated from model.json (AI-assisted, review pending)
---
flowchart LR
  APP_0001["OrderHub<br/>APP-0001"]
  APP_0002["FinCore<br/>APP-0002"]
  APP_0003["CRM (proposed)<br/>APP-0003"]
  APP_0001 -->|"INT-0001 Orders, nightly"| APP_0002
  APP_0002 -.->|"INT-0002 Customer sync (inferred)"| APP_0003
  classDef proposed stroke-dasharray: 5 5
  class APP_0003 proposed
  subgraph Legend
    L1["Solid: documented"]
    L2["Dashed: inferred or proposed"]
  end
```

Swimlane-style process (flowchart with lane subgraphs):

```mermaid
flowchart LR
  subgraph Sales
    STP_0001["Enter order<br/>STP-0001"]
  end
  subgraph Finance
    STP_0003["Approve order<br/>STP-0003"]
  end
  start((Start)) --> STP_0001 --> D1{"Value > 10,000 EUR?<br/>STP-0002"}
  D1 -->|Yes| STP_0003 --> done((End))
  D1 -->|No| done
```

Other Mermaid diagram types:
- `sequenceDiagram` for interactions;
- `erDiagram` or `classDiagram` for data;
- `mindmap` for capability hierarchies;
- `C4Context` and `C4Container` for C4. Mermaid labels its C4 support as experimental, so prefer PlantUML or Structurizr for C4 deliverables.

Rules:
- Node IDs use `_` instead of `-`.
- Put quotes around labels that contain special characters.
- Use `<br/>` for line breaks.

## 3. PlantUML (`.puml`)

C4 System Context using the bundled standard library. It needs no network access.

```plantuml
@startuml
!include <C4/C4_Context>
title System Context - generated from model.json (AI-assisted, review pending)
Person(ACT_0001, "Sales", "ACT-0001")
System(APP_0001, "OrderHub", "APP-0001")
System(APP_0002, "FinCore", "APP-0002")
Rel(ACT_0001, APP_0001, "Enters orders", "REL-0004")
Rel(APP_0001, APP_0002, "Orders, nightly", "INT-0001")
SHOW_LEGEND()
@enduml
```

For C4 containers, use `!include <C4/C4_Container>` with `Container(...)` and `System_Boundary(...)`. For inferred or proposed relationships, append "(proposed)" to the label. Dashed styling through `AddRelTag` depends on the C4-PlantUML version bundled with the user's PlantUML.

UML activity diagram with swimlanes:

```plantuml
@startuml
title Order approval - as-is (AI-assisted, review pending)
|Sales|
start
:Enter order in OrderHub (STP-0001);
if (Value > 10,000 EUR? (STP-0002)) then (yes)
  |Finance|
  :Approve order (STP-0003);
else (no)
endif
stop
@enduml
```

Other UML views:
- `sequence` for interactions;
- `class` for the data model;
- `component` for the application structure;
- `deployment` for TEC and `runs_on`.

## 4. draw.io / diagrams.net (`.drawio`, uncompressed XML)

Wrap each cell in `<object>` so the model ID and evidence travel with the shape. In draw.io they appear under Edit Data.

```xml
<mxfile host="mj-enterprise-dna-ai">
  <diagram id="integration-landscape" name="Integration landscape">
    <mxGraphModel dx="1000" dy="600" grid="1" gridSize="10" guides="1" page="1" pageWidth="1169" pageHeight="827" math="0" shadow="0">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>
        <object id="APP-0001" label="OrderHub" model_id="APP-0001" status="documented" evidence="EV-0001">
          <mxCell style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="1">
            <mxGeometry x="40" y="80" width="160" height="60" as="geometry"/>
          </mxCell>
        </object>
        <object id="APP-0002" label="FinCore" model_id="APP-0002" status="documented" evidence="EV-0001 EV-0004">
          <mxCell style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="1">
            <mxGeometry x="320" y="80" width="160" height="60" as="geometry"/>
          </mxCell>
        </object>
        <object id="INT-0001" label="Orders, nightly" model_id="INT-0001" status="documented" evidence="EV-0001">
          <mxCell style="endArrow=block;html=1;" edge="1" parent="1" source="APP-0001" target="APP-0002">
            <mxGeometry relative="1" as="geometry"/>
          </mxCell>
        </object>
        <object id="APP-0003" label="CRM (proposed)" model_id="APP-0003" status="proposed" evidence="">
          <mxCell style="rounded=1;whiteSpace=wrap;html=1;dashed=1;" vertex="1" parent="1">
            <mxGeometry x="600" y="80" width="160" height="60" as="geometry"/>
          </mxCell>
        </object>
        <object id="INT-0002" label="Customer sync (inferred)" model_id="INT-0002" status="inferred" evidence="EV-0017">
          <mxCell style="endArrow=block;html=1;dashed=1;" edge="1" parent="1" source="APP-0002" target="APP-0003">
            <mxGeometry relative="1" as="geometry"/>
          </mxCell>
        </object>
        <mxCell id="legend" value="Solid = documented; dashed = inferred/proposed. Generated from model.json (AI-assisted, review pending)." style="text;html=1;align=left;" vertex="1" parent="1">
          <mxGeometry x="40" y="200" width="560" height="30" as="geometry"/>
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

Rules:
- Cell IDs are unique, and `0` and `1` are reserved for the root and the default layer.
- Every edge `source` and `target` names an existing vertex ID.
- For a capability map, use parent containers: set `container=1` in the parent's style and give child cells `parent="<parent id>"` with coordinates relative to the parent.
- Swimlanes use `style="swimlane;horizontal=0;"` containers.

## 5. BPMN 2.0 XML (`.bpmn`) with diagram interchange

Most modelers need the `bpmndi` section to display the diagram. Every flow node and sequence flow needs a shape or edge.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bpmn:definitions xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL"
                  xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI"
                  xmlns:dc="http://www.omg.org/spec/DD/20100524/DC"
                  xmlns:di="http://www.omg.org/spec/DD/20100524/DI"
                  id="Definitions_PRC_0001" targetNamespace="urn:mj-enterprise-dna-ai:prc-0001">
  <bpmn:collaboration id="Collaboration_1">
    <bpmn:participant id="Participant_1" name="Order approval (PRC-0001) - AI-assisted, review pending" processRef="PRC_0001"/>
  </bpmn:collaboration>
  <bpmn:process id="PRC_0001" name="Order approval" isExecutable="false">
    <bpmn:documentation>Generated from model.json. Evidence: EV-0019, EV-0020, EV-0021.</bpmn:documentation>
    <bpmn:laneSet id="LaneSet_1">
      <bpmn:lane id="Lane_ACT_0001" name="Sales">
        <bpmn:flowNodeRef>Start_1</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>STP_0001</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>STP_0002</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>End_1</bpmn:flowNodeRef>
      </bpmn:lane>
      <bpmn:lane id="Lane_ACT_0002" name="Finance Manager">
        <bpmn:flowNodeRef>STP_0003</bpmn:flowNodeRef>
      </bpmn:lane>
    </bpmn:laneSet>
    <bpmn:startEvent id="Start_1" name="Order received"/>
    <bpmn:task id="STP_0001" name="Enter order in OrderHub"/>
    <bpmn:exclusiveGateway id="STP_0002" name="Value &gt; 10,000 EUR?"/>
    <bpmn:task id="STP_0003" name="Approve order"/>
    <bpmn:endEvent id="End_1" name="Order released"/>
    <bpmn:sequenceFlow id="Flow_1" sourceRef="Start_1" targetRef="STP_0001"/>
    <bpmn:sequenceFlow id="Flow_2" sourceRef="STP_0001" targetRef="STP_0002"/>
    <bpmn:sequenceFlow id="Flow_3" name="No" sourceRef="STP_0002" targetRef="End_1"/>
    <bpmn:sequenceFlow id="Flow_4" name="Yes" sourceRef="STP_0002" targetRef="STP_0003"/>
    <bpmn:sequenceFlow id="Flow_5" sourceRef="STP_0003" targetRef="End_1"/>
  </bpmn:process>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Collaboration_1">
      <bpmndi:BPMNShape id="Participant_1_di" bpmnElement="Participant_1" isHorizontal="true">
        <dc:Bounds x="100" y="80" width="800" height="360"/>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Lane_ACT_0001_di" bpmnElement="Lane_ACT_0001" isHorizontal="true">
        <dc:Bounds x="130" y="80" width="770" height="180"/>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Lane_ACT_0002_di" bpmnElement="Lane_ACT_0002" isHorizontal="true">
        <dc:Bounds x="130" y="260" width="770" height="180"/>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Start_1_di" bpmnElement="Start_1">
        <dc:Bounds x="180" y="152" width="36" height="36"/>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="STP_0001_di" bpmnElement="STP_0001">
        <dc:Bounds x="260" y="130" width="120" height="80"/>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="STP_0002_di" bpmnElement="STP_0002" isMarkerVisible="true">
        <dc:Bounds x="420" y="145" width="50" height="50"/>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="STP_0003_di" bpmnElement="STP_0003">
        <dc:Bounds x="520" y="310" width="120" height="80"/>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="End_1_di" bpmnElement="End_1">
        <dc:Bounds x="700" y="152" width="36" height="36"/>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="Flow_1_di" bpmnElement="Flow_1">
        <di:waypoint x="216" y="170"/><di:waypoint x="260" y="170"/>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_2_di" bpmnElement="Flow_2">
        <di:waypoint x="380" y="170"/><di:waypoint x="420" y="170"/>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_3_di" bpmnElement="Flow_3">
        <di:waypoint x="470" y="170"/><di:waypoint x="700" y="170"/>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_4_di" bpmnElement="Flow_4">
        <di:waypoint x="445" y="195"/><di:waypoint x="445" y="350"/><di:waypoint x="520" y="350"/>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_5_di" bpmnElement="Flow_5">
        <di:waypoint x="640" y="350"/><di:waypoint x="718" y="350"/><di:waypoint x="718" y="188"/>
      </bpmndi:BPMNEdge>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</bpmn:definitions>
```

Rules:
- IDs must be valid XML NCNames: no leading digit, no spaces. Use `_` instead of `-`.
- Use `task` unless the evidence states that a step is manual (`manualTask`), human (`userTask`) or automated (`serviceTask`).
- Set `isExecutable="false"`. This is a documentation model, not an executable process.
- Escape `>` as `&gt;` and `&` as `&amp;` in names.

## 6. ArchiMate Open Group Exchange Format (`.archimate.xml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<model xmlns="http://www.opengroup.org/xsd/archimate/3.0/"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       identifier="id-mjdna-model">
  <name xml:lang="en">Application landscape (AI-assisted, review pending)</name>
  <elements>
    <element identifier="id-APP-0001" xsi:type="ApplicationComponent">
      <name xml:lang="en">OrderHub</name>
      <documentation xml:lang="en">Model ID APP-0001; status documented; evidence EV-0001</documentation>
    </element>
    <element identifier="id-APP-0002" xsi:type="ApplicationComponent">
      <name xml:lang="en">FinCore</name>
      <documentation xml:lang="en">Model ID APP-0002; status documented; evidence EV-0001, EV-0004</documentation>
    </element>
    <element identifier="id-CAP-0004" xsi:type="Capability">
      <name xml:lang="en">Order Capture</name>
      <documentation xml:lang="en">Model ID CAP-0004; status documented; evidence EV-0003</documentation>
    </element>
  </elements>
  <relationships>
    <relationship identifier="id-INT-0001" source="id-APP-0001" target="id-APP-0002" xsi:type="Flow">
      <name xml:lang="en">Orders, nightly (INT-0001)</name>
    </relationship>
    <relationship identifier="id-REL-0002" source="id-APP-0001" target="id-CAP-0004" xsi:type="Realization"/>
  </relationships>
  <views>
    <diagrams>
      <view identifier="id-view-landscape" xsi:type="Diagram">
        <name xml:lang="en">Application landscape</name>
        <node identifier="id-n-APP-0001" elementRef="id-APP-0001" xsi:type="Element" x="40" y="160" w="160" h="60"/>
        <node identifier="id-n-APP-0002" elementRef="id-APP-0002" xsi:type="Element" x="320" y="160" w="160" h="60"/>
        <node identifier="id-n-CAP-0004" elementRef="id-CAP-0004" xsi:type="Element" x="40" y="40" w="160" h="60"/>
        <connection identifier="id-c-INT-0001" relationshipRef="id-INT-0001" xsi:type="Relationship" source="id-n-APP-0001" target="id-n-APP-0002"/>
        <connection identifier="id-c-REL-0002" relationshipRef="id-REL-0002" xsi:type="Relationship" source="id-n-APP-0001" target="id-n-CAP-0004"/>
      </view>
    </diagrams>
  </views>
</model>
```

Rules:
- Identifiers must be valid `xs:ID` values: start with a letter and contain no spaces.
- Keep the child element order: `name`, `documentation`, `elements`, `relationships`, `views`.
- The exchange format does not mark proposed items visually. Put the status in the `documentation`, and optionally add "(proposed)" to the name.

## 7. Structurizr DSL (`.dsl`), for C4

```
workspace "Integration landscape" "Generated from model.json (AI-assisted, review pending)" {
    model {
        sales = person "Sales" "ACT-0001"
        orderhub = softwareSystem "OrderHub" "APP-0001"
        fincore = softwareSystem "FinCore" "APP-0002"
        sales -> orderhub "Enters orders (REL-0004)"
        orderhub -> fincore "Orders, nightly (INT-0001)"
    }
    views {
        systemLandscape "landscape" {
            include *
            autoLayout lr
        }
    }
}
```

## 8. Microsoft Visio

There is no native `.vsdx` writer in this skill. The routes below are offered to the user as **unverified** options:

1. Generate a `.drawio` file, open it in draw.io (desktop or web), and use its VSDX export. Check the shapes, labels, connectors and data in Visio yourself.
2. Render SVG from Mermaid, PlantUML or draw.io with your own tooling, insert the SVG into Visio, and convert it to shapes if your Visio edition supports this. The model IDs survive only as label text.

Always tell the user which route was used and that fidelity was not verified by this project.
