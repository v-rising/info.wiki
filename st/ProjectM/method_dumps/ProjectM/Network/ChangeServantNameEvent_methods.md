Type: ChangeServantNameEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChangeServantNameEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		Unity.Collections.FixedString64 name = this.Name
		  = this.
		System.Byte byte0014 = this.Name.bytes.offset0016.byte0014
		System.Byte byte00142 = this.Name.bytes.offset0032.byte0014

		netBuffer.WriteFixedString64(name) //(FixedString64 text)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChangeServantNameEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Workstation = networkId

		Unity.Collections.FixedString64 fixedString64 = .ReadFixedString64()
		this.Name = constant10
		  = fixedString64.
		this. = 
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		this.Name.bytes.offset0016.byte0014 = byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		this.Name.bytes.offset0032.byte0014 = byte00142
		return


