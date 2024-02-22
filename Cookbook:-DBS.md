# DBS - Deutsche Bibliotheksstatistik (German library statistics)

**This page is still under construction!**

The German Library Statistics (DBS) contains all important data on public and academic libraries. It documents the work of libraries on a national level.

The German library statistics (DBS) follows the uniform definitions of the international library statistics (ISO standard 2789). They enable a comparison of performance based on statistical data in the areas of equipment, inventory, loans, expenses, finance and staff.

In this cookbook, we would like to explain the different statistical points for academic libraries and how they can be queried.

## Table of Contents
<details>
  <summary>DBS 1 - 10 | General information</summary>

- [DBS 1 - Library locations](#dbs-1---library-locations)
- [DBS 2 - Students](#dbs-2---students)
- [DBS 3 - Scientific staff](#dbs-3---scientific-staff)
- [DBS 4 - Borrower](#dbs-4---borrower)
- [DBS 5 - Registrations](#dbs-5---registrations)
    - [DBS 5.1 - Registered users](#dbs-51---registered-users)
    - [DBS 5.2 - Registered users: students](#dbs-52---registered-users-students)
    - [DBS 5.3 - Registered users: scientific staff](#dbs-53---registered-users-scientific-staff)
    - [DBS 5.4 - Registered users: external](#dbs-54---registered-users-external)
- [DBS 6 - Opening days per year](#dbs-6---opening-days-per-year)
- [DBS 7 - Opening hours during the week \(regular opening hours\)](#dbs-7---opening-hours-during-the-week-regular-opening-hours)
- [DBS 8 - Percentage of closed stacks](#dbs-8---percentage-of-closed-stacks)
- [DBS 9 - Exhibitions in the reporting year](#dbs-9---exhibitions-in-the-reporting-year)
- [DBS 10 - Other cultural events](#dbs-10---other-cultural-events)

</details>
<details>
  <summary>DBS 11 - 17 | Building, facility</summary>

- [DBS 11 - Total useful floor area (TUFA) of ​​the library (qm)](#dbs-11---total-useful-floor-area-tufa-of-​​the-library-qm)
- [DBS 12 - Total useful floor area (TUFA): public areas (qm)](#dbs-12---total-useful-floor-area-tufa-public-areas-qm)
- [DBS 13 - Total useful floor area (TUFA): stack (qm)](#dbs-13---total-useful-floor-area-tufa-stack-qm)
- [DBS 14 - User workplaces](#dbs-14---user-workplaces)
- [DBS 15 - User workplaces: computer workplaces](#dbs-15---user-workplaces-computer-workplaces)
  

</details>

<details>
  <summary>DBS 18 - 34 | Books, dissertations, magazines and newspapers</summary>

- [DBS 18 - Books (including dissertations), journals and newspapers counting by bookbinding unit, total - inventory](#dbs-18---books-including-dissertations-journals-and-newspapers-counting-by-bookbinding-unit-total---inventory)
- [DBS 19 - Books (including dissertations), journals and newspapers counting by bookbinding unit, total - receiving](#dbs-19---books-including-dissertations-journals-and-newspapers-counting-by-bookbinding-unit-total---receiving)
- [DBS 20 - Books (including dissertations), journals and newspapers counting by bookbinding unit, total - withdrawal](#dbs-20---books-including-dissertations-journals-and-newspapers-counting-by-bookbinding-unit-total---withdrawal)
- [DBS 21 - Books (including dissertations), journals and newspapers, total - expenses](#dbs-21---books-including-dissertations-journals-and-newspapers-total---expenses)
- [DBS 30 - Books in inventory: Incunabula](#dbs-30---books-in-inventory-incunabula)
- [DBS 34 - Books in inventory: Book rarity](#dbs-34---books-in-inventory-book-rarity)

</details>

<details>
  <summary>DBS 38 - 58 | Other printed works</summary>

- [DBS 38 - Other printed works, total - inventory](#dbs-38---other-printed-works-total---inventory)
- [DBS 39 - Other printed works, total - receiving](#dbs-39---other-printed-works-total---receiving)
- [DBS 40 - Other printed works, total - withdrawal](#dbs-40---other-printed-works-total---withdrawal)
- [DBS 41 - Other printed works, total - expenses](#dbs-41---other-printed-works-total---expenses)
- [DBS 42 - Other printed works: Maps and plans by sheets - inventory](#dbs-42---other-printed-works-maps-and-plans-by-sheets---inventory)
- [DBS 46 - Other printed works: Music notes by physical units - inventory](#dbs-46---other-printed-works-music-notes-by-physical-units---inventory)
- [DBS 50 - Other printed works: Single-sheet materials - inventory](#dbs-50---other-printed-works-single-sheet-materials---inventory)
- [DBS 54 - Other printed works: Patents by physical units - inventory](#dbs-54---other-printed-works-patents-by-physical-units---inventory)
- [DBS 58 - Other printed works: Norms by physical units - inventory](#dbs-58---other-printed-works-norms-by-physical-units---inventory)

</details>

<details>
  <summary>DBS 62 - 74 | Other non-electronic materials</summary>

- [DBS 62 - Other non-electronic materials, total - inventory](#dbs-62---other-non-electronic-materials-total---inventory)
- [DBS 63 - Other non-electronic materials, total - receiving](#dbs-63---other-non-electronic-materials-total---receiving)
- [DBS 64 - Other non-electronic materials, total - withdrawal](#dbs-64---other-non-electronic-materials-total---withdrawal)
- [DBS 65 - Other non-electronic materials, total - expenses](#dbs-65---other-non-electronic-materials-total---expenses)
- [DBS 66 - Other non-electronic materials: AV materials - inventory](#dbs-66---other-non-electronic-materials-av-materials---inventory)
- [DBS 70 - Other non-electronic materials: Micromaterials according to individual pieces - inventory](#dbs-70---other-non-electronic-materials-micromaterials-according-to-individual-pieces---inventory)
- [DBS 74 - Other non-electronic materials: Further materials by physical units - inventory](#dbs-74---other-non-electronic-materials-further-materials-by-physical-units---inventory)

</details>

<details>
  <summary>DBS 78 - 98 | Manuscripts and autographs</summary>

- [DBS 78 - Manuscripts and autographs, manuscript fragments and certificates, total - inventory](#dbs-78---manuscripts-and-autographs-manuscript-fragments-and-certificates-total---inventory)
- [DBS 79 - Manuscripts and autographs, total - receiving](#dbs-79---manuscripts-and-autographs-total---receiving)
- [DBS 80 - Manuscripts and autographs, total - withdrawal](#dbs-80---manuscripts-and-autographs-total---withdrawal)
- [DBS 81 - Manuscripts and autographs, total - expenses](#dbs-81---manuscripts-and-autographs-total---expenses)
- [DBS 82 - Manuscripts: Textual manuscripts and manuscript fragments - inventory](#dbs-82---manuscripts-textual-manuscripts-and-manuscript-fragments---inventory)
- [DBS 90 - Manuscripts: Musical manuscripts and manuscript fragments - inventory](#dbs-90---manuscripts-musical-manuscripts-and-manuscript-fragments---inventory)
- [DBS 98 - Manuscripts and autographs: Autographs - inventory](#dbs-98---manuscripts-and-autographs-autographs)

</details>

<details>
  <summary>DBS 102 | Literary remains</summary>

- [DBS 102 - Literary remains](#dbs-102--literary-remains)

</details>

<details>
  <summary>DBS 110 - 121 | Digital Library Holdings</summary>

- [DBS 110 - Digital Library Holdings, total - inventory (without electronic journals and newspapers)](#dbs-110---digital-library-holdings-total---inventory-without-electronic-journals-and-newspapers)
- [DBS 111 - Digital Library Holdings, total - withdrawal](#dbs-111---digital-library-holdings-total---withdrawal)
- [DBS 113 - Digital Library Holdings, total - expenses](#dbs-113---digital-library-holdings-total---expenses)
- [DBS 113.1 - Digital Library Holdings: Inventory of commercially distributed e-books (related to number 110)](#dbs-1131---digital-library-holdings-inventory-of-commercially-distributed-ebooks-related-to-number-110)
- [DBS 113.4 - Digital Library Holdings: Expenses of commercially distributed e-books (related to number 113)](#dbs-1134---digital-library-holdings-expenses-of-commercially-distributed-ebooks-related-to-number-113)
- [DBS 113.5 - Digital Library Holdings: Digitized works that are self-hosted (inventory by volume)](#dbs-1134---digital-library-holdings-digitized-works-that-are-selfhosted-inventory-by-volume)
- [DBS 114 - Digital Library Holdings: AV materials - inventory (related to number 110)](#dbs-114---digital-library-holdings-av-materials---inventory-related-to-number-110)
- [DBS 118 - Digital Library Holdings: Databases and platforms - inventory (related to number 110)](#dbs-114---digital-library-holdings-databases-and-platforms---inventory-related-to-number-110)
- [DBS 121 - Digital Library Holdings: Expenses for databases (related to number 110)](#dbs-114---digital-library-holdings-expenses-for-databases-related-to-number-110)

</details>

<details>
  <summary>DBS 122 - 130 | Journals and newspapers in non-electronic form</summary>

- [DBS 122 - Count of subscriptions in the reporting year of continuously holded non-electronic journals and newspapers](#dbs-122---count-of-subscriptions-in-the-reporting-year-of-continuously-holded-nonelectronic-journals-and-newspapers)
- [DBS 123 - Expenses of continuously holded non-electronic journals and newspapers](#dbs-122---expenses-of-continuously-holded-nonelectronic-journals-and-newspapers)
- [DBS 130 - Count of subscriptions in the reporting year of non-electronic paid journals and newspapers that are unsubscribed](#dbs-130---count-of-subscriptions-in-the-reporting-year-of-nonelectronic-paid-journals-and-newspapers-that-are-unsubscribed)

</details>

<details>
  <summary>DBS 131 - 138 | Journals and newspapers in electronic form</summary>

- [DBS 131 - Count of titles in the reporting year of licensed and digitized electronic journals and newspapers](#dbs-131---count-of-titles-in-the-reporting-year-of-licensed-and-digitized-electronic-journals-and-newspapers)
- [DBS 132 - Count of titles in the reporting year of licensed electronic journals and newspapers (related to number 131): Count of titles in the reporting year of licensed paid electronic journals and newspapers](#dbs-132---count-of-titles-in-the-reporting-year-of-licensed-electronic-journals-and-newspapers-related-to-number-131-count-of-titles-in-the-reporting-year-of-licensed-paid-electronic-journals-and-newspapers)
- [DBS 133 - Count of titles in the reporting year of licensed electronic journals and newspapers (related to number 131): Count of titles in the reporting year of continuously holded paid electronic journals and newspapers](#dbs-133---count-of-titles-in-the-reporting-year-of-licensed-electronic-journals-and-newspapers-related-to-number-131-count-of-titles-in-the-reporting-year-of-continuously-holded-paid-electronic-journals-and-newspapers)
- [DBS 134 - Expenses of continuously holded electronic journals and newspapers in the reporting year](#dbs-134---expenses-of-continuously-holded-electronic-journals-and-newspapers-in-the-reporting-year)
- [DBS 135 - Further expenses for electronic journals and newspapers](#dbs-135---further-expenses-for-electronic-journals-and-newspapers)
- [DBS 138 - Count of titles in the reporting year continuously holded electronic journals and newspapers: new licensed paid electronic journals and newspapers](#dbs-138---count-of-titles-in-the-reporting-year-continuously-holded-electronic-journals-and-newspapers-new-licensed-paid-electronic-journals-and-newspapers)

</details>

<details>
  <summary>DBS 141 - 148 | Receiving (Accession)</summary>

- [DBS 141 - Receiving of conventional media: purchase, exchange, gifts](#dbs-141---receiving-of-conventional-media-purchase-exchange-gifts)
- [DBS 142 - Receiving of digital media: purchase/license, exchange, gifts](#dbs-142---receiving-of-digital-media-purchaselicense-exchange-gifts)
- [DBS 143 - Receiving of conventional media: "Pflichtexemplar"](#dbs-143---receiving-of-conventional-media-pflichtexemplar)
- [DBS 144 - Receiving of digital media: "Pflichtexemplar"](#dbs-143---receiving-of-digital-media-pflichtexemplar)
- [DBS 146 - Receiving of other non-paid digital media](#dbs-146---receiving-of-other-nonpaid-digital-media)
- [DBS 147 - Receiving of conventional media, total](#dbs-147---receiving-of-conventional-media-total)
- [DBS 148 - Receiving of digital media, total](#dbs-148---receiving-of-digital-media-total)

</details>

<details>
  <summary>DBS 149 - 166 | Expenses, financing</summary>

- [DBS 149 - Acquisition, total](#dbs-149-acquisition-total)
- [DBS 150 - Acquisition: Purchase (related to number 149)](#dbs-149-acquisition-purchase-related-to-number-149)
- [DBS 151 - Acquisition: Purchase, Expenses for digital/electronic media (related to number 150)](#dbs-149-acquisition-purchase-for-digitalelectronic-media-related-to-number-150)
- [DBS 151.1 - Acquisition: Purchase, Expenses for Open Access publications (related to number 149)](#dbs-1511---acquisition-purchase-expenses-for-open-access-publications-related-to-number-149)
- [DBS 152 - Acquisition: Compensation for "Pflichtexemplar" (related to number 149)](#dbs-152---acquisition-compensation-for-pflichtexemplar-related-to-number-149)
- [DBS 152.1 - Acquisition: Compensation for digital/electronic "Pflichtexemplar" (related to number 152)](#dbs-152---acquisition-compensation-for-digital-electronic-pflichtexemplar-related-to-number-152)
- [DBS 153 - Acquisition: Book cover](#dbs-153---acquisition-book-cover)
- [DBS 154 - Other material expenses, total](#dbs-154---other-material-expenses-total)
- [DBS 157 - Other material expenses: Expenses for inventory preservation measures](#dbs-157---other-material-expenses-expenses-for-inventory-preservation-measures)
- [DBS 159 - Cost for staff](#dbs-159---cost-for-staff)
- [DBS 162 - Total of expenses](#dbs-162---total-of-expenses)
- [DBS 163 - Financing from the financier](#dbs-163---financing-from-the-financier)
- [DBS 164 - Financing with third-party funds](#dbs-164---financing-with-thirdparty-funds)
- [DBS 165 - Self-generated funds](#dbs-165---selfgenerated-funds)
- [DBS 166 - Total of funds](#dbs-166---total-of-funds)

</details>

<details>
  <summary>DBS 167 - 184 | Offers and Use of Services</summary>

- [DBS 167 - Loans by physical units, total](#dbs-167---loans-by-physical-units-total)
- [DBS 170 - Loans: Renewals from user](#dbs-170---loans-renewals-from-user)
- [DBS 172 - Holds](#dbs---holds)
- [DBS 174 - Usage of items from the reference collection](#dbs-174---usage-of-items-from-the-reference-collection)
- [DBS 175 - Inquiries to the information desk](#dbs-175---inquiries-to-the-information-desk)
- [DBS 176 - Number of visitors to the library](#dbs-176---number-of-visitors-to-the-library)
- [DBS 176.1 - Number of virtual visitors (visits)](#dbs-176---number-of-virtual-visitors-visits)
- [DBS 177 - Courses for user (hours)](#dbs-177---courses-for-user-hours)
- [DBS 178 - Number of participants in courses for user](#dbs-178---number-of-participants-in-courses-for-user)
- [DBS 178.1 - Views of e-learning courses of the library](#dbs-1781---views-of-elearning-courses-of-the-library)
- [DBS 178.2 - Accepted dissertations from the own college](#dbs-1782---accepted-dissertations-from-the-own-college)
- [DBS 178.3 - Accepted dissertations from the own college: online dissertation](#dbs-1783---accepted-dissertations-from-the-own-college-online-dissertation)
- [DBS 178.4 - Open Access publications (green and gold) that are hosted on own repositories (Receiving in the reporting year)](#dbs-1784---open-access-publications-green-and-gold-that-are-hosted-on-own-repositories-receiving-in-the-reporting-year)
- [DBS 179 - Number of searches in the OPAC and the discovery system](#dbs-179---number-of-searches-in-the-OPAC-and-the-discovery-system)
- [DBS 180 - Number of searches in databases and platforms](#dbs-180---number-of-searches-in-databases-and-platforms)
- [DBS 181 - Total number of accesses to journal titles](#dbs-181---total-number-of-accesses-to-journal-titles)
- [DBS 183 - Total number of full text views of articles in journals](#dbs-183---total-number-of-full-text-views-of-articles-in-journals)
- [DBS 184 - Total number of full text views of individual documents](#dbs-184---total-number-of-full-text-views-of-individual-documents)
- [DBS 184.1 - Total number of full text views of individual documents: Full text view of commercial distributed e-books](#dbs-1841---total-number-of-full-text-views-of-individual-documents-full-text-view-of-commercial-distributed-ebooks)
- [DBS 184.2 - Total number of full text views of individual documents: Full text view of e-books from institutional repositories](#dbs-1841---total-number-of-full-text-views-of-individual-documents-full-text-view-of-ebooks-from-institutional-repositories)


</details>

<details>
  <summary>DBS 185 - 208 | Interlibrary loan, document delivery</summary>

**Types of orders**
| Type of order (German) | Explanation (German) | Type of order (English) | Explanation (English) |
|---|---|---|---|
| Gebende Fernleihe (aktive Fernleihe, AFL) | Bücher aus der eigenen Bibliothek an fremde Bibliotheken ausleihen | Interlibrary loan (active interlibrary loan, AFL) | Borrow books from your own library to other libraries |
| Nehmende Fernleihe (passive Fernleihe, PFL) | Bücher aus fremden Bibliotheken für die eigenen Benutzer:innen bestellen und ausleihen | Interlibrary loan (passive interlibrary loan, PFL) | Order and borrow books from other libraries for your own users |

**DBS statistics**
- [DBS 185 - Active ILL: Total number of orders](#dbs-185---active-ill-total-number-of-orders)
- [DBS 186 - Passive ILL: Total number of orders](#dbs-186---passive-ill-total-number-of-orders)
- [DBS 189 - Active ILL: Received orders: Direct delivery service](#dbs-189---active-ill-received-orders-direct-delivery-service)
- [DBS 189.1 - Active ILL: Received orders: Direct delivery service, Campus delivery service](#dbs-1891---active-ill-received-orders-direct-delivery-service-campus-delivery-service)
- [DBS 190 - Passive ILL: Shipped orders: Direct delivery service](#dbs-190---passive-ill-shipped-orders-direct-delivery-service)
- [DBS 191 - Active ILL: Positively completed orders](#dbs-191---active-ill-positively-completed-orders)
- [DBS 192 - Passive ILL: Positively completed orders](#dbs-192---passive-ill-positively-completed-orders)
- [DBS 195 - Active ILL: Positively completed orders: Direct delivery service](#dbs-195---active-ill-positively-completed-orders-direct-delivery-service)
- [DBS 195.1 - Active ILL: Positively completed orders: Direct delivery service, Campus delivery service](#dbs-1951---active-ill-positively-completed-orders-direct-delivery-service-campus-delivery-service)
- [DBS 196 - Passive ILL: Positively completed orders: Direct delivery service](#dbs-196---passive-ill-positively-completed-orders-direct-delivery-service)
- [DBS 197 - Active ILL: Total orders completed through hard copied](#dbs-197---active-ill-total-orders-completed-through-hard-copied)
- [DBS 198 - Passive ILL: Total orders completed through hard copied](#dbs-198---passive-ill-total-orders-completed-through-hard-copied)
- [DBS 201 - Active ILL: Total orders completed through hard copied: Direct delivery service](#dbs-201---active-ill-total-orders-completed-through-hard-copied-direct-delivery-service)
- [DBS 201.1 - Active ILL: Total orders completed through hard copied: Direct delivery service, Campus delivery service](#dbs-2011---active-ill-total-orders-completed-through-hard-copied-direct-delivery-service-campus-delivery-service)
- [DBS 202 - Passive ILL: Total orders completed through hard copied: Direct delivery service](#dbs-202---passive-ill-total-orders-completed-through-hard-copied-direct-delivery-service)
- [DBS 203 - Active ILL: Total orders completed by electronic transmission](#dbs-203---active-ill-total-orders-completed-by-electronic-transmission)
- [DBS 204 - Passive ILL: Total orders completed by electronic transmission](#dbs-203---passive-ill-total-orders-completed-by-electronic-transmission)
- [DBS 207 - Active ILL: Total orders completed by electronic transmission: Direct delivery service](#dbs-203---active-ill-total-orders-completed-by-electronic-transmission-direct-delivery-service)
- [DBS 208 - Passive ILL: Total orders completed by electronic transmission: Direct delivery service](#dbs-203---passive-ill-total-orders-completed-by-electronic-transmission-direct-delivery-service)

</details>

<details>
  <summary>DBS 210 - 214 | Descriptive and subject cataloging</summary>

- [DBS 210 - Descriptive cataloging: Number of newly recorded titles](#dbs-210---descriptive-cataloging-number-of-newly-recorded-titles)
- [DBS 211 - Descriptive cataloging: Number of newly recorded titles, own created records](#dbs-210---descriptive-cataloging-number-of-newly-recorded-titles-own-created-records)
- [DBS 212 - Descriptive cataloging: Number of retroconversions](#dbs-212-descriptive-cataloging-number-of-retroconversions)
- [DBS 213 - Subject cataloging: Verbally indexed titles](#dbs-213-subject-cataloging-verbally-indexed-titles)
- [DBS 214 - Subject cataloging: Classified indexed titles](#dbs-214-subject-cataloging-classified-indexed-titles)

</details>

<details>
  <summary>DBS 215 - 223 | Staff, education level and training</summary>

- [DBS 215 - Number of library staff positions according to "VZÄ" and financed from the institution's financier (excluding student assistants)](#dbs-215---number-of-library-staff-positions-according-to-vzä-and-financed-from-the-institutions-financier-excluding-student-assistants)
- [DBS 216 - Number of library staff positions according to "VZÄ" and financed from the institution's financier: Ordinary level and intermediate level civil servants](#dbs-216---number-of-library-staff-positions-according-to-vzä-and-financed-from-the-institutions-financier-ordinary-level-and-intermediate-level-civil-servants)
- [DBS 217 - Number of library staff positions according to "VZÄ" and financed from the institution's financier: Higher intermediate level civil servants](#dbs-217---number-of-library-staff-positions-according-to-vzä-and-financed-from-the-institutions-financier-higher-intermediate-level-civil-servants)
- [DBS 218 - Number of library staff positions according to "VZÄ" and financed from the institution's financier: Higher level civil servants](#dbs-218---number-of-library-staff-positions-according-to-vzä-and-financed-from-the-institutions-financier-higher-level-civil-servants)
- [DBS 219 - Number of staff positions according to "VZÄ", financed with third-party funds (excluding student assistants)](#dbs-219---number-of-staff-positions-according-to-vzä-financed-with-thirdparty-funds-excluding-student-assistants)
- [DBS 221 - Number of student assistants (Financing does not matter)](#dbs-221---number-of-student-assistants-financing-does-not-matter)
- [DBS 222 - Person-month from the apprentices and interns](#dbs-222---personmonth-from-the-apprentices-and-interns)
- [DBS 223 - Number of training days for all employees](#dbs-223---number-of-training-days-for-all-employees)

</details>

<details>
  <summary>DBS 224 - 234 | Further libraries in the library system</summary>

- [DBS 224 - Number of all libraries from the college](#dbs-224---number-of-all-libraries-from-the-college)
- [DBS 225 - Number of all libraries from the college: Libraries with an inventory of over 100,000 items](#dbs-225---number-of-all-libraries-from-the-college-libraries-with-an-inventory-of-over-100000-items)
- [DBS 226 - Number of all libraries from the college: Libraries with an inventory of 50,001 to 100,000 items](#dbs-226---number-of-all-libraries-from-the-college-libraries-with-an-inventory-of-50001-to-100000-items)
- [DBS 227 - Number of all libraries from the college: Libraries with an inventory of 10,001 to 50,000 items](#dbs-227---number-of-all-libraries-from-the-college-libraries-with-an-inventory-of-10001-to-50000-items)
- [DBS 228 - Number of all libraries from the college: Libraries with an inventory of to 10,000 items](#dbs-225---number-of-all-libraries-from-the-college-libraries-with-an-inventory-of-to-10000-items)

</details>

<details>
  <summary>DBS 235 - 409 | Subject Statistics</summary>

- [19.1\. General](#191-general)
- [19.2\. Philosophy](#192-philosophy)
- [19.3\. Psychology](#193-psychology)
- [19.4\. Religion and theology](#194-religion-and-theology)
- [19.5\. Pedagogy, education, teaching](#195-pedagogy-education-teaching)
- [19.6\. Sociology, society, statistics](#196-sociology-society-statistics)
- [19.7\. Politics, public administration, military](#197-politics-public-administration-military)
- [19.8\. Economy, work, tourism industry](#198-economy-work-tourism-industry)
- [19.9\. Law](#199-law)
- [19.10\. Nature, natural science in general](#1910-nature-natural-science-in-general)
- [19.11\. Mathematics](#1911-mathematics)
- [19.12\. Informatics, cybernetics](#1912-informatics-cybernetics)
- [19.13\. Physics, astronomy](#1913-physics-astronomy)
- [19.14\. Chemistry](#1914-chemistry)
- [19.15\. Earth Sciences, Mining](#1915-earth-sciences-mining)
- [19.16\. Biology](#1916-biology)
- [19.17\. Medicine, veterinary medicine](#1917-medicine-veterinary-medicine)
- [19.18\. Technology, basics](#1918-technology-basics)
- [19.19\. Mechanical engineering including materials science, production engineering, transport technology, microtechnology, process engineering](#1919-mechanical-engineering-including-materials-science-production-engineering-transport-technology-microtechnology-process-engineering)
- [19.20\. Electrical engineering including electronics, communication technology, energy technology](#1920-electrical-engineering-including-electronics-communication-technology-energy-technology)
- [19.21\. Civil engineering, mining engineering](#1921-civil-engineering-mining-engineering)
- [19.22\. Agricultural and forestry science, household and nutritional science, food technology](#1922-agricultural-and-forestry-science-household-and-nutritional-science-food-technology)
- [19.23\. Environmental protection, spatial planning, landscape design](#1923-environmental-protection-spatial-planning-landscape-design)
- [19.24\. Architecture, fine arts, photography](#1924-architecture-fine-arts-photography)
- [19.25\. Music, theater, dance, film](#1925-music-theater-dance-film)
- [19.26\. Sport](#1926-sport)
- [19.27\. General and comparative linguistics and literature](#1927-general-and-comparative-linguistics-and-literature)
- [19.28\. English language and literature](#1928-english-language-and-literature)
- [19.29\. German Linguistics and Literature](#1929-german-linguistics-and-literature)
- [19.30\. Romance Linguistics and Literature](#1930-romance-linguistics-and-literature)
- [19.31\. Classical Linguistics and Literature](#1931-classical-linguistics-and-literature)
- [19.32\. Slavic and Baltic Linguistics and Literature](#1932-slavic-and-baltic-linguistics-and-literature)
- [19.33\. Linguistics and literature of other languages](#1933-linguistics-and-literature-of-other-languages)
- [19.34\. Archaeology, history, including social and economic history](#1934-archaeology-history-including-social-and-economic-history)
- [19.35\. Geography, local and regional studies, travel, atlases, folk and ethnology](#1935-geography-local-and-regional-studies-travel-atlases-folk-and-ethnology)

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


DBS 5.2 - Registered users: students
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 5.3 - Registered users: scientific staff
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


DBS 5.4 - Registered users: external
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

DBS 30 - Books in inventory: Incunabula
--------------------
Incunabula (incunable, lat.) are printed matters (not manuscripts) printed in Europe before the year 1501, printed with movable types.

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

DBS 151.1 - Acquisition: Purchase, Expenses for Open Access publications (related to number 149)
--------------------
The expenses for open access publications. That includes all costs for Open Access (APCs, BPCs, Open Access memberships, pledging (e.g. Knowledge Unlatched)).

In FOLIO there are different ways to record the costs for open access. You can use the FOLIO app "Open Access" and use it to manage costs, or you can configure special budgets, funds or cost types for Open Access expenses in the FOLIO app "Finance". This cookbook describes the database query options for both variants. Additional costs must be added if necessary.

**FOLIO app "Open Access"**

Example:
```

```

**FOLIO app "Finance"**

You can set up budgets, funds or cost types specifically for Open Access in the FOLIO “Finance” app and query them via the database. Since you only need the actual expenses, you should start from the actual transactions made. This means that you look for all invoice transactions for the relevant period and filter out the corresponding budgets, funds or cost types for open access. 
Another advantage is that the transactions are in the system currency. This means that you receive calculable amounts through the transactions.


Example:
```
WITH parameters AS (
    SELECT 
        'APC' :: VARCHAR AS expense_class_name,
        '' :: VARCHAR AS expense_class_code,
        '' :: VARCHAR AS fund_name,
        '' :: VARCHAR AS budget_name,        
        '' :: VARCHAR AS ledger_name,
        '' :: VARCHAR AS fiscal_year_name,
        '' :: VARCHAR AS vendor_code,
        '' :: VARCHAR AS vendor_name
),
finance_funds AS (
    SELECT
        fiscal_year.id AS fiscal_year_id,
        jsonb_extract_path_text(fiscal_year.jsonb, 'code') AS fiscal_year,
        jsonb_extract_path_text(budget.jsonb, 'name') AS budget_name,
        fund.id AS fund_id,
        jsonb_extract_path_text(fund.jsonb, 'code') AS fund_code,
        ledger.id AS ledger_id,
        jsonb_extract_path_text(ledger.jsonb, 'code') AS ledger_code
    FROM
        folio_finance.fiscal_year
        LEFT JOIN folio_finance.budget    ON budget.fiscalyearid = fiscal_year.id
        LEFT JOIN folio_finance.fund      ON fund.id             = budget.fundid
        LEFT JOIN folio_finance.fund_type ON fund_type.id        = fund.fundtypeid
        LEFT JOIN folio_finance.ledger    ON ledger.id           = fund.ledgerid
),
transactions AS (
    SELECT 
        transaction.id AS transaction_id,
        CASE 
            WHEN jsonb_extract_path_text(transaction.jsonb, 'transactionType') = 'Credit'
                THEN 
                    jsonb_extract_path_text(transaction.jsonb, 'amount') :: NUMERIC(19,2) * -1
                ELSE 
                    jsonb_extract_path_text(transaction.jsonb, 'amount') :: NUMERIC(19,2)
        END AS transaction_amount,
        jsonb_extract_path_text(transaction.jsonb, 'currency') AS transaction_currency,
        jsonb_extract_path_text(transaction.jsonb, 'sourceInvoiceId')::UUID AS source_invoice_id,
        jsonb_extract_path_text(transaction.jsonb, 'sourceInvoiceLineId')::UUID AS source_invoice_line_id,
        jsonb_extract_path_text(transaction.jsonb, 'fromFundId')::UUID as from_fund_id,
        jsonb_extract_path_text(transaction.jsonb, 'fiscalYearId')::UUID AS fiscal_year_id,
        jsonb_extract_path_text(transaction.jsonb, 'transactionType') AS transaction_type,
        transaction.expenseclassid AS transaction_expense_class_id,
        jsonb_extract_path_text(expense_class.jsonb, 'name') AS transaction_expense_class_name,
        jsonb_extract_path_text(expense_class.jsonb, 'code') AS transaction_expense_class_code,
        CASE
            WHEN jsonb_extract_path_text(transaction.jsonb, 'transactionType') = 'Credit'
                THEN 
                    transaction.tofundid
                ELSE
                    transaction.fromfundid
        END AS transaction_fund_id
    FROM 
        folio_finance.transaction
        LEFT JOIN folio_finance.expense_class ON expense_class.id = transaction.expenseclassid
    WHERE 
    (
           jsonb_extract_path_text(transaction.jsonb, 'transactionType') = 'Pending payment'
        OR jsonb_extract_path_text(transaction.jsonb, 'transactionType') = 'Payment'
        OR jsonb_extract_path_text(transaction.jsonb, 'transactionType') = 'Credit'
    )
),
invoice_lines__fund_distributions AS (
    SELECT 
        invoice_lines.id,
        jsonb_extract_path_text(fundDistributions.jsonb, 'code') AS code,
        jsonb_extract_path_text(fundDistributions.jsonb, 'value') :: NUMERIC(19,2) AS value,
        jsonb_extract_path_text(fundDistributions.jsonb, 'fundId') :: UUID AS fund_id,
        jsonb_extract_path_text(fundDistributions.jsonb, 'expenseClassId') :: UUID AS expense_class_id,
        jsonb_extract_path_text(fundDistributions.jsonb, 'distributionType') AS distribution_type
    FROM 
        folio_invoice.invoice_lines
        CROSS JOIN LATERAL jsonb_array_elements(jsonb_extract_path(invoice_lines.jsonb, 'fundDistributions')) WITH ORDINALITY AS fundDistributions (jsonb)
),
all_transactions AS (
    SELECT
        *
    FROM
        transactions
        LEFT JOIN finance_funds                      ON finance_funds.fund_id                              = transactions.transaction_fund_id
                                                    AND finance_funds.fiscal_year_id                       = transactions.fiscal_year_id             
        LEFT JOIN invoice_lines__fund_distributions  ON invoice_lines__fund_distributions.id               = transactions.source_invoice_line_id
                                                    AND invoice_lines__fund_distributions.expense_class_id = transactions.transaction_expense_class_id
        LEFT JOIN folio_invoice.invoices             ON invoices.id                                        = invoice_lines__fund_distributions.id
        LEFT JOIN folio_organizations.organizations  ON organizations.id                                   = jsonb_extract_path_text(invoices.jsonb, 'vendorId')::uuid 
    WHERE
        invoice_lines__fund_distributions.expense_class_id IS NOT NULL 
        AND 
        ((finance_funds.fiscal_year = (SELECT fiscal_year_name FROM parameters)) OR ((SELECT fiscal_year_name FROM parameters) = ''))
        AND 
        ((finance_funds.ledger_code = (SELECT ledger_name FROM parameters)) OR ((SELECT ledger_name FROM parameters) = ''))
        AND 
        ((finance_funds.budget_name = (SELECT budget_name FROM parameters)) OR ((SELECT budget_name FROM parameters) = ''))
        AND 
        ((finance_funds.fund_code = (SELECT fund_name FROM parameters)) OR ((SELECT fund_name FROM parameters) = ''))
        AND 
        ((transactions.transaction_expense_class_name = (SELECT expense_class_name FROM parameters)) OR ((SELECT expense_class_name FROM parameters) = ''))
        AND 
        ((transactions.transaction_expense_class_code = (SELECT expense_class_code FROM parameters)) OR ((SELECT expense_class_code FROM parameters) = ''))
        AND 
        ((jsonb_extract_path_text(organizations.jsonb, 'code')  = (SELECT vendor_code FROM parameters)) OR ((SELECT vendor_code FROM parameters) = ''))
        AND 
        ((jsonb_extract_path_text(organizations.jsonb, 'name')  = (SELECT vendor_name FROM parameters)) OR ((SELECT vendor_name FROM parameters) = ''))
    --
    UNION 
    --
    SELECT
        *
    FROM
        transactions
        LEFT JOIN finance_funds                      ON finance_funds.fund_id                              = transactions.transaction_fund_id
                                                    AND finance_funds.fiscal_year_id                       = transactions.fiscal_year_id             
        LEFT JOIN invoice_lines__fund_distributions  ON invoice_lines__fund_distributions.id               = transactions.source_invoice_line_id
                                                    AND invoice_lines__fund_distributions.expense_class_id = transactions.transaction_expense_class_id
        LEFT JOIN folio_invoice.invoices             ON invoices.id                                        = invoice_lines__fund_distributions.id
        LEFT JOIN folio_organizations.organizations  ON organizations.id                                   = jsonb_extract_path_text(invoices.jsonb, 'vendorId')::uuid 
    WHERE
        invoice_lines__fund_distributions.expense_class_id IS NULL 
        AND 
        ((finance_funds.fiscal_year = (SELECT fiscal_year_name FROM parameters)) OR ((SELECT fiscal_year_name FROM parameters) = ''))
        AND 
        ((finance_funds.ledger_code = (SELECT ledger_name FROM parameters)) OR ((SELECT ledger_name FROM parameters) = ''))
        AND 
        ((finance_funds.budget_name = (SELECT budget_name FROM parameters)) OR ((SELECT budget_name FROM parameters) = ''))
        AND 
        ((finance_funds.fund_code = (SELECT fund_name FROM parameters)) OR ((SELECT fund_name FROM parameters) = ''))
        AND 
        ((transactions.transaction_expense_class_name = (SELECT expense_class_name FROM parameters)) OR ((SELECT expense_class_name FROM parameters) = ''))
        AND 
        ((transactions.transaction_expense_class_code = (SELECT expense_class_code FROM parameters)) OR ((SELECT expense_class_code FROM parameters) = ''))
        AND 
        ((jsonb_extract_path_text(organizations.jsonb, 'code')  = (SELECT vendor_code FROM parameters)) OR ((SELECT vendor_code FROM parameters) = ''))
        AND 
        ((jsonb_extract_path_text(organizations.jsonb, 'name')  = (SELECT vendor_name FROM parameters)) OR ((SELECT vendor_name FROM parameters) = ''))
)
SELECT
    SUM(all_transactions.transaction_amount) AS expenses,
    all_transactions.transaction_currency AS currency,
    COUNT(all_transactions.transaction_id) AS count_transactions,
    all_transactions.fiscal_year
FROM 
    all_transactions
GROUP BY 
    currency,
    fiscal_year
ORDER BY 
    fiscal_year DESC
```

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


DBS 235 - 409 | Subject Statistics
--------------------


19.1\. General
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.2\. Philosophy
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.3\. Psychology
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.4\. Religion and theology
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.5\. Pedagogy, education, teaching
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.6\. Sociology, society, statistics
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.7\. Politics, public administration, military
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.8\. Economy, work, tourism industry
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.9\. Law
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.10\. Nature, natural science in general
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.11\. Mathematics
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.12\. Informatics, cybernetics
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.13\. Physics, astronomy
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.14\. Chemistry
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.15\. Earth Sciences, Mining
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.16\. Biology
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.17\. Medicine, veterinary medicine
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.18\. Technology, basics
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.19\. Mechanical engineering including materials science, production engineering, transport technology, microtechnology, process engineering
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.20\. Electrical engineering including electronics, communication technology, energy technology
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.21\. Civil engineering, mining engineering
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.22\. Agricultural and forestry science, household and nutritional science, food technology
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.23\. Environmental protection, spatial planning, landscape design
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.24\. Architecture, fine arts, photography
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.25\. Music, theater, dance, film
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.26\. Sport
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.27\. General and comparative linguistics and literature
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.28\. English language and literature
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.29\. German Linguistics and Literature
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.30\. Romance Linguistics and Literature
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.31\. Classical Linguistics and Literature
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.32\. Slavic and Baltic Linguistics and Literature
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.33\. Linguistics and literature of other languages
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.34\. Archaeology, history, including social and economic history
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]


19.35\. Geography, local and regional studies, travel, atlases, folk and ethnology
--------------------

[[top](#dbs---deutsche-bibliotheksstatistik-german-library-statistics)]