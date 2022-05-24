Type: SendPlayerBehaviorReportOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptionsInternal
	System.Void set_ReporterUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptionsInternal
	System.Void set_ReportedUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptionsInternal
	System.Void set_Category(Epic.OnlineServices.Reports.PlayerReportsCategory value)
		this.m_Category = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptionsInternal
	System.Void set_Message(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptionsInternal
	System.Void set_Context(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptionsInternal
	System.Void Set(Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Reports.PlayerReportsCategory Category = other.<Category>k__BackingField
		    this.m_Category = Category

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


