Type: KillEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.KillEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()

		netBuffer.Write()
		ProjectM.Network.NetworkId userNetworkId = this.UserNetworkId

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, userNetworkId) //(NetBufferOut& netBuffer, NetworkId networkId)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.KillEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()
		this.Who = byte

		System.Byte byte2 = netBuffer.ReadByte()
		this.Filter = byte2

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.UserNetworkId = networkId
		return


