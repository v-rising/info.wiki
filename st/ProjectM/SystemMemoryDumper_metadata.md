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
		File Offset 0x04BB9A40
		Ram Offset 0x184bba640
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
		File Offset 0x04BB9140
		Ram Offset 0x184bb9d40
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
		File Offset 0x04BB7BB0
		Ram Offset 0x184bb87b0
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
		File Offset 0x04BB8250
		Ram Offset 0x184bb8e50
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
		File Offset 0x04BB9B90
		Ram Offset 0x184bba790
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
		File Offset 0x04BB9060
		Ram Offset 0x184bb9c60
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
		File Offset 0x04BB9C60
		Ram Offset 0x184bba860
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
		File Offset 0x04BB9CD0
		Ram Offset 0x184bba8d0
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
		File Offset 0x04BB9D70
		Ram Offset 0x184bba970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BB9D80
		Ram Offset 0x184bba980
		Virtual Method Slot: 65535
