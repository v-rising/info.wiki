Type: RandomizeCustomizationDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.RandomizeCustomizationDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.RandomizeCustomizationDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()
		this.Options = byte
		return


