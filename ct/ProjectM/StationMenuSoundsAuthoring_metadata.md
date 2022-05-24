Type: ProjectM.StationMenuSoundsAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: SoundMapping
		Type: ProjectM.UISoundMapping
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OpenSoundEvent
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CloseSoundEvent
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x24
		Has Default: False

	Field: OpenSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CloseSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C09F40
		Ram Offset 0x182c0b140
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
