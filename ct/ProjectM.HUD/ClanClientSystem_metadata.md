Type: ProjectM.UI.ClanClientSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.ClanClientSystem/<>c__DisplayClass12_0
		ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanMembers
		ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites

	Field: _ClanParent
		Type: ProjectM.UI.ClanParent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ClanPlayers
		Type: System.Collections.Generic.List`1<ProjectM.UI.ClanPlayerEntry/Data>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ClanPlayerInvites
		Type: System.Collections.Generic.List`1<ProjectM.UI.ClanInvitePlayerEntry/Data>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _TempClanPlayerInvites
		Type: Unity.Collections.NativeList`1<ProjectM.UI.ClanInvitePlayerEntry/Data>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ServerGameBalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>FindClanMembers_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>FindClanInvites_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>FindClanInvites_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0299B520
		Ram Offset 0x18299c720
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0299B600
		Ram Offset 0x18299c800
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0299B6E0
		Ram Offset 0x18299c8e0
		Virtual Method Slot: 6

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 14

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0299B730
		Ram Offset 0x18299c930
		Virtual Method Slot: 13

	Method: InitializeClanParentUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299AF00
		Ram Offset 0x18299c100
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0299C8A0
		Ram Offset 0x18299daa0
		Virtual Method Slot: 65535

	Method: <InitializeClanParentUI>b__13_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299C360
		Ram Offset 0x18299d560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.ClanPlayerEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.ClanPlayerEntry/Data
			Default Value: 
	Method: <InitializeClanParentUI>b__13_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299C530
		Ram Offset 0x18299d730
		Virtual Method Slot: 65535

	Method: <InitializeClanParentUI>b__13_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299C620
		Ram Offset 0x18299d820
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0299B200
		Ram Offset 0x18299c400
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForFindClanInvites_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0299C710
		Ram Offset 0x18299d910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_FindClanMembers_RunWithoutJobSystem_0000048D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0299B1B0
		Ram Offset 0x18299c3b0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindClanInvites_RunWithoutJobSystem_00000494$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0299B160
		Ram Offset 0x18299c360
		Virtual Method Slot: 65535
