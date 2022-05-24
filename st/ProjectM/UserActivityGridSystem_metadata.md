Type: ProjectM.Network.UserActivityGridSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.UserActivityGridSystem/<>c__DisplayClass16_0
		ProjectM.Network.UserActivityGridSystem/<>c
		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_DrawDebugData_LambdaJob0

	Static Field: CELL_SIZE
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 32

	Field: _UserActivityGrid
		Type: Unity.Collections.NativeBitArray
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _UserBitMaskGrid
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _UserEntities
		Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _UserEntitiesNetworkId
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _UserControlled
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _UserControlledEntities
		Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _UserInputDataNetworkId
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _UserPositions
		Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float2>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _CellCountAxis
		Type: System.Int32
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _CellCount
		Type: System.Int32
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: _IsServerWorld
		Type: System.Boolean
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _Cells
		Type: Unity.Collections.NativeList`1<System.Int32>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>DrawDebugData_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>DrawDebugData_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A85C10
		Ram Offset 0x184a86810
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A85E80
		Ram Offset 0x184a86a80
		Virtual Method Slot: 9

	Method: GetUserActivityGrid:
		Accessibility: Public
		Return Type: ProjectM.Network.UserActivityGrid
		File Offset 0x04A856F0
		Ram Offset 0x184a862f0
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A85F70
		Ram Offset 0x184a86b70
		Virtual Method Slot: 13

	Method: DrawDebugData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A851E0
		Ram Offset 0x184a85de0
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
		File Offset 0x04A85840
		Ram Offset 0x184a86440
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A86560
		Ram Offset 0x184a87160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A86760
		Ram Offset 0x184a87360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDrawDebugData_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A863D0
		Ram Offset 0x184a86fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002B63$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A857A0
		Ram Offset 0x184a863a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00002B6C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A857F0
		Ram Offset 0x184a863f0
		Virtual Method Slot: 65535
