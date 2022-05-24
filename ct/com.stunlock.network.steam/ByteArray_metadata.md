Type: Stunlock.Network.Steam.Wrapper.ByteArray:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IDisposable

	Field: Data
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Allocate:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.ByteArray
		File Offset 0x05D71EB0
		Ram Offset 0x185d730b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: temporaryAllocation
			Type: System.Boolean
			Default Value: 
	Method: Resize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D72080
		Ram Offset 0x185d73280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newLength
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: temporaryAllocation
			Type: System.Boolean
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D72040
		Ram Offset 0x185d73240
		Virtual Method Slot: 4

	Method: CopyToUnmanaged:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x05D71FC0
		Ram Offset 0x185d731c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: byteCount
			Type: System.Int32
			Default Value: 
	Method: CopyFromUnmanaged:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x05D71F40
		Ram Offset 0x185d73140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: byteCount
			Type: System.Int32
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<System.Byte>
		File Offset 0x00D0EBC0
		Ram Offset 0x180d0fdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: b
			Type: Stunlock.Network.Steam.Wrapper.ByteArray
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.ByteArray
		File Offset 0x00D0EBC0
		Ram Offset 0x180d0fdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: b
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 