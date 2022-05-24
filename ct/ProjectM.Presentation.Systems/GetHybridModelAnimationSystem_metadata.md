Type: ProjectM.Hybrid.GetHybridModelAnimationSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Hybrid.GetHybridModelAnimationSystem/AnimationFeaturesEnum
		ProjectM.Hybrid.GetHybridModelAnimationSystem/<>c__DisplayClass1_0
		ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D57E30
		Ram Offset 0x182d59030
		Virtual Method Slot: 13

	Method: TryGetUpperBodyLayerOrFallbackToFullBody:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D58230
		Ram Offset 0x182d59430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: animationLayerToAnimatorLayerBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Hybrid.AnimationLayerToAnimatorLayerBuffer>
			Default Value: 
		Parameter 1:
			Name: type
			Type: ProjectM.AnimationLayerEnum
			Default Value: 
		Parameter 2:
			Name: layer
			Type: System.Int32
			Default Value: 
	Method: TryGetAnimatorLayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D58160
		Ram Offset 0x182d59360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: animationLayerToAnimatorLayerBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Hybrid.AnimationLayerToAnimatorLayerBuffer>
			Default Value: 
		Parameter 1:
			Name: animationLayer
			Type: ProjectM.AnimationLayerEnum
			Default Value: 
		Parameter 2:
			Name: layer
			Type: System.Int32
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
		File Offset 0x02D57B00
		Ram Offset 0x182d58d00
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D582C0
		Ram Offset 0x182d594c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D58450
		Ram Offset 0x182d59650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000004A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D57A60
		Ram Offset 0x182d58c60
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000053$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D57AB0
		Ram Offset 0x182d58cb0
		Virtual Method Slot: 65535
