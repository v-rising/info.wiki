Type: VivoxClientStateEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.VivoxClientStateEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.VivoxClientStateEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Boolean boolean = netBuffer.ReadBoolean()
		this.IsSpeaking = boolean
		return


