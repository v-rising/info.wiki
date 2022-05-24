Type: UnequipServantItemEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UnequipServantItemEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		ProjectM.Network.NetworkId toInventory = this.ToInventory

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, toInventory) //(NetBufferOut& netBuffer, NetworkId networkId)
		ProjectM.Network.NetworkId fromEntity = this.FromEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, fromEntity) //(NetBufferOut& netBuffer, NetworkId networkId)
		System.Int32 toSlotIndex = this.ToSlotIndex

		netBuffer.Write(toSlotIndex) //(Int32 source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UnequipServantItemEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.EquipmentType = int32

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.ToInventory = networkId

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.FromEntity = networkId2

		System.Int32 int322 = netBuffer.ReadInt32()
		this.ToSlotIndex = int322
		return


