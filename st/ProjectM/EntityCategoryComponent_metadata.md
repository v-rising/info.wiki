Type: EntityCategoryComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: MainCategory
		Type: ProjectM.MainEntityCategory
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UnitCategory
		Type: ProjectM.UnitCategory
		Offset in Defining Type: 0x19
		Has Default: False

	Field: ResourceLevel
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: StructureCategory
		Type: ProjectM.StructureCategory
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaterialCategory
		Type: ProjectM.MaterialCategory
		Offset in Defining Type: 0x21
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A365E0
		Ram Offset 0x184a371e0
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
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
