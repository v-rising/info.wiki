Type: ClanInviteResponse


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Client/ClanInviteResponse
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Client/ClanInviteResponse
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.ClanId = networkId

		System.Byte byte = netBuffer.ReadByte()
		this.Response = byte
		return


