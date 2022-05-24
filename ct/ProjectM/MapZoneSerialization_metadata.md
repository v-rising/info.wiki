Type: ProjectM.Terrain.MapZoneSerialization:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Terrain.MapZoneSerialization/ZoneData

	Method: CalculateSizeBytes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02EFC080
		Ram Offset 0x182efd280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkMapZones
			Type: ProjectM.Terrain.ChunkMapZoneAuthoring[]
			Default Value: 
	Method: SerializeArray:
		Accessibility: Public
		Return Type: Stunlock.Network.NetBufferOut
		File Offset 0x02EFC590
		Ram Offset 0x182efd790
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
		File Offset 0x02EFC140
		Ram Offset 0x182efd340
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
		File Offset 0x02EFCD20
		Ram Offset 0x182efdf20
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
		File Offset 0x02EFC260
		Ram Offset 0x182efd460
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
		File Offset 0x02EFD320
		Ram Offset 0x182efe520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zoneType
			Type: ProjectM.Terrain.MapZoneType
			Default Value: 