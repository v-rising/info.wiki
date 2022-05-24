Type: StartCraftItemEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StartCraftItemEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StartCraftItemEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Workstation = networkId

		System.Int32 int32 = netBuffer.ReadInt32()
		this.RecipeId = int32
		return


