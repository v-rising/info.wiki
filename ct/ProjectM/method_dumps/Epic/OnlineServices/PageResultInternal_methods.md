Type: PageResultInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResultInternal
	System.Int32 get_StartIndex()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResultInternal
	System.Void set_StartIndex(System.Int32 value)
		this.m_StartIndex = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResultInternal
	System.Int32 get_Count()
		System.Int32 m_Count = this.m_Count
		return m_Count



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResultInternal
	System.Void set_Count(System.Int32 value)
		this.m_Count = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResultInternal
	System.Int32 get_TotalCount()
		System.Int32 m_TotalCount = this.m_TotalCount
		return m_TotalCount



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResultInternal
	System.Void set_TotalCount(System.Int32 value)
		this.m_TotalCount = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResultInternal
	System.Void Set(Epic.OnlineServices.PageResult other)

		if (other != 0)
		    System.Int32 StartIndex = other.<StartIndex>k__BackingField
		    this.m_StartIndex = StartIndex
		    System.Int32 Count = other.<Count>k__BackingField
		    this.m_Count = Count
		    System.Int32 TotalCount = other.<TotalCount>k__BackingField
		    this.m_TotalCount = TotalCount
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResultInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_StartIndex = local2
		          = other.
		        this.m_Count = local2
		          = other.
		        this.m_TotalCount = local2
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResultInternal
	System.Void Dispose()


