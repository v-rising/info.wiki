Type: SplitItemEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SplitItemEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		System.Int32 slot = this.Slot

		netBuffer.Write(slot) //(Int32 source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SplitItemEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Inventory = networkId

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Slot = int32
		return


