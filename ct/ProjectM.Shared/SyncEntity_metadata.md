Type: ProjectM.Network.SyncEntity:
	Base Class: 
		ProjectM.Network.SyncAttribute

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036F3A90
		Ram Offset 0x1836f4c90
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
		File Offset 0x036F3A20
		Ram Offset 0x1836f4c20
		Virtual Method Slot: 7

		Parameter 0:
			Name: targetField
			Type: System.Reflection.FieldInfo
			Default Value: 
	Method: GenerateSerializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036F3960
		Ram Offset 0x1836f4b60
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
		File Offset 0x036F38F0
		Ram Offset 0x1836f4af0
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
		File Offset 0x036F3560
		Ram Offset 0x1836f4760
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
		File Offset 0x036F37F0
		Ram Offset 0x1836f49f0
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