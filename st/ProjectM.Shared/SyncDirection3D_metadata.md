Type: ProjectM.Network.SyncDirection3D:
	Base Class: 
		ProjectM.Network.SyncAttribute

	Interfaces:

	Field: _NumOfBits
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CanBeZero
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: _TwoD
		Type: System.Boolean
		Offset in Defining Type: 0x2D
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C6A000
		Ram Offset 0x181c6ac00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numOfBits
			Type: System.Int32
			Default Value: 18
		Parameter 1:
			Name: canBeZero
			Type: System.Boolean
			Default Value: False
		Parameter 2:
			Name: fieldPostfix
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: customSnapshotFieldName
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C6A070
		Ram Offset 0x181c6ac70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: twoD
			Type: System.Boolean
			Default Value: True
		Parameter 1:
			Name: numOfBits
			Type: System.Int32
			Default Value: 12
		Parameter 2:
			Name: canBeZero
			Type: System.Boolean
			Default Value: False
		Parameter 3:
			Name: fieldPostfix
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: customSnapshotFieldName
			Type: System.String
			Default Value: 
	Method: GenerateSerializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C69C10
		Ram Offset 0x181c6a810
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
		File Offset 0x01C69B20
		Ram Offset 0x181c6a720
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
		File Offset 0x01C69D00
		Ram Offset 0x181c6a900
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
		File Offset 0x01C69AF0
		Ram Offset 0x181c6a6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: var1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: var2
			Type: Unity.Mathematics.float3
			Default Value: 