Type: RepairItemEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.RepairItemEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		ProjectM.Network.NetworkId inventory = this.Inventory

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, inventory) //(NetBufferOut& netBuffer, NetworkId networkId)
		System.Int32 slot = this.Slot

		netBuffer.Write(slot) //(Int32 source)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.RepairItemEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Workstation = networkId

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Inventory = networkId2

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Slot = int32

		System.Int32 int322 = netBuffer.ReadInt32()
		this.PrefabGUID = int322
		return


