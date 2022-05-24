Type: ProjectM.MouseWorldPositionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.MouseWorldPositionSystem/<>c__DisplayClass6_0
		ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: OFFSET_AIM_HEIGHT
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MouseWorldPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MouseWorldPositionPlayerPlane
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x34
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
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
		File Offset 0x04CF6500
		Ram Offset 0x184cf7100
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CF65B0
		Ram Offset 0x184cf71b0
		Virtual Method Slot: 13

	Method: PlaneRaycast:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CF6970
		Ram Offset 0x184cf7570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rayVector
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: rayPoint
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: planeNormal
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: planePoint
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: hitDistance
			Type: System.Single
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
		File Offset 0x04CF6290
		Ram Offset 0x184cf6e90
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04CF6A70
		Ram Offset 0x184cf7670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000012AA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CF6240
		Ram Offset 0x184cf6e40
		Virtual Method Slot: 65535
