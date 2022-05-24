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
		File Offset 0x036F3280
		Ram Offset 0x1836f4480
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
		File Offset 0x036F32F0
		Ram Offset 0x1836f44f0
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
		File Offset 0x036F2E90
		Ram Offset 0x1836f4090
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
		File Offset 0x036F2DA0
		Ram Offset 0x1836f3fa0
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
		File Offset 0x036F2F80
		Ram Offset 0x1836f4180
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
		File Offset 0x036F2D70
		Ram Offset 0x1836f3f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: var1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: var2
			Type: Unity.Mathematics.float3
			Default Value: 