Type: ProjectM.Terrain.HeightOptimization:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: MaxHeight
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 50

	Static Field: MinHeight
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: -50

	Static Field: HeightDiff
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 100

	Static Field: CompressRange
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 50000

	Static Field: ToCompressedMultiplier
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 500

	Static Field: ToUncompressedMultiplier
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.002

	Method: Compress:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x0189DF30
		Ram Offset 0x18189eb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: height
			Type: System.Single
			Default Value: 
	Method: Decompress:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0189DFA0
		Ram Offset 0x18189eba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: compressedHeight
			Type: System.UInt16
			Default Value: 