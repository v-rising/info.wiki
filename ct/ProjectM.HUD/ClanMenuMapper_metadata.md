Type: ProjectM.UI.ClanMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.ClanMenuMapper/<>c__DisplayClass12_0
		ProjectM.UI.ClanMenuMapper/<>c__DisplayClass15_0
		ProjectM.UI.ClanMenuMapper/<>c__DisplayClass25_0
		ProjectM.UI.ClanMenuMapper/<>c
		ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
		ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_FindClanMembers

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Menu
		Type: ProjectM.UI.ClanMenu
		Offset in Defining Type: 0x38
		Has Default: False

	Field: State
		Type: ProjectM.UI.ClanMenuState
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ClanEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x44
		Has Default: False

	Field: _ClanMembers
		Type: System.Collections.Generic.List`1<ProjectM.UI.ClanMenu_MemberEntry/Data>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _LeaveClanPopup
		Type: ProjectM.UI.ClanMenu_LeaveClanPopup
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _InvitePlayerPopup
		Type: ProjectM.UI.ClanMenu_InvitePlayerPopup
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _ServerGameBalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>FindClanMembers_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0299E740
		Ram Offset 0x18299f940
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0299E9D0
		Ram Offset 0x18299fbd0
		Virtual Method Slot: 6

	Method: HandleMemberEntryClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299D8C0
		Ram Offset 0x18299eac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: OnEditMottoConfirm:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0299E8C0
		Ram Offset 0x18299fac0
		Virtual Method Slot: 65535

	Method: StopEditMotto:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0299F630
		Ram Offset 0x1829a0830
		Virtual Method Slot: 65535

	Method: AddContextMenuItem:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299D260
		Ram Offset 0x18299e460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: interactable
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: onClick
			Type: System.Action
			Default Value: 
	Method: HandleMemberContextMenuEntryClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299D850
		Ram Offset 0x18299ea50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.ClanMenu_MemberContextMenuEntry
			Default Value: 
	Method: ChangeRole:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299D520
		Ram Offset 0x18299e720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: role
			Type: ProjectM.ClanRoleEnum
			Default Value: 
	Method: Kick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299E3E0
		Ram Offset 0x18299f5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0299F0B0
		Ram Offset 0x1829a02b0
		Virtual Method Slot: 7

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0299D7A0
		Ram Offset 0x18299e9a0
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
	Method: AnyInputFieldFocused:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0299D4A0
		Ram Offset 0x18299e6a0
		Virtual Method Slot: 65535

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
		File Offset 0x0299F1E0
		Ram Offset 0x1829a03e0
		Virtual Method Slot: 13

	Method: UpdateCreateOrEditClan:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299FE50
		Ram Offset 0x1829a1050
		Virtual Method Slot: 65535

	Method: UpdateInClan:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029A01C0
		Ram Offset 0x1829a13c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: ProjectM.TeamChecker
			Default Value: 
	Method: NoClan_HandleCreateClanClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299E470
		Ram Offset 0x18299f670
		Virtual Method Slot: 65535

	Method: CreateClan_HandleCancelClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299D5D0
		Ram Offset 0x18299e7d0
		Virtual Method Slot: 65535

	Method: InClan_HandleEditClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299DFE0
		Ram Offset 0x18299f1e0
		Virtual Method Slot: 65535

	Method: InClan_HandleLeaveClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299E170
		Ram Offset 0x18299f370
		Virtual Method Slot: 65535

	Method: InClan_InvitePlayerClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299E300
		Ram Offset 0x18299f500
		Virtual Method Slot: 65535

	Method: CreateClan_HandleCreateClanClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299D5E0
		Ram Offset 0x18299e7e0
		Virtual Method Slot: 65535

	Method: SetState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299F490
		Ram Offset 0x1829a0690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: ProjectM.UI.ClanMenuState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029A0C30
		Ram Offset 0x1829a1e30
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__11_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299F7D0
		Ram Offset 0x1829a09d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.ClanMenu
			Default Value: 
	Method: <OnStartRunning>b__11_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299FC50
		Ram Offset 0x1829a0e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.String
			Default Value: 
	Method: <OnStartRunning>b__11_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299E8C0
		Ram Offset 0x18299fac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _
			Type: System.String
			Default Value: 
	Method: <OnStartRunning>b__11_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299FC40
		Ram Offset 0x1829a0e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__11_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299FC40
		Ram Offset 0x1829a0e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <InClan_HandleLeaveClicked>b__29_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299F6A0
		Ram Offset 0x1829a08a0
		Virtual Method Slot: 65535

	Method: <InClan_InvitePlayerClicked>b__30_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299F720
		Ram Offset 0x1829a0920
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0299E480
		Ram Offset 0x18299f680
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0299FCF0
		Ram Offset 0x1829a0ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_FindClanMembers_RunWithoutJobSystem_0000072B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0299E390
		Ram Offset 0x18299f590
		Virtual Method Slot: 65535
