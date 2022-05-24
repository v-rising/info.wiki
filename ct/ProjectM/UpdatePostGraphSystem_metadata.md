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
		File Offset 0x01DD05D0
		Ram Offset 0x181dd17d0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DD0760
		Ram Offset 0x181dd1960
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DD07A0
		Ram Offset 0x181dd19a0
		Virtual Method Slot: 13

	Method: UpdateScreenShakeEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD18C0
		Ram Offset 0x181dd2ac0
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
		File Offset 0x01DD16D0
		Ram Offset 0x181dd28d0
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
		File Offset 0x01DD1320
		Ram Offset 0x181dd2520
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01DD03E0
		Ram Offset 0x181dd15e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01DD1120
		Ram Offset 0x181dd2320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000022D8$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD0390
		Ram Offset 0x181dd1590
		Virtual Method Slot: 65535
