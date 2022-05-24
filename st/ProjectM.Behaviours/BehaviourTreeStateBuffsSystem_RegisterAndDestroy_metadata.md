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
		File Offset 0x00EBCA90
		Ram Offset 0x180ebd690
		Virtual Method Slot: 13

	Method: BuffShouldExistInState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00EBC4D0
		Ram Offset 0x180ebd0d0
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00EBC650
		Ram Offset 0x180ebd250
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForRegister_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EBCF80
		Ram Offset 0x180ebdb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDestroy_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EBCE20
		Ram Offset 0x180ebda20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Register_RunWithoutJobSystem_0000050D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EBC600
		Ram Offset 0x180ebd200
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_Destroy_RunWithoutJobSystem_00000516$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EBC5B0
		Ram Offset 0x180ebd1b0
		Virtual Method Slot: 65535
