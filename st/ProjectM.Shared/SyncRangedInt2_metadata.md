Type: ProjectM.Network.SyncRangedInt2:
	Base Class: 
		ProjectM.Network.SyncAttribute

	Interfaces:

	Field: _Min
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Max
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _OverflowHandling
		Type: ProjectM.Network.OverflowHandling
		Offset in Defining Type: 0x38
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C72E30
		Ram Offset 0x181c73a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: max
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: overflowHandling
			Type: ProjectM.Network.OverflowHandling
			Default Value: 1
		Parameter 3:
			Name: fieldPostfix
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: customSnapshotFieldName
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C72F10
		Ram Offset 0x181c73b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minX
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: minY
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: maxX
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: maxY
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: overflowHandling
			Type: ProjectM.Network.OverflowHandling
			Default Value: 1
		Parameter 5:
			Name: fieldPostfix
			Type: System.String
			Default Value: 
		Parameter 6:
			Name: customSnapshotFieldName
			Type: System.String
			Default Value: 
	Method: GenerateSerializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C72A30
		Ram Offset 0x181c73630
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
		File Offset 0x01C72960
		Ram Offset 0x181c73560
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
		File Offset 0x01C72B30
		Ram Offset 0x181c73730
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
		File Offset 0x01C6E880
		Ram Offset 0x181c6f480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: var1
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: var2
			Type: Unity.Mathematics.int2
			Default Value: 