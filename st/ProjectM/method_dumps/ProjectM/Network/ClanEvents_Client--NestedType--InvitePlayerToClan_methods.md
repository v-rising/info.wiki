Type: InvitePlayerToClan


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Client/InvitePlayerToClan
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)
		  = this.
		  = this.
		  = this.

		netBuffer.WriteFixedString64()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Client/InvitePlayerToClan
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		Unity.Collections.FixedString64 fixedString64 = .ReadFixedString64()
		  = fixedString64.
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		this.PlayerName = constant2
		this. = 
		this. = byte0014
		this. = byte00142
		return


