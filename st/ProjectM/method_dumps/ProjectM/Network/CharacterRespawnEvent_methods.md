Type: CharacterRespawnEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CharacterRespawnEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Int32 spawnOptionIndex = this.SpawnOptionIndex

		netBuffer.Write(spawnOptionIndex) //(Byte source)
		ProjectM.Network.NetworkId spawnLocationIcon = this.SpawnLocationIcon

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnLocationIcon) //(NetBufferOut& netBuffer, NetworkId networkId)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CharacterRespawnEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		if (constant1 == 0)
		endif
        

		System.Byte byte = netBuffer.ReadByte()
		this.SpawnLocationType = byte

		System.Byte byte2 = netBuffer.ReadByte()
		this.SpawnOptionIndex = byte2

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpawnLocationIcon = networkId
		return


