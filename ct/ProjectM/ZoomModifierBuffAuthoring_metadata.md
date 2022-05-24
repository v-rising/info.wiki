Type: ProjectM.ZoomModifierBuffAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Importance
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MinZoomBonus
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MaxZoomBonus
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MinPitchBonus
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MaxPitchBonus
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0272D4E0
		Ram Offset 0x18272e6e0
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
