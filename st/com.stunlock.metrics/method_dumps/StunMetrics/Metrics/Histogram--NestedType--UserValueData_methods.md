Type: UserValueData


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram/UserValueData
	System.Void .ctor(System.Int64 value)
		this.Value = value
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram/UserValueData
	static System.Void .cctor()
		StunMetrics.Metrics.Histogram/UserValueData/UserValueComparer userValueComparer = new StunMetrics.Metrics.Histogram/UserValueData/UserValueComparer()

		userValueComparer..ctor()
		userValueComparer._Reverse = True
		StunMetrics.Metrics.Histogram/UserValueData.ReverseComparer = userValueComparer
		StunMetrics.Metrics.Histogram/UserValueData/UserValueComparer userValueComparer2 = new StunMetrics.Metrics.Histogram/UserValueData/UserValueComparer()

		userValueComparer2..ctor()
		userValueComparer2._Reverse = False
		 += 8
		StunMetrics.Metrics.Histogram/UserValueData.ReverseComparer = userValueComparer2


