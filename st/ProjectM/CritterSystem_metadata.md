Type: ProjectM.Hybrid.CritterSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0
		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid
		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS
		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles
		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences
		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles

	Static Field: NUM_OBSTACLE_DETECTION_RAYS
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: CIRCLE_CHECK_RADIUS
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: RAY_ANGLE_INCREMENT
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.40142572

	Static Field: RAY_ANGLE_RADIAN
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.40142572

	Static Field: MAX_OBSTACLE_DETECTION_DIST_SQ
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 25

	Static Field: MIN_ANGLES_TO_ESCAPE
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.7853982

	Static Field: FLYING_CRITTER_MAX_UP_ANGLE
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.7853982

	Static Field: FLYING_CRITTER_UP_SPEED
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.8

	Static Field: MAX_OBSTACLE_DETECTION_DIST
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Field: _TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _LocalPlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>UpdateCrittersHybrid_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>UpdateCrittersHybrid_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>UpdateCrittersDOTS_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>UpdateCrittersDOTS_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>FlyingCritter_AvoidObstacles_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>FlyingCritter_AvoidObstacles_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>SpawnCritterSequences_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>SpawnCritterSequences_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>GroundCritter_AvoidObstacles_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>GroundCritter_AvoidObstacles_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x100
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B7D8B0
		Ram Offset 0x184b7e4b0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B8EC80
		Ram Offset 0x180b8f880
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B7DAD0
		Ram Offset 0x184b7e6d0
		Virtual Method Slot: 13

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x04B7D0C0
		Ram Offset 0x184b7dcc0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04B7D2A0
		Ram Offset 0x184b7dea0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdateCrittersHybrid_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B7EDF0
		Ram Offset 0x184b7f9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateCrittersDOTS_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B7EBF0
		Ram Offset 0x184b7f7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFlyingCritter_AvoidObstacles_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B7E690
		Ram Offset 0x184b7f290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSpawnCritterSequences_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B7EA90
		Ram Offset 0x184b7f690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGroundCritter_AvoidObstacles_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B7E890
		Ram Offset 0x184b7f490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_UpdateCrittersDOTS_RunWithoutJobSystem_000025B6$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B7D250
		Ram Offset 0x184b7de50
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FlyingCritter_AvoidObstacles_RunWithoutJobSystem_000025BF$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B7D1B0
		Ram Offset 0x184b7ddb0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GroundCritter_AvoidObstacles_RunWithoutJobSystem_000025D1$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B7D200
		Ram Offset 0x184b7de00
		Virtual Method Slot: 65535
