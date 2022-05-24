Type: StunMetrics.MetricsLogger:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: Log
		Type: System.Action`1<System.String>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: LogWarning
		Type: System.Action`1<System.String>
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: LogError
		Type: System.Action`1<System.String>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: InitializeLogging:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F42F60
		Ram Offset 0x183f44160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: logDebug
			Type: System.Action`1<System.String>
			Default Value: 
		Parameter 1:
			Name: logWarning
			Type: System.Action`1<System.String>
			Default Value: 
		Parameter 2:
			Name: logError
			Type: System.Action`1<System.String>
			Default Value: 