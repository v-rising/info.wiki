Type: SmartMergeItemsBetweenInventoriesEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SmartMergeItemsBetweenInventoriesEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		ProjectM.Network.NetworkId toInventory = this.ToInventory

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, toInventory) //(NetBufferOut& netBuffer, NetworkId networkId)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SmartMergeItemsBetweenInventoriesEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.FromInventory = networkId

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.ToInventory = networkId2
		return


