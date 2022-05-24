Type: ProjectM.Network.SyncRangedFloat2:
	Base Class: 
		ProjectM.Network.SyncAttribute

	Interfaces:

	Field: _Min
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Max
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Decimals
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _OverflowHandling
		Type: ProjectM.Network.OverflowHandling
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036FB8F0
		Ram Offset 0x1836fcaf0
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036FB800
		Ram Offset 0x1836fca00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minX
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: minY
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: maxX
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: maxY
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: decimals
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: overflowHandling
			Type: ProjectM.Network.OverflowHandling
			Default Value: 1
		Parameter 6:
			Name: fieldPostfix
			Type: System.String
			Default Value: 
		Parameter 7:
			Name: customSnapshotFieldName
			Type: System.String
			Default Value: 
	Method: GenerateSerializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036FB3E0
		Ram Offset 0x1836fc5e0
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
		File Offset 0x036FB2F0
		Ram Offset 0x1836fc4f0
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
		File Offset 0x036FB500
		Ram Offset 0x1836fc700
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
		File Offset 0x036F27F0
		Ram Offset 0x1836f39f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: var1
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: var2
			Type: Unity.Mathematics.float2
			Default Value: 