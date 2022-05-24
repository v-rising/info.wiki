Type: MetricsLogger


	Generated Pseudocode:

	Declaring Type: StunMetrics.MetricsLogger
	static System.Void InitializeLogging(System.Action`1<System.String> logDebug, System.Action`1<System.String> logWarning, System.Action`1<System.String> logError)
		 += 8
		StunMetrics.MetricsLogger.Initialized = logDebug
		 += 16
		StunMetrics.MetricsLogger.Initialized = logWarning
		 += 24
		StunMetrics.MetricsLogger.Initialized = logError


