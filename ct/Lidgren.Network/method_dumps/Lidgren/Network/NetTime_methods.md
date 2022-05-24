Type: NetTime


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetTime
	static System.Double get_Now()
		ulong local0 = 0

		System.Int64 timeMonotonic = System.Threading.Timer.GetTimeMonotonic()
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetTime
	static System.Void .cctor()
		ulong local0 = 0

		System.Int64 timeMonotonic = System.Threading.Timer.GetTimeMonotonic()
		Lidgren.Network.NetTime.s_timeInitialized = timeMonotonic
		return


