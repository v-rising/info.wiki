Type: ProjectM.VerifyRespawnPointConnectionsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.VerifyRespawnPointConnectionsSystem/<>c__DisplayClass0_0
		ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1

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
		File Offset 0x026E2770
		Ram Offset 0x1826e3970
		Virtual Method Slot: 13

	Method: RespawnPointOwnerBufferContains:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x026E2B00
		Ram Offset 0x1826e3d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: respawnPointOwnerBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.RespawnPointOwnerBuffer>
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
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
		File Offset 0x026E2370
		Ram Offset 0x1826e3570
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x026E2BC0
		Ram Offset 0x1826e3dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x026E2D50
		Ram Offset 0x1826e3f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 