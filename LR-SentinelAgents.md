## Paper Info
Name: Sentinel Agents for Secure and Trustworthy Agentic AI in Multi-Agent Systems
<br/>Access: [Paper Link](https://arxiv.org/abs/2509.14956)
<br/>Authors: [Diego Gosmar](https://arxiv.org/search/cs?searchtype=author&query=Gosmar,+D), [Deborah A. Dahl](https://arxiv.org/search/cs?searchtype=author&query=Dahl,+D+A)

## Literature Review
### Sentinel Agents
These are agents, introduced novel to the paper, that monitor communications between other agents and stop threats before they are able to go anywhere. Designed to prevent prompt injection, hallucinations, malicious behaviour, privacy violations, and data exfiltration.

### Coordination Agent
This agent, also novel to the paper, oversees the Sentinel Agents based off a general system policy/governance protocols. This ties the entire system together, allowing sentinel agents to communicate between one another.

### Implementation
Sentinel agents can be implemented in three ways:
1. Continuous Listener Pattern: Sentinel Agents passively observe across the entire system (ie. wherever they are implemented) to detect system-wide threats.
2. Proxy/Gateway Pattern: All communications are filtered via Sentinel Agents
3. Sidecar Pattern: Each individual agent has an accompanying Sentinel Agent.

### Experiment
The authors tested Sentinel Agents (+ Coordination Agent) against 162 synthetic threats. This resulted in a 100% detection rate.

### Critique
 While everything is conceptually sound, there may be problems in real-world implementation, especially given the computational overhead required to implement such a system,ie. creating a Sentinel Agent instance for each existing agent instance, essentially x2 computational overhead. Obviously using smaller models can lower this, but still. Furthermore, the test set the authors used was quite small, with hallucinations only being tested in 3 cases. Even the authors themselves acknowledge room for improvement in this area. Overall, I think it would be interesting to play around with this, proving there are more test-cases across the board and very small models (ie. TinyLlama, Phi3:mini, etc.) are used for Sentinel Agents. It would be interesting if there was a model specifically developed to act as a Sentinel Agent - I think it would be especially effective if it could be < 1B params.