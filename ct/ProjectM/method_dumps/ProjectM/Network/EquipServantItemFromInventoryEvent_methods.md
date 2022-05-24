Type: EquipServantItemFromInventoryEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.EquipServantItemFromInventoryEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		ProjectM.Network.NetworkId toEntity = this.ToEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, toEntity) //(NetBufferOut& netBuffer, NetworkId networkId)
		System.Int32 slotIndex = this.SlotIndex

		netBuffer.Write(slotIndex) //(Int32 source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.EquipServantItemFromInventoryEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.FromInventory = networkId

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.ToEntity = networkId2

		System.Int32 int32 = netBuffer.ReadInt32()
		this.SlotIndex = int32
		return


