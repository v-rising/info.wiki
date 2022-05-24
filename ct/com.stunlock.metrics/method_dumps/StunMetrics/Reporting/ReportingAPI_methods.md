Type: ReportingAPI


	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportingAPI
	System.Void .ctor(StunMetrics.Core.MetricRegistry registry)

		base..ctor()
		this._Registry = registry



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportingAPI
	StunMetrics.DataId AddSnapshotListener(StunMetrics.Reporting.ReportSnapshotDelegate report)
		System.IntPtr method_ptr = report.method_ptr

		if ( != 0)

		    if ( == 0)
		          = method_ptr.
		        ulong local3 = 0

		        System.Boolean boolean = .Get()

		        if (boolean != False)

		            .set_Item()
		        endif
                
		        this. = local3
		        return this
		    endif
            
		    ulong local6 = 0
		    this. = local6
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportingAPI
	System.Void ReturnSnapshot(StunMetrics.DataId listenerId, StunMetrics.DataId snapshotId)
		StunMetrics.Core.MetricRegistry _Registry = this._Registry

		if (_Registry.Config != 0)

		    if (_Registry._Destroyed == False)
		        StunMetrics.Core.MetricPool dataPool = _Registry.DataPool
		        StunMetrics.Reporting.ReportingPool Reporting = dataPool.<Reporting>k__BackingField
		        System.Byte generation = snapshotId.Generation
		        System.Byte generation2 = listenerId.Generation

		        Reporting.ReturnSnapshot()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportingAPI
	System.Void TriggerManualSnapshot()
		StunMetrics.Core.MetricRegistry _Registry = this._Registry

		if (_Registry.Config != 0)

		    if (_Registry._Destroyed == False)
		        StunMetrics.Core.MetricPool dataPool = _Registry.DataPool
		        StunMetrics.Reporting.ReportingPool Reporting = dataPool.<Reporting>k__BackingField

		        Reporting.ProduceSnapshot()
		        return
		    endif
            
		    return
		    throw new System.NullReferenceException()


