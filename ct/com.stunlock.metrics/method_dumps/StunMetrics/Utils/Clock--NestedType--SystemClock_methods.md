Type: SystemClock


	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.Clock/SystemClock
	System.Int64 get_Nanoseconds()
		ulong local2 = 0

		System.DateTime utcNow = System.DateTime.UtcNow

		[instruction error - managed method being called is null]
		System.Int64 local5 = utcNow * 100
		return local5



	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.Clock/SystemClock
	System.DateTime get_UTCDateTime()
		ulong local1 = 0

		System.DateTime utcNow = System.DateTime.UtcNow
		return utcNow



	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.Clock/SystemClock
	System.Void .ctor()

		base..ctor()
		return


