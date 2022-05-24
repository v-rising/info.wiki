Type: SamplePriorityComparer


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/SamplePriorityComparer
	System.Void .ctor(System.Boolean reverse)

		base..ctor()
		this._Reverse = reverse
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/SamplePriorityComparer
	System.Int32 Compare(StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample x, StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample y)

		if (this._Reverse != False)

		    System.Int32 int32 = .CompareTo()
		    return int32
		endif
        

		System.Int32 int322 = .CompareTo()
		return int322



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/SamplePriorityComparer
	static System.Void .cctor()
		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/SamplePriorityComparer samplePriorityComparer = new StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/SamplePriorityComparer()

		samplePriorityComparer..ctor()
		samplePriorityComparer._Reverse = False
		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/SamplePriorityComparer.Instance = samplePriorityComparer
		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/SamplePriorityComparer samplePriorityComparer2 = new StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/SamplePriorityComparer()

		samplePriorityComparer2..ctor()
		samplePriorityComparer2._Reverse = True
		 += 8
		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/SamplePriorityComparer.Instance = samplePriorityComparer2


