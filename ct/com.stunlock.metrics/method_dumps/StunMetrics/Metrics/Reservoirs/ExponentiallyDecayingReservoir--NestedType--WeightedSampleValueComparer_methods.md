Type: WeightedSampleValueComparer


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSampleValueComparer
	System.Void .ctor(System.Boolean reverse)

		base..ctor()
		this._Reverse = reverse
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSampleValueComparer
	System.Int32 Compare(StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample x, StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample y)

		if (this._Reverse != False)

		    System.Collections.Generic.Comparer`1<T> default = System.Collections.Generic.Comparer`1.Default

		    System.Int32 int32 = default.Compare()
		    return int32
		endif
        

		System.Collections.Generic.Comparer`1<T> default2 = System.Collections.Generic.Comparer`1.Default
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSampleValueComparer
	static System.Void .cctor()
		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSampleValueComparer weightedSampleValueComparer = new StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSampleValueComparer()

		weightedSampleValueComparer..ctor()
		weightedSampleValueComparer._Reverse = False
		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSampleValueComparer.Instance = weightedSampleValueComparer
		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSampleValueComparer weightedSampleValueComparer2 = new StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSampleValueComparer()

		weightedSampleValueComparer2..ctor()
		weightedSampleValueComparer2._Reverse = True
		 += 8
		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSampleValueComparer.Instance = weightedSampleValueComparer2


