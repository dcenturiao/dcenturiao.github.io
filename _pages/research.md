---
layout: page
permalink: /research/
title: Publications
description: 
nav: true
nav_order: 2
---

<style>
/* Research sections */
.home-research {
  margin-top: 1.25rem;
}

.home-research-category {
  font-size: 1.2rem;
  font-weight: 500;
  margin-top: 1.8rem;
  margin-bottom: 1rem;
}

/* Individual papers - no separators */
.home-paper {
  margin-bottom: 1.6rem;
  padding: 0;
  border: none;
}

.home-paper-title {
  font-size: 1.02rem;
  font-weight: 600;
  line-height: 1.5;
  margin-bottom: 0.2rem;
}

.home-paper-authors {
  font-size: 0.92rem;
  line-height: 1.5;
  margin-bottom: 0.55rem;
}

.home-paper-status {
  color: var(--global-text-color-light, #777);
  font-style: italic;
}

/* Buttons on the same line */
.home-paper-actions {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.6rem;
}

.home-abstract {
  display: contents;
}

/* Abstract and PDF/Published Paper buttons */
.home-abstract summary,
.home-paper-pdf {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.45rem;
  padding: 0.3rem 0.75rem;
  border: 1px solid var(--global-text-color, #555);
  border-radius: 3px;
  background: transparent;
  color: var(--global-text-color, #333);
  font-size: 0.8rem;
  font-weight: 500;
  line-height: 1.4;
  cursor: pointer;
  text-decoration: none !important;
  transition: all 0.2s ease;
}

/* Hide default arrow */
.home-abstract summary {
  list-style: none;
}

.home-abstract summary::-webkit-details-marker {
  display: none;
}

/* Add custom dropdown arrow */
.home-abstract summary::after {
  content: "▼";
  font-size: 0.6rem;
  margin-left: 0.2rem;
  transition: transform 0.2s ease;
}

.home-abstract[open] summary::after {
  transform: rotate(180deg);
}

/* Hover effect */
.home-abstract summary:hover,
.home-paper-pdf:hover {
  color: var(--global-theme-color, #007bff);
  border-color: var(--global-theme-color, #007bff);
}

/* Expanded abstract */
.home-abstract-text {
  flex-basis: 100%;
  width: 100%;
  padding: 0.8rem 0 0.3rem;
  font-size: 0.92rem;
  line-height: 1.7;
  text-align: justify;
}
</style>

Here you can find the most recent list of my peer reviewed publications. For a complete list of my citations you can check my <a href='https://scholar.google.com/citations?user=g-H-RbMAAAAJ&hl=en'>Google Scholar</a> profile.

## In press and R&R

<!-- PAPER 1 -->
  <div class="home-paper">
    <div class="home-paper-title">
      When Is a Commute "Reverse"? Network Centrality and the Geography of Urban Labor Markets
    </div>
    <div class="home-paper-authors">
      With Eli Kochersperger.
      <span class="home-paper-status">Under review.</span>
    </div>
    <div class="home-paper-actions">
      <details class="home-abstract">
        <summary>Abstract</summary>
        <div class="home-abstract-text">
          Reverse commuting has a familiar monocentric meaning: travel from a central res-
          idential area toward suburban employment. Yet an origin–destination matrix does
          not identify a commute as reverse without first specifying the metropolitan hierarchy
          relative to which its direction is judged. We develop a network-based measure that
          uses the stationary structure of the full tract-to-tract commuting system to identify
          counter-directional flows. Under a conventional near-monocentric configuration with
          predominantly inward commuting, the measure recovers the familiar classification of
          outward trips as reverse. In polycentric systems, the same rule remains operational
          without requiring a unique CBD or a predetermined core–periphery boundary. Applying 
          the method to U.S. Census LODES data, we show that network, distance-based,
          and local inflow–outflow classifications imply substantially different levels and geographies 
          of reverse commuting across metropolitan areas. These differences demonstrate
          that empirical conclusions about commute direction depend materially on the urban
          hierarchy embedded in the measurement rule.
        </div>
      </details>
      <a class="home-paper-pdf"
         href="https://dcenturiao.github.io/research-papers/reverse-commute/paper.pdf"
         target="_blank" rel="noopener noreferrer">
        <i class="far fa-file-pdf"></i> Draft PDF
      </a>
      <span class="home-paper-status">Revise and Resubmit Urban Studies</span>
    </div>
  </div>

<!-- PAPER 1 -->
<div class="home-paper">
  <div class="home-paper-title">
    Traffic Safety Externalities of Urban Construction: Evidence from New York City
  </div>
  <div class="home-paper-authors">
    With Brad Humphreys and Heather Stephens.
    <span class="home-paper-status">Working paper.</span>
  </div>
  <div class="home-paper-actions">
    <details class="home-abstract">
      <summary>Abstract</summary>
      <div class="home-abstract-text">
        Urban development and redevelopment, through building construction, demolition,
        and renovation, are essential to accommodate urban growth and modernize
        infrastructure. However, these processes can generate unintended externalities,
        including increased traffic collisions, injuries, and fatalities. This study examines
        the impact of urban development, measured through construction permit activity, on
        vehicle collisions in New York City (NYC) from 2013 to 2018. Using data at the census
        block level, we find that construction sites are associated with a 2% increase in the
        number of collisions, an 11% increase in injuries, and a 10% increase in fatalities.
        Cyclists and pedestrians are particularly vulnerable. Heterogeneous effects reveal
        that new construction and building demolition represent the most disruptive events.
        High concentrations of construction sites also amplify risks. The estimated marginal
        costs of these construction-related traffic disruptions range from $1,215 to $6,471 per
        NYC resident. These findings emphasize the need for optimized construction permit
        management and targeted urban planning to mitigate the social costs associated with
        urban growth.
      </div>
    </details>

    <!-- DRAFT PDF - Uncomment when ready
    <a class="home-paper-pdf"
       href="INSERT_PDF_URL"
       target="_blank" rel="noopener noreferrer">
      <i class="far fa-file-pdf"></i> Draft PDF
    </a>
    -->

    <span class="home-paper-status">Revise and Resubmit Journal of Regional Science</span>
  </div>
</div>

<!-- PAPER 2 -->
<div class="home-paper">
  <div class="home-paper-title">
    Federal Research Grants and Regional Economic Impact: Evidence from West Virginia University
  </div>
  <div class="home-paper-authors">
    With Heather Stephens.
    <span class="home-paper-status">Working paper.</span>
  </div>
  <div class="home-paper-actions">
    <details class="home-abstract">
      <summary>Abstract</summary>
      <div class="home-abstract-text">
        This study estimates the economic impact of federal research grant funding at West Virginia University
in 2023 using a multiregional input-output model for all 55 West Virginia counties. Excluding facilities
and administrative costs, West Virginia University received $148 million in federal research funding.
According to our estimates, the expenditure of these funds supported approximately 3,171 jobs, $92.1
million in labor income, $250.2 million in statewide gross output, $139.4 million in gross domestic product
(GDP), and $32.5 million in tax revenues. Indirect and induced effects accounted for a substantial share
of the total economic impact. Although most impacts were concentrated in counties hosting WVU
campuses, approximately 2.7% of labor income and 3.7% of gross output accrued to other West Virginia
counties.
      </div>
    </details>

    <!-- DRAFT PDF - Uncomment when ready
    <a class="home-paper-pdf"
       href="INSERT_PDF_URL"
       target="_blank" rel="noopener noreferrer">
      <i class="far fa-file-pdf"></i> Draft PDF
    </a>
    -->

    <span class="home-paper-status">Forthcoming Journal of Regional Analysis and Policy</span>
  </div>
</div>

## Published Research

<!-- PUBLISHED PAPER 1 -->
<div class="home-paper">
  <div class="home-paper-title">
    <strong>
      Assessing the Local Cost of Urban Climate Resilience:
      An Analysis of the NYC Financial District and Seaport
      Climate Resilience (FiDi) Master Plan
    </strong>
  </div>

  <div class="home-paper-authors">
    With Caroline Welter.
    <span class="home-paper-status">2025.</span>
  </div>

  <div class="home-paper-authors">
    <em>Papers in Regional Science</em>, 104(5), 100110.
  </div>

  <div class="home-paper-actions">
    <details class="home-abstract">
      <summary>Abstract</summary>
      <div class="home-abstract-text">
        This study assesses the economic, environmental, and fiscal
        implications of New York City's Financial District and Seaport
        Climate Resilience Master Plan, a proposed investment of
        $5–7 billion over 10–15 years. We combine multi-regional
        input-output modeling with an S-curve framework to simulate
        expenditure timing, economic interactions across New York
        City, and regional spillover effects. The findings suggest
        that the project could generate substantial net economic
        benefits, although environmental impacts may be concentrated
        during particular construction phases. The analysis also
        highlights the importance of intergovernmental coordination
        and offers a framework for evaluating large-scale climate
        adaptation investments before implementation.
      </div>
    </details>

    <a class="home-paper-pdf"
       href="https://doi.org/10.1016/j.pirs.2025.100110"
       target="_blank" rel="noopener noreferrer">
      <i class="fas fa-external-link-alt"></i> Published Paper
    </a>
  </div>
</div>


<!-- PUBLISHED PAPER 2 -->
<div class="home-paper">
  <div class="home-paper-title">
    <strong>
      Regional Economic Impacts of COVID-19 Lockdowns and
      Mitigation Effects of Stimulus Checks and Unemployment Insurance
    </strong>
  </div>

  <div class="home-paper-authors">
    With Caroline Welter, Amir Ferreira Neto, and Fernando Perobelli.
    <span class="home-paper-status">2025.</span>
  </div>

  <div class="home-paper-authors">
    <em>Economic Analysis and Policy</em>.
  </div>

  <div class="home-paper-actions">
    <details class="home-abstract">
      <summary>Abstract</summary>
      <div class="home-abstract-text">
        This paper develops a framework for estimating the regional
        economic consequences of major disruptions using publicly
        available information. Applying a partial hypothetical
        input-output extraction approach with higher-frequency data,
        we simulate changes in value added and employment in
        Southwest Florida during the COVID-19 pandemic. The results
        reveal a substantial contraction in the second quarter of
        2020, followed by a pronounced recovery in the third quarter
        and a smaller decline in the fourth. Stimulus payments and
        unemployment insurance helped mitigate economic losses but
        did not fully reverse the downturn. Household spending
        behavior, savings decisions, and supply constraints limited
        the effectiveness of income support. The framework provides
        a tool for assessing regional crisis-response policies.
      </div>
    </details>

    <a class="home-paper-pdf"
       href="https://doi.org/10.1016/j.eap.2025.08.029"
       target="_blank" rel="noopener noreferrer">
      <i class="fas fa-external-link-alt"></i> Published Paper
    </a>
  </div>
</div>


<!-- PUBLISHED PAPER 3 -->
<div class="home-paper">
  <div class="home-paper-title">
    <strong>
      Land Use and Regulating Ecosystem Services Scenarios for
      the Brazilian Pantanal and Its Surroundings Under Different
      Storylines of Future Regional Development
    </strong>
  </div>

  <div class="home-paper-authors">
    With coauthors.
    <span class="home-paper-status">2025.</span>
  </div>

  <div class="home-paper-authors">
    <em>Conservation Science and Practice</em>, e70012.
  </div>

  <div class="home-paper-actions">
    <details class="home-abstract">
      <summary>Abstract</summary>
      <div class="home-abstract-text">
        This study uses process-based modeling to explore how
        alternative development pathways could affect land use
        and ecosystem services in the Brazilian Pantanal and
        surrounding highlands by 2050. The simulations examine
        soil erosion, sediment production, nutrient retention,
        water quality, and carbon storage. Compared with a
        business-as-usual scenario, a sustainability-oriented
        pathway could reduce soil losses and sediment yield by
        approximately 45%, improve nutrient retention by 2%,
        and increase above-ground carbon storage by 7%.
        Conversely, accelerated human-driven land-use changes
        could increase soil loss by 8% and sediment yield by
        11%, while reducing nutrient retention and carbon
        storage. These findings demonstrate how alternative
        development strategies can influence the long-term
        provision of ecosystem services.
      </div>
    </details>

    <a class="home-paper-pdf"
       href="https://doi.org/10.1111/csp2.70012"
       target="_blank" rel="noopener noreferrer">
      <i class="fas fa-external-link-alt"></i> Published Paper
    </a>
  </div>
</div>


<!-- PUBLISHED PAPER 4 -->
<div class="home-paper">
  <div class="home-paper-title">
    <strong>
      Impacts of Road Transport Infrastructure Investments
      on the Latin American Integration Route
    </strong>
  </div>

  <div class="home-paper-authors">
    With Mateus Boldrine Abrita, Angelo Rondina Neto,
    Ana Paula Camilo, Rafaella Stradiotto Vignandi,
    Guilherme Espíndola Junior, Vanessa Weber,
    Nelagley Marques, and Ruberval Franco Maciel.
    <span class="home-paper-status">2024.</span>
  </div>

  <div class="home-paper-authors">
    <em>Regional Science Policy &amp; Practice</em>,
    16(8), 100061.
  </div>

  <div class="home-paper-actions">
    <details class="home-abstract">
      <summary>Abstract</summary>
      <div class="home-abstract-text">
        This paper evaluates the short-term economic consequences
        of road infrastructure investments associated with the
        Latin American Integration Route in Mato Grosso do Sul,
        Brazil. Using structural impact analysis and three
        alternative investment scenarios, we estimate the effects
        on regional GDP, productive sectors, and municipalities.
        The simulations suggest that these investments can
        stimulate economic activity, although the benefits differ
        substantially across sectors and locations, with Campo
        Grande emerging as an important beneficiary. Transport
        infrastructure spending also exhibits relatively limited
        geographic dispersion compared with other investments.
        Methodologically, the study incorporates S-curve investment
        scheduling and spatial location quotients to estimate
        project expenditure patterns and distribute their impacts
        geographically, supporting more spatially informed
        public investment planning.
      </div>
    </details>

    <a class="home-paper-pdf"
       href="https://doi.org/10.1016/j.rspp.2024.100061"
       target="_blank" rel="noopener noreferrer">
      <i class="fas fa-external-link-alt"></i> Published Paper
    </a>
  </div>
</div>


<!-- PUBLISHED PAPER 5 -->
<div class="home-paper">
  <div class="home-paper-title">
    <strong>
      Dynamics of Local Productive Arrangements in the
      Municipalities of Mato Grosso do Sul Considering
      the Transformations of the Bioceanic Corridor
    </strong>
  </div>

  <div class="home-paper-authors">
    With Mateus Boldrine Abrita, Rafaella Stradiotto Vignandi,
    Angelo Rondina Neto, Ana Paula Camilo Pereira,
    Guilherme Espíndola Junior, Nelagley Marques,
    Vanessa Aparecida de Moraes Weber, and Ruberval Franco Maciel.
    <span class="home-paper-status">2023.</span>
  </div>

  <div class="home-paper-authors">
    <em>PLOS ONE</em>, 18(4), e0284023.
  </div>

  <div class="home-paper-actions">
    <details class="home-abstract">
      <summary>Abstract</summary>
      <div class="home-abstract-text">
        This paper examines how the emerging Bioceanic Corridor
        may influence local productive arrangements in Mato Grosso
        do Sul, Brazil. The corridor is designed to improve
        transportation links between the region and ports in
        northern Chile, potentially shortening trade routes
        between South America and Asia. Using spatial econometric
        methods, the study identifies patterns of productive
        specialization and analyzes the regional economic
        opportunities associated with the new logistics network.
        The findings indicate that the corridor could support
        economic development and competitiveness. However,
        realizing these benefits requires coordinated public
        policies and effective regional integration. Without
        appropriate planning, the corridor may reinforce
        existing geographic inequalities rather than promote
        broadly distributed development.
      </div>
    </details>

    <a class="home-paper-pdf"
       href="https://doi.org/10.1371/journal.pone.0284023"
       target="_blank" rel="noopener noreferrer">
      <i class="fas fa-external-link-alt"></i> Published Paper
    </a>
  </div>
</div>


<!-- PUBLISHED PAPER 6 -->
<div class="home-paper">
  <div class="home-paper-title">
    <strong>
      Identification and Analysis of the Evolution
      of Local Productive Arrangements
    </strong>
  </div>

  <div class="home-paper-authors">
    With Caroline Welter and Luiz Cypriano.
    <span class="home-paper-status">2021.</span>
  </div>

  <div class="home-paper-authors">
    <em>Journal of Regional Analysis &amp; Policy</em>,
    51(2), 49–66.
  </div>

  <div class="home-paper-actions">
    <details class="home-abstract">
      <summary>Abstract</summary>
      <div class="home-abstract-text">
        This study identifies and examines changes in local
        productive arrangements across the extractive and
        manufacturing industries of Paraná, Brazil, between
        2006 and 2016. The empirical strategy combines a
        normalized concentration index with exploratory spatial
        data analysis, including global and local Moran's I
        statistics. The analysis identifies 57 industrial
        productive arrangements spanning 23 economic sectors,
        particularly concentrated in the Curitiba Metropolitan
        Region and North Central Paraná. The results indicate
        continued consolidation and development of these
        industrial clusters over the period, especially around
        Curitiba and Londrina. Prominent sectors include food
        and beverages, textiles and clothing, wood and furniture,
        machinery and equipment, rubber, and plastics.
      </div>
    </details>

    <a class="home-paper-pdf"
       href="https://jrap.scholasticahq.com/article/27454-identification-and-analysis-of-the-evolution-of-local-productive-arrangements"
       target="_blank" rel="noopener noreferrer">
      <i class="fas fa-external-link-alt"></i> Published Paper
    </a>
  </div>
</div>


<details>
  <summary><strong>Pre-Doctoral Peer Reviewed Publications: click to view full list</strong></summary>

{% bibliography
   --file papers
   --query @*[language=pt]
   --group_by year
   --group_order descending
   --details false
   --template bib_compact
%}

</details>

<br><br>   <!-- adds empty vertical space -->

## Policy Briefs and Reports

<!-- POLICY BRIEF 1 -->
<div class="home-paper">
  <div class="home-paper-title">
    <strong>
      The Impact of West Virginia University Federal Research
      Grant Funding on the State's Economy
    </strong>
  </div>

  <div class="home-paper-authors">
    With Heather Stephens.
    <span class="home-paper-status">2025.</span>
  </div>

  <div class="home-paper-authors">
    <em>Regional Research Institute</em>,
    West Virginia University.
  </div>

  <div class="home-paper-actions">

    <details class="home-abstract">
      <summary>Abstract</summary>
      <div class="home-abstract-text">
        This report evaluates the economic impact of federal
        research funding received by West Virginia University's
        four campuses. In 2023, WVU received $148 million in
        federal research grants, excluding facilities and
        administrative costs. These expenditures generated
        approximately $250.2 million in gross economic output,
        $139.4 million in GDP, $92.1 million in labor income,
        and supported approximately 3,171 jobs across the state.
        The analysis uses a multi-regional input-output model
        to capture direct, indirect, and induced effects,
        including economic activity extending beyond counties
        hosting WVU campuses. Every dollar of federal research
        spending generated approximately $1.69 in gross output
        and $0.62 in labor income. The findings highlight the
        contribution of university research funding to economic
        activity and regional development in West Virginia.
      </div>
    </details>

    <a class="home-paper-pdf"
       href="https://researchrepository.wvu.edu/rri_reports/1/"
       target="_blank" rel="noopener noreferrer">
      <i class="fas fa-external-link-alt"></i> Published Report
    </a>

  </div>
</div>


<br><br>   <!-- adds empty vertical space -->  
