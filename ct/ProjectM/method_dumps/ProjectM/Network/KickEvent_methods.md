Type: KickEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.KickEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.KickEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.UInt64 uInt64 = netBuffer.ReadUInt64()
		this.PlatformId = uInt64
		return


