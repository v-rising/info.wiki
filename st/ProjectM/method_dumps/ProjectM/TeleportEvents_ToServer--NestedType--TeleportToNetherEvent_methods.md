Type: TeleportToNetherEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportEvents_ToServer/TeleportToNetherEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportEvents_ToServer/TeleportToNetherEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.FromChunkWaypoint = networkId
		return


