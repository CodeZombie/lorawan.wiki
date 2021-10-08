Graphs we want to generate:
	<All Node Average> Packet Failuire (how many times a retransmission is necessary) rate vs time
	<All Node Average> TX energy consumption rate vs time
	Packet-retry-rate (def. 8) vs energy consumption (run a whole month-long test for each packet-retry-rate and see how it affects the energy consumption)
	Population Size vs Energy Consumption
	Population Size vs Energy Consumption
	Mutation Rate vs Energy Consumption
	Crossover Rate/parent preference vs Energy Consumption
	max-generations VS Energy Consumption.
	lost-packet-because-interference VS time.
	Average fitness VS time.


things to do:

	!!!!!! Do NOT cut out all individuals where `succesful == 0`. This is limiting how close the next generation can get to the perfect values.
	!!!!!! We should try to work Success into the fitness function so that a failed individual can replicate and help push the values lower.
	
	Setup the Periodic Sender so we can configure the min-max time from the SimFile itself.
	implement buildings.
	Figure out the maximum theoretical distance and place nodes out there.
	Optimize the algorithm so it 
		mutates downward.
		Starts with a more widely-distributed set of random params.
		
	Eventually the GA should end and stop requiring downlink ACKs after n generations.
	
Low priority things to try:
	See about getting listen-before-transmit on uplink and downlink transmissions if its not already a thing. 
	
	
	
Notes:
	end-device-lorawan-mac.cc already includes a trace for txPower. Ensure this value is still valid.