Type: ChangeBloodDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChangeBloodDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Single quality = this.Quality

		netBuffer.Write(quality) //(Single source)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChangeBloodDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Amount = int32

		System.Single single = netBuffer.ReadFloat()
		this.Quality = single

		System.Int32 int322 = netBuffer.ReadInt32()
		this.Source = int322
		return


