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
	
## Notes:
1. At really high distances (6500+), nodes are able to communicate with the gateway, but can't receive an ACK. This seems to be a physical limitation and not an error in the MAC layer. No approach seems to fix this (ADR, GA, fixed-tx-settings) Just don't have your network be that physically large during testing. 

# PAPER
:bangbang: = Super important.
:curly_loop: = Less important, but still needs to get done by Friday.
:trident: = Cosmetic improvements.

## General
0. ⚜️ Your tables vary wildly in size. Fix this pls.
0. 🔱 The descriptions for figures should be one sentence max. Very short. The context should be in the preceding paragraphs.
0. 🔱 The "Table/Figure 1.4" things should be bold.
0. 🔱 Dont jump into a subsection without going into a section first. In 3.0.1 should not happen, it  should be 3.1.1 first.
0. 🔱 Headings of table columns should be bold.
0. Shorten descriptions/titles under figures.
0 🔱 Ensure Definitions which have short-hand are all styled consistently and look correct. Add more definitions if need be?
1. :trident: Ensure tables are facing the right direction. A table with lots of columns should probably be rotated and turned into a lot of rows.
2. :trident: Ensure variable names are consistent across the entire paper.
3. :trident: **Don't refer to people as "researchers" use "<last name> et al."**
4. :trident: **Use "R_B" for Datarate (aka bitrate), use "B" for bandwidth.**
5. :trident: **Use "E" for energy consumption. Voltage is V and current is I.**
6. :trident: Increase the size of the text in your graphs! Use more "..."s to simplify your graphs.
7. :trident: Add more descriptions to your graphs so someone can just jump to the diagram and know what it is without necessarily having to read the surrounding paragraphs. 
8. :bangbang: Go through the example thesis paper and other notes on Slate and take notes on what he did that you didn't. And then do them.

## Introduction
0. :trident: Move Definitions to the Introduction. Put it before problem statement.
0. :trident: Add genetic algo terms to definitions (you dont need to define Mutation, etc, but like Cost/Fitness you should mention)
0. :trident: Remove all definitions that someone should already be familiar with if they're a network dev. However, you should define PRR and PER spcifically, because there is a distinction wrt reTransmission vs Packet : error
0. :trident: Make sure this section is bulletproof - it'll be the most heavily scrutinized.
1. :trident: Go through it again and ensure there is no future-tense language.
2. :bangbang: **Add the ""Topology"" graph, giving a high level overview of how LoRa works so anyone unfamiliar with the tech can get a basic understanding.**
3. :curly_loop: Do we have an Organization of Thesis section? If not, you need that.

## Literature Review
1. :curly_loop: Add info about Carrier Sensing and what's been done on that front in LoRa. Is it a feature already in any implementation of LoRaWAN?
2. :curly_loop: **Add a section on ADR - how it works ? I think we might already have this.**
3. :curly_loop: Add a section on Confirmed/unconfirmed traffic
4. :bangbang: Add a visualization of the MAC packet structure in the ADR section as well as in the CONFIRMED/UNCONFIRMED TRAFFIC section.
5. :bangbang: **A description of the current ADR method implemented in NS-3. This method is, from what I can tell, very standard. Find references to this in other literature.**
6. :curly_loop: Add things from the actual Semtech LoRa spec to the lit review.
7. :curly_loop: DESCRIBE EUROPEAN FORMAT LORA SOMEWHERE IN THE LIT REVIEW AND PUT FIGURES IN THE METHODOLOGY.
 

## Methodology
0. ‼️ Move ALL standard info out of the Methodology. You do not describe how something that already exists works ever. Only what modifications you made to a thing. 
0. ‼️ Talk about testing as if we're talking about hardware. Talk about simulation stuff last.
0. ‼️ Get rid of the word "Layer" in application layer - you're not modifying the app layer, you're just making application.
0. :bangbang: **The intro of the methodology should focus on how we're going to confirm the thesis statement. Talk about what you're about to do in respect to this. Then talk about the organization of the methodology section.(Aka a "story" of what you're going to do, so the reader knows what they're about to start reading). Really go hard on explaining what's up - as if the reader has no idea what your plan is so far (Im making a GA based optimizer, high level how it works, what i want it to do, etc).**
1. :bangbang: **Mention packet size for each uplink in a table somewhere.**
2. :bangbang: **Discuss how we're collecting energy data. We talked about the calculation in the Lit review, but we need to mention how we're calculating it in NS3 and collating the data.**
3. :bangbang: **Same as above, but with PRR. **
4. :bangbang: Add a section on what kind of outputs we're expecting. Use charts or whatever. Right now its a big list and it sucks. It should probably be at the end with the other Data Collection section(s)
5. :bangbang: **Is the fitness function even described anywhere? It needs to be laid out**
6. :bangbang: **The rest of the genetic algorithm needs to be laid out here as well - Crossover, mutation, selection - with graphs and everything - This chapter should have its own sections for each of these, with an introduction chapter as well which describes the overall idea of what a GA is.**
7. :bangbang: **Instead of talking about Discrete-Event Simulation first, mention the Deployment Scenario first. "In this topology, I will implement my algorithm" give a high level approach of your research method. -> then show your simulation topology (not map) diagram, reminding the user of how LoRa is laid out, but say "im going to be focusing on modifying _this_ section of the LORa stack" and point to the MAC layer.**
8. :curly_loop: **The genetic algorithm is based on Data. You must present how many possible combinations of TPSs there are. Maybe in the TPS description section, have a chart or a table or something describing how many possible combos there are. For each parameter (say, SF), you must give not only the range of data, but the steps as well. There are 6 discrete SFs available, but this has to be described.**
9. :bangbang: Go through the whole chapter and make sure paragraphs and sentences flow - fix grammar, fix phrasing. Add citations where you can.
10. ‼️ Describe the genetic algorithm approach used to discover the optimal results for the GAO.

## Findings
1. :trident: Use the word "Scenario" to describe different simulation runs. Show their parameters.
2. :trident: Scenario parameter tables should be placed at the beginning of the sections, not in the middle.
3. :curly_loop: WAY more data in the Simulation Environment table. Put things like path loss, etc etc etc. Any data you have, throw it in there. The idea is that someone who wanted to reproduce this would have a good starting point by reading this table.
4. :bangbang: Add the remaining sections of data.
5. :bangbang: Have a section on individual-node performance. How good is it at different distances for a single node? Put this first before any network-wide analysis. We can use these single-node sections to show how TPSs are optimized and actually show parameters and stuff.
6. ‼️ Run some kind of meta-analysis to get some metadata about runs. Perhaps run a bunch of runs where you increase Node Count and see how much that affects change in PER/Energy consumption between GAO and ADR.

## Conclusion
1. :bangbang: Write the conclusion chapter.
