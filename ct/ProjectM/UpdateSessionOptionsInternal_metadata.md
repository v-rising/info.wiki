Type: Epic.OnlineServices.Sessions.UpdateSessionOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_SessionModificationHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: set_SessionModificationHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D3920
		Ram Offset 0x1826d4b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.SessionModification
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D3820
		Ram Offset 0x1826d4a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.UpdateSessionOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D3890
		Ram Offset 0x1826d4a90
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D37C0
		Ram Offset 0x1826d49c0
		Virtual Method Slot: 5
