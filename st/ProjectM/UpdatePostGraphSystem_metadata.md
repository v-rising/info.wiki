Type: ProjectM.Sequencer.UpdatePostGraphSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.UpdatePostGraphSystem/<>c__DisplayClass4_0
		ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _ScreenShakePrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ScreenShakeOutputs
		Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.ScreenShakeOutput>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _SingletonEntityQuery_HybridCameraData_42
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SingletonEntityQuery_LocalCharacter_43
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04794780
		Ram Offset 0x184795380
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04794910
		Ram Offset 0x184795510
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04794950
		Ram Offset 0x184795550
		Virtual Method Slot: 13

	Method: UpdateScreenShakeEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04795A70
		Ram Offset 0x184796670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: screenShakeEvent
			Type: ProjectM.Sequencer.ScreenShakeEvent
			Default Value: 
		Parameter 1:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 2:
			Name: updateData
			Type: Stunlock.Sequencer.UpdateData
			Default Value: 
		Parameter 3:
			Name: screenShakeOutputs
			Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.ScreenShakeOutput>
			Default Value: 
	Method: UpdateAnimationParameterNode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04795880
		Ram Offset 0x184796480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: animationParameterEvent
			Type: ProjectM.Sequencer.AnimatorParameterEvent
			Default Value: 
		Parameter 1:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 2:
			Name: animatorParameterEntries
			Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.AnimatorParameterSystem/Entry>
			Default Value: 
	Method: UpdateAnimationNode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047954D0
		Ram Offset 0x1847960d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: animationEvent
			Type: ProjectM.Sequencer.AnimationEvent
			Default Value: 
		Parameter 2:
			Name: input
			Type: Stunlock.Sequencer.InputData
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
		File Offset 0x04794590
		Ram Offset 0x184795190
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x047952D0
		Ram Offset 0x184795ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000022D8$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04794540
		Ram Offset 0x184795140
		Virtual Method Slot: 65535
