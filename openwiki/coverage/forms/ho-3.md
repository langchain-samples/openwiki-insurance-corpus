---
type: coverage form comparison
title: HO-3 Form Line
description: Compares the HO-3 Homeowners 3 Special Form editions 2011-05, 2018-09, and 2024-03. Tracks edition governance, property and liability coverage, exclusions, conditions, settlement, supported endorsement interactions, and the associated filing memoranda.
tags: [HO-3, homeowners insurance, form edition, property coverage, personal liability]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-6a71dbfe57881e21b8a0e5ea
    resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - id: openwiki-source-e727058d16eee86c951e380a
    resource: repo://forms/HO/MS/HO-3/2011-05.md
  - id: openwiki-source-f4ebd2ece3eaf490178dfc41
    resource: repo://forms/HO/MS/HO-3/2018-09.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-7433017bf6321ec1bc9e4bb0
    resource: repo://memoranda/HO-3-2018-09.md
  - id: openwiki-source-9a9291b2de270f91ca242ea5
    resource: repo://memoranda/HO-3-2024-03.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---
# HO-3 Form Line

The HO-3 line is a **coverage** form family. The edition in force is determined by the policy's effective date, not by the date on which a claim is adjusted:

```mermaid
flowchart TD
    P["Policy effective date"] --> A["Before 2018-09-01"]
    P --> B["2018-09-01 through 2024-02-29"]
    P --> C["On or after 2024-03-01"]
    A --> F1["HO-3 2011-05 governs"]
    B --> F2["HO-3 2018-09 governs"]
    C --> F3["HO-3 2024-03 governs"]
```

*The decision path reflects the supersession notices and effective dates in the three forms.*

