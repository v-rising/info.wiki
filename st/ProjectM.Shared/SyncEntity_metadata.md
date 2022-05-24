Type: ProjectM.Network.SyncEntity:
	Base Class: 
		ProjectM.Network.SyncAttribute

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C6A810
		Ram Offset 0x181c6b410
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
		File Offset 0x01C6A7A0
		Ram Offset 0x181c6b3a0
		Virtual Method Slot: 7

		Parameter 0:
			Name: targetField
			Type: System.Reflection.FieldInfo
			Default Value: 
	Method: GenerateSerializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C6A6E0
		Ram Offset 0x181c6b2e0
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
		File Offset 0x01C6A670
		Ram Offset 0x181c6b270
		Virtual Method Slot: 11

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Network.GenerateFieldContextData
			Default Value: 
	Method: GenerateCopyFromSnapshotCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C6A2E0
		Ram Offset 0x181c6aee0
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
	Method: GenerateCopyToSnapshotCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C6A570
		Ram Offset 0x181c6b170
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