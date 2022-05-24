Type: TeleportDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TeleportDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		netBuffer.Write()
		ProjectM.Network.NetworkId targetNetworkId = this.TargetNetworkId

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, targetNetworkId) //(NetBufferOut& netBuffer, NetworkId networkId)

		netBuffer.Write()
		ProjectM.Network.NetworkId locationNetworkId = this.LocationNetworkId

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, locationNetworkId) //(NetBufferOut& netBuffer, NetworkId networkId)

		netBuffer.Write()
		System.Single single = this.LocationPosition.y

		netBuffer.Write(single) //(Single source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TeleportDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Single single = netBuffer.ReadFloat()
		this.MousePosition = single

		System.Single single2 = netBuffer.ReadFloat()
		this. = single2

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Target = int32

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.TargetNetworkId = networkId

		System.Int32 int322 = netBuffer.ReadInt32()
		this.Location = int322

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.LocationNetworkId = networkId2

		System.Single single3 = netBuffer.ReadFloat()
		this.LocationPosition = single3

		System.Single single4 = netBuffer.ReadFloat()
		this.LocationPosition.y = single4
		return


