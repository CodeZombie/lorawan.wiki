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
7. ~~LocalAverage Packet Error Rage (AKA the PER of the last ~8 transmissions or so.)~~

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
1. !!!!!! Do NOT cut out all individuals where `succesful == 0`. This is limiting how close the next generation can get to the perfect values.
2. !!!!!! We should try to work Success into the fitness function so that a failed individual can replicate and help push the values lower.
3. Setup the Periodic Sender so we can configure the min-max time from the SimFile itself.
4. implement buildings.
5. Figure out the maximum theoretical distance and place nodes out there.
6. Optimize the algorithm so it mutates downward and starts with a more widely-distributed set of random params.
7. Eventually the GA should end and stop requiring downlink ACKs after n generations.
8. Inside the Population, there should never be two of the exact same individuals. This should encourage a lot more variation in testing.
9. Individuals should be aware of their success across generations. Perhaps the best-4 are stored somewhere else in memory and every success is counted up.
10. Place the GA individual class into its own file.
	
## Low priority things to try:
1. See about getting listen-before-transmit on uplink and downlink transmissions if its not already a thing. 
	
## Notes:
1. end-device-lorawan-mac.cc already includes a trace for txPower. Ensure this value is still valid.
2. ADR seems inconsistent and perhaps even useless if the Random Loss Propagation Model is set too high. At around 10 ADR really takes a beating and even the most rudimentary GA seems to beat it.
3. At RandomLoss = 5 the ADR based algorithm beats the hell out of the GA one. The GA algorithm fails to even optimize and just makes things worse over time. The algorithm needs to be fixed so it no longer does this.
4. !!!! According to the PERvsTIME graphs, there seems to be some optimization already happening at the end-node mac layer. It reduces PER very quickly at the start regardless of which MAC algorithm I choose. Figure out why this is happening and control for it.
5. At really high distances (6500+), nodes are able to communicate with the gateway, but can't receive an ACK. This seems to be a physical limitation and not an error in the MAC layer. No approach seems to fix this (ADR, GA, fixed-tx-settings) Just don't have your network be that physically large during testing. 