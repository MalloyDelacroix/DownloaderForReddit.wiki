## Overview

In April 2023, Reddit announced significant changes to its API policy, transitioning from a free access model to a paid tier system. This shift aimed to monetize Reddit's (users) data, especially in light of its use by large AI models. However, the move had profound implications for third-party developers, moderators, and the broader Reddit community.

---

## Key API Changes

* **Introduction of Paid Access**: Starting July 1, 2023, Reddit began charging \$0.24 per 1,000 API calls for "high-usage" applications. Previously, the API was free for all developers since its inception in 2008.

* **Rate Limits**:

  * **OAuth-Authenticated Clients**: Limited to 100 queries per minute (QPM).
  * **Unauthenticated Clients**: Restricted to 10 QPM.

* **Restrictions on Mature Content**: As of July 5, 2023, access to mature content via the API was limited, affecting applications that displayed such content.

---

## Impact on Open-Source Applications

The new API pricing model rendered several popular third-party Reddit applications financially unsustainable:

* **Apollo**: Developer Christian Selig estimated costs up to $20 million annually under the new pricing, leading to the app's shutdown on June 30, 2023.

* **Reddit is Fun (RIF)**: Announced its closure, citing Reddit's "hostile treatment of developers" and the prohibitive API costs.

* **Sync for Reddit**: Also ceased operations due to the unsustainable financial model imposed by the API changes.

These closures significantly impacted users who relied on these apps for enhanced Reddit experiences, including better user interfaces and additional features not available in the official Reddit app.

---

## What Does This Have To Do With Downloader For Reddit?

While Downloader For Reddit is not on the same scale as the third-party apps previously mentioned, it has nonetheless been significantly affected by Reddit's API changes. We have implemented some mitigation strategies—such as allowing users to sign in with their Reddit account to benefit from the higher QPM rate, and disabling or restricting features that contributed to excessive API usage—but the overall quality of the application has suffered as a result.

Although Reddit's official documentation specifies limits of 10 QPM for unauthenticated clients and 100 QPM for authenticated ones, real-world testing does not consistently align with these numbers. More concerningly, the rate limiting behavior appears erratic and is not reliably communicated through the API responses, making debugging and error handling extremely difficult.

As a result, many issues reported by users trace back to these limitations and, in most cases, cannot be resolved without a significant time investment, if at all. This has left the future of Downloader For Reddit uncertain. However, I intend to maintain the application for as long as there is user interest. While some functionality has been lost or degraded, the continued support from the community is appreciated, and I felt it was important to provide this long-overdue explanation.



