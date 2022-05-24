Type: ProjectM.CastleBuilding.TerritoryFloorSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.TerritoryFloorSystem/<>c__DisplayClass13_0
		ProjectM.CastleBuilding.TerritoryFloorSystem/<>c__DisplayClass14_0
		ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0
		ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0

	Field: _MeshCollection
		Type: ProjectM.CastleBuilding.TerritoryMeshCollection
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _MinimapData
		Type: System.Collections.Generic.List`1<ProjectM.CastleBuilding.MinimapCastleGroup>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _AllySampleEntities
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _EntityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _LocalPlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>BuildMapMesh_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>BuildMapMesh_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>InitializeAll_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>InitializeAll_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: GetPlayerTerritories:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.CastleBuilding.MinimapCastleGroup>
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: UpdateMinimapGroupAllegiance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02CA5780
		Ram Offset 0x182ca6980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: Unity.Collections.NativeList`1<System.Int32>
			Default Value: 
		Parameter 1:
			Name: value
			Type: Unity.Collections.NativeList`1<System.Boolean>
			Default Value: 
	Method: GetSampleEntities:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		File Offset 0x01F84E80
		Ram Offset 0x181f86080
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02CA4760
		Ram Offset 0x182ca5960
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02CA4A50
		Ram Offset 0x182ca5c50
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02CA4AC0
		Ram Offset 0x182ca5cc0
		Virtual Method Slot: 13

	Method: BuildMapMesh:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02CA2BB0
		Ram Offset 0x182ca3db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayerEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: InitializeAll:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02CA3BB0
		Ram Offset 0x182ca4db0
		Virtual Method Slot: 65535

	Method: ConvertFloat3ToVector3:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x02CA3A10
		Ram Offset 0x182ca4c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: toConvert
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x02CA3A50
		Ram Offset 0x182ca4c50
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
		File Offset 0x02CA43F0
		Ram Offset 0x182ca55f0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForBuildMapMesh_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02CA53B0
		Ram Offset 0x182ca65b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForInitializeAll_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02CA5580
		Ram Offset 0x182ca6780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_BuildMapMesh_LambdaJob0_RunWithoutJobSystem_0000016C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02CA4350
		Ram Offset 0x182ca5550
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_InitializeAll_LambdaJob0_RunWithoutJobSystem_00000175$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02CA43A0
		Ram Offset 0x182ca55a0
		Virtual Method Slot: 65535
