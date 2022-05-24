Type: LoggingInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Logging.LoggingInterface
	static Epic.OnlineServices.Result SetCallback(Epic.OnlineServices.Logging.LogMessageFunc callback)
		Epic.OnlineServices.Logging.LogMessageFuncInternal logMessageFuncInternal = new Epic.OnlineServices.Logging.LogMessageFuncInternal()
		logMessageFuncInternal.method_ptr = LogMessageFuncInternalImplementation
		logMessageFuncInternal.method = LogMessageFuncInternalImplementation

		Epic.OnlineServices.Helper.AddStaticCallback("LogMessageFuncInternalImplementation", callback, logMessageFuncInternal) //(String key, Delegate publicDelegate, Delegate privateDelegate)

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Logging_SetCallback(logMessageFuncInternal) //(LogMessageFuncInternal callback)
		return result



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Logging.LoggingInterface
	static Epic.OnlineServices.Result SetLogLevel(Epic.OnlineServices.Logging.LogCategory logCategory, Epic.OnlineServices.Logging.LogLevel logLevel)

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Logging_SetLogLevel(logCategory, logLevel) //(LogCategory logCategory, LogLevel logLevel)
		return result



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Logging.LoggingInterface
	static System.Void LogMessageFuncInternalImplementation(System.IntPtr message)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetStaticCallback<Epic.OnlineServices.Logging.LogMessageFunc>("LogMessageFuncInternalImplementation", local1) //(String key, TCallback& callback)

		if (boolean != False)

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Logging.LogMessageInternal, Epic.OnlineServices.Logging.LogMessage>(message, local1) //(IntPtr source, TPublic& target)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


