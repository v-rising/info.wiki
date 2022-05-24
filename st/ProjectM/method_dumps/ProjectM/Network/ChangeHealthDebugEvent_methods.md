Type: ChangeHealthDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChangeHealthDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChangeHealthDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Amount = int32
		return


