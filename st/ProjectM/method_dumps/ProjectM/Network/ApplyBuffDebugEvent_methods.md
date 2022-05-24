Type: ApplyBuffDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ApplyBuffDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ApplyBuffDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.BuffPrefabGUID = int32
		return


