Type: ChatMessageServerEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChatMessageServerEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.WriteFixedString512()
		ProjectM.Network.NetworkId fromUser = this.FromUser

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, fromUser) //(NetBufferOut& netBuffer, NetworkId networkId)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChatMessageServerEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.UInt64 uInt64 = netBuffer.ReadUInt64()
		this.TimeUTC = uInt64

		System.Byte byte = netBuffer.ReadByte()
		this.MessageType = byte

		Unity.Collections.FixedString512 fixedString512 = .ReadFixedString512()
		System.Int64 local8 = 4
		this.MessageText = constant6
		this.MessageText = 
		this.MessageText = constant6
		this.MessageText = 
		this.MessageText = constant6
		this.MessageText = 
		this.MessageText = constant6
		this.MessageText = 

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.FromUser = networkId
		return


