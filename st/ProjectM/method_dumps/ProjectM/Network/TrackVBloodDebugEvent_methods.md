Type: TrackVBloodDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TrackVBloodDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TrackVBloodDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.PrefabGuid = int32
		return


