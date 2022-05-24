Type: AcknowledgeEventIdOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.AcknowledgeEventIdOptionsInternal
	System.Void set_UiEventId(System.UInt64 value)
		this.m_UiEventId = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.AcknowledgeEventIdOptionsInternal
	System.Void set_Result(Epic.OnlineServices.Result value)
		this.m_Result = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.AcknowledgeEventIdOptionsInternal
	System.Void Set(Epic.OnlineServices.UI.AcknowledgeEventIdOptions other)

		if (other != 0)
		    System.UInt64 UiEventId = other.<UiEventId>k__BackingField
		    this.m_UiEventId = UiEventId
		    Epic.OnlineServices.Result Result = other.<Result>k__BackingField
		    this.m_Result = Result
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.AcknowledgeEventIdOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_UiEventId = local2
		          = other.
		        this.m_Result = local2
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.AcknowledgeEventIdOptionsInternal
	System.Void Dispose()


