Type: ItemOwnershipInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.ItemOwnershipInternal
	System.String get_Id()
		System.IntPtr m_Id = this.m_Id

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.ItemOwnershipInternal
	System.Void set_Id(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.ItemOwnershipInternal
	Epic.OnlineServices.Ecom.OwnershipStatus get_OwnershipStatus()
		Epic.OnlineServices.Ecom.OwnershipStatus m_OwnershipStatus = this.m_OwnershipStatus
		return m_OwnershipStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.ItemOwnershipInternal
	System.Void set_OwnershipStatus(Epic.OnlineServices.Ecom.OwnershipStatus value)
		this.m_OwnershipStatus = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.ItemOwnershipInternal
	System.Void Set(Epic.OnlineServices.Ecom.ItemOwnership other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Ecom.OwnershipStatus OwnershipStatus = other.<OwnershipStatus>k__BackingField
		    this.m_OwnershipStatus = OwnershipStatus
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.ItemOwnershipInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.ItemOwnershipInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


