Type: DebugTeleportToEntityEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportEvents_ToServer/DebugTeleportToEntityEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportEvents_ToServer/DebugTeleportToEntityEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.TargetEntity = networkId
		return


