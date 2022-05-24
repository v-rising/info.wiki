Type: Clock


	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.Clock
	System.Int64 get_Seconds()

		System.Int64 nanoseconds = this.Nanoseconds
		ulong local3 = 0
		System.Int32 3 = 3

		System.Int64 int64 = StunMetrics.Utils.TimeUnitExtensions.Convert(local3, 3, nanoseconds) //(TimeUnit sourceUnit, TimeUnit targetUnit, Int64 value)
		return int64



	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.Clock
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.Clock
	static System.Void .cctor()
		StunMetrics.Utils.Clock/SystemClock systemClock = new StunMetrics.Utils.Clock/SystemClock()

		systemClock..ctor()
		StunMetrics.Utils.Clock.SystemDateTime = systemClock
		StunMetrics.Utils.Clock/StopwatchClock stopwatchClock = new StunMetrics.Utils.Clock/StopwatchClock()

		stopwatchClock..ctor()
		 += 8
		StunMetrics.Utils.Clock.SystemDateTime = stopwatchClock


