Type: StunMetrics.Collections.SafeIdCollection_RWLock:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _Generations
		Type: System.Byte[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _FreeIndices
		Type: System.Collections.Generic.Queue`1<System.UInt32>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _UsedIndices
		Type: System.Collections.Generic.List`1<System.UInt32>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Resizable
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _MinFreeIndices
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: _Lock
		Type: System.Threading.ReaderWriterLockSlim
		Offset in Defining Type: 0x20
		Has Default: False

	Field: InitialCapacity
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_Capacity:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03F47CB0
		Ram Offset 0x183f48eb0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F47B20
		Ram Offset 0x183f48d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: resizable
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: minFreeIndices
			Type: System.Int32
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03F47590
		Ram Offset 0x183f48790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: generation
			Type: System.Byte
			Default Value: 
	Method: Return:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03F47980
		Ram Offset 0x183f48b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: generation
			Type: System.Byte
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03F47790
		Ram Offset 0x183f48990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: generation
			Type: System.Byte
			Default Value: 
	Method: Resize:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F47890
		Ram Offset 0x183f48a90
		Virtual Method Slot: 65535

	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F472D0
		Ram Offset 0x183f484d0
		Virtual Method Slot: 65535
