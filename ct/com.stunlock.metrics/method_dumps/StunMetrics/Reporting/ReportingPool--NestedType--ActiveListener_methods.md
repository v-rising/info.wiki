Type: ActiveListener


	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportingPool/ActiveListener
	System.Void .ctor(StunMetrics.DataId listenerId, StunMetrics.DataId snapshotId)
		System.Byte generation = listenerId.Generation
		this. = generation
		System.Byte generation2 = snapshotId.Generation
		this.SnapshotId.Generation = generation2
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportingPool/ActiveListener
	System.Boolean Equals(StunMetrics.Reporting.ReportingPool/ActiveListener other)
		System.Byte generation = this.SnapshotId.Generation

		if (constant3 == constant2)
		    System.Byte generation2 = this.SnapshotId.Generation

		    if ( == generation2)
		          = this.

		        if (this == constant5)
		              = this.
		            System.Boolean local7 =  == constant5
		            return local7
		        endif
                
		        ulong local8 = 0
		        return local8



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportingPool/ActiveListener
	System.Int32 GetHashCode()
		System.Byte generation = this.SnapshotId.Generation
		  = this.
		return generation


