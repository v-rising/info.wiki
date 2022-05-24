Type: ProjectM.HideWeaponDuringCastAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Sequence
		Type: ProjectM.Sequencer.SequenceEditorObject
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Type
		Type: ProjectM.HideWeaponDuringCastType
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CustomDuration
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA33C0
		Ram Offset 0x181fa45c0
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
		File Offset 0x01FA3570
		Ram Offset 0x181fa4770
		Virtual Method Slot: 65535
