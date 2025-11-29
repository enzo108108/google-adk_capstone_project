## google-adk Capstone Project - November 2025   TRACK: Concierge Agents


The project belongs to the Concierge Agents Track.

### HIGH_LEVEL Description

The project is aimed at giving a modern interactive online presence to a brick and mortar fashion shop.

Putting the multimodal fashion shop catalogue online  and allowing customers to browse it offer a significant expansion of the customer pool and reach.


### Summary Features

These are the summary features showcased:

1. Multimodal catalogue search + visualization to help users with clothes' recommendation
2. MultiAgent solution: `Orchestrator` + 3 `AgentTools`
3. Use of `custom tools` for: search; visualization, check stock and book appointments
4. Simple session and state management using `InMemorySessionService`
5. The solution implements a simple `guardrail` using `callback`, to make sure that users questions are always pertinent to fashion


### Solution benefits & Expected results

The key benefit is the ability to expand the customers reach for a traditional online shop, sharing the access to the shop catalogue with all users.

The multimodal recommendation is a modern up-to-date way to navigate a product catalogue to attract and keep users interest.

The solution will still require online advertising and SEO techniques to make users aware of the solution, but it offers great promise to maintain the connection with customers at all time.


### Future plans

The solution is eminently scalable and can heasily improved:

* Extending AI and multimodal capability: a customer may upload their photo and the clothes can be shown as directly weared to check on effects of style and colour.
* Adding ECommerce (the ability to directly purchase items) is a possibility but typical of the bottom of the market e.g. Temo; Amazon.
* Currently the memory of the solution is limited to the current session.  This could be extended creating a DB with customer choices and preferences.


### Technical note

The solution uses a simplified (1000 items in total) fashion catalogue: `detection-datasets/fashionpedia` as offered in hugging face https://huggingface.co/datasets/detection-datasets/fashionpedia

The solution uses `LanceDB` as the catalogue database using `open_clip` for visual similarity searches.


### High Level Architecture

![alt text](image.png)