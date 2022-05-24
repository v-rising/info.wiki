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
		File Offset 0x010669D0
		Ram Offset 0x1810675d0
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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01066E80
		Ram Offset 0x181067a80
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01067020
		Ram Offset 0x181067c20
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01067070
		Ram Offset 0x181067c70
		Virtual Method Slot: 7

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01066F70
		Ram Offset 0x181067b70
		Virtual Method Slot: 9

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01067960
		Ram Offset 0x181068560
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
		File Offset 0x010670A0
		Ram Offset 0x181067ca0
		Virtual Method Slot: 13

	Method: InitializeLinksHUD:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01066B10
		Ram Offset 0x181067710
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <InitializeLinksHUD>b__15_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01067A90
		Ram Offset 0x181068690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01066DD0
		Ram Offset 0x1810679d0
		Virtual Method Slot: 4
