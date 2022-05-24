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
		File Offset 0x01410E30
		Ram Offset 0x181411a30
		Virtual Method Slot: 13

	Method: TryGetUpperBodyLayerOrFallbackToFullBody:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01411230
		Ram Offset 0x181411e30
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
		File Offset 0x01411160
		Ram Offset 0x181411d60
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01410B00
		Ram Offset 0x181411700
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x014112C0
		Ram Offset 0x181411ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01411450
		Ram Offset 0x181412050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000004A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01410A60
		Ram Offset 0x181411660
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000053$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01410AB0
		Ram Offset 0x1814116b0
		Virtual Method Slot: 65535
