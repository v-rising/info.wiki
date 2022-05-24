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
		File Offset 0x012681F0
		Ram Offset 0x181268df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.UI.FloatRange
		File Offset 0x01268190
		Ram Offset 0x181268d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.UI.FloatRange
		File Offset 0x012681C0
		Ram Offset 0x181268dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: max
			Type: System.Single
			Default Value: 