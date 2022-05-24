Type: ProjectM.Hybrid.SetHybridModelAnimationSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Hybrid.SetHybridModelAnimationSystem/ClipData
		ProjectM.Hybrid.SetHybridModelAnimationSystem/<>c__DisplayClass0_0
		ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0141B9E0
		Ram Offset 0x18141c5e0
		Virtual Method Slot: 13

	Method: TryFindClip:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0141BB70
		Ram Offset 0x18141c770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: animationComponent
			Type: ProjectM.Hybrid.HybridModelAnimationComponent
			Default Value: 
		Parameter 1:
			Name: animationName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: clipData
			Type: ProjectM.Hybrid.SetHybridModelAnimationSystem/ClipData
			Default Value: 
	Method: IsOverriddenClip:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0141B3F0
		Ram Offset 0x18141bff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: animationComponent
			Type: ProjectM.Hybrid.HybridModelAnimationComponent
			Default Value: 
		Parameter 1:
			Name: animationName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: overriddenClipData
			Type: ProjectM.Hybrid.SetHybridModelAnimationSystem/ClipData
			Default Value: 
	Method: TryRemapToRandomClip:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0141BF50
		Ram Offset 0x18141cb50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: animationComponent
			Type: ProjectM.Hybrid.HybridModelAnimationComponent
			Default Value: 
		Parameter 1:
			Name: animationName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: clip
			Type: UnityEngine.AnimationClip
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
		File Offset 0x0141B7B0
		Ram Offset 0x18141c3b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0141C0E0
		Ram Offset 0x18141cce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 