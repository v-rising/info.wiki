Type: TeleportToWaypointEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportEvents_ToServer/TeleportToWaypointEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		ProjectM.Network.NetworkId targetChunkWaypoint = this.TargetChunkWaypoint

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, targetChunkWaypoint) //(NetBufferOut& netBuffer, NetworkId networkId)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportEvents_ToServer/TeleportToWaypointEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.FromWaypoint = networkId

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.TargetChunkWaypoint = networkId2
		return


