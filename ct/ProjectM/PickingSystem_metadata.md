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
		File Offset 0x025A1130
		Ram Offset 0x1825a2330
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025A1190
		Ram Offset 0x1825a2390
		Virtual Method Slot: 13

	Method: TryPick:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x025A15F0
		Ram Offset 0x1825a27f0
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x025A0D30
		Ram Offset 0x1825a1f30
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x025A19B0
		Ram Offset 0x1825a2bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x025A1B10
		Ram Offset 0x1825a2d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002355$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A0C90
		Ram Offset 0x1825a1e90
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_0000235E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A0CE0
		Ram Offset 0x1825a1ee0
		Virtual Method Slot: 65535
