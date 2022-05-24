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
		File Offset 0x02ADD0F0
		Ram Offset 0x182ade2f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022A3540
		Ram Offset 0x1822a4740
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02ADD310
		Ram Offset 0x182ade510
		Virtual Method Slot: 13

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x02ADC900
		Ram Offset 0x182addb00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02ADCAE0
		Ram Offset 0x182addce0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdateCrittersHybrid_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02ADE630
		Ram Offset 0x182adf830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateCrittersDOTS_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02ADE430
		Ram Offset 0x182adf630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFlyingCritter_AvoidObstacles_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02ADDED0
		Ram Offset 0x182adf0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSpawnCritterSequences_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02ADE2D0
		Ram Offset 0x182adf4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGroundCritter_AvoidObstacles_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02ADE0D0
		Ram Offset 0x182adf2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_UpdateCrittersDOTS_RunWithoutJobSystem_000025B6$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ADCA90
		Ram Offset 0x182addc90
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FlyingCritter_AvoidObstacles_RunWithoutJobSystem_000025BF$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ADC9F0
		Ram Offset 0x182addbf0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GroundCritter_AvoidObstacles_RunWithoutJobSystem_000025D1$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ADCA40
		Ram Offset 0x182addc40
		Virtual Method Slot: 65535
