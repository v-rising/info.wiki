Type: ProjectM.PlayerMapZonesDiscoverySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.PlayerMapZonesDiscoverySystem/<>c__DisplayClass5_0
		ProjectM.PlayerMapZonesDiscoverySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _SpatialLookup
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _UpdateBarrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _EntityRange
		Type: ProjectM.EntityRange
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A5A230
		Ram Offset 0x184a5ae30
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A5A3C0
		Ram Offset 0x184a5afc0
		Virtual Method Slot: 13

	Method: DiscoverZoneAtPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A596B0
		Ram Offset 0x184a5a2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: spatialLookupMap
			Type: ProjectM.Tiles.SpatialLookupParams
			Default Value: 
		Parameter 2:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 3:
			Name: showDiscoveredAnnouncement
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
		Parameter 6:
			Name: userPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 7:
			Name: discoveredZones
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement>
			Default Value: 
		Parameter 8:
			Name: forceDiscover
			Type: System.Boolean
			Default Value: False
	Method: DiscoverZone:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A59820
		Ram Offset 0x184a5a420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: mapZoneId
			Type: ProjectM.Terrain.MapZoneId
			Default Value: 
		Parameter 3:
			Name: mapZoneType
			Type: ProjectM.Terrain.MapZoneType
			Default Value: 
		Parameter 4:
			Name: mapZoneEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: showDiscoveredAnnouncement
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
		Parameter 8:
			Name: discoveredZones
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement>
			Default Value: 
		Parameter 9:
			Name: forceDiscover
			Type: System.Boolean
			Default Value: False
	Method: TryGetMapZoneForWorldPos:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A5A760
		Ram Offset 0x184a5b360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: spatialLookup
			Type: ProjectM.Tiles.SpatialLookupParams
			Default Value: 
		Parameter 2:
			Name: worldPos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 3:
			Name: mapZoneId
			Type: ProjectM.Terrain.MapZoneId
			Default Value: 
		Parameter 4:
			Name: mapZoneType
			Type: ProjectM.Terrain.MapZoneType
			Default Value: 
		Parameter 5:
			Name: mapZoneEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04A5A130
		Ram Offset 0x184a5ad30
		Virtual Method Slot: 4

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001310$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A5A0E0
		Ram Offset 0x184a5ace0
		Virtual Method Slot: 65535
