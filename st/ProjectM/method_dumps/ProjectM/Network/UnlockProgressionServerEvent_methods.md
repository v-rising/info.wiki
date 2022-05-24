Type: UnlockProgressionServerEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UnlockProgressionServerEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UnlockProgressionServerEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.UnlockID = int32
		return


