Type: ProjectM.CreateInputCommandsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CreateInputCommandsSystem/<>c__DisplayClass7_0
		ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: SpeedHack
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: SpeedHackTimeAddition
		Type: System.Double
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _LastAbilityCastStartTime
		Type: System.Double
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SingletonEntityQuery_ClientNetworkState_24
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B74220
		Ram Offset 0x184b74e20
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B742E0
		Ram Offset 0x184b74ee0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B74340
		Ram Offset 0x184b74f40
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B74960
		Ram Offset 0x184b75560
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04B74070
		Ram Offset 0x184b74c70
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B74760
		Ram Offset 0x184b75360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001284$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B74020
		Ram Offset 0x184b74c20
		Virtual Method Slot: 65535
