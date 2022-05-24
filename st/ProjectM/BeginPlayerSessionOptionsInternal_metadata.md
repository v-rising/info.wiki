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
		File Offset 0x0479E910
		Ram Offset 0x18479f510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountId
			Default Value: 
	Method: set_DisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479E990
		Ram Offset 0x18479f590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ControllerType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Metrics.UserControllerType
			Default Value: 
	Method: set_ServerIp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479EA70
		Ram Offset 0x18479f670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_GameSessionId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479EA00
		Ram Offset 0x18479f600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479E740
		Ram Offset 0x18479f340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479E880
		Ram Offset 0x18479f480
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479E6B0
		Ram Offset 0x18479f2b0
		Virtual Method Slot: 5
