# Security and Privacy Considerations

## Security and privacy in the project

Although this was a local PoC with synthetic data, the healthcare context made security and privacy important from the start.

Synthetic data reduced risk during development, but it did not remove the need for privacy-aware design. The same architecture with real users or real health-related data would require much stricter operational controls.

## Integration boundary

The integration boundary was important from both technical and security perspectives. It created a clear separation between application logic and interoperability concerns.

Instead of allowing applications to interact directly with the simulated EHR environment, the boundary gave one controlled point for validation, access control, error handling, and exchange. In production, this would need stronger security and operational support.

## PoC limitations

One of the main distinctions in the project was the gap between a working local PoC and a production healthcare integration.

The PoC demonstrated data flow, system boundaries, and standards-based thinking in a simulated environment, but it did not attempt the full security, privacy, governance, and operational requirements of a real healthcare system.


## Security takeaway

My main takeaway is that security and privacy shape architecture decisions from day one, even in a local PoC with synthetic data. Treating them as design constraints rather than final checklists made the system boundaries and documentation choices clearer.
