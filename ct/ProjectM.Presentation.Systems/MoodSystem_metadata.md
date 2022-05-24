Type: ProjectM.Presentation.MoodSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Presentation.MoodSystem/Data
		ProjectM.Presentation.MoodSystem/MoodProfileState
		ProjectM.Presentation.MoodSystem/LocalMood
		ProjectM.Presentation.MoodSystem/<>c__DisplayClass19_0
		ProjectM.Presentation.MoodSystem/<>c__DisplayClass25_0
		ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0
		ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1
		ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_IsIndoor_LambdaJob0

	Static Field: _OnBlendMoodsProfilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _NewMoodVolumesQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _RegisteredMoods
		Type: System.Collections.Generic.List`1<ProjectM.MoodSetting>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _MoodImportance
		Type: Unity.Collections.NativeList`1<System.Int32>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _BlendedMoodCurrent
		Type: ProjectM.Presentation.BlendedMood
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _BlendedMoodTarget
		Type: ProjectM.Presentation.BlendedMood
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _EndIndoorMusicTime
		Type: System.Double
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _IndoorMusicSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _Data
		Type: ProjectM.Presentation.MoodSystem/Data
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>GetLocalVolumeMood_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x150
		Has Default: False

	Field: <>GetLocalVolumeMood_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x160
		Has Default: False

	Field: <>GetLocalVolumeMood_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x168
		Has Default: False

	Field: <>GetLocalVolumeMood_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x178
		Has Default: False

	Field: <>IsIndoor_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x180
		Has Default: False

	Field: _SingletonEntityQuery_CameraTarget_10
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x188
		Has Default: False

	Field: _SingletonEntityQuery_LocalControlled_11
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x198
		Has Default: False

	Field: _SingletonEntityQuery_DayNightCycle_12
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1A8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D5E600
		Ram Offset 0x182d5f800
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D5E960
		Ram Offset 0x182d5fb60
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D5EA90
		Ram Offset 0x182d5fc90
		Virtual Method Slot: 13

	Method: PlayIndoorMusic:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D5F720
		Ram Offset 0x182d60920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: isIndoor
			Type: System.Boolean
			Default Value: 
	Method: GetLocalVolumeMood:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D5C550
		Ram Offset 0x182d5d750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lookAtPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: moodManager
			Type: ProjectM.Presentation.MoodManagerComponent
			Default Value: 
		Parameter 2:
			Name: ignoreIndoor
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: indoorWeight
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: mood1
			Type: ProjectM.MoodSetting
			Default Value: 
		Parameter 5:
			Name: mood2
			Type: ProjectM.MoodSetting
			Default Value: 
		Parameter 6:
			Name: weight1
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: weight2
			Type: System.Single
			Default Value: 
		Parameter 8:
			Name: isIndoor
			Type: System.Boolean
			Default Value: 
	Method: BlendInternalMood:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D5C2A0
		Ram Offset 0x182d5d4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stack
			Type: UnityEngine.Rendering.VolumeStack
			Default Value: 
		Parameter 1:
			Name: blendedMood
			Type: ProjectM.Presentation.BlendedMood
			Default Value: 
		Parameter 2:
			Name: mood
			Type: ProjectM.MoodSetting
			Default Value: 
		Parameter 3:
			Name: dayNightCycle
			Type: ProjectM.DayNightCycle
			Default Value: 
	Method: OnBlendMoods:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D5D9D0
		Ram Offset 0x182d5ebd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stack
			Type: UnityEngine.Rendering.VolumeStack
			Default Value: 
	Method: SqDistanceToOOBB:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x02D5FB90
		Ram Offset 0x182d60d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: boxLocalToWorld
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 2:
			Name: boxSize
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: SqDistPointAABB:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x02D5F9F0
		Ram Offset 0x182d60bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: boxSize
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: DistanceToExtend:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D5C510
		Ram Offset 0x182d5d710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: axisPoint
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: axisSize
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: sqDist
			Type: System.Single
			Default Value: 
	Method: IsIndoor:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D5D7A0
		Ram Offset 0x182d5e9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: playerPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: spatialLookupParams
			Type: ProjectM.Tiles.SpatialLookupParams
			Default Value: 
		Parameter 2:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 3:
			Name: getTilePosition
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition>
			Default Value: 
		Parameter 4:
			Name: getTileData
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData>
			Default Value: 
	Method: GetVolumeProfilesAndWeightFromMoodAndTimeOfDay:
		Accessibility: Private
		Return Type: ProjectM.Presentation.MoodSystem/MoodProfileState
		File Offset 0x02D5CD40
		Ram Offset 0x182d5df40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: activeMood
			Type: ProjectM.MoodSetting
			Default Value: 
		Parameter 1:
			Name: dayNightCycle
			Type: ProjectM.DayNightCycle
			Default Value: 
	Method: TryGetMoodInChunk:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D5FDD0
		Ram Offset 0x182d60fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainManager
			Type: ProjectM.Terrain.TerrainManager
			Default Value: 
		Parameter 1:
			Name: lookAtPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: chunkEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: mood
			Type: ProjectM.MoodSetting
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D602F0
		Ram Offset 0x182d614f0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02D5DED0
		Ram Offset 0x182d5f0d0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForGetLocalVolumeMood_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D5FF50
		Ram Offset 0x182d61150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetLocalVolumeMood_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D60120
		Ram Offset 0x182d61320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0_RunWithoutJobSystem_000001D9$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D5D6B0
		Ram Offset 0x182d5e8b0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1_RunWithoutJobSystem_000001E2$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D5D700
		Ram Offset 0x182d5e900
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_IsIndoor_LambdaJob0_RunWithoutJobSystem_000001EA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D5D750
		Ram Offset 0x182d5e950
		Virtual Method Slot: 65535
