Type: SpawnCharmeableDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SpawnCharmeableDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()

		netBuffer.Write()
		System.Single single = this.Position.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Position.z

		netBuffer.Write(single2) //(Single source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SpawnCharmeableDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.PrefabGuid = int32

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()

		System.Single single3 = netBuffer.ReadFloat()
		this.Position.z = single3
		return