The 2011-05 form says that it is “SUPERSEDED by HO-3 Homeowners 3 — Special Form (Edition 2018-09) for policies effective on or after 2018-09-01” but “remains in force for policies written under it” ([2011-05, notice and metadata](../../../forms/HO/MS/HO-3/2011-05.md#L1-L8)). The 2018-09 form uses the same treatment for 2024-03: it is superseded for policies effective on or after 2024-03-01 but remains in force for policies written under it ([2018-09, notice and metadata](../../../forms/HO/MS/HO-3/2018-09.md#L1-L8)). The 2024-03 form is the current seed edition and has an effective date of 2024-03-01 ([2024-03, metadata](../../../forms/HO/MS/HO-3/2024-03.md#L1-L8)). Do not silently substitute newer wording for a superseded policy; compare the policy's edition and its attached state or optional forms first. See also [editions and state attachments](../../policy-assembly/editions-and-state-attachments.md).

## Edition-at-a-glance

| Edition | Governing period in this line | Main drafting/coverage signal | Filing memorandum |
| --- | --- | --- | --- |
| **2011-05** | Policies written under the edition before 2018-09-01 | Broad base agreement, open-peril Section I organization, and the original lower special limits | No HO-3-2011 memorandum is included in the assigned source set; preserve its wording from the form itself |
| **2018-09** | Policies effective 2018-09-01 through 2024-02-29 | Reorganized and clarified coverages, explicit claim-handling and settlement language, and revised Section II terminology | [HO-3-2018-09 memorandum](../../../memoranda/HO-3-2018-09.md) |
| **2024-03** | Policies effective on or after 2024-03-01 | More explicit coverage grants, larger selected Section I sublimits, a $1,000 base Section I deductible, and expanded Section II exclusions and conditions | [HO-3-2024-03 memorandum](../../../memoranda/HO-3-2024-03.md) |

The memoranda describe the 2018 filing as a clarification and coordination exercise, while the 2024 filing emphasizes direct coverage wording, clearer exclusions and conditions, and internal consistency ([2018 memorandum, M.1.1–M.1.12](../../../memoranda/HO-3-2018-09.md#L13-L66); [2024 memorandum, M.1.1–M.1.21](../../../memoranda/HO-3-2024-03.md#L13-L60)). Those summaries are filing explanations, not a license to treat every editorial explanation as an expansion of coverage.

## Agreement, definitions, and policy architecture

The **2011-05** agreement states the core property grant as coverage for “direct physical loss to covered property caused by a covered cause of loss,” separately promises payment of covered damages for which an insured is legally responsible, and states that the insurer will provide a defense when the agreement requires it ([2011-05 AGR](../../../forms/HO/MS/HO-3/2011-05.md#L10-L24)). Its definitions are compact and include actual cash value, replacement cost, occurrence, residence premises, insured, insured location, business, motor vehicle, residence employee, bodily injury, property damage, sudden and accidental, and vacant ([2011-05 definitions](../../../forms/HO/MS/HO-3/2011-05.md#L26-L61)).

The **2018-09** agreement makes the policy's component parts explicit: the policy consists of its provisions, endorsements, and Declarations; the Declarations identify the residence premises, limits, and deductible; and coverage is determined under the terms in force when the loss occurs ([2018-09 AGR.1–AGR.8](../../../forms/HO/MS/HO-3/2018-09.md#L10-L22)). It adds express provisions for concealment or misrepresentation, assignment, legal action, and conformity to law ([2018-09 AGR.9–AGR.13](../../../forms/HO/MS/HO-3/2018-09.md#L23-L35)). The filing memorandum says the revision was intended to align terms, clarify covered property, conditions, exclusions, valuation, replacement-cost eligibility, roof settlement, mortgage interests, deductibles, and claim duties ([2018 memorandum, M.1.1–M.1.18](../../../memoranda/HO-3-2018-09.md#L13-L45)).

The **2024-03** agreement separates the property and liability grants: it promises direct physical loss to covered property caused by a covered peril, and damages for which an insured is legally liable because of bodily injury or property damage caused by an occurrence. It also states the defense obligation and a prejudice-based consequence for failure to perform post-loss duties ([2024-03 AGR.1–AGR.13](../../../forms/HO/MS/HO-3/2024-03.md#L10-L35)). Its definitions expressly address the policy-period occurrence, resident and permissive-use aspects of “insured,” qualifying insured locations, business conducted away from the residence, road-use characteristics of motor vehicles, and the difference between physical, emotional, reputational, and financial injury ([2024-03 definitions](../../../forms/HO/MS/HO-3/2024-03.md#L37-L95)). The filing memorandum identifies the corresponding changes as alignment of definitions, residence-premises treatment, business terminology, motor-vehicle characteristics, occurrence, vacancy, replacement cost, actual cash value, fungi, and collapse ([2024 memorandum, M.2.1–M.2.22](../../../memoranda/HO-3-2024-03.md#L77-L121)).

## Section I property coverage

### Dwelling, other structures, and personal property

All three editions retain the familiar structure of Coverage A through Coverage D, but the operative descriptions change materially.

* **Coverage A and B.** The 2011 form describes the dwelling and attached structures and sets Coverage B at ten percent of Coverage A ([2011-05 A.1–A.7 and B.1–B.4](../../../forms/HO/MS/HO-3/2011-05.md#L65-L128)). The 2018 form expressly ties the dwelling to the Declarations, treats building and outdoor equipment as covered property, states the 80-percent insured-to-value threshold, and separately explains other-structure separation, business use, and rental use ([2018-09 A.1–A.11 and B.1–B.18](../../../forms/HO/MS/HO-3/2018-09.md#L85-L207)). The 2024 form keeps the ten-percent Coverage B limit but makes ownership or insurable interest, separation, private use, and business/rental limitations explicit ([2024-03 A.1–A.10 and B.1–B.12](../../../forms/HO/MS/HO-3/2024-03.md#L97-L215)). The 2018 memorandum characterizes these changes as clarification of attached structures, materials, other structures, business use, and rental use rather than a new blanket grant ([2018 memorandum, M.3.1–M.3.10](../../../memoranda/HO-3-2018-09.md#L149-L185)).
* **Coverage C.** The 2011 form covers personal property owned or used by an insured “while it is anywhere in the world” and sets the limit at 50 percent of the dwelling limit ([2011-05 C.1–C.2](../../../forms/HO/MS/HO-3/2011-05.md#L183-L188)). The 2018 form keeps the 50-percent limit but separately addresses property of guests, off-premises property, newly acquired property, and property under repair ([2018-09 C.1–C.5 and C.26–C.31](../../../forms/HO/MS/HO-3/2018-09.md#L209-L223); [2018-09 C.26–C.31](../../../forms/HO/MS/HO-3/2018-09.md#L261-L273)). The 2024 form describes household property and expressly covers guest or household-employee property at the residence premises only when other insurance does not apply ([2024-03 C.1–C.4](../../../forms/HO/MS/HO-3/2024-03.md#L217-L227)).
* **Coverage D.** The 2011 form covers additional living expense and fair rental value up to 20 percent of Coverage A ([2011-05 D.1–D.4](../../../forms/HO/MS/HO-3/2011-05.md#L305-L315)). The 2018 form retains 20 percent but makes “unfit for its intended use,” reasonable comparable housing, reduced expenses, rental value, and civil-authority damage to neighboring premises more explicit ([2018-09 D.1–D.15](../../../forms/HO/MS/HO-3/2018-09.md#L327-L383)). The 2024 form preserves the 20-percent limit while organizing temporary living arrangements, rental income, civil authority, mitigation, and the return to normal use as separate conditions ([2024-03 D.1–D.24](../../../forms/HO/MS/HO-3/2024-03.md#L355-L403)).

### Selected Section I sublimits and additional coverages

The following are material, stated limits. They are not interchangeable across editions:

| Item | 2011-05 | 2018-09 | 2024-03 |
| --- | ---: | ---: | ---: |
| Money and precious metals | $200 | $250 | $300 |
| Theft of jewelry, watches, precious stones | $1,000 | $1,500 | $2,000 |
| Theft of firearms | $2,000 | $2,500 | $3,000 |
| Watercraft and trailers | $1,000 | $1,500 | $1,500 |
| Theft of silverware/goldware/pewterware | $2,500 | $2,500 | $3,000 |
| Business property at residence premises | $2,500 | $3,000 | $3,000 |
| Electronic apparatus in a motor vehicle | $1,000 | $1,500 | $1,500 |
| Debris removal additional amount | 5% | 5% | 10% |
| Trees, shrubs, and plants aggregate | 5% of Coverage A | 5% of Coverage A | 10% of Coverage A |
| Any one tree, shrub, or plant | $500 | $750 | $1,000 |
| Fire department service charge | $500 | $750 | $1,000 |
| Credit-card/forgery loss | $500 | $1,000 | $1,500 |
| Loss assessment | $1,000 | $1,500 | $2,000 |
| Ordinance or law | 10% of Coverage A | 10% of Coverage A | 15% of Coverage A |
| Grave markers | $5,000 | $5,000 | $7,500 |
| Refrigerated property | $500 | $1,000 | $1,500 |

The 2011 figures are stated in Coverage C and Additional Coverages ([2011-05 C.21–C.28](../../../forms/HO/MS/HO-3/2011-05.md#L225-L240); [2011-05 E.1–E.11](../../../forms/HO/MS/HO-3/2011-05.md#L357-L377)). The 2018 figures are stated in Coverage C and E.2, E.5–E.6, E.24, E.35, E.39, E.43, E.47, E.50, and E.53 ([2018-09 C.16–C.23](../../../forms/HO/MS/HO-3/2018-09.md#L241-L255); [2018-09 additional limits](../../../forms/HO/MS/HO-3/2018-09.md#L381-L483)). The 2024 figures are stated in Coverage C and E.1, E.3, E.5, E.14, E.16, E.18, E.20–E.22 ([2024-03 C.22–C.34](../../../forms/HO/MS/HO-3/2024-03.md#L261-L285); [2024-03 additional limits](../../../forms/HO/MS/HO-3/2024-03.md#L407-L449)). The 2024 memorandum expressly records the 2024 limit changes, including 10-percent debris removal, 10-percent landscaping, $1,000 per plant, $1,000 fire department charge, $1,500 card/forgery, $2,000 assessment, 15-percent ordinance or law, $7,500 grave markers, and $1,500 refrigerated property ([2024 memorandum, M.3.1–M.3.13](../../../memoranda/HO-3-2024-03.md#L123-L149)).

The editions also differ in the amount of additional-coverage detail. The 2011 form groups protective repairs, removal, fire response, temporary protection, and water-related loss under Section I ([2011-05 E.1–E.50](../../../forms/HO/MS/HO-3/2011-05.md#L355-L455)). The 2018 form expands and separates debris, tree removal, temporary repairs, moving/storage, loss of use, emergency services, landlord furnishings, grave markers, refrigeration, and repair-access expenses ([2018-09 E.1–E.72](../../../forms/HO/MS/HO-3/2018-09.md#L377-L521)). The 2024 form keeps those subjects but changes several limits and makes each payment subject to its stated cause, condition, and applicable limit ([2024-03 E.1–E.30](../../../forms/HO/MS/HO-3/2024-03.md#L405-L465)). Treat an added sentence as a limit or condition only where the edition actually says so; the memoranda repeatedly describe these changes as clarification and coordination ([2018 memorandum, M.3.39–M.3.70](../../../memoranda/HO-3-2018-09.md#L219-L301); [2024 memorandum, M.3.14–M.3.31](../../../memoranda/HO-3-2024-03.md#L149-L187)).

## Perils and Section I exclusions

The 2011 Section I peril language states open-peril coverage for direct physical loss unless excluded or limited, then separately lists exclusions for ordinance or law, earth movement, subsurface water, flood, sewer backup, power failure, neglect, war, nuclear hazard, pollutants, wear and tear, settling, animals, freezing, seepage, and other causes ([2011-05 P.1–P.16](../../../forms/HO/MS/HO-3/2011-05.md#L457-L490); [2011-05 X.1–X.16](../../../forms/HO/MS/HO-3/2011-05.md#L599-L629)).

The 2018 form consolidates and expands the exclusion presentation. Examples include a 30-day vacancy trigger for vandalism, theft restrictions for construction, separate treatment of power failure, mold and microbial matter, mechanical breakdown, faulty work, business and farming, vehicle/watercraft/aircraft use, and electronic-data and cyber-related loss ([2018-09 X.1–X.25](../../../forms/HO/MS/HO-3/2018-09.md#L625-L681); [2018-09 X.40–X.92](../../../forms/HO/MS/HO-3/2018-09.md#L703-L809)). The filing memorandum says that the purpose was to distinguish excluded causes from ensuing covered loss, clarify concurrent-cause treatment, and identify the water, earth movement, power failure, governmental action, business, pollutant, microbial, and construction conditions ([2018 memorandum, M.4.1–M.4.23](../../../memoranda/HO-3-2018-09.md#L379-L425); [2018 memorandum, M.4.74–M.4.120](../../../memoranda/HO-3-2018-09.md#L523-L619)).

The 2024 form retains the core exclusions but directly ties selected exclusions to endorsements and adds more detailed technology, utility, safeguard, controlled-substance, and property-condition language. It says ordinance-or-law loss is excluded **unless an ordinance or law endorsement is attached** ([2024-03 X.1–X.3](../../../forms/HO/MS/HO-3/2024-03.md#L579-L585)); sewer, drain, and sump-backup loss is excluded **unless a water backup endorsement is attached** ([2024-03 X.7–X.11](../../../forms/HO/MS/HO-3/2024-03.md#L591-L603)); and fungi, wet rot, dry rot, or bacteria remain excluded except as provided by a limited fungi endorsement ([2024-03 X.28–X.32](../../../forms/HO/MS/HO-3/2024-03.md#L635-L643)). The memorandum describes these as clarified relationships between exclusions, resulting damage, endorsement treatment, and maintenance or sudden-loss analysis—not as automatic coverage in the base form ([2024 memorandum, M.4.1–M.4.17](../../../memoranda/HO-3-2024-03.md#L353-L389); [2024 memorandum, M.4.18–M.4.38](../../../memoranda/HO-3-2024-03.md#L389-L431)).

## Settlement and Section I conditions

The shared settlement architecture is: establish covered direct physical loss, apply limits and deductibles, satisfy post-loss duties, then use the edition's repair, replacement, actual-cash-value, appraisal, mortgage, other-insurance, and legal-action provisions. The wording is not interchangeable.

* **2011-05:** the deductible minimum is $500; the insured must give prompt notice, protect property, provide a signed sworn proof of loss within 60 days after request, and cooperate. Appraisal determines the amount of loss, not coverage, and payment is due within 60 days after agreement, final judgment, or filing of an appraisal award ([2011-05 S.1–S.18](../../../forms/HO/MS/HO-3/2011-05.md#L785-L821); [2011-05 S.29–S.40](../../../forms/HO/MS/HO-3/2011-05.md#L841-L864)).
* **2018-09:** the same $500 deductible floor remains, but the conditions are reorganized into a much more detailed claim workflow: records and authorizations, inventory, actual cash value and claimed amount by item, recovery rights, proof of loss, inspection, appraisal, undisputed payment, mortgageholders, assignment, other insurance, and electronic information. Appraisal is expressly limited to amount of loss, payment follows agreement, a binding award, or final judgment, and payment is due within 60 days ([2018-09 S.1–S.30](../../../forms/HO/MS/HO-3/2018-09.md#L811-L869); [2018-09 S.46–S.67](../../../forms/HO/MS/HO-3/2018-09.md#L901-L943)).
* **2024-03:** the base Section I deductible floor increases to $1,000, and the form states that the deductible is applied under the policy and applicable endorsement. It sets a 90-day proof-of-loss deadline after request, expressly treats the deductible, windstorm and hail percentage, payment, appraisal, mortgage, subrogation, other insurance, and legal action as separate conditions, and gives payment within 60 days after agreement, final judgment, or the appraisal event ([2024-03 S.13–S.18](../../../forms/HO/MS/HO-3/2024-03.md#L735-L749); [2024-03 S.29–S.52](../../../forms/HO/MS/HO-3/2024-03.md#L767-L815)). The 2024 memorandum specifically identifies the $1,000 minimum, multi-cause deductible handling, and the distinction between post-loss duties and policy-term duties ([2024 memorandum, M.1.6–M.1.7 and M.1.22–M.1.24](../../../memoranda/HO-3-2024-03.md#L25-L38)).

For replacement cost, do not back-port 2024 wording. The 2018 Coverage A provision states an 80-percent threshold and permits actual-cash-value settlement when the threshold and other conditions are not met ([2018-09 A.5](../../../forms/HO/MS/HO-3/2018-09.md#L93-L99)). The 2024 form again states the 80-percent threshold, but adds a roof-surfacing settlement rule and names an actual-cash-value roof schedule endorsement as the exception ([2024-03 A.10–A.13](../../../forms/HO/MS/HO-3/2024-03.md#L115-L125)). The 2018 memorandum explains the relationship between replacement-cost eligibility, initial payment, depreciation, repair/replacement, and roof settlement ([2018 memorandum, M.4.33–M.4.45](../../../memoranda/HO-3-2018-09.md#L437-L469)).

## Section II: liability, medical payments, and additional coverages

### Coverage E and Coverage F

The **2011-05** liability grant pays damages for which an insured is legally liable because of bodily injury or property damage caused by an occurrence and provides a defense for a claim or suit; the defense ends when the applicable limit is exhausted ([2011-05 E.1–E.8](../../../forms/HO/MS/HO-3/2011-05.md#L947-L964)). Coverage F pays necessary medical expenses without regard to legal liability when the stated insured-location, activity, residence-employee, or animal connections exist, with the three-year expense window ([2011-05 F.1–F.18](../../../forms/HO/MS/HO-3/2011-05.md#L997-L1033)).

The **2018-09** form preserves that basic grant but more explicitly defines bodily injury, property damage, occurrence, suit, coverage territory, defense expenses, and the exhaustion point for the defense obligation ([2018-09 E.1–E.10](../../../forms/HO/MS/HO-3/2018-09.md#L973-L1000)). It separately identifies Coverage F's accident, three-year medical-expense period, insured-location and off-premises triggers, residence employee and animal triggers, and exclusions ([2018-09 F.1–F.27](../../../forms/HO/MS/HO-3/2018-09.md#L1039-L1093)). The filing memorandum says the change was meant to distinguish damages from defense, clarify business, professional-service, contractual, vehicle, watercraft, aircraft, controlled-substance, communicable-disease, and abuse exclusions, and state the insurer's requested-expense and cooperation boundaries ([2018 memorandum, M.5.10–M.5.30](../../../memoranda/HO-3-2018-09.md#L621-L683)).

The **2024-03** form states that liability applies to an occurrence at an insured location or personal activities, applies separately to each insured without increasing the limit, and ends the defense when payment exhausts the limit ([2024-03 E.1–E.6](../../../forms/HO/MS/HO-3/2024-03.md#L933-L958)). Its Coverage F continues no-fault medical payments and the three-year period but states the qualifying locations, activities, residence employee, and animal circumstances in a more segmented way ([2024-03 F.1–F.20](../../../forms/HO/MS/HO-3/2024-03.md#L983-L1025)). The filing memorandum identifies the intended changes as a clearer grant, definitions for injury, property damage, occurrence, motor vehicle, watercraft, and coverage territory, an explicit separate-insured treatment, and clearer defense and medical-payments duties ([2024 memorandum, M.5.1–M.5.29](../../../memoranda/HO-3-2024-03.md#L553-L621)).

### Section II exclusions and additional coverages

The liability exclusions become progressively more explicit. In 2011, Section II separately addresses expected or intended injury, business, professional services, aircraft, watercraft, motor vehicles, controlled substances, workers compensation, owned or controlled property, abuse, and communicable disease ([2011-05 II.X.1–II.X.70](../../../forms/HO/MS/HO-3/2011-05.md#L1035-L1175)). In 2018, the form adds or expands exclusions and exceptions for occasional rental, premises not qualifying as an insured location, vehicle and watercraft characteristics, abuse-related supervision and reporting, pollutants, electronic data, and contractual or employment-related liability ([2018-09 II.X.1–II.X.50](../../../forms/HO/MS/HO-3/2018-09.md#L1095-L1195)). In 2024, the form further spells out racing, commercial carriage, rental, watercraft horsepower and length, alcohol, pollutants and cleanup, lead/asbestos/microbial matter, privacy and publication, electronic data, employment practices, punitive damages, and agricultural or business operations ([2024-03 II.X.1–II.X.55](../../../forms/HO/MS/HO-3/2024-03.md#L1025-L1135)).

The Section II additional coverages also change in scope and limit. The 2018 provision for damage to property of others is capped at $1,000 ([2018-09 II.10–II.20](../../../forms/HO/MS/HO-3/2018-09.md#L1211-L1239)); the 2024 provision raises the stated cap to $2,000 and makes the occurrence requirement explicit ([2024-03 II.6–II.10](../../../forms/HO/MS/HO-3/2024-03.md#L1145-L1157)). The 2024 additional-coverages section also conditions emergency aid, property damage of others, loss assessment, civil-authority expense, debris, tree removal, reasonable repairs, and fire-department charges on the applicable covered event and policy conditions ([2024-03 II.1–II.36](../../../forms/HO/MS/HO-3/2024-03.md#L1137-L1211)).

## Endorsements: modify, write back, or preserve only when the text supports it

An endorsement is not automatically part of the HO-3 base form. The 2018 form defines the policy as including applicable endorsements and says a policy provision may be changed only by an endorsement issued by the insurer ([2018-09 AGR.1](../../../forms/HO/MS/HO-3/2018-09.md#L10-L13); [2018-09 S.67](../../../forms/HO/MS/HO-3/2018-09.md#L945-L947)). The 2024 form uses the same written-change boundary and expressly makes several base exclusions conditional on attached endorsements ([2024-03 S.66–S.68](../../../forms/HO/MS/HO-3/2024-03.md#L865-L873)). Therefore:

* **Water backup:** the 2024 base form excludes sewer, drain, and sump-system backup unless a water backup endorsement is attached. The assigned HO 04 90 2027-01 form says in its preamble that it “modifies the insurance provided under your policy” and its Coverage Provided section grants direct physical loss caused by water backup or sump discharge/overflow ([HO 04 90 2027-01 W.0](../../../forms/HO/MS/HO-04-90/2027-01.md#L14-L22); [HO 04 90 2027-01 W.1](../../../forms/HO/MS/HO-04-90/2027-01.md#L62-L78)). Describe it as modifying the base exclusion and providing the stated endorsement coverage—not as removing every water exclusion. The earlier 2010-10 form likewise granted direct physical loss for water backup or sump discharge/overflow, but its organization and wording are superseded as an endorsement reference for later policy assemblies ([HO 04 90 2010-10 W.1](../../../forms/HO/MS/HO-04-90/2010-10.md#L35-L55)). See [water backup](../perils/water-backup.md).
* **Ordinance or law:** the 2024 base exclusion expressly says coverage may apply when an ordinance-or-law endorsement is attached ([2024-03 X.2](../../../forms/HO/MS/HO-3/2024-03.md#L581-L585)). The base form's Section I additional coverage is still a separate stated 15-percent provision ([2024-03 E.18](../../../forms/HO/MS/HO-3/2024-03.md#L439-L443)). The evidence supports saying that an endorsement can modify or add ordinance-or-law treatment; it does not support saying that the endorsement automatically replaces the base provision in every respect.
* **Roof surfacing:** the 2024 Coverage A text preserves ordinary dwelling settlement unless an actual-cash-value roof schedule endorsement is attached ([2024-03 A.13](../../../forms/HO/MS/HO-3/2024-03.md#L121-L125)). Call that endorsement a modifying limitation or settlement schedule only when it is actually attached; the base HO-3 text preserves ordinary dwelling settlement absent that attachment.
* **State amendatories and premium:** the 2024 conditions state that state amendatory endorsements control to the extent of a conflict for listed windstorm and hail deductible rules ([2024-03 S.88–S.95](../../../forms/HO/MS/HO-3/2024-03.md#L887-L901)). The 2024 memorandum says applicable endorsements remain reflected in premium ([2024 memorandum, M.7.1–M.7.9](../../../memoranda/HO-3-2024-03.md#L703-L723)). That supports describing endorsements as modifying the policy and preserving rating treatment, not as silently rewriting an edition for every policy.

For related assembly comparisons, use [HO-4 Form Line](ho-4.md), [property A–D](../parts/property-a-d.md), and [liability E–F](../parts/liability-e-f.md).

## Filing memorandum takeaways

The memoranda are useful for intent and filing-level impact, but the form text controls the coverage comparison:

1. **2018-09 filing:** the memorandum identifies a **3 percent filed rate change**, while retaining rating treatment for selected coverages, deductibles, location, construction, occupancy, protection, territory, limits, exclusions, and endorsements ([2018 memorandum, M.7.1–M.7.17](../../../memoranda/HO-3-2018-09.md#L777-L849)).
2. **2024-03 filing:** the memorandum identifies a **5 percent filed rate change**, explains that rate and premium remain distinct, and says that eligibility, location, limits, deductibles, optional coverage, endorsements, credits, surcharges, and policy changes continue to affect premium where applicable ([2024 memorandum, M.7.1–M.7.20](../../../memoranda/HO-3-2024-03.md#L703-L765)).
3. **Why the text grew:** both memoranda repeatedly describe reorganizing, clarifying, and coordinating definitions, limits, exclusions, conditions, loss settlement, claim duties, and liability terms. A longer 2024 provision is therefore not, by itself, proof of broader coverage. Compare the exact edition provision and any attached endorsement before concluding that an exclusion was written back or that a limit was expanded.

## Practical comparison rule

For a claim or policy review, identify the effective-date edition, read its Declarations and endorsements, then compare the relevant provision in this order: coverage grant, definitions, covered peril or occurrence, exclusions, exceptions and endorsement text, limit or deductible, conditions, and settlement. Preserve the superseded wording in the edition-specific source links above. This avoids the most consequential error in an HO-3 comparison: applying a 2024 limit, deductible, exclusion, or endorsement trigger to a 2011-05 or 2018-09 policy.
