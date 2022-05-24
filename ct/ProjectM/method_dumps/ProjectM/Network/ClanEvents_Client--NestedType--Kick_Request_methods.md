Type: Kick_Request


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Client/Kick_Request
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Client/Kick_Request
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.TargetUserEntity = networkId
		return


