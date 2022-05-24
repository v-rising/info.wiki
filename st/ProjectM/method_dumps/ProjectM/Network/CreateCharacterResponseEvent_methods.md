Type: CreateCharacterResponseEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CreateCharacterResponseEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CreateCharacterResponseEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()
		this.FailureReason = byte
		return


