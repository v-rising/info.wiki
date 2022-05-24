Type: ProjectM.UI.HUDMenu:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: OnEnabled
		Type: System.Action
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OnDisabled
		Type: System.Action
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SoundMapping
		Type: ProjectM.UISoundMapping
		Offset in Defining Type: 0x38
		Has Default: False

	Field: OpenSound
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x40
		Has Default: False

	Field: CloseSound
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x44
		Has Default: False

	Field: OpenMotions
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x48
		Has Default: False

	Field: OpenSoundOld
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x50
		Has Default: False

	Field: CloseSoundOld
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x60
		Has Default: False

	Method: CreateEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x01270100
		Ram Offset 0x181270d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: OnAddToEntity:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: _ResetInAnimation:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012704C0
		Ram Offset 0x1812710c0
		Virtual Method Slot: 6

	Method: _OnEnabled:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 7

	Method: _OnDisabled:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 8

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01270280
		Ram Offset 0x181270e80
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012701D0
		Ram Offset 0x181270dd0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01270350
		Ram Offset 0x181270f50
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
