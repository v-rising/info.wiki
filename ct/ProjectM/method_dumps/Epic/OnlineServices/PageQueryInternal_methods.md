Type: PageQueryInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageQueryInternal
	System.Int32 get_StartIndex()
		System.Int32 m_StartIndex = this.m_StartIndex
		return m_StartIndex



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageQueryInternal
	System.Void set_StartIndex(System.Int32 value)
		this.m_StartIndex = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageQueryInternal
	System.Int32 get_MaxCount()
		System.Int32 m_MaxCount = this.m_MaxCount
		return m_MaxCount



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageQueryInternal
	System.Void set_MaxCount(System.Int32 value)
		this.m_MaxCount = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageQueryInternal
	System.Void Set(Epic.OnlineServices.PageQuery other)

		if (other != 0)
		    System.Int32 StartIndex = other.<StartIndex>k__BackingField
		    this.m_StartIndex = StartIndex
		    System.Int32 MaxCount = other.<MaxCount>k__BackingField
		    this.m_MaxCount = MaxCount
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageQueryInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_StartIndex = local2
		          = other.
		        this.m_MaxCount = local2
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageQueryInternal
	System.Void Dispose()


