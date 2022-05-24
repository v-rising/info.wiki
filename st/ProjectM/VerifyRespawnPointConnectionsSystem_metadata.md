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
		File Offset 0x04A916A0
		Ram Offset 0x184a922a0
		Virtual Method Slot: 13

	Method: RespawnPointOwnerBufferContains:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A91A30
		Ram Offset 0x184a92630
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04A912A0
		Ram Offset 0x184a91ea0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A91AF0
		Ram Offset 0x184a926f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A91C80
		Ram Offset 0x184a92880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 