Type: ChangeVBloodDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChangeVBloodDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChangeVBloodDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Source = int32
		return


