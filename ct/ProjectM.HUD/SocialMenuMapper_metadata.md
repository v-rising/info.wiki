Type: ProjectM.UI.SocialMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.SocialMenuMapper/<>c__DisplayClass10_0
		ProjectM.UI.SocialMenuMapper/<>c__DisplayClass11_0
		ProjectM.UI.SocialMenuMapper/<>c__DisplayClass18_0
		ProjectM.UI.SocialMenuMapper/<>c
		ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
		ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0

	Static Field: SqMaxDist
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1225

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
		Type: ProjectM.UI.SocialMenu
		Offset in Defining Type: 0x38
		Has Default: False

	Field: SocialEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _SocialMembers
		Type: System.Collections.Generic.List`1<ProjectM.UI.SocialMenu_MemberEntry/Data>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ServerGameBalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>UpdateProximityMembers_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>UpdateProximityMembers_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_16
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0238ABF0
		Ram Offset 0x18238bdf0
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0238AD70
		Ram Offset 0x18238bf70
		Virtual Method Slot: 6

	Method: HandleMemberEntryClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0238A150
		Ram Offset 0x18238b350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: AddContextMenuItem:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02389D60
		Ram Offset 0x18238af60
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
	Method: ChangeMute:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02389F90
		Ram Offset 0x18238b190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: HandleMemberContextMenuEntryClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0238A0E0
		Ram Offset 0x18238b2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.SocialMenu_MemberContextMenuEntry
			Default Value: 
	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E08C80
		Ram Offset 0x181e09e80
		Virtual Method Slot: 7

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0238A0C0
		Ram Offset 0x18238b2c0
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
		File Offset 0x0238B010
		Ram Offset 0x18238c210
		Virtual Method Slot: 13

	Method: UpdateProximityMembers:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0238B880
		Ram Offset 0x18238ca80
		Virtual Method Slot: 65535

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0238B390
		Ram Offset 0x18238c590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0238BD40
		Ram Offset 0x18238cf40
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__9_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0238B4B0
		Ram Offset 0x18238c6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.SocialMenu
			Default Value: 
	Method: <OnStartRunning>b__9_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0238B540
		Ram Offset 0x18238c740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__9_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0238B540
		Ram Offset 0x18238c740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0238A770
		Ram Offset 0x18238b970
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0238B550
		Ram Offset 0x18238c750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateProximityMembers_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0238B6B0
		Ram Offset 0x18238c8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 