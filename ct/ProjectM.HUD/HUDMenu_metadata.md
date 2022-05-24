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
		File Offset 0x02B905C0
		Ram Offset 0x182b917c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: OnAddToEntity:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x02B90980
		Ram Offset 0x182b91b80
		Virtual Method Slot: 6

	Method: _OnEnabled:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 7

	Method: _OnDisabled:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 8

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B90740
		Ram Offset 0x182b91940
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B90690
		Ram Offset 0x182b91890
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B90810
		Ram Offset 0x182b91a10
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
