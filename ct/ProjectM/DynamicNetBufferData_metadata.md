Type: ProjectM.DynamicNetBufferData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Data
		Type: Unity.Collections.NativeList`1<System.Byte>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: LengthBits
		Type: Unity.Collections.NativeReference`1<System.Int32>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: Allocate:
		Accessibility: Public
		Return Type: ProjectM.DynamicNetBufferData
		File Offset 0x024F5830
		Ram Offset 0x1824f6a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lengthBytes
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024F5930
		Ram Offset 0x1824f6b30
		Virtual Method Slot: 65535
