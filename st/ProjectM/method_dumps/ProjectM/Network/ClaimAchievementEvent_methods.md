Type: ClaimAchievementEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClaimAchievementEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClaimAchievementEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Achievement = int32
		return


