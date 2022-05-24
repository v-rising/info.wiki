Type: ProjectM.Network.SyncNetworkedEntity:
	Base Class: 
		ProjectM.Network.SyncAttribute

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C71120
		Ram Offset 0x181c71d20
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
		File Offset 0x01C710B0
		Ram Offset 0x181c71cb0
		Virtual Method Slot: 7

		Parameter 0:
			Name: targetField
			Type: System.Reflection.FieldInfo
			Default Value: 
	Method: GenerateSerializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C70FF0
		Ram Offset 0x181c71bf0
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
		File Offset 0x01C706F0
		Ram Offset 0x181c712f0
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
		File Offset 0x01C70B10
		Ram Offset 0x181c71710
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
		File Offset 0x01C70A10
		Ram Offset 0x181c71610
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
		File Offset 0x01C70980
		Ram Offset 0x181c71580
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