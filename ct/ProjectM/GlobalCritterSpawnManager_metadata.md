Type: ProjectM.GlobalCritterSpawnManager:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.GlobalCritterSpawnManager/<>c__DisplayClass18_0
		ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns

	Static Field: PlayerVisionRange
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 25

	Static Field: ValidSpawnRangeOutsideVision
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 15

	Static Field: MaxTemporaryGroupAliveTime
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 30

	Static Field: SpawnCooldown
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 15

	Static Field: MaxSpawnPosValidationAttempts
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: MaxActiveCritterSpawns
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Field: PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0x20
		Has Default: False

	Field: TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x70
		Has Default: False

	Field: LocalPlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Randomizer
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0x88
		Has Default: False

	Field: PlayerVisionFrustumAngle
		Type: System.Single
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: MinDistanceSq
		Type: System.Single
		Offset in Defining Type: 0x90
		Has Default: False

	Field: MaxDistanceSq
		Type: System.Single
		Offset in Defining Type: 0x94
		Has Default: False

	Field: TimeSinceLastSpawn
		Type: System.Single
		Offset in Defining Type: 0x98
		Has Default: False

	Field: AngleIncrement
		Type: System.Single
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>FindValidCritterSpawns_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>FindValidCritterSpawns_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F968F0
		Ram Offset 0x181f97af0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F96B50
		Ram Offset 0x181f97d50
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F96B60
		Ram Offset 0x181f97d60
		Virtual Method Slot: 13

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01F96320
		Ram Offset 0x181f97520
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F98040
		Ram Offset 0x181f99240
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01F964B0
		Ram Offset 0x181f976b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F97EE0
		Ram Offset 0x181f990e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFindValidCritterSpawns_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F97D50
		Ram Offset 0x181f98f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000450$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F96460
		Ram Offset 0x181f97660
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindValidCritterSpawns_RunWithoutJobSystem_00000459$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F96410
		Ram Offset 0x181f97610
		Virtual Method Slot: 65535
