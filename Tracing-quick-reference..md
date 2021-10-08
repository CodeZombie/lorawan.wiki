## How to set up traces.

For this example, we're going to use traces to monitor and print out a value from the Mac layer of every node in our network.

First, we need to go into the Mac layer and set a Trace Source for the variable we want to trace.

Inside our mac .cc file, there should be a TypeId call with a bunch of methods chained after it. Add another line to the chain:

	.AddTraceSource ("Fitness",
	    "The fitness of most-fit individual in the population.",
	    MakeTraceSourceAccessor (&ClassAEndDeviceLorawanMac::m_mostFitFitness),
	    "ns3::TracedValueCallback::Float");
    
The first line is the name-identifier for this trace. The next is a description. The following is the address of the value we want to monitor. 
I'm pretty sure this must be a TracedValue<type> type variable, where "type" is whatever you want.

Finally the last value is the type of the traced variable.

That's all you need for the mac cc file. Now we just need to modify our sim cc file.

First, lets create a method that gets called when the traced variable changes:

	void printTrace (float oldValue, float newValue)
	{
	  std::cout << "Traced " << oldValue << " to " << newValue << std::endl;
	}

Finally, we just need to connect the trace source with our print method (the trace sink):

	for (NodeContainer::Iterator j = endDevices.Begin (); j != endDevices.End (); ++j)
	{
		(*j)->GetDevice(0)->GetObject<LoraNetDevice>()->GetMac()->TraceConnectWithoutContext ("Fitness", MakeCallback(&printTrace));
	}


if you want to print the sim time, you can use 

	ns3::Simulator::Now()
	
	
	
## TRACING USING ATTRIBUTES:

If we want to capture data at a fixed interval rather than on-value-change, we can use Attributes.
Attach the following to the class whose value you want to capture:

	.AddAttribute("Fitness",
	      "The fitness of the most-fit individual in the population",
	      DoubleValue (0),
	      MakeDoubleAccessor (&ClassAEndDeviceLorawanMac::m_mostFitFitness),
	      MakeDoubleChecker<float> ());

Let's say that this was attached to the endDevices in your sim. We need to now create a scheduler to check these values once an interval:

	Simulator::Schedule(Hours(1), &intervalMethod, &endDevices);
	
Now we just write intervalMethod(endDevices)

	void intervalMethod(NodeContainer *endDevices) {
	  for (NodeContainer::Iterator j = endDevices->Begin (); j != endDevices->End (); ++j)
	    {
		DoubleValue val;
		(*j)->GetDevice(0)->GetObject<LoraNetDevice>()->GetMac()->GetAttribute("Fitness", val); 
		fitnessOverTimeTraceFile << ns3::Simulator::Now().GetHours() << " " << val.Get() << std::endl;
	    }
	  Simulator::Schedule(Hours(1), &intervalMethod, endDevices);
	}
	
Note that the scheduler must be called again. it does not auto-reschedule.
