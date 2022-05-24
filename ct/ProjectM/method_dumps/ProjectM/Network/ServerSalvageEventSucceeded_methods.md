Type: ServerSalvageEventSucceeded


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServerSalvageEventSucceeded
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()
		System.Single single = this.Position.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Position.z

		netBuffer.Write(single2) //(Single source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServerSalvageEventSucceeded
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.TargetEntity = networkId

		System.Int32 int32 = netBuffer.ReadInt32()
		this.MaterialType = int32

		System.Int32 int322 = netBuffer.ReadInt32()
		this.DefaultImpactSequence = int322

		System.Int32 int323 = netBuffer.ReadInt32()
		this.ImpactMapping = int323

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()

		System.Single single3 = netBuffer.ReadFloat()
		this.Position.z = single3
		return


