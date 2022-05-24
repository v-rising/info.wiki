Type: VivoxClientEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.VivoxClientEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.VivoxClientEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()
		this.Type = byte
		return


