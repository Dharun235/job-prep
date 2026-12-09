# System design (junior level)

**Reality:** new grads rarely get full distributed-system design. You are more likely to get:

| Type | Example | When |
|---|---|---|
| Object-oriented design | Design classes for a parking lot or an elevator | Software / SDE roles |
| Simple system | URL shortener, rate limiter | Software / Amazon |
| ML system | Defect detection on a production line: data → train → deploy → monitor | ML / CV roles |
| Robotics pipeline | Perception stack for a delivery robot (sensors → detection → tracking → planning) | Robotics roles |

## Framework (any question)

1. **Clarify requirements:** users, scale, latency, accuracy.
2. **Define the API**, or the inputs and outputs.
3. **Data:** what is stored, and where.
4. **Draw the high-level diagram.**
5. **Deep dive** into 1 component.
6. **Trade-offs and bottlenecks:** what breaks first, and how to fix it.

## Resources (commit to these only)

- [Hello Interview: system design](https://www.hellointerview.com/learn/system-design): free guides, start here
- [System Design Primer](https://github.com/donnemartin/system-design-primer): basics section only
- [Awesome Low-Level Design](https://github.com/ashishps1/awesome-low-level-design): OOD problems
- ML system design: [ML Interviews book](https://huyenchip.com/ml-interviews-book/)

## Practice set

- [ ] Parking lot (OOD)
- [ ] URL shortener
- [ ] Rate limiter
- [ ] Defect detection system (ML)
- [ ] Robot perception pipeline
