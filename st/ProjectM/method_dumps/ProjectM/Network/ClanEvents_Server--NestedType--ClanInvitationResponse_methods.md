Type: ClanInvitationResponse


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Server/ClanInvitationResponse
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)
		  = this.
		  = this.
		  = this.

		netBuffer.WriteFixedString64()

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Server/ClanInvitationResponse
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		Unity.Collections.FixedString64 fixedString64 = .ReadFixedString64()
		  = fixedString64.
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		this.PlayerName = constant2
		this. = 
		this. = byte0014
		this. = byte00142

		System.Byte byte = netBuffer.ReadByte()
		this.Response = byte
		return


