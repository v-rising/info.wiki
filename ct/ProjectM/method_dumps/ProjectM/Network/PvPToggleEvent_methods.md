Type: PvPToggleEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PvPToggleEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PvPToggleEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()
		this.Type = byte
		return


