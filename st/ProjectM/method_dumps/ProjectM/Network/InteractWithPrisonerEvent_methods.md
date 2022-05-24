Type: InteractWithPrisonerEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InteractWithPrisonerEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InteractWithPrisonerEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Prison = networkId

		System.Int32 int32 = netBuffer.ReadInt32()
		this.PrisonInteraction = int32
		return


