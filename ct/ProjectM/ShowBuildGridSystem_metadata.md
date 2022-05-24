Type: ProjectM.ShowBuildGridSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ShowBuildGridSystem/ShowBuildGridActive
		ProjectM.ShowBuildGridSystem/ShowPreviewGridJob
		ProjectM.ShowBuildGridSystem/<>c__DisplayClass8_0
		ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _NewPreviewQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CleanupPreviewQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ActiveGridQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ActivePreviewQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _LocalUserControllerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021389F0
		Ram Offset 0x182139bf0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02138E10
		Ram Offset 0x18213a010
		Virtual Method Slot: 13

	Method: GetGridBounds:
		Accessibility: Private
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x02138670
		Ram Offset 0x182139870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02138780
		Ram Offset 0x182139980
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02139AE0
		Ram Offset 0x18213ace0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000194E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02138730
		Ram Offset 0x182139930
		Virtual Method Slot: 65535
