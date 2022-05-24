Type: GiveDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.GiveDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Int32 amount = this.Amount

		netBuffer.Write(amount) //(Int32 source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.GiveDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.PrefabGuidHash = int32

		System.Int32 int322 = netBuffer.ReadInt32()
		this.Amount = int322
		return


