Type: UnequipItemEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UnequipItemEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		ProjectM.Network.NetworkId toInventory = this.ToInventory

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, toInventory) //(NetBufferOut& netBuffer, NetworkId networkId)
		System.Int32 toSlotIndex = this.ToSlotIndex

		netBuffer.Write(toSlotIndex) //(Int32 source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UnequipItemEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.EquipmentType = int32

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.ToInventory = networkId

		System.Int32 int322 = netBuffer.ReadInt32()
		this.ToSlotIndex = int322
		return


