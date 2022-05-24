Type: ProjectM.UI.FloatRange:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _RandomFactor
		Type: System.Nullable`1<System.Single>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Min
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Max
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Method: GetRandomValue:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02B886A0
		Ram Offset 0x182b898a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.UI.FloatRange
		File Offset 0x02B88640
		Ram Offset 0x182b89840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.UI.FloatRange
		File Offset 0x02B88670
		Ram Offset 0x182b89870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: max
			Type: System.Single
			Default Value: 