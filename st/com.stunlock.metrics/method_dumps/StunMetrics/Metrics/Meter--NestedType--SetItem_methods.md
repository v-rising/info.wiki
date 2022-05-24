Type: SetItem


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/SetItem
	System.Void Initialize(StunMetrics.Metrics.Meter/SetItem/Definition definition)
		this.DefinitionData = constant1

		.Initialize()
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/SetItem
	StunMetrics.Reporting.MeterSnapshot/SetItem GetSnapshotData(StunMetrics.TimeUnit targetUnit, System.Int64 totalCount, System.Double elapsedTime)
		ulong local4 = 0

		StunMetrics.Reporting.MeterSnapshot/Data snapshotData = this.GetSnapshotData(targetUnit, totalCount) //(TimeUnit targetUnit, Double elapsedTime)

		if ( > 0)
		endif
        
		  = targetUnit.
		System.Double oneMinuteRate = snapshotData.OneMinuteRate
		this. = local4
		this. = local4
		this.Meter = local4
		this. = local4
		this. = local4
		this. = local4
		this.DefinitionData = targetUnit
		this. = constant3
		this. = oneMinuteRate
		return this



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/SetItem
	System.Void Mark(System.Int64 count)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/SetItem
	System.Void Tick()

		.Tick()
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/SetItem
	System.Void Reset()

		.Reset()
		return


