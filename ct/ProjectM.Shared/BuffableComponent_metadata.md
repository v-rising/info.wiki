Type: ProjectM.BuffableComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: KnockbackResistance
		Type: ProjectM.KnockbackResistanceCategory
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UniqueBuffCategories
		Type: ProjectM.BuffCategoryFlag
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B6290
		Ram Offset 0x1827b7490
		Virtual Method Slot: 4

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
		File Offset 0x027B6420
		Ram Offset 0x1827b7620
		Virtual Method Slot: 65535
