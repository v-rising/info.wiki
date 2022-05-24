Type: LevelUpServerEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.LevelUpServerEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.LevelUpServerEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Points = int32
		return


