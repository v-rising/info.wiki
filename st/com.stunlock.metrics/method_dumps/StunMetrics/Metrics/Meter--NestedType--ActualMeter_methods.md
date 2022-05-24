Type: ActualMeter


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/ActualMeter
	System.Void Tick()
		  = this.
		ulong local2 = 0
		this. = local2

		if (constant1 == local2)
		else
		endif
        
		this._FiveMinuteRate.uncounted = local2

		if (this._FiveMinuteRate != local2)
            goto INSN_18258F3B4
        endif
		this._FiveMinuteRate = 1

		INSN_18258F3B4:
		System.Int64 uncounted = this._FifteenMinuteRate.uncounted
		this._FifteenMinuteRate.uncounted = local2

		if (this._FifteenMinuteRate != local2)
            goto INSN_18258F3EC
        endif
		this._FifteenMinuteRate = 1
		return

		INSN_18258F3EC:
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/ActualMeter
	System.Void Mark(System.Int64 count)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/ActualMeter
	System.Void Reset()
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 3 = 3
		System.Int32 5 = 5

		local1..ctor()
		this._OneMinuteRate = 
		this. = 
		ulong local3 = 0
		System.Int32 3 = 3
		System.Int32 5 = 5

		local3..ctor()
		this._FiveMinuteRate = 
		this._FiveMinuteRate.uncounted = 
		ulong local4 = 0
		System.Int32 3 = 3
		System.Int32 5 = 5

		local4..ctor()
		this._Count = local2
		this._FifteenMinuteRate = 
		this._FifteenMinuteRate.uncounted = 
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/ActualMeter
	System.Double GetMeanRate(System.Double elapsed)
		System.Int64 _Count = this._Count

		if (_Count != constant4)
		    ulong local4 = 0
		    System.Int32 constant19 = 1
		    System.Int32 3 = 3

		    System.Int64 int64 = StunMetrics.Utils.TimeUnitExtensions.Convert(3, local4, {'constant19' (constant value of type System.Int64)}) //(TimeUnit sourceUnit, TimeUnit targetUnit, Int64 value)
		    ulong local7 = 0
		    return local7
		endif
        
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/ActualMeter
	System.Void Initialize()
		ulong local1 = 0
		System.Int32 3 = 3
		System.Int32 5 = 5

		local1..ctor()
		this._OneMinuteRate = 
		this. = 
		ulong local2 = 0
		System.Int32 3 = 3
		System.Int32 5 = 5

		local2..ctor()
		this._FiveMinuteRate = 
		this._FiveMinuteRate.uncounted = 
		ulong local3 = 0
		System.Int32 3 = 3
		System.Int32 5 = 5

		local3..ctor()
		this._FifteenMinuteRate = 
		this._FifteenMinuteRate.uncounted = 
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/ActualMeter
	StunMetrics.Reporting.MeterSnapshot/Data GetSnapshotData(StunMetrics.TimeUnit targetUnit, System.Double elapsedTime)
		System.Int32 6.365987373E-314 = 3

		System.Double double = StunMetrics.Utils.TimeUnitExtensions.ScalingFactorFor()

		System.Double meanRate = targetUnit.GetMeanRate(6.365987373E-314) //(Double elapsed)
		System.Int32 3 = 3

		System.Double rate = targetUnit.GetRate(3) //(TimeUnit rateUnit)
		System.Int32 3 = 3

		System.Double rate2 = targetUnit.GetRate(3) //(TimeUnit rateUnit)
		System.Int32 3 = 3

		System.Double rate3 = targetUnit.GetRate(3) //(TimeUnit rateUnit)
		  = targetUnit.
		this._OneMinuteRate = TimeUnitExtensions
		return this


