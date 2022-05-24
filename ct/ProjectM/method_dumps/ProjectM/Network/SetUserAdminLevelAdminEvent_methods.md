Type: SetUserAdminLevelAdminEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetUserAdminLevelAdminEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetUserAdminLevelAdminEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.UserNetworkId = networkId

		System.Byte byte = netBuffer.ReadByte()
		this.AdminLevel = byte
		return


