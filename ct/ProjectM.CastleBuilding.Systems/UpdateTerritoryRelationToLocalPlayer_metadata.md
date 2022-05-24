Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/<>c__DisplayClass10_0
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/<>c__DisplayClass10_1
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/<>c__DisplayClass12_0
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/<>c__DisplayClass13_0
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob1
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HideTerritoryByDefault_LambdaJob0

	Field: _PreviousRelation
		Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Boolean>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _LocalPlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ClanModifiedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _TerritoryFloorSystem
		Type: ProjectM.CastleBuilding.TerritoryFloorSystem
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _IsInBuildMode
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _IsInit
		Type: System.Boolean
		Offset in Defining Type: 0x61
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>HandleBuildMode_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>HandleBuildMode_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>HandleBuildMode_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>HandleBuildMode_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>HideTerritoryByDefault_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>HideTerritoryByDefault_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _SingletonEntityQuery_BuildMenuState_3
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02CA93D0
		Ram Offset 0x182caa5d0
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02CA9610
		Ram Offset 0x182caa810
		Virtual Method Slot: 6

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02CA95B0
		Ram Offset 0x182caa7b0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02CA9620
		Ram Offset 0x182caa820
		Virtual Method Slot: 13

	Method: UpdateAllRelationsToLocalPlayer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02CAA0F0
		Ram Offset 0x182cab2f0
		Virtual Method Slot: 65535

	Method: HandleBuildMode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02CA7D50
		Ram Offset 0x182ca8f50
		Virtual Method Slot: 65535

	Method: HideTerritoryByDefault:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02CA8350
		Ram Offset 0x182ca9550
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x02CA7BF0
		Ram Offset 0x182ca8df0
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
		File Offset 0x02CA8920
		Ram Offset 0x182ca9b20
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02CA9E00
		Ram Offset 0x182cab000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02CA9F60
		Ram Offset 0x182cab160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHandleBuildMode_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02CA9950
		Ram Offset 0x182caab50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHandleBuildMode_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02CA9AE0
		Ram Offset 0x182caace0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHideTerritoryByDefault_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02CA9C70
		Ram Offset 0x182caae70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000001A5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02CA88D0
		Ram Offset 0x182ca9ad0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_HandleBuildMode_LambdaJob0_RunWithoutJobSystem_000001AE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02CA87E0
		Ram Offset 0x182ca99e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_HandleBuildMode_LambdaJob1_RunWithoutJobSystem_000001B7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02CA8830
		Ram Offset 0x182ca9a30
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_HideTerritoryByDefault_LambdaJob0_RunWithoutJobSystem_000001C0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02CA8880
		Ram Offset 0x182ca9a80
		Virtual Method Slot: 65535
