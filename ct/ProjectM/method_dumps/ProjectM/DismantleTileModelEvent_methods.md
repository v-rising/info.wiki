Type: DismantleTileModelEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.DismantleTileModelEvent
	ProjectM.Network.NetworkId ProjectM.Network.INetworkEventWithTarget.get_Target()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.DismantleTileModelEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DismantleTileModelEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Target = networkId
		return


