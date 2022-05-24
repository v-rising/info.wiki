Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_AccountId
		Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountIdInternal
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_DisplayName
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ControllerType
		Type: Epic.OnlineServices.Metrics.UserControllerType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ServerIp
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_GameSessionId
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Method: set_AccountId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DDB050
		Ram Offset 0x181ddc250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountId
			Default Value: 
	Method: set_DisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DDB0D0
		Ram Offset 0x181ddc2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ControllerType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Metrics.UserControllerType
			Default Value: 
	Method: set_ServerIp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DDB1B0
		Ram Offset 0x181ddc3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_GameSessionId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DDB140
		Ram Offset 0x181ddc340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DDAE80
		Ram Offset 0x181ddc080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DDAFC0
		Ram Offset 0x181ddc1c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DDADF0
		Ram Offset 0x181ddbff0
		Virtual Method Slot: 5
