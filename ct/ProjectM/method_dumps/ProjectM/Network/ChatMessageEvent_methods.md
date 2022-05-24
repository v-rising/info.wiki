Type: ChatMessageEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChatMessageEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()

		netBuffer.WriteFixedString512()

		if (constant8 == 3)
		    ProjectM.Network.NetworkId receiverEntity = this.ReceiverEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, receiverEntity) //(NetBufferOut& netBuffer, NetworkId networkId)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChatMessageEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()
		this.MessageType = byte

		Unity.Collections.FixedString512 fixedString512 = .ReadFixedString512()
		System.Int64 local6 = 4
		this.MessageText = constant6
		this.MessageText = 
		this.MessageText = constant6
		this.MessageText = 
		this.MessageText = constant6
		this.MessageText = 
		this.MessageText = constant6
		this.MessageText = 

		if (constant8 == 3)

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.ReceiverEntity = networkId
		endif
        
		return


