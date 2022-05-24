Type: ProjectM.Network.SyncRangedFloat:
	Base Class: 
		ProjectM.Network.SyncAttribute

	Interfaces:

	Field: _Min
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Max
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: _Decimals
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _OverflowHandling
		Type: ProjectM.Network.OverflowHandling
		Offset in Defining Type: 0x34
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036FBB00
		Ram Offset 0x1836fcd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: max
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: decimals
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: overflowHandling
			Type: ProjectM.Network.OverflowHandling
			Default Value: 1
		Parameter 4:
			Name: fieldPostfix
			Type: System.String
			Default Value: 
		Parameter 5:
			Name: customSnapshotFieldName
			Type: System.String
			Default Value: 
	Method: GenerateSerializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036FBA50
		Ram Offset 0x1836fcc50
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
		File Offset 0x036FB9D0
		Ram Offset 0x1836fcbd0
		Virtual Method Slot: 11

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Network.GenerateFieldContextData
			Default Value: 