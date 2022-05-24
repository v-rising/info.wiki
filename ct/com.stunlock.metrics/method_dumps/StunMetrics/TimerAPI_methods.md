Type: TimerAPI


	Generated Pseudocode:

	Declaring Type: StunMetrics.TimerAPI
	System.Void .ctor(StunMetrics.DataId timerId)
		System.Byte generation = timerId.Generation
		this. = generation
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.TimerAPI
	System.Void Record(System.Int64 duration, StunMetrics.TimeUnit unit)
		System.Int32 local3 = unit.value__
		  = .
		  = this.

		if ("{il2cpp array field il2cppMethodInfo->}" != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" == 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		        StunMetrics.Collections.RefActionDelegate`4<StunMetrics.Metrics.Timer,StunMetrics.Core.MetricPool,System.Int64,StunMetrics.TimeUnit> record = StunMetrics.Metrics.Timer/RefDelegates.Record

		        this.Do<StunMetrics.Core.MetricPool, System.Int64, StunMetrics.TimeUnit>()
		    endif
            
		    return
		    throw new System.NullReferenceException()


