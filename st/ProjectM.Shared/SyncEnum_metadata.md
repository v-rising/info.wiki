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
		File Offset 0x01C6D480
		Ram Offset 0x181c6e080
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
		File Offset 0x01C6AF60
		Ram Offset 0x181c6bb60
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
		File Offset 0x01C6A8C0
		Ram Offset 0x181c6b4c0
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
		File Offset 0x01C6B640
		Ram Offset 0x181c6c240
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
		File Offset 0x01C6C020
		Ram Offset 0x181c6cc20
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
		File Offset 0x01C6B010
		Ram Offset 0x181c6bc10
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
		File Offset 0x01C6A970
		Ram Offset 0x181c6b570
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
		File Offset 0x01C6B6F0
		Ram Offset 0x181c6c2f0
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
		File Offset 0x01C6C0C0
		Ram Offset 0x181c6ccc0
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
		File Offset 0x01C6D100
		Ram Offset 0x181c6dd00
		Virtual Method Slot: 65535

	Method: GetAnalyzedEnumData:
		Accessibility: Private
		Return Type: ProjectM.Network.SyncEnum/EnumAnalyzeResult
		File Offset 0x01C6BB30
		Ram Offset 0x181c6c730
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
		File Offset 0x01C6C1E0
		Ram Offset 0x181c6cde0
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
		File Offset 0x01C6C550
		Ram Offset 0x181c6d150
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
		File Offset 0x01C6CB20
		Ram Offset 0x181c6d720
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