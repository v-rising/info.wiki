Type: ProjectM.AdminAuthSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AdminAuthSystem/<>c__DisplayClass6_0
		ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: REFRESH_MINIMUM_INTERVAL
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 60

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _AdminList
		Type: ProjectM.FileUserList
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _NextRefresh
		Type: System.Double
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ServerBootsrapSystem
		Type: ProjectM.ServerBootstrapSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022F2680
		Ram Offset 0x1822f3880
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022F26E0
		Ram Offset 0x1822f38e0
		Virtual Method Slot: 13

	Method: IsAdmin:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022F2430
		Ram Offset 0x1822f3630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022F2A80
		Ram Offset 0x1822f3c80
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x022F24B0
		Ram Offset 0x1822f36b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022F28F0
		Ram Offset 0x1822f3af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 