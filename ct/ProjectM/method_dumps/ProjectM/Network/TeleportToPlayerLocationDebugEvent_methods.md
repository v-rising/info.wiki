Type: TeleportToPlayerLocationDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TeleportToPlayerLocationDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		ProjectM.Network.NetworkId playerNetworkId = this.PlayerNetworkId

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, playerNetworkId) //(NetBufferOut& netBuffer, NetworkId networkId)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TeleportToPlayerLocationDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()
		this.TeleportType = byte

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.PlayerNetworkId = networkId
		return


