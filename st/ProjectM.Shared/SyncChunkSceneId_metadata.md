Type: ProjectM.Network.SyncChunkSceneId:
	Base Class: 
		ProjectM.Network.SyncAttribute

	Interfaces:

	Field: _OverflowHandling
		Type: ProjectM.Network.OverflowHandling
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C694B0
		Ram Offset 0x181c6a0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: overflowHandling
			Type: ProjectM.Network.OverflowHandling
			Default Value: 1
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
		File Offset 0x01C69250
		Ram Offset 0x181c69e50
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
		File Offset 0x01C690C0
		Ram Offset 0x181c69cc0
		Virtual Method Slot: 11

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Network.GenerateFieldContextData
			Default Value: 
	Method: SerializeAdditionalSettingsForComparison:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01C69400
		Ram Offset 0x181c6a000
		Virtual Method Slot: 15

		Parameter 0:
			Name: targetField
			Type: System.Reflection.FieldInfo
			Default Value: 
		Parameter 1:
			Name: writer
			Type: System.IO.BinaryWriter
			Default Value: 