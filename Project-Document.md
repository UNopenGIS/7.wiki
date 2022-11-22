# Background
## Who we are and what are our challenges
**Sharing authoritative and reliable geospatial information** has been an important issue for decades or nearly a century inside and outside the United Nations. [[United Nations Geospatial]] has been collaborating with country-led projects like [[International Map of the World]] ([[IMW]]) project and [[Global Mapping]] ([[GM]]) project in spite of technological challenges regarding possible [[political concerns]] involved. 

**Vector Tile (VT) technology** is a key technology for [[Smart Maps]] that enables **full data ownership and control** by data providers with reasonable cost-sharing arrangements, which is a technological solution reducing possible political concerns. **[[United Nations Vector Tile Toolkit]] ([[UNVT]])** was established in 2018 as a successor of the [[GM]] project with an **unchanging ideal of sharing authoritative and reliable geospatial information** for [[Sustainable Development]], and with a new important objective to meet the requirements of [[UN operations]]. 

[[DWG7]] is a [[UN Open GIS Initiative]] [[Domain Working Group]] built on top of the [[UNVT]] project and is going beyond. Participated by partners from not only Member State governments and International Organizations but also the private sector and academia, Domain Working Group ([[DWG]]) 7 is **building a global community of engineers and operators who are keeping web maps open and diverse**. [[DWG7]] is contributing to **informed decision making** by providing **fast and smart maps** based on **modern web technologies**. 

## [[UN Open GIS Strategy Manifesto]]
_This part is an excerpt from the [[UN Open GIS Initiative]] document._

The [[UN Open GIS Initiative]] is to identify and develop an Open Source GIS bundle that **meets the requirement of UN operations**, taking full advantage of the expertise of mission partners ([[Member States]], technology contributing countries, [[international organizations]], academia, NGO's, and the private sector).

The strategic approach shall be developed with best and shared principles, standards, and ownership, in a prioritized manner that addresses capability gaps and needs without duplicating the efforts of other [[Member States]] or entities. The [[UN Open GIS Initiative]] strategy shall collaboratively and cooperatively develop, validate, assess, migrate, and implement sound technical capabilities with all the appropriate [[documentation]] and [[training]] that in the end provides a **united effort to improve the effectiveness and efficiency of utilizing [[Open Source]] [[GIS]] around the world**.

## UN Open GIS Membership
_This part is an excerpt from the [[UN Open GIS Initiative]] [[ToR]] (updated 29 June 2018)._

<dl>
<dt>Contributor</dt>
<dd>any [[Member State]] or organization who agrees with the strategy manifesto of the [[UN Open GIS Initiative]] and actively contributes to the [[UN Open GIS Initiative]] in terms of financial, materials, solutions, technologies, and/or human resources. The contributor membership shall be decided by the [[Strategic Board]].</dd>
<dt>Observer</dt>
<dd>any [[Member State]] or organization who agrees with the strategy manifesto of the [[UN Open GIS Initiative]] and participates in the [[UN Open GIS Initiative]] actively. The observer membership shall be granted by the [[Strategic Board]].</dd>
</dl>

# [[DWG7]] Structure
## Mission
Build a global [[community]] of [[engineers]] and [[operators]] who are keeping [[web maps]] [[open]] and [[diverse]].

## DWG Leads
- [[Hidenori]] Fujimura [@hfu](https://github.com/hfu) ([[Geospatial Information Authority of Japan]] - [[GSI]])
- [[Diego]] Gonzalez Ferreiro [@diegonfer](https://github.com/diegonfer) ([[United Nations Global Service Centre]] - [[UNGSC]])

## Objective owners
- [[Taro]]
- [[Hidenori]]
- [[Taichi]]
- [[Santosh]]
- [[Takayuki]]

## Reporting
[[DWG7]] shall be reporting to the [[Co-Chairs]] and the [[Strategic Board]] of the [[UN Open GIS Initiative]]. In practice, [[DWG7]] is reporting to the [[UN Open GIS Initiative]] through [[monthly meetings]]. 

## How we operate
We consider [[DWG7]] as a [[community]] and take a federated approach; participants bring their high-level objectives with clearly defined owners and success criteria to get all the [[DWG]] members on the same page. Participants will get opportunities to share their progress within [[DWG]] and also to the [[UN Open GIS Initiative]] through its [[monthly meetings]].

## Community promises
1. We treat people as equals. Everyone is welcome.
1. We prefer open collaboration.
1. Contributions are esteemed by their merit.
1. We respect [[data producers]].
1. We criticize ideas, not people.
1. We believe in [[fail forward]] to learn and improve.

### Ground rules as a part of community promises
1. We move by [[empathy]] and [[trust]], not by requests.
1. It is OK to use a local language. It is nice to use a common language. 

## Community value statement
We support participants: 

1. to design, produce, style, host, and optimize [[vector tiles]].
1. to cope with [[resource-limited environments]].
1. to learn about [[use cases]].
1. to have fun. 
1. to introduce new ideas.
1. to help each other.
1. to handle images, raster data ([[terrain tiles]]), [[point clouds]], and [[3D city models]], too.

# Objectives

![Objectives](https://user-images.githubusercontent.com/18297/197392454-77fcafa6-8251-40e8-9478-a374f1b03183.jpg)

## Objective 1: UN operation
<dl>
<dt>short description<dt>
<dd>Operationalize [[vector tiles]] in the UN</dd>
<dt>overview</dt>
<dd>
We introduce an effective and efficient geospatial data dissemination mechanism for the [[UN field missions]] and the [[UN Secretariat]]. It will be cost-saving for [[the Organization]]. 
</dd>
<dt>key initiatives</dt>
<dd>
<ul>
<li>[[Vector tile]] production from both UN and [[OpenStreetMap]] data (concordant with the [[UniteMap]].)</li>
<li>Hosting [[vector tiles]] for open-source map libraries (such as [[MapLibre GL JS]]) and [[ArcGIS]] Geoportal.</li>
<li>Develop elevation RGB raster tile ([[Terrain Tiles]]) from existing [[DEM]] and contour lines for 3D terrain maps.</li>
<li>Continuous improvement of the data structure and map style for better operations.</li>
</ul>
</dd>
<dt>key performance indicators</dt>
<dd>
<ol>
<li>Regular update of the [[vector tiles]]
<dl>
<dt>current</dt>
<dd>daily for mission areas, twice a week for other areas</dd>
<dt>target</dt>
<dd>keep regular updates</dd>
</dl>
</li>
</ol>
</dd>
<dt>owner</dt>
<dd>[[Taro]]</dd>
<dt>participants</dt>
<dd>
<ul>
<li>[[United Nations Geospatial Information Section]] ([[UNGIS]])</li>
<li>[[United Nations Global Service Centre]] ([[UNGSC]])</li>
</ul>
</dd>
</dl>

## Objective 2: [[GSI]] operation
<dl>
<dt>short description<dt>
<dd>Operationalize GSI vector tiles in distributed hosting environments</dd>
<dt>overview</dt>
<dd>
We scale out map applications by promoting vector tile hosting by different parties including private enterprises. 
</dd>
<dt>key initiatives</dt>
<dd>
<ul>
<li>Officially release [[GSI topographic vector tiles]]</li>
<li>Promote tools to replicate and host [[GSI topographic vector tiles]]</li>
<li>Promote distributed use of [[GSI topographic vector tiles]]</li>
<li>Promote value-added applications of [[GSI topographic vector tiles]]</li>
</ul>
</dd>
<dt>key performance indicators</dt>
<dd>
<ol>
<li>
Number of tiles monthly sent from [[GSI]] server [tiles/month]
<dl>
<dt>current</dt>
<dd>6 billion tiles/month</dd>
<dt>target</dt>
<dd>0% increase from 6 billion tiles/month in 2023-10</dd>
</dl>
</li>
<li>
Number of operators hosting [[GSI topographic vector tiles]]
<dl>
<dt>target</dt>
<dd>+3 in 2023-10</dd>
</dl>
</li>
<ol>
</dd>
<dt>owner</dt>
<dd>[[Hidenori]]</dd>
<dt>participants</dt>
<dd>
<ul>
<li>[[Geospatial Information Authority of Japan]]</li>
</ul>
</dd>
</dl>

## Objective 3: [[UNVT Portable]]
<dl>
<dt>short description<dt>
<dd>Introduce [[UNVT Portable]] in [[local governments]]</dd>
<dt>overview</dt>
<dd>
We equip [[local governments]] with modern and portable [[web map]] services. We promote [[informed decision making]] by [[local governments]], [[residents]], and [[volunteers]] especially in [[disaster response]].
</dd>
<dt>key initiatives</dt>
<dd>
<ul>
<li>Support [[local governments]] introducing [[UNVT Portable]].</li>
<li>Promote [[UNVT Portable]] by joining [[hackathons]] in the context of public use of [[ICT]].</li>
</ul>
</dd>
<dt>key performance indicators</dt>
<dd>
<ol>
<li>Number of [[local governments]] we approached</li>
<li>Number of [[hackathons]] we participated</li>
</ol>
</dd>
<dt>owner</dt>
<dd>[[Taichi]]</dd>
<dt>participants</dt>
<dd>
<ul>
<li>[[Aoyama Gakuin University]]</li>
<li>[[CrisisMappers Japan]]/[[DRONEBIRD]]/[[JapanFlyingLabs, NPO]]</li>
<li>[[Tokyo Cartographic]]</li>
<li>[[Geospatial Information Authority of Japan]]</li>
</ul>
</dd>
</dl>

## [Objective 4](https://github.com/unopengis/74): [[Smart Campus]]
<dl>
<dt>short description<dt>
<dd>Demonstrate a distributed map hosting environment for equitable [[Smart Campus]] solutions</dd>
<dt>overview</dt>
<dd>
We support educational campuses and potentially other premises through equitable smart solutions. We provide a schematic and efficient geospatial data solution ([[Campus Layers]]) to various educational campuses and integrate it with [[dashboard]] feature, [[routing]] feature, and 3D capabilities.
</dd>
<dt>key initiatives</dt>
<dd>
</dd>
<dt>key performance indicators</dt>
<dd></dd>
<dt>owner</dt>
<dd>[[Santosh]]</dd>
<dt>participants</dt>
<dd>
<ul>
<li>[[Nascent Infotechnologies Pvt. Ltd.]] - [[Santosh]]</li>
<li>[[Aoyama Gakuin University]] - [[Taichi]]</li>
<li>[[Geospatial Information Authority of Japan]] - [[Hidenori]]</li>
</ul>
</dd>
</dl>

## Objective 5: [[3D Spatial ID]]
<dl>
<dt>short description<dt>
<dd>Develop and facilitate 3D geospatial data free flow by extending vector tiles for 3D applications</dd>
<dt>overview</dt>
<dd>We provide a [[3D spatial object model]] for [[3D Spatial ID]]s. It will be available at https://github.com/spatial-id with related libraries and applications. Typical use cases include UAV flight planning and underground utility management.</dd>
<dt>key initiatives</dt>
<dd>
<ul>
<li>Provide [[3D spatial object model]] implementation at https://github.com/spatial-id.</li>
<li>Promote applications of [[3D Spatial ID]]s.</li>
<li>Ideate the use of [[3D Spatial ID]]s in the context of the [[UN Open GIS Initiative]].</li>
<li>Explore different [[3D Spatial ID]] 'content-type' such as [[3D Tiles]] and [[COPC]].</li>
</ul>
</dd>
<dt>key performance indicators</dt>
<dd>
<ol>
<li>
Number of software implementations at https://github.com/spatial-id.
<dl>
<dt>target</dt>
<dd>3 in 2023-10</dd>
</dl>
</li>
<li>
Number of [[3D Spatial ID]] applications we coordinated.
<dl>
<dt>target</dt>
<dd>5 in 2023-10</dd>
</dl>
</li>
</ol>
</dd>
<dt>owner</dt>
<dd>[[Takayuki]]</dd>
<dt>participants</dt>
<dd>
<ul>
<li>[[Geolonia]]</li>
<li>[[Geospatial Information Authority of Japan]]</li>
</ul>
</dd>
</dl>

## Objective 6: Sensor data integration
### short description
Integrate sensor data
### overview
TBD
### key initiatives
TBD
### key performance indicators
TBD
### owner
[[Hidenori]]
### participants
TBD

## Objective 7: Core
### short description
Support all other objectives through understanding and utilizing the OSS and Open Data that is essential to Smart Maps.
### overview
We understand and contribute to a number of OSS and Open Data that are essential to Smart Maps. We will research and prepare OSS and Open Data for other objectives to take advantage of. These OSS and Open Data may be held by several disparate organizations or individuals, but we understand and coordinate their interests. Depending on the situation, we may develop new OSS ourselves.
### key initiatives
- **Understand** and **document** how important each OSS and Open Data is to Smart Maps, including how to utilize it
- **Package** OSS and Open Data for ready-to-use
- **Contribute** to relevant OSS and Open Data
### key performance indicators
- Number of OSS and Open Data we utilized
- Number of OSS and Open Data we contributed
### owner
- Taro Matsuzawa (@smellman)
### participants
- Yui Matsumura (@yuiseki)
- Taro Ubukawa (@ubukawa)
- Hidenori Fujimura (@hfu)

## Objective n: TODO TEMPLATE
### short description

### overview

### key initiatives

### key performance indicators

### owner

### participants

# [[Related GitHub organizations]]
# [[References]]
# [[ChangeLog]]
