Type: ProjectM.TeleportBuffSystem_Client:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.TeleportBuffSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.TeleportBuffSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1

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
		File Offset 0x00B85160
		Ram Offset 0x180b85d60
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__0_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00B85340
		Ram Offset 0x180b85f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: teleportBuff
			Type: ProjectM.TeleportBuff
			Default Value: 
		Parameter 2:
			Name: fadeToBlack
			Type: ProjectM.FadeToBlack_Manual
			Default Value: 
		Parameter 3:
			Name: buff
			Type: ProjectM.Buff
			Default Value: 
		Parameter 4:
			Name: age
			Type: ProjectM.Age
			Default Value: 
	Method: <OnUpdate>b__0_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00B85560
		Ram Offset 0x180b86160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teleportBuff
			Type: ProjectM.TeleportBuff
			Default Value: 
		Parameter 1:
			Name: buff
			Type: ProjectM.Buff
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00B850B0
		Ram Offset 0x180b85cb0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00B856C0
		Ram Offset 0x180b862c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00B858C0
		Ram Offset 0x180b864c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 