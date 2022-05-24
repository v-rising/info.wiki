Type: LeaveClan


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Client/LeaveClan
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Client/LeaveClan
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.ClanId = networkId
		return


