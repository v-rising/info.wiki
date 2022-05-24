Type: ProjectM.EntityCategory:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: MainCategory
		Type: ProjectM.MainEntityCategory
		Offset in Defining Type: 0x0
		Has Default: False

	Field: UnitCategory
		Type: ProjectM.UnitCategory
		Offset in Defining Type: 0x1
		Has Default: False

	Field: StructureCategory
		Type: ProjectM.StructureCategory
		Offset in Defining Type: 0x2
		Has Default: False

	Field: MaterialCategory
		Type: ProjectM.MaterialCategory
		Offset in Defining Type: 0x3
		Has Default: False

	Field: ResourceLevel
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Method: IsSame:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02006030
		Ram Offset 0x182006c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: ProjectM.EntityCategory
			Default Value: 
	Method: IsSameMaterial:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02006020
		Ram Offset 0x182006c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: ProjectM.EntityCategory
			Default Value: 