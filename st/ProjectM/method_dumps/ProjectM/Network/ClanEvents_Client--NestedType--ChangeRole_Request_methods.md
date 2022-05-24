Type: ChangeRole_Request


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Client/ChangeRole_Request
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Client/ChangeRole_Request
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.TargetUserEntity = networkId

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Role = int32
		return


