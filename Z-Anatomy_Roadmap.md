# Z-Anatomy: vision, business model and roadmap

*Last updated: 2026-12-11*

## Contents

1. [Long-term vision](#long-term-vision)
2. [Business model and licensing](#business-model-and-licensing)
3. [Roadmap](#roadmap)

---

# Long-term vision

## Ambition

Z-Anatomy aims to become a general viewer for complex 3D models. Any model organized according to an open, documented standard could be explored in it, and anatomy would be only the first domain. The same app could present a machine, a building, a geological structure or a cell, as long as the file follows the standard.

## A standard for structured 3D files

A compatible file combines the 3D geometry with a layer of structured information:

- **Layers and hierarchy:** collections and sub-collections that can be shown, hidden or isolated.
- **Definitions:** a text for every structure, with hyperlinks between related structures.
- **Labels:** anchored annotations with leader lines, organized in parent-child relationships.
- **Color codes:** materials that carry meaning, such as system, type or status.
- **Media:** videos and images associated with a structure.
- **Languages:** official identifiers (such as TA2ID and NAVID in anatomy) are the stable reference. Names and definitions are translations that can be updated without re-exporting the model.
- **Filtered sections:** cutting planes that can be limited to chosen collections.
- **User notes:** annotations with a viewpoint, attached to a position in 3D space.

The Blender-to-Unity export pipeline will carry this information as explicit metadata, so it no longer depends on object names or on the Blender scene organization. Authors will be able to build a new model in Blender, fill in its data from a table (CSV), and load it into the app without changing the app's code.

## Anatomy as the reference domain

Anatomy remains the reference domain and the proving ground of the standard. The app aims to be the interactive equivalent of reference works such as the *Feneis* and of illustrated veterinary anatomy atlases. It offers:

- official terminology (Terminologia Anatomica 2, Nomina Anatomica Veterinaria) in several languages;
- correspondence between human and veterinary structures;
- consultation by region, system or structure, with free dissection.

## Learning mode

A learning mode will let students revise the subjects they choose, at a difficulty level suited to their knowledge and learning goals.

Learners will be able to select a chapter or topic to review, then choose a difficulty level, from introductory to advanced study. The experience will use the interactive 3D model to make revision more engaging and help learners become familiar with the structures they are studying.

The intended experience takes inspiration from the general concept of [Poke-A-Muscle](https://www.anatomyarcade.com/games/PAM/PAM.html): learning anatomy through active, game-like interaction with an anatomical representation. This is a reference for the overall learning experience, not a specification to reproduce its implementation, assets or detailed game mechanics. The exact activities and rules remain to be designed.

The same general approach could be adapted to any model that follows the standard. Teachers could also prepare their own chapters or subject lists for use in their own field.

## Principles

- **Open and free:** the standard, the tools and the app are documented and shared, with the license clearly visible.
- **Multilingual by design:** adding a language requires no change to the model.
- **Accessible:** the app runs locally and on the web (Windows, Mac, Linux, z-anatomy.com).
- **Robust:** structure identity depends on stable codes, not on names that change with language or revisions.

---

# Business model and licensing

Z-Anatomy is free software for the public interest. Its development is funded by donations, partnerships, commissioned work, training and collective funding campaigns, not by locking down access to the atlas. [Software in the Public Interest (SPI)](https://www.spi-inc.org/projects/z-anatomy/) hosts the project.

## Licences

The licence depends on each model's publication date and is indicated for each model:

- Models published **before 2027**: CC BY-SA 4.0.
- Models published **from 2027 onwards**: CC BY-NC-SA 4.0.

The applicable licence governs use, modification and redistribution. Some models prohibit commercial use. Paid services, sponsorships and commissioned work do not exempt anyone from licence requirements, including ShareAlike.

> Read the [full licensing document](https://docs.google.com/document/d/1peWW_7IiVgTTAwcI_auv38YSJ6qGWRuTMxzzhkRpXIk/edit?tab=t.0#heading=h.dxist1y53h8t) before starting a project.

## Ways to use, support and collaborate

The [full guide: how to use, support and collaborate](https://docs.google.com/document/d/1vEr0rKQdBe8EoU-WrbZ06LeP9Zig0FhvkxwH-zSGHoM/edit?tab=t.0) details every option.

| Your goal | What the project offers |
|---|---|
| Integrate Z-Anatomy images into your own solution | Produce your own images, request an image export, or request customised image processing. Integrating Z-Anatomy images into a proprietary solution requires prior written authorisation from the project. |
| Integrate Z-Anatomy into an application or commercial product | The project does not permit the integration of Z-Anatomy models into proprietary applications by default. Such an integration requires prior written commercial authorisation from the relevant rights holders. Any use of CC BY-SA 4.0 or CC BY-NC-SA 4.0 material must also remain consistent with the rights and obligations of the applicable licence. |
| Get a specific segmentation, model or modification | Commission the work and receive a proposal with scope, schedule and price. It grants no exclusive ownership and does not remove ShareAlike. |
| Fund and vote for the next anatomical model | Join collective funding campaigns. New models go under CC BY-SA 4.0 or CC BY-NC-SA 4.0, with no exclusive ownership for contributors. |
| Support the project financially | One-time or recurring donation through [SPI](https://www.spi-inc.org/projects/z-anatomy/). |
| Sponsor or partner as an organisation | Universities, hospitals, schools and companies can support development or specific projects. Partnerships may include acknowledgement or co-authorship in attribution. |
| Training or technical assistance | Training and support on model use, navigation, adaptation and educational workflows. |

**Rules**

- **Proprietary integration is not permitted by default.** Integrating Z-Anatomy models or images into a proprietary application or product requires prior written commercial authorisation from the relevant rights holders.
- Any commercial authorisation must be formalised in writing. It may define the permitted purpose, products, audience, territory, duration and/or usage limits. No written authorisation means that no additional permission has been granted by the project.
- **Open licences remain applicable.** These project conditions do not revoke or narrow rights already granted to users under an applicable Creative Commons licence. In particular, CC BY-SA 4.0 permits commercial reuse when its conditions are met, including ShareAlike for adaptations. CC BY-NC-SA 4.0 does not permit commercial reuse without separate permission from the relevant rights holders.
- Before integrating, adapting or redistributing any material, check the licence displayed for that specific model and for each third-party resource. Different models, images, texts and learning resources may have different rights holders or licences.
- When reusing or adapting licensed material, provide the required attribution, link to the licence, indicate changes and comply with ShareAlike where applicable. A separate agreement can only grant additional rights controlled by the relevant rights holders; it cannot cancel rights already granted to the public under an open licence.
- The reference to Poke-A-Muscle describes an inspiration for the broad learning experience. It does not grant permission to reuse its code, graphics, text, branding or other protected elements. Any such reuse would require checking the rights and obtaining permission where necessary.
- The project does not provide free individual licensing advice or informal permissions. Not sure which option applies? Describe your intended use to [gauthier.kervyn@z-anatomy.com](mailto:gauthier.kervyn@z-anatomy.com).
