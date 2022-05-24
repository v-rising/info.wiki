Type: UseItemEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UseItemEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		ProjectM.Network.NetworkId target = this.Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, target) //(NetBufferOut& netBuffer, NetworkId networkId)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UseItemEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.SlotIndex = int32

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Target = networkId
		return


