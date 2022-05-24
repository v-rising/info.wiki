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
		File Offset 0x036F2730
		Ram Offset 0x1836f3930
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
		File Offset 0x036F24D0
		Ram Offset 0x1836f36d0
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
		File Offset 0x036F2340
		Ram Offset 0x1836f3540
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
		File Offset 0x036F2680
		Ram Offset 0x1836f3880
		Virtual Method Slot: 15

		Parameter 0:
			Name: targetField
			Type: System.Reflection.FieldInfo
			Default Value: 
		Parameter 1:
			Name: writer
			Type: System.IO.BinaryWriter
			Default Value: 