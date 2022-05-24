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
		File Offset 0x04468860
		Ram Offset 0x184469460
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
		File Offset 0x04468A30
		Ram Offset 0x184469630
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
		File Offset 0x044689F0
		Ram Offset 0x1844695f0
		Virtual Method Slot: 4

	Method: CopyToUnmanaged:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04468970
		Ram Offset 0x184469570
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
		File Offset 0x044688F0
		Ram Offset 0x1844694f0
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
		File Offset 0x007047B0
		Ram Offset 0x1807053b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: b
			Type: Stunlock.Network.Steam.Wrapper.ByteArray
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.ByteArray
		File Offset 0x007047B0
		Ram Offset 0x1807053b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: b
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 