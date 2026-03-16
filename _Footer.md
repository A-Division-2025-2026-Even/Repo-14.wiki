# 5. Concept Selection

## Pugh Chart

| Criteria | Weight | Servo Gate | Sliding Gate | Rotary Diverter (Datum) | Rotating Bin | Rack & Pinion |
|----------|--------|------------|--------------|---------------------------|--------------|---------------|
| Cost | 8 | ➖ | ➕ | 0 | 0 | ➖ |
| Ease of Fabrication | 7 | ➖ | ➕ | 0 | ➕ | ➖ |
| Compactness | 6 | 0 | ➕ | 0 | 0 | ➖ |
| Object Handling Stability | 9 | 0 | ➖ | 0 | ➕ | 0 |
| Ease of Use | 7 | 0 | ➕ | 0 | ➕ | 0 |
| Portability | 6 | 0 | 0 | 0 | 0 | ➖ |
| **Total Positive (Weighted)** |  | **0** | **28** | **0** | **23** | **0** |
| **Total Negative (Weighted)** |  | **15** | **9** | **0** | **0** | **27** |
| **Final Score** |  | **-15** | **19** | **0** | **23** | **-27** |
---

## 5.1 Justification for the Scores Given

| Design | Objective | Score Allocated | Justification for the Score |
|--------|-----------|----------------|------------------------------|
| Servo Gate | Cost | ➖ | Requires servo motor and electronic control components which increase the overall system cost compared to the datum design. |
|  | Ease of Fabrication | ➖ | Integration of servo mounting and electronic control makes fabrication more complex. |
| | Compactness | 0 | Occupies approximately the same space as the rotary diverter mechanism. |
|  | Object Handling Stability | 0 | Sorting performance and object guidance are similar to the datum mechanism. |
|  | Ease of Use | 0 | Operation and control are similar to the datum design. |
|  | Portability | 0 | Frame structure and overall size are comparable to the datum system. |
| Sliding Gate | Cost | ➕ | Sliding mechanism uses fewer components and simpler actuation, making it slightly cheaper than the datum. |
|  | Ease of Fabrication | ➕ | Simple linear sliding components make the mechanism easy to manufacture and assemble. |
|  | Compactness | ➕ | Sliding mechanism allows a relatively compact arrangement compared to the datum design. |
|  | Object Handling Stability | ➖ | Sliding movement may cause objects to misalign or jam during sorting. |
|  | Ease of Use | ➕ | Simple mechanical movement makes the system easy to operate. |
|  | Portability | 0 | Overall system size remains similar to the datum mechanism. |
| Rotary Diverter (Datum) | Cost | 0 | Used as the reference design for comparison with other concepts. |
|  | Ease of Fabrication | 0 | Baseline fabrication complexity used as reference. |
|  | Compactness | 0 | Serves as the spatial reference for comparison. |
|  | Object Handling Stability | 0 | Baseline sorting stability used for comparison. |
|  | Ease of Use | 0 | Used as the operational reference for comparison. |
|  | Portability | 0 | Baseline structure used for portability comparison. |
| Rotating Bin | Cost | 0 | Rotating bin and motor result in a cost comparable to the datum mechanism. |
|  | Ease of Fabrication | ➕ | Rotating disc and bin compartments can be fabricated easily using basic mechanical components. |
|  | Compactness | 0 | Requires rotational clearance similar to the datum mechanism. |
|  | Object Handling Stability | ➕ | Controlled rotation directs objects directly into bins, improving sorting stability. |
|  | Ease of Use | ➕ | Rotational sorting mechanism makes the system simple and intuitive to operate. |
|  | Portability | 0 | Overall system size and structure remain similar to the datum design. |
| Rack & Pinion | Cost | ➖ | Rack and pinion gears increase manufacturing cost due to additional mechanical components. |
|  | Ease of Fabrication | ➖ | Precise machining and alignment of gears are required. |
|  | Compactness | ➖ | Rack movement requires additional linear space. |
|  | Object Handling Stability | 0 | Sorting performance is similar to the datum mechanism. |
|  | Ease of Use | 0 | Operation is comparable to the datum without major advantages. |
|  | Portability | ➖ | Additional mechanical components increase system weight and reduce portability. |

---

## 5.2 Selected Design

*(Add description of the selected concept here.)*

---

# PRODUCT ARCHITECTURE

## 5.3 Function Clustering

*(Add clustering explanation or diagram here.)*

---

## 5.4 Subsystem List

| SL. No. | Subsystem |
|--------|-----------|
| 1 | Sensory Unit |
| 2 | Identification Unit |
| 3 | Sorting Unit |

---

## 5.5 Interaction Between Subsystems

### 5.6.1

| Subsystem 1 | Subsystem 2 | Subsystem 3 |
|-------------|-------------|-------------|
| Spatial | ✅ | ✅ |
| Data | ✅ |  |
| Material |  | ✅ |

---

### 5.6.2

| Subsystem 2 | Subsystem 1 | Subsystem 3 |
|-------------|-------------|-------------|
| Spatial |  |  |
| Data | ✅ | ✅ |
| Material |  |  |

---

### 5.6.3

| Subsystem 3 | Subsystem 1 | Subsystem 2 |
|-------------|-------------|-------------|
| Spatial | ✅ | ✅ |
| Data |  | ✅ |
| Material | ✅ |  |