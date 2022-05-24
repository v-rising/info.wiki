Type: TeleportPlayerToLocationDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TeleportPlayerToLocationDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()

		netBuffer.Write()
		System.Single single = this.Position.y

		netBuffer.Write(single) //(Single source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TeleportPlayerToLocationDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.PlayerNetworkId = networkId

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()
		this.Position = single
		this.Position.y = single2
		return


