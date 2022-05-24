Type: UnlockResearchEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UnlockResearchEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UnlockResearchEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Researchstation = networkId

		System.Int32 int32 = netBuffer.ReadInt32()
		this.ResearchGUID = int32
		return


