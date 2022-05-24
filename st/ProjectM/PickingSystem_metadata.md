Type: ProjectM.Physics.PickingSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Physics.PickingSystem/<>c__DisplayClass2_0
		ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A48550
		Ram Offset 0x184a49150
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A485B0
		Ram Offset 0x184a491b0
		Virtual Method Slot: 13

	Method: TryPick:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A48A10
		Ram Offset 0x184a49610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cameraPos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: mouseWorldPos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 3:
			Name: getPickParentTag
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PickParentTag>
			Default Value: 
		Parameter 4:
			Name: getParent
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Parent>
			Default Value: 
		Parameter 5:
			Name: getPhysicsParent
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent>
			Default Value: 
		Parameter 6:
			Name: pick
			Type: ProjectM.Physics.Pick
			Default Value: 
		Parameter 7:
			Name: collidesWith
			Type: ProjectM.Physics.CollisionFilterFlags
			Default Value: 4294967295
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04A48150
		Ram Offset 0x184a48d50
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A48DD0
		Ram Offset 0x184a499d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A48F30
		Ram Offset 0x184a49b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002355$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A480B0
		Ram Offset 0x184a48cb0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_0000235E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A48100
		Ram Offset 0x184a48d00
		Virtual Method Slot: 65535
