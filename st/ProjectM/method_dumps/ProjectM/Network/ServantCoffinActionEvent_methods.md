Type: ServantCoffinActionEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServantCoffinActionEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServantCoffinActionEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Workstation = networkId

		System.Byte byte = netBuffer.ReadByte()
		this.Action = byte
		return


