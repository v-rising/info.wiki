Type: ServantMissionFinishedEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServantMissionFinishedEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()

		netBuffer.Write()
		System.Boolean success = this.Success

		netBuffer.Write(success) //(Boolean value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServantMissionFinishedEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CoffinEntity = networkId

		System.Int32 int32 = netBuffer.ReadInt32()
		this.MissionId = int32

		System.Boolean boolean = netBuffer.ReadBoolean()
		this.Success = boolean
		return


