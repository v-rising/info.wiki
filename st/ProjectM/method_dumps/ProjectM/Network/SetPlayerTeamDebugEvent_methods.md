Type: SetPlayerTeamDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetPlayerTeamDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Boolean createNewTeam = this.CreateNewTeam

		netBuffer.Write(createNewTeam) //(Boolean value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetPlayerTeamDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.TeamId = int32

		System.Boolean boolean = netBuffer.ReadBoolean()
		this.CreateNewTeam = boolean
		return


