Type: SendOnMissionEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SendOnMissionEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		ProjectM.Network.NetworkId servant1 = this.Servant1

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, servant1) //(NetBufferOut& netBuffer, NetworkId networkId)
		ProjectM.Network.NetworkId servant2 = this.Servant2

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, servant2) //(NetBufferOut& netBuffer, NetworkId networkId)
		ProjectM.Network.NetworkId servant3 = this.Servant3

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, servant3) //(NetBufferOut& netBuffer, NetworkId networkId)
		System.Int32 missionDataID = this.MissionDataID

		netBuffer.Write(missionDataID) //(Int32 source)

		ProjectM.Network.NetworkSync.WriteTerrainChunk()
		System.Byte zoneIndex = this.MapZoneId.ZoneIndex

		netBuffer.Write(zoneIndex) //(Byte source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SendOnMissionEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)
		ulong local2 = 0

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Throne = networkId

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Servant1 = networkId2

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Servant2 = networkId3

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Servant3 = networkId4

		System.Int32 int32 = netBuffer.ReadInt32()
		this.MissionDataID = int32

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Network.NetworkSync.ReadTerrainChunk(netBuffer) //(NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()
		this.MapZoneId.ZoneIndex = byte
		return


