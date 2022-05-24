Type: ThreadLocalRandom


	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.ThreadLocalRandom
	static System.Random get_Random()
		ulong local0 = 0

		System.Int32 tickCount = System.Environment.TickCount

		if (constant6 == 0)

		    System.Int32 int32 = System.Threading.Interlocked.Increment(tickCount) //(Int32& location)
		    System.Random random = new System.Random()

		    random..ctor(int32) //(Int32 Seed)
		    random. = random
		endif
        
		return constant6



	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.ThreadLocalRandom
	static System.Double NextDouble()
		ulong local0 = 0

		System.Int32 tickCount = System.Environment.TickCount

		if (constant6 == 0)

		    System.Int32 int32 = System.Threading.Interlocked.Increment(tickCount) //(Int32& location)
		    System.Random random = new System.Random()

		    random..ctor(int32) //(Int32 Seed)
		    random. = random
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE
		  = tickCount.
		return 
		throw new System.NullReferenceException()


