Type: BanEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.BanEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Boolean unban = this.Unban

		netBuffer.Write(unban) //(Boolean value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.BanEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.UInt64 uInt64 = netBuffer.ReadUInt64()
		this.PlatformId = uInt64

		System.Boolean boolean = netBuffer.ReadBoolean()
		this.Unban = boolean
		return


