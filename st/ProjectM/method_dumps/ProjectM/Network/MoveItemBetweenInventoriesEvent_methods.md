Type: MoveItemBetweenInventoriesEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MoveItemBetweenInventoriesEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		System.Int32 fromSlot = this.FromSlot

		netBuffer.Write(fromSlot) //(Int32 source)
		ProjectM.Network.NetworkId toInventory = this.ToInventory

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, toInventory) //(NetBufferOut& netBuffer, NetworkId networkId)
		System.Int32 toSlot = this.ToSlot

		netBuffer.Write(toSlot) //(Int32 source)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MoveItemBetweenInventoriesEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.FromInventory = networkId

		System.Int32 int32 = netBuffer.ReadInt32()
		this.FromSlot = int32

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.ToInventory = networkId2

		System.Int32 int322 = netBuffer.ReadInt32()
		this.ToSlot = int322

		System.Byte byte = netBuffer.ReadByte()
		this.TransferMethod = byte
		return


