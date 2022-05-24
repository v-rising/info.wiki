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
		File Offset 0x02299A20
		Ram Offset 0x18229ac20
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__0_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02299C00
		Ram Offset 0x18229ae00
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
		File Offset 0x02299E20
		Ram Offset 0x18229b020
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
		File Offset 0x02299970
		Ram Offset 0x18229ab70
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02299F80
		Ram Offset 0x18229b180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0229A180
		Ram Offset 0x18229b380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 