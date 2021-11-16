## Parameters:
1. ADR Method (Avg Min Max)
2. ADR HistoryRange ( 1 - 20 )
3. Random path loss (0 - 10 )
4. number of nodes in network (1 - 1024)
5. number of gateways in network ( 1 - n )
6. GA population size ( 4 - 16 )
7. GA Mutation Rate ( 0 - 1 )

## Measurements:
1. Total Transmissions 
2. Acknowledged Transmissions
3. Goodput (Acknowledged Transmissions / Total Transmissions)
4. Transmission Power Consumption
5. Re-transmission Rate (The number of re transmissions required for an ACK (per packet))
6. Distance from Gateway
7. LocalAverage Packet Error Rage (AKA the PER of the last ~8 transmissions or so.)

## Graphs we want to generate:
1. <All Node Average> Packet Failure (how many times a re transmission is necessary) rate vs time
2. <All Node Average> TX energy consumption rate vs time
3. Packet-retry-rate (def. 8) vs energy consumption (run a whole month-long test for each packet-retry-rate and see how it affects the energy consumption)
4. Population Size vs Energy Consumption
5. Population Size vs Energy Consumption
6. Mutation Rate vs Energy Consumption
7. Crossover Rate/parent preference vs Energy Consumption
8. max-generations VS Energy Consumption.
9. lost-packet-because-interference VS time.
10. Average fitness VS time.
11. Distance from gateway VS throughput.

## things to do:
1. Modify the Periodic Signal Sender so we can control the send interval via CMD
2. implement buildings.
3. Implement "Crossover rate" conceptually in the TPS and link it to CMD

	
## Low priority things to try:
1. See about getting listen-before-transmit on uplink and downlink transmissions if its not already a thing. 
	
## Notes:
1. end-device-lorawan-mac.cc already includes a trace for txPower. Ensure this value is still valid.
2. ADR seems inconsistent and perhaps even useless if the Random Loss Propagation Model is set too high. At around 10 ADR really takes a beating and even the most rudimentary GA seems to beat it.
3. At RandomLoss = 5 the ADR based algorithm beats the hell out of the GA one. The GA algorithm fails to even optimize and just makes things worse over time. The algorithm needs to be fixed so it no longer does this.
4. !!!! According to the PERvsTIME graphs, there seems to be some optimization already happening at the end-node mac layer. It reduces PER very quickly at the start regardless of which MAC algorithm I choose. Figure out why this is happening and control for it.
5. At really high distances (6500+), nodes are able to communicate with the gateway, but can't receive an ACK. This seems to be a physical limitation and not an error in the MAC layer. No approach seems to fix this (ADR, GA, fixed-tx-settings) Just don't have your network be that physically large during testing. 

# PAPER

## General
1. Ensure tables are facing the right direction. A table with lots of columns should probably be rotated and turned into a lot of rows.
2. Ensure variable names are consistent across the entire paper.
3. Don't refer to people as "researchers" use "<last name> et al."
4. Use "R_B" for Datarate (aka bitrate), use "B" for bandwidth.
5. Use "E" for energy consumption. Voltage is V and current is I.
6. Increase the size of the text in your graphs! Use more "..."s to simplify your graphs.
7. Add more descriptions to your graphs so someone can just jump to the diagram and know what it is without necessarily having to read the surrounding paragraphs. 


## Introduction
0. Make sure this section is bulletproof - it'll be the most heavily scrutinized.
1. Go through it again and ensure there is no future-tense language.
2. Add the ""Topology"" graph, giving a high level overview of how LoRa works so anyone unfamiliar with the tech can get a basic understanding.
3. Do we have an Organization of Thesis section? If not, you need that.

## Literature Review
1. Add info about Carrier Sensing and what's been done on that front in LoRa. Is it a feature already in any implementation of LoRaWAN?
2. Add a section on ADR - how it works ? I think we might already have this.
3. Add a section on Confirmed/unconfirmed traffic
4. Add a visualization of the MAC packet structure in the ADR section as well as in the CONFIRMED/UNCONFIRMED TRAFFIC section.
5. A description of the current ADR method implemented in NS-3. This method is, from what I can tell, very standard. Find references to this in other literature.
6. Add things from the actual Semtech LoRa spec to the lit review. 

## Methodology
0. The intro of the methodology should focus on how we're going to confirm the thesis statement. Talk about what you're about to do in respect to this.
Then talk about the organization of the methodology section.(Aka a "story" of what you're going to do, so the reader knows what they're about to start reading). Really go hard on explaining whats up - as if the reader has no idea what your plan is so far (Im making a GA based optimizer, high level how it works, what i want it to do, etc).
1. Mention packet size for each uplink in a table somewhere.
2. Discuss how energy is calculated in NS-3.
3. Discuss how PRR is calculated too.
4. Is the fitness function even described anywhere? It needs to be laid out
5. The rest of the genetic algorithm needs to be laid out here as well - Crossover, mutation, selection - with graphs and everything - This chapter should have its own sections for each of these, with an introduction chapter as well which describes the overall idea of what a GA is.
6. Instead of talking about Discrete-Event Simulation first, mention the Deployment Scenario first. "In this topology, I will implement my algorithm" give a high level approach of your research method. -> then show your simulation topology (not map) diagram, reminding the user of how LoRa is laid out, but say "im going to be focusing on modifying _this_ section of the LORa stack" and point to the MAC layer.
7. The genetic algorithm is based on Data. You must present how many possible combinations of TPSs there are. Maybe in the TPS description section, have a chart or a table or something describing how many possible combos there are. For each parameter (say, SF), you must give not only the range of data, but the steps as well. There are 6 discrete SFs available, but this has to be described.
8. Add a section on how we're collecting data, and what kind of outputs we expect. Use charts or whatever. Right now its a big list and it sucks.

## Findings
1. Use the word "Scenario" to describe different simulation runs. Show their parameters.
2. Scenario parameter tables should be placed at the beginning of the sections, not in the middle.
3. WAY more data in the Simulation Environment table. Put things like path loss, etc etc etc. Any data you have, throw it in there. The idea is that someone who wanted to reproduce this would have a good starting point by reading this table.
