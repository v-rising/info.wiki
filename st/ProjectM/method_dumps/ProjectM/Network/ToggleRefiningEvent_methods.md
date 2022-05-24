Type: ToggleRefiningEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ToggleRefiningEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ToggleRefiningEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Refinementstation = networkId
		return


