Type: Epic.OnlineServices.Sessions.CreateSessionModificationOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_SessionName
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_BucketId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_MaxPlayers
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_PresenceEnabled
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_SessionId
		Type: System.IntPtr
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_SanctionsEnabled
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Method: set_SessionName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B76480
		Ram Offset 0x184b77080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_BucketId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B76250
		Ram Offset 0x184b76e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_MaxPlayers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B762C0
		Ram Offset 0x184b76ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_PresenceEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B76330
		Ram Offset 0x184b76f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_SessionId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B76410
		Ram Offset 0x184b77010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_SanctionsEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B763A0
		Ram Offset 0x184b76fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B76030
		Ram Offset 0x184b76c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.CreateSessionModificationOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B75FA0
		Ram Offset 0x184b76ba0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B75F20
		Ram Offset 0x184b76b20
		Virtual Method Slot: 5
