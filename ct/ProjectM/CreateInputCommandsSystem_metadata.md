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
		File Offset 0x02AD3A60
		Ram Offset 0x182ad4c60
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02AD3B20
		Ram Offset 0x182ad4d20
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02AD3B80
		Ram Offset 0x182ad4d80
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AD41A0
		Ram Offset 0x182ad53a0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02AD38B0
		Ram Offset 0x182ad4ab0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02AD3FA0
		Ram Offset 0x182ad51a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001284$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD3860
		Ram Offset 0x182ad4a60
		Virtual Method Slot: 65535
