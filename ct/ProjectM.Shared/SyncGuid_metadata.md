Type: ProjectM.Network.SyncGuid:
	Base Class: 
		ProjectM.Network.SyncAttribute

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036F78B0
		Ram Offset 0x1836f8ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fieldPostfix
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: customSnapshotFieldName
			Type: System.String
			Default Value: 
	Method: GenerateSerializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036F77E0
		Ram Offset 0x1836f89e0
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
		File Offset 0x036F7770
		Ram Offset 0x1836f8970
		Virtual Method Slot: 11

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Network.GenerateFieldContextData
			Default Value: 
	Method: SerializeGuid:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036F7860
		Ram Offset 0x1836f8a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
		Parameter 1:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: DeserializeGuid:
		Accessibility: Public
		Return Type: System.Guid
		File Offset 0x036F75A0
		Ram Offset 0x1836f87a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 