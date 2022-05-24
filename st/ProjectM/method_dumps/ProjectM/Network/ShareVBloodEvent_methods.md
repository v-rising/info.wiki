Type: ShareVBloodEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ShareVBloodEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ShareVBloodEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.VBloodUnit = int32
		return


