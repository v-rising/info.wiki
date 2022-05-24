Type: Epic.OnlineServices.Logging.LoggingInterface:
	Base Class: 
		System.Object

	Interfaces:

	Method: SetCallback:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04C23EB0
		Ram Offset 0x184c24ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: Epic.OnlineServices.Logging.LogMessageFunc
			Default Value: 
	Method: SetLogLevel:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04C23F80
		Ram Offset 0x184c24b80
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
		File Offset 0x04C23DC0
		Ram Offset 0x184c249c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.IntPtr
			Default Value: 