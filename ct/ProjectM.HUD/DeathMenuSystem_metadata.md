Type: ProjectM.DeathMenuSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.DeathMenuSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.DeathMenuSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _InitializeSystem
		Type: ProjectM.SpawnBarrier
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
		File Offset 0x02D97D60
		Ram Offset 0x182d98f60
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D97DC0
		Ram Offset 0x182d98fc0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__2_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D97F90
		Ram Offset 0x182d99190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localCharacter
			Type: ProjectM.Network.LocalControlled
			Default Value: 
	Method: <OnUpdate>b__2_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D98050
		Ram Offset 0x182d99250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: sleepingBuff
			Type: ProjectM.SpawnSleepingBuff
			Default Value: 
		Parameter 2:
			Name: buff
			Type: ProjectM.Buff
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02D97A50
		Ram Offset 0x182d98c50
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D980F0
		Ram Offset 0x182d992f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D98250
		Ram Offset 0x182d99450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 