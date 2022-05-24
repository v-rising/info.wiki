Type: ProjectM.Network.SyncAttribute:
	Base Class: 
		System.Attribute

	Interfaces:

	Field: SubFieldPostfix
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CustomSnapshotFieldName
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: FieldType
		Type: System.Type
		Offset in Defining Type: 0x20
		Has Default: False

	Method: IsEntityField:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E75990
		Ram Offset 0x185e76b90
		Virtual Method Slot: 65535

	Method: IsNetworkedEntityField:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E75B00
		Ram Offset 0x185e76d00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E75D40
		Ram Offset 0x185e76f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fieldType
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: subFieldPostfix
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: customSnapshotFieldName
			Type: System.String
			Default Value: 
	Method: GetSnapshotFieldType:
		Accessibility: Public
		Return Type: System.Type
		File Offset 0x05E75960
		Ram Offset 0x185e76b60
		Virtual Method Slot: 7

		Parameter 0:
			Name: targetField
			Type: System.Reflection.FieldInfo
			Default Value: 
	Method: GenerateBeforeBufferSerializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 8

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Network.GenerateFieldContextData
			Default Value: 
	Method: GenerateBeforeBufferDeserializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 9

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Network.GenerateFieldContextData
			Default Value: 
	Method: GenerateSerializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 10

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Network.GenerateFieldContextData
			Default Value: 
	Method: GenerateDeserializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 11

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Network.GenerateFieldContextData
			Default Value: 
	Method: GenerateCopyToSnapshotCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E75860
		Ram Offset 0x185e76a60
		Virtual Method Slot: 12

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: snapshotFieldName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: fullRealFieldName
			Type: System.String
			Default Value: 
	Method: GenerateCopyFromSnapshotCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E757D0
		Ram Offset 0x185e769d0
		Virtual Method Slot: 13

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: snapshotFieldName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: fullRealFieldName
			Type: System.String
			Default Value: 
	Method: GenerateServerEqualsCheck:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E758F0
		Ram Offset 0x185e76af0
		Virtual Method Slot: 14

		Parameter 0:
			Name: targetField
			Type: System.Reflection.FieldInfo
			Default Value: 
		Parameter 1:
			Name: variable1
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: variable2
			Type: System.String
			Default Value: 
	Method: SerializeAdditionalSettingsForComparison:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 15

		Parameter 0:
			Name: targetField
			Type: System.Reflection.FieldInfo
			Default Value: 
		Parameter 1:
			Name: writer
			Type: System.IO.BinaryWriter
			Default Value: 
	Method: SerializeSettingsForComparison:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E75C10
		Ram Offset 0x185e76e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetField
			Type: System.Reflection.FieldInfo
			Default Value: 
		Parameter 1:
			Name: writer
			Type: System.IO.BinaryWriter
			Default Value: 