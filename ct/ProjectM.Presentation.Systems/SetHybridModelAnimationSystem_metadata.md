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
		File Offset 0x02D629E0
		Ram Offset 0x182d63be0
		Virtual Method Slot: 13

	Method: TryFindClip:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D62B70
		Ram Offset 0x182d63d70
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
		File Offset 0x02D623F0
		Ram Offset 0x182d635f0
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
		File Offset 0x02D62F50
		Ram Offset 0x182d64150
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02D627B0
		Ram Offset 0x182d639b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D630E0
		Ram Offset 0x182d642e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 