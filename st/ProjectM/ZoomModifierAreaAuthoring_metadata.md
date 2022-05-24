Type: ProjectM.ZoomModifierAreaAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: KeepZoomBonusDistance
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: LerpDuration
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Importance
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MinZoomBonus
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MaxZoomBonus
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: MinPitchBonus
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MaxPitchBonus
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A75740
		Ram Offset 0x184a76340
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
	Method: OnDrawGizmos:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A75820
		Ram Offset 0x184a76420
		Virtual Method Slot: 65535
