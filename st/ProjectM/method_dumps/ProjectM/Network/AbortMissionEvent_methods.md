Type: AbortMissionEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.AbortMissionEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()

		ProjectM.Network.NetworkSync.WriteTerrainChunk()
		System.Byte zoneIndex = this.MapZoneId.ZoneIndex

		netBuffer.Write(zoneIndex) //(Byte source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.AbortMissionEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)
		ulong local2 = 0

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Throne = networkId

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Network.NetworkSync.ReadTerrainChunk(netBuffer) //(NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()
		this.MapZoneId.ZoneIndex = byte
		return


