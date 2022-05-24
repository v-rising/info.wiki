Type: ProjectM.Terrain.MapZoneSerialization:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Terrain.MapZoneSerialization/ZoneData

	Method: CalculateSizeBytes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04C273D0
		Ram Offset 0x184c27fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkMapZones
			Type: ProjectM.Terrain.ChunkMapZoneAuthoring[]
			Default Value: 
	Method: SerializeArray:
		Accessibility: Public
		Return Type: Stunlock.Network.NetBufferOut
		File Offset 0x04C278E0
		Ram Offset 0x184c284e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkMapZones
			Type: ProjectM.Terrain.ChunkMapZoneAuthoring[]
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: DeserializeArray:
		Accessibility: Public
		Return Type: ProjectM.Terrain.MapZoneSerialization/ZoneData[]
		File Offset 0x04C27490
		Ram Offset 0x184c28090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: SerializeZone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C28070
		Ram Offset 0x184c28c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Terrain.MapZoneSerialization/ZoneData
			Default Value: 
	Method: DeserializeZone:
		Accessibility: Public
		Return Type: ProjectM.Terrain.MapZoneSerialization/ZoneData
		File Offset 0x04C275B0
		Ram Offset 0x184c281b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: SupportsServantMission:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04C28670
		Ram Offset 0x184c29270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zoneType
			Type: ProjectM.Terrain.MapZoneType
			Default Value: 