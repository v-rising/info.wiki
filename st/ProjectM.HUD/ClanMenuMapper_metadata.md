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
		File Offset 0x010F78E0
		Ram Offset 0x1810f84e0
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010F7B70
		Ram Offset 0x1810f8770
		Virtual Method Slot: 6

	Method: HandleMemberEntryClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F6A60
		Ram Offset 0x1810f7660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: OnEditMottoConfirm:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010F7A60
		Ram Offset 0x1810f8660
		Virtual Method Slot: 65535

	Method: StopEditMotto:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010F87D0
		Ram Offset 0x1810f93d0
		Virtual Method Slot: 65535

	Method: AddContextMenuItem:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F6400
		Ram Offset 0x1810f7000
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
		File Offset 0x010F69F0
		Ram Offset 0x1810f75f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.ClanMenu_MemberContextMenuEntry
			Default Value: 
	Method: ChangeRole:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F66C0
		Ram Offset 0x1810f72c0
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
		File Offset 0x010F7580
		Ram Offset 0x1810f8180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010F8250
		Ram Offset 0x1810f8e50
		Virtual Method Slot: 7

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010F6940
		Ram Offset 0x1810f7540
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
		File Offset 0x010F6640
		Ram Offset 0x1810f7240
		Virtual Method Slot: 65535

	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010F8380
		Ram Offset 0x1810f8f80
		Virtual Method Slot: 13

	Method: UpdateCreateOrEditClan:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F8FF0
		Ram Offset 0x1810f9bf0
		Virtual Method Slot: 65535

	Method: UpdateInClan:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F9360
		Ram Offset 0x1810f9f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: ProjectM.TeamChecker
			Default Value: 
	Method: NoClan_HandleCreateClanClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F7610
		Ram Offset 0x1810f8210
		Virtual Method Slot: 65535

	Method: CreateClan_HandleCancelClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F6770
		Ram Offset 0x1810f7370
		Virtual Method Slot: 65535

	Method: InClan_HandleEditClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F7180
		Ram Offset 0x1810f7d80
		Virtual Method Slot: 65535

	Method: InClan_HandleLeaveClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F7310
		Ram Offset 0x1810f7f10
		Virtual Method Slot: 65535

	Method: InClan_InvitePlayerClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F74A0
		Ram Offset 0x1810f80a0
		Virtual Method Slot: 65535

	Method: CreateClan_HandleCreateClanClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F6780
		Ram Offset 0x1810f7380
		Virtual Method Slot: 65535

	Method: SetState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F8630
		Ram Offset 0x1810f9230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: ProjectM.UI.ClanMenuState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010F9DD0
		Ram Offset 0x1810fa9d0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__11_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F8970
		Ram Offset 0x1810f9570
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
		File Offset 0x010F8DF0
		Ram Offset 0x1810f99f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.String
			Default Value: 
	Method: <OnStartRunning>b__11_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F7A60
		Ram Offset 0x1810f8660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _
			Type: System.String
			Default Value: 
	Method: <OnStartRunning>b__11_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F8DE0
		Ram Offset 0x1810f99e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__11_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F8DE0
		Ram Offset 0x1810f99e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <InClan_HandleLeaveClicked>b__29_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F8840
		Ram Offset 0x1810f9440
		Virtual Method Slot: 65535

	Method: <InClan_InvitePlayerClicked>b__30_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F88C0
		Ram Offset 0x1810f94c0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x010F7620
		Ram Offset 0x1810f8220
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010F8E90
		Ram Offset 0x1810f9a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_FindClanMembers_RunWithoutJobSystem_0000072B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010F7530
		Ram Offset 0x1810f8130
		Virtual Method Slot: 65535
