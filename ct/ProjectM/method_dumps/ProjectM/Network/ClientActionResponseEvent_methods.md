Type: ClientActionResponseEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClientActionResponseEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClientActionResponseEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()
		this.EventType = byte
		return


