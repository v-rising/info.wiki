Type: AcceptClanInviteResultResponse


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Server/AcceptClanInviteResultResponse
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Server/AcceptClanInviteResultResponse
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()
		this.Result = byte
		return


