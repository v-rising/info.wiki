Type: ProjectM.KickBanSystem_Server:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.KickBanSystem_Server/<>c__DisplayClass7_0
		ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2

	Field: _ServerBootstrapSystem
		Type: ProjectM.ServerBootstrapSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PostUpdateBarrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _BanList
		Type: ProjectM.FileUserList
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _KickQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _BanQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _BannedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0243DCE0
		Ram Offset 0x18243eee0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0243DD80
		Ram Offset 0x18243ef80
		Virtual Method Slot: 13

	Method: IsBanned:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0243D710
		Ram Offset 0x18243e910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243E890
		Ram Offset 0x18243fa90
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0243D730
		Ram Offset 0x18243e930
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0243E440
		Ram Offset 0x18243f640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0243E5D0
		Ram Offset 0x18243f7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0243E730
		Ram Offset 0x18243f930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000012C8$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243D6C0
		Ram Offset 0x18243e8c0
		Virtual Method Slot: 65535
