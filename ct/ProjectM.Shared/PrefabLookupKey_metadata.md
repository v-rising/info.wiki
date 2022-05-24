Type: ProjectM.PrefabLookupKey:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.PrefabLookupKey>

	Field: PrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ComponentType
		Type: System.Type
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.PrefabLookupKey
		File Offset 0x03C4DC30
		Ram Offset 0x183c4ee30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02BC98B0
		Ram Offset 0x182bcaab0
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02BC9860
		Ram Offset 0x182bcaa60
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02BC97C0
		Ram Offset 0x182bca9c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.PrefabLookupKey
			Default Value: 