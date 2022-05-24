Type: RenameInteractable


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InteractEvents_Client/RenameInteractable
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)
		  = this.
		  = this.
		  = this.

		netBuffer.WriteFixedString64()
		ProjectM.Network.NetworkId interactableId = this.InteractableId

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, interactableId) //(NetBufferOut& netBuffer, NetworkId networkId)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InteractEvents_Client/RenameInteractable
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		Unity.Collections.FixedString64 fixedString64 = .ReadFixedString64()
		  = fixedString64.
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		this.NewName = constant5
		this. = 
		this. = byte0014
		this. = byte00142

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.InteractableId = networkId
		return


