Type: MoveTileModelEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.MoveTileModelEvent
	ProjectM.Network.NetworkId ProjectM.Network.INetworkEventWithTarget.get_Target()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveTileModelEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveTileModelEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Target = networkId

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()

		System.Single single3 = netBuffer.ReadFloat()
		this. = single3

		System.Byte byte = netBuffer.ReadByte()
		this.NewTileRotation = byte
		return


