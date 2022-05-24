Type: BuildTileModelEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.BuildTileModelEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		netBuffer.Write()
		ProjectM.Network.NetworkId transformedEntity = this.TransformedEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, transformedEntity) //(NetBufferOut& netBuffer, NetworkId networkId)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuildTileModelEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.PrefabGuid = int32

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()

		System.Single single3 = netBuffer.ReadFloat()
		this. = single3

		System.Byte byte = netBuffer.ReadByte()
		this.SpawnTileRotation = byte

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.TransformedEntity = networkId
		return


