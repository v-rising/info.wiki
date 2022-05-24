Type: CreateClan_Request


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Client/CreateClan_Request
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)
		  = this.
		  = this.
		  = this.

		netBuffer.WriteFixedString64()
		Unity.Collections.FixedString64 clanMotto = this.ClanMotto
		  = this.
		System.Byte byte0014 = this.ClanMotto.bytes.offset0016.byte0014
		System.Byte byte00142 = this.ClanMotto.bytes.offset0032.byte0014

		netBuffer.WriteFixedString64(clanMotto) //(FixedString64 text)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ClanEvents_Client/CreateClan_Request
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		Unity.Collections.FixedString64 fixedString64 = .ReadFixedString64()
		  = fixedString64.
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		this.ClanName = constant3
		this. = 
		this. = byte0014
		this. = byte00142

		Unity.Collections.FixedString64 fixedString642 = .ReadFixedString64()
		this.ClanMotto = constant5
		  = fixedString642.
		this. = 
		System.Byte byte00143 = fixedString642.bytes.offset0016.byte0014
		this.ClanMotto.bytes.offset0016.byte0014 = byte00143
		System.Byte byte00144 = fixedString642.bytes.offset0032.byte0014
		this.ClanMotto.bytes.offset0032.byte0014 = byte00144
		return


