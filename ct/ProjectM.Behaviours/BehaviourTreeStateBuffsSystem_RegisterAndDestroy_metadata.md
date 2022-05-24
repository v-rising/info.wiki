Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/<>c__DisplayClass1_0
		ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Register
		ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy

	Field: _RegisterQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>Register_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>Register_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>Destroy_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>Destroy_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026A6300
		Ram Offset 0x1826a7500
		Virtual Method Slot: 13

	Method: BuffShouldExistInState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x026A5D40
		Ram Offset 0x1826a6f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: state
			Type: ProjectM.Behaviours.GenericEnemyState
			Default Value: 
		Parameter 2:
			Name: buffs
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeStateBuffsBuffer>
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
		File Offset 0x026A5EC0
		Ram Offset 0x1826a70c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForRegister_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x026A67F0
		Ram Offset 0x1826a79f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDestroy_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x026A6690
		Ram Offset 0x1826a7890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Register_RunWithoutJobSystem_0000050D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026A5E70
		Ram Offset 0x1826a7070
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_Destroy_RunWithoutJobSystem_00000516$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026A5E20
		Ram Offset 0x1826a7020
		Virtual Method Slot: 65535
