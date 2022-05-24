Type: ProjectM.SystemMemoryDumper:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.SystemMemoryDumper/Item
		ProjectM.SystemMemoryDumper/<>c

	Static Field: LENGTH_STRING
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: MB
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1048576

	Static Field: COUNT_STRING
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: CAPACITY_STRING
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: EMPTY_ITEM_LIST
		Type: System.Collections.Generic.List`1<ProjectM.SystemMemoryDumper/Item>
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: UNITY_SYSTEM_TYPES
		Type: System.Type[]
		Offset in Defining Type: 0x20
		Has Default: False

	Method: GetFieldsIncludeBaseTypes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C26AA0
		Ram Offset 0x182c27ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: fields
			Type: System.Collections.Generic.List`1<System.Reflection.FieldInfo>
			Default Value: 
	Method: Dump:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C261A0
		Ram Offset 0x182c273a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: alsoLogToConsole
			Type: System.Boolean
			Default Value: 
	Method: AnalyzeField:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<ProjectM.SystemMemoryDumper/Item>
		File Offset 0x02C24C10
		Ram Offset 0x182c25e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: field
			Type: System.Reflection.FieldInfo
			Default Value: 
		Parameter 1:
			Name: parentInstance
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: depth
			Type: System.Int32
			Default Value: 
	Method: AnalyzeGenericField:
		Accessibility: Private
		Return Type: ProjectM.SystemMemoryDumper/Item
		File Offset 0x02C252B0
		Ram Offset 0x182c264b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: field
			Type: System.Reflection.FieldInfo
			Default Value: 
		Parameter 1:
			Name: fieldInstance
			Type: System.Object
			Default Value: 
	Method: InvokeCountMethod:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02C26BF0
		Ram Offset 0x182c27df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: instance
			Type: System.Object
			Default Value: 
	Method: CalculateHashMapSize:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02C260C0
		Ram Offset 0x182c272c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: keyType
			Type: System.Type
			Default Value: 
		Parameter 2:
			Name: valueType
			Type: System.Type
			Default Value: 
	Method: IsOfType:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C26CC0
		Ram Offset 0x182c27ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: b
			Type: System.Type
			Default Value: 
	Method: SizeOfGenericArgument:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02C26D30
		Ram Offset 0x182c27f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: SizeOf:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02C26DD0
		Ram Offset 0x182c27fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C26DE0
		Ram Offset 0x182c27fe0
		Virtual Method Slot: 65535
