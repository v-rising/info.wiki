Type: ProjectM.UI.LinksHUDSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _LinksHUD
		Type: ProjectM.UI.LinksHUDParent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _LinksDatas
		Type: System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: LastInputVersion
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: UnlockedSpells
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: PendingVBloods
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_29
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028489C0
		Ram Offset 0x182849bc0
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
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02848E70
		Ram Offset 0x18284a070
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02849010
		Ram Offset 0x18284a210
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02849060
		Ram Offset 0x18284a260
		Virtual Method Slot: 7

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02848F60
		Ram Offset 0x18284a160
		Virtual Method Slot: 9

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02849950
		Ram Offset 0x18284ab50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02849090
		Ram Offset 0x18284a290
		Virtual Method Slot: 13

	Method: InitializeLinksHUD:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02848B00
		Ram Offset 0x182849d00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <InitializeLinksHUD>b__15_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02849A80
		Ram Offset 0x18284ac80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02848DC0
		Ram Offset 0x182849fc0
		Virtual Method Slot: 4
