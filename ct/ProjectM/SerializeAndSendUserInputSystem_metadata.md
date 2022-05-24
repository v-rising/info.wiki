Type: ProjectM.Network.SerializeAndSendUserInputSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.SerializeAndSendUserInputSystem/SerializeUserInputJob
		ProjectM.Network.SerializeAndSendUserInputSystem/<>c__DisplayClass10_0
		ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0

	Field: _SerializeQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ClientBootstrapSystem
		Type: ProjectM.ClientBootstrapSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _EmptyInputCommands
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.InputCommandBufferElement>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _TeamChecker
		Type: ProjectM.TeamCheckerMain
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>IsInSafeSpace_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>IsInSafeSpace_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_52
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _SingletonEntityQuery_ClientNetworkState_53
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E4A820
		Ram Offset 0x181e4ba20
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E4AA80
		Ram Offset 0x181e4bc80
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E4AB00
		Ram Offset 0x181e4bd00
		Virtual Method Slot: 13

	Method: IsInSafeSpace:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E4A350
		Ram Offset 0x181e4b550
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01E4A620
		Ram Offset 0x181e4b820
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForIsInSafeSpace_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E4B290
		Ram Offset 0x181e4c490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_IsInSafeSpace_LambdaJob0_RunWithoutJobSystem_00002B0E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E4A300
		Ram Offset 0x181e4b500
		Virtual Method Slot: 65535
