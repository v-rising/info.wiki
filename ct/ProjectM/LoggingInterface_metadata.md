Type: Epic.OnlineServices.Logging.LoggingInterface:
	Base Class: 
		System.Object

	Interfaces:

	Method: SetCallback:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02EF8B60
		Ram Offset 0x182ef9d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: Epic.OnlineServices.Logging.LogMessageFunc
			Default Value: 
	Method: SetLogLevel:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02EF8C30
		Ram Offset 0x182ef9e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: logCategory
			Type: Epic.OnlineServices.Logging.LogCategory
			Default Value: 
		Parameter 1:
			Name: logLevel
			Type: Epic.OnlineServices.Logging.LogLevel
			Default Value: 
	Method: LogMessageFuncInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02EF8A70
		Ram Offset 0x182ef9c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.IntPtr
			Default Value: 