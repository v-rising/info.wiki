Type: ProjectM.Network.SyncTilePosition:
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
		File Offset 0x036FCF30
		Ram Offset 0x1836fe130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rangeHandling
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
		File Offset 0x036FCB30
		Ram Offset 0x1836fdd30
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
		File Offset 0x036FCA50
		Ram Offset 0x1836fdc50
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
		File Offset 0x036FCC30
		Ram Offset 0x1836fde30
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
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036F7B00
		Ram Offset 0x1836f8d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: var1
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: var2
			Type: Unity.Mathematics.int2
			Default Value: 