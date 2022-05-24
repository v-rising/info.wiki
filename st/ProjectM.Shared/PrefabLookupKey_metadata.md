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
		File Offset 0x01F2BAC0
		Ram Offset 0x181f2c6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x011FFF70
		Ram Offset 0x181200b70
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x011FFF20
		Ram Offset 0x181200b20
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x011FFE80
		Ram Offset 0x181200a80
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.PrefabLookupKey
			Default Value: 