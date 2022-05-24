Type: AchievementClaimedServerEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.AchievementClaimedServerEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.AchievementClaimedServerEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.AchievementGuid = int32
		return


