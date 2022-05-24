Type: EquipItemFromInventoryEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.EquipItemFromInventoryEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		System.Int32 slotIndex = this.SlotIndex

		netBuffer.Write(slotIndex) //(Int32 source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.EquipItemFromInventoryEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.FromInventory = networkId

		System.Int32 int32 = netBuffer.ReadInt32()
		this.SlotIndex = int32
		return


