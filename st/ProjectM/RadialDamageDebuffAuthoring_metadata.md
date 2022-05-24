Type: ProjectM.RadialDamageDebuffAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: OuterDamagePerSecond
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: InnerDamagePerSecond
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: OuterRadius
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: InnerRadius
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: DamageType
		Type: ProjectM.MainDamageType
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DamageIncrements
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFDFA0
		Ram Offset 0x184afeba0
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
		File Offset 0x04AFE070
		Ram Offset 0x184afec70
		Virtual Method Slot: 65535
