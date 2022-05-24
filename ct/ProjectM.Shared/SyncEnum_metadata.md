Type: ProjectM.Network.SyncEnum:
	Base Class: 
		ProjectM.Network.SyncAttribute

	Interfaces:

	Nested Types:
		ProjectM.Network.SyncEnum/EnumAnalyzeResult
		ProjectM.Network.SyncEnum/SerializedEnumId

	Static Field: _DeserializeFunctions
		Type: System.Collections.Generic.Dictionary`2<System.Type,System.String>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _EnumData
		Type: System.Collections.Generic.Dictionary`2<ProjectM.Network.SyncEnum/SerializedEnumId,ProjectM.Network.SyncEnum/EnumAnalyzeResult>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SyncEnumType
		Type: ProjectM.Network.SyncEnumType
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036F6700
		Ram Offset 0x1836f7900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: syncEnumType
			Type: ProjectM.Network.SyncEnumType
			Default Value: 
		Parameter 1:
			Name: fieldPostfix
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: customSnapshotFieldName
			Type: System.String
			Default Value: 
	Method: GenerateSerializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036F41E0
		Ram Offset 0x1836f53e0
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
		File Offset 0x036F3B40
		Ram Offset 0x1836f4d40
		Virtual Method Slot: 11

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Network.GenerateFieldContextData
			Default Value: 
	Method: GenerateServerEqualsCheck:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x036F48C0
		Ram Offset 0x1836f5ac0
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
		File Offset 0x036F52A0
		Ram Offset 0x1836f64a0
		Virtual Method Slot: 15

		Parameter 0:
			Name: targetField
			Type: System.Reflection.FieldInfo
			Default Value: 
		Parameter 1:
			Name: writer
			Type: System.IO.BinaryWriter
			Default Value: 
	Method: GenerateSerializeEnumCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036F4290
		Ram Offset 0x1836f5490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: enumFieldName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: enumType
			Type: System.Type
			Default Value: 
		Parameter 3:
			Name: syncEnumType
			Type: ProjectM.Network.SyncEnumType
			Default Value: 
	Method: GenerateDeserializeEnumCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036F3BF0
		Ram Offset 0x1836f4df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: enumFieldName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: enumType
			Type: System.Type
			Default Value: 
		Parameter 3:
			Name: syncEnumType
			Type: ProjectM.Network.SyncEnumType
			Default Value: 
	Method: GenerateServerEqualsCheck:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x036F4970
		Ram Offset 0x1836f5b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enumType
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: variable1
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: variable2
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: syncEnumType
			Type: ProjectM.Network.SyncEnumType
			Default Value: 
	Method: SerializeAdditionalSettingsForComparison:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036F5340
		Ram Offset 0x1836f6540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enumType
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: writer
			Type: System.IO.BinaryWriter
			Default Value: 
		Parameter 2:
			Name: syncEnumType
			Type: ProjectM.Network.SyncEnumType
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x036F6380
		Ram Offset 0x1836f7580
		Virtual Method Slot: 65535

	Method: GetAnalyzedEnumData:
		Accessibility: Private
		Return Type: ProjectM.Network.SyncEnum/EnumAnalyzeResult
		File Offset 0x036F4DB0
		Ram Offset 0x1836f5fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: syncEnumType
			Type: ProjectM.Network.SyncEnumType
			Default Value: 
		Parameter 1:
			Name: enumType
			Type: System.Type
			Default Value: 
	Method: TryGetRangedIntegerValue:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x036F5460
		Ram Offset 0x1836f6660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enumId
			Type: ProjectM.Network.SyncEnum/SerializedEnumId
			Default Value: 
		Parameter 1:
			Name: minValue
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: maxValue
			Type: System.Int32
			Default Value: 
	Method: TryGetValueAsLong:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x036F57D0
		Ram Offset 0x1836f69d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: values
			Type: System.Array
			Default Value: 
		Parameter 1:
			Name: i
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: integralType
			Type: System.Type
			Default Value: 
		Parameter 3:
			Name: result
			Type: System.Int64
			Default Value: 
	Method: TryGetValueAsULong:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x036F5DA0
		Ram Offset 0x1836f6fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: values
			Type: System.Array
			Default Value: 
		Parameter 1:
			Name: i
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: integralType
			Type: System.Type
			Default Value: 
		Parameter 3:
			Name: result
			Type: System.UInt64
			Default Value: 