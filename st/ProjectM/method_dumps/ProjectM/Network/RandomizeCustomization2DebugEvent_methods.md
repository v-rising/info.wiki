Type: RandomizeCustomization2DebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.RandomizeCustomization2DebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		System.Int32 int32 = netBuffer.WriteRangedInteger()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.RandomizeCustomization2DebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)
		ulong local3 = 0

		System.Int32 int32 = netBuffer.ReadRangedInteger(local3, 511) //(Int32 min, Int32 max)
		this.Options = int32
		return


