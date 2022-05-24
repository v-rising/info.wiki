Type: ToggleUserPermissionsEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ToggleUserPermissionsEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		ProjectM.Network.NetworkId target = this.Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, target) //(NetBufferOut& netBuffer, NetworkId networkId)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ToggleUserPermissionsEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Permission = int32

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Target = networkId
		return


