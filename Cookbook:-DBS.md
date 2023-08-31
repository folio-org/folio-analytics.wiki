# DBS - Deutsche Bibliotheksstatistik (German library statistics)

**This page is still under construction!**

The German Library Statistics (DBS) contains all important data on public and academic libraries. It documents the work of libraries on a national level.

The German library statistics (DBS) follows the uniform definitions of the international library statistics (ISO standard 2789). They enable a comparison of performance based on statistical data in the areas of equipment, inventory, loans, expenses, finance and personnel.

In this cookbook, we would like to explain the different statistical points for academic libraries and how they can be queried.

## Table of Contents
<details>
  <summary>DBS 1 - 10 | General information</summary>

  - [DBS 1 - 10 | General information](#dbs-1---10--general-information)
    - [DBS 1 - Library locations](#dbs-1---library-locations)
	- [DBS 2 - Students](#dbs-2---students)
	- [DBS 3 - Scientific staff](#dbs-3---scientific-staff)
	- [DBS 4 - Borrower](#dbs-4---borrower)
	- [DBS 5 - Registrations](#dbs-5---registrations)
	    - [DBS 5.1 - Registered users](#dbs-51---registered-users)
		- [DBS 5.2 - Registered users: including students](#dbs-52---registered-users-including-students)
		- [DBS 5.3 - Registered users: including scientific staff](#dbs-53---registered-users-including-scientific-staff)
		- [DBS 5.4 - Registered users: including external](#dbs-54---registered-users-including-external)
	- [DBS 6 - Opening days per year](#dbs-6---opening-days-per-year)
	- [DBS 7 - Opening hours during the week \(regular opening hours\)](#dbs-7---opening-hours-during-the-week-regular-opening-hours)
	- [DBS 8 - Percentage of closed stacks](#dbs-8---percentage-of-closed-stacks)
	- [DBS 9 - Exhibitions in the reporting year](#dbs-9---exhibitions-in-the-reporting-year)
	- [DBS 10 - Other cultural events](#dbs-10---other-cultural-events)

</details>
<details>
  <summary>DBS 11 - 17 | Building, facility</summary>

- [DBS 11 - 17 | Building, facility](#dbs-11---17--building-facility)

</details>

<details>
  <summary>DBS 18 - 34 | Books, dissertations, magazines and newspapers</summary>

- [DBS 18 - 34 | Books, dissertations, magazines and newspapers](#dbs-18---34--books-dissertations-magazines-and-newspapers)

</details>

<details>
  <summary>DBS 38 - 58 | Other printed works</summary>

- [DBS 38 - 58 | Other printed works](#dbs-38---58--other-printed-works)

</details>

<details>
  <summary>DBS 62 - 74 | Other non-electronic materials</summary>

- [DBS 62 - 74 | Other non-electronic materials](#dbs-62---74--other-non-electronic-materials)

</details>

<details>
  <summary>DBS 78 - 98 | Manuscripts and autographs</summary>

- [DBS 78 - 98 | Manuscripts and autographs](#dbs-78---98--manuscripts-and-autographs)

</details>

<details>
  <summary>DBS 102 | Literary remains</summary>

- [DBS 102 | Literary remains](#dbs-102--literary-remains)

</details>

<details>
  <summary>DBS 110 - 121 | Digital Library Holdings</summary>

- [DBS 110 - 121 | Digital Library Holdings](#dbs-110---121--digital-library-holdings)

</details>

<details>
  <summary>DBS 122 - 130 | Journals and newspapers in non-electronic form</summary>

- [DBS 122 - 130 | Journals and newspapers in non-electronic form](#dbs-122---130--journals-and-newspapers-in-non-electronic-form)#

</details>

<details>
  <summary>DBS 131 - 138 | Journals and newspapers in electronic form</summary>

- [DBS 131 - 138 | Journals and newspapers in electronic form](#dbs-131---138--journals-and-newspapers-in-electronic-form)

</details>

<details>
  <summary>DBS 141 - 148 | Receiving</summary>

- [DBS 141 - 148 | Receiving](#dbs-141---148--receiving)

</details>

<details>
  <summary>DBS 149 - 166 | Expenses, financing</summary>

- [DBS 149 - 166 | Expenses, financing](#dbs-149---166--expenses-financing)

</details>

<details>
  <summary>DBS 167 - 184 | Offers and Use of Services</summary>

- [DBS 167 - 184 | Offers and Use of Services](#dbs-167---184--offers-and-use-of-services)

</details>

<details>
  <summary>DBS 185 - 208 | Interlibrary loan, document delivery</summary>

- [DBS 185 - 208 | Interlibrary loan, document delivery](#dbs-185---208--interlibrary-loan-document-delivery)

</details>

<details>
  <summary>DBS 210 - 214 | Formal and subject indexing</summary>

- [DBS 210 - 214 | Formal and subject indexing](#dbs-210---214--formal-and-subject-indexing)

</details>

<details>
  <summary>DBS 215 - 223 | Personnel, education and training</summary>

- [DBS 215 - 223 | Personnel, education and training](#dbs-215---223--personnel-education-and-training)

</details>

<details>
  <summary>DBS 224 - 234 | Other libraries in the library system</summary>

- [DBS 224 - 234 | Other libraries in the library system](#dbs-224---234--other-libraries-in-the-library-system)

</details>

<details>
  <summary>DBS 235 - 409 | Subject Statistics</summary>

- [18\. Subject Statistics](#18-subject-statistics)
    - [18.1\. Subject Statistics: General](#181-subject-statistics-general)
	- [18.2\. Subject Statistics: Philosophy](#182-subject-statistics-philosophy)
	- [18.3\. Subject Statistics: Psychology](#183-subject-statistics-psychology)
	- [18.4\. Subject Statistics: Religion and theology](#184-subject-statistics-religion-and-theology)
	- [18.5\. Subject Statistics: Upbringing, education, teaching](#185-subject-statistics-upbringing-education-teaching)
	- [18.6\. Subject Statistics: Sociology, society, statistics](#186-subject-statistics-sociology-society-statistics)
	- [18.7\. Subject Statistics: Politics, public administration, military](#187-subject-statistics-politics-public-administration-military)
	- [18.8\. Subject Statistics: Economy, work, tourism industry](#188-subject-statistics-economy-work-tourism-industry)
	- [18.9\. Subject Statistics: Law](#189-subject-statistics-law)
	- [18.10\. Subject Statistics: Nature, natural science in general](#1810-subject-statistics-nature-natural-science-in-general)
	- [18.11\. Subject Statistics: Mathematics](#1811-subject-statistics-mathematics)
	- [18.12\. Subject Statistics: Informatics, cybernetics](#1812-subject-statistics-informatics-cybernetics)
	- [18.13\. Subject Statistics: Physics, astronomy](#1813-subject-statistics-physics-astronomy)
	- [18.14\. Subject Statistics: Chemistry](#1814-subject-statistics-chemistry)
	- [18.15\. Subject Statistics: Earth Sciences, Mining](#1815-subject-statistics-earth-sciences-mining)
	- [18.16\. Subject Statistics: Biology](#1816-subject-statistics-biology)
	- [18.17\. Subject Statistics: Medicine, veterinary medicine](#1817-subject-statistics-medicine-veterinary-medicine)
	- [18.18\. Subject Statistics: Technology, basics](#1818-subject-statistics-technology-basics)
	- [18.19\. Subject Statistics: Mechanical engineering including materials science, production engineering, transport technology, microtechnology, process engineering](#1819-subject-statistics-mechanical-engineering-including-materials-science-production-engineering-transport-technology-microtechnology-process-engineering)
    - [18.20\. Subject Statistics: Electrical engineering including electronics, communication technology, energy technology](#1820-subject-statistics-electrical-engineering-including-electronics-communication-technology-energy-technology)
	- [18.21\. Subject Statistics: Civil engineering, mining engineering](#1821-subject-statistics-civil-engineering-mining-engineering)
	- [18.22\. Subject Statistics: Agricultural and forestry science, household and nutritional science, food technology](#1822-subject-statistics-agricultural-and-forestry-science-household-and-nutritional-science-food-technology)
	- [18.23\. Subject Statistics: Environmental protection, spatial planning, landscape design](#1823-subject-statistics-environmental-protection-spatial-planning-landscape-design)
	- [18.24\. Subject Statistics: Architecture, fine arts, photography](#1824-subject-statistics-architecture-fine-arts-photography)
	- [18.25\. Subject Statistics: Music, theater, dance, film](#1825-subject-statistics-music-theater-dance-film)
	- [18.26\. Subject Statistics: Sport](#1826-subject-statistics-sport)
	- [18.27\. Subject Statistics: General and comparative linguistics and literature](#1827-subject-statistics-general-and-comparative-linguistics-and-literature)
	- [18.28\. Subject Statistics: English language and literature](#1828-subject-statistics-english-language-and-literature)
	- [18.29\. Subject Statistics: German Linguistics and Literature](#1829-subject-statistics-german-linguistics-and-literature)
	- [18.30\. Subject Statistics: Romance Linguistics and Literature](#1830-subject-statistics-romance-linguistics-and-literature)
	- [18.31\. Subject Statistics: Classical Linguistics and Literature](#1831-subject-statistics-classical-linguistics-and-literature)
	- [18.32\. Subject Statistics: Slavic and Baltic Linguistics and Literature](#1832-subject-statistics-slavic-and-baltic-linguistics-and-literature)
	- [18.33\. Subject Statistics: Linguistics and literature of other languages](#1833-subject-statistics-linguistics-and-literature-of-other-languages)
	- [18.34\. Subject Statistics: Archaeology, history, including social and economic history](#1834-subject-statistics-archaeology-history-including-social-and-economic-history)
	- [18.35\. Subject Statistics: Geography, local and regional studies, travel, atlases, folk and ethnology](#1835-subject-statistics-geography-local-and-regional-studies-travel-atlases-folk-and-ethnology)

</details>




DBS 1 - 10 | General information
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 1 - Library locations
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 2 - Students
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 3 - Scientific staff
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 4 - Borrower
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 5 - Registrations
--------------------


DBS 5.1 - Registered users
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 5.2 - Registered users: including students
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 5.3 - Registered users: including scientific staff
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 5.4 - Registered users: including external
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 6 - Opening days per year
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 7 - Opening hours during the week \(regular opening hours\)
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 8 - Percentage of closed stacks
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 9 - Exhibitions in the reporting year
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 10 - Other cultural events
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 11 - 17 | Building, facility
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 18 - 34 | Books, dissertations, magazines and newspapers
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 38 - 58 | Other printed works
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 62 - 74 | Other non-electronic materials
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 78 - 98 | Manuscripts and autographs
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 102 | Literary remains
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 110 - 121 | Digital Library Holdings
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 122 - 130 | Journals and newspapers in non-electronic form
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 131 - 138 | Journals and newspapers in electronic form
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 141 - 148 | Receiving
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 149 - 166 | Expenses, financing
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 167 - 184 | Offers and Use of Services
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 185 - 208 | Interlibrary loan, document delivery
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 210 - 214 | Formal and subject indexing
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 215 - 223 | Personnel, education and training
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 224 - 234 | Other libraries in the library system
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18\. Subject Statistics
--------------------


18.1\. Subject Statistics: General
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.1\. Subject Statistics: General
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]



18.2\. Subject Statistics: Philosophy
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.3\. Subject Statistics: Psychology
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.4\. Subject Statistics: Religion and theology
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.5\. Subject Statistics: Upbringing, education, teaching
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.6\. Subject Statistics: Sociology, society, statistics
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.7\. Subject Statistics: Politics, public administration, military
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.8\. Subject Statistics: Economy, work, tourism industry
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.9\. Subject Statistics: Law
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.10\. Subject Statistics: Nature, natural science in general
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.11\. Subject Statistics: Mathematics
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.12\. Subject Statistics: Informatics, cybernetics
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.13\. Subject Statistics: Physics, astronomy
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.14\. Subject Statistics: Chemistry
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.15\. Subject Statistics: Earth Sciences, Mining
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.16\. Subject Statistics: Biology
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.17\. Subject Statistics: Medicine, veterinary medicine
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.18\. Subject Statistics: Technology, basics
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.19\. Subject Statistics: Mechanical engineering including materials science, production engineering, transport technology, microtechnology, process engineering
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.20\. Subject Statistics: Electrical engineering including electronics, communication technology, energy technology
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.21\. Subject Statistics: Civil engineering, mining engineering
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.22\. Subject Statistics: Agricultural and forestry science, household and nutritional science, food technology
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.23\. Subject Statistics: Environmental protection, spatial planning, landscape design
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.24\. Subject Statistics: Architecture, fine arts, photography
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.26\. Subject Statistics: Sport
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.27\. Subject Statistics: General and comparative linguistics and literature
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.28\. Subject Statistics: English language and literature
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.29\. Subject Statistics: German Linguistics and Literature
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.30\. Subject Statistics: Romance Linguistics and Literature
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.31\. Subject Statistics: Classical Linguistics and Literature
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.32\. Subject Statistics: Slavic and Baltic Linguistics and Literature
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.33\. Subject Statistics: Linguistics and literature of other languages
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.34\. Subject Statistics: Archaeology, history, including social and economic history
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


18.35\. Subject Statistics: Geography, local and regional studies, travel, atlases, folk and ethnology
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]