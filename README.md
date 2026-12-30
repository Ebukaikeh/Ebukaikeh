# Hi, I'm Ebuka Ikeh

**MSc student in ICT at Chalmers, Gothenburg. I'm working towards mobile networks that run themselves.**

[LinkedIn](https://www.linkedin.com/in/ebukaikeh)

## Main project: a 5G network that controls itself

[**5g-ai-network**](https://github.com/Ebukaikeh/5g-ai-network) is a complete simulated 5G network on my MacBook. A controller reads live measurements and changes the base station's radio resources without a human in the loop.

![Closed-loop controller in Grafana](https://raw.githubusercontent.com/Ebukaikeh/5g-ai-network/main/docs/images/closed-loop-controller.png)

- **Works end to end:** phone, base station, core, RIC and dashboard
- **Tested:** the controller went from its 20% floor back to full capacity in about 45 seconds when traffic arrived
- **Debugged:** adapted a FlexRIC xApp to control the OCUDU base station

**Next:** replace the fixed rules with a learning agent aimed at saving energy.

## Tools I've used in it

| Area | Tools |
|---|---|
| 5G and O-RAN | OCUDU, Open5GS, srsUE, FlexRIC |
| Code | Python, Bash, some C |
| Monitoring | Grafana, InfluxDB, Wireshark |
| Setup | Linux, Docker, Git |

## Background

I've worked as an ICT technician and in software product development.
