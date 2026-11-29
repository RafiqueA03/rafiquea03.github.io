---
layout: page
title: Cross-Camera Colour Constancy
description: Sensor distance learning for camera-invariant illuminant estimation
importance: 1
category: imaging & vision
related_publications: true
---

Colour constancy models trained on one camera often fail on another because each sensor has different spectral sensitivities. For my master's thesis at Laboratoire Hubert Curien, I developed **sensor-invariant colour constancy** methods.

- I designed a new loss function based on **contrastive learning** that trains an auto-encoder to learn a distance between camera sensors.
- I built and deployed an [interactive web demo](https://icip25crosscameracolorconstancy.netlify.app/) of the full pipeline.

**[Try the demo →](https://icip25crosscameracolorconstancy.netlify.app/)**

Published at **IEEE ICIP 2025**.

**Related publications:** {% cite ahmed2025sensor %}
