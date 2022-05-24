Type: ProjectM.Network.SyncModifiableEntity:
	Base Class: 
		ProjectM.Network.SyncAttribute

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C6FCA0
		Ram Offset 0x181c708a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fieldPostfix
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: customSnapshotFieldName
			Type: System.String
			Default Value: 
	Method: GetSnapshotFieldType:
		Accessibility: Public
		Return Type: System.Type
		File Offset 0x01C6FC30
		Ram Offset 0x181c70830
		Virtual Method Slot: 7

		Parameter 0:
			Name: targetField
			Type: System.Reflection.FieldInfo
			Default Value: 
	Method: GenerateSerializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C6FB70
		Ram Offset 0x181c70770
		Virtual Method Slot: 10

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
		File Offset 0x01C6F270
		Ram Offset 0x181c6fe70
		Virtual Method Slot: 9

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
		File Offset 0x01C6F690
		Ram Offset 0x181c70290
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
		File Offset 0x01C6F590
		Ram Offset 0x181c70190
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
		File Offset 0x01C6F500
		Ram Offset 0x181c70100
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