Type: DefaultEqualityComparer


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricId/DefaultEqualityComparer
	System.Boolean System.Collections.Generic.IEqualityComparer<StunMetrics.Metrics.MetricId>.Equals(StunMetrics.Metrics.MetricId x, StunMetrics.Metrics.MetricId y)
		  = x.

		if (this == constant2)
		      = x.

		    if ( == constant2)
		        System.Boolean local5 = x.MetricIdentifier == constant2
		        return local5
		    endif
            
		    ulong local6 = 0
		    return local6



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricId/DefaultEqualityComparer
	System.Int32 System.Collections.Generic.IEqualityComparer<StunMetrics.Metrics.MetricId>.GetHashCode(StunMetrics.Metrics.MetricId obj)
		  = obj.
		System.Int32 metricIdentifier = obj.MetricIdentifier

		[instruction error - managed method being called is null]
		System.Int64 local4 = constant2 * 23
		metricIdentifier += local4
		return metricIdentifier


