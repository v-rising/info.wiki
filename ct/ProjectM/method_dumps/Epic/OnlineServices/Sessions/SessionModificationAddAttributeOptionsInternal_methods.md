Type: SessionModificationAddAttributeOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptionsInternal
	System.Void set_SessionAttribute(Epic.OnlineServices.Sessions.AttributeData value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.AttributeDataInternal, Epic.OnlineServices.Sessions.AttributeData>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptionsInternal
	System.Void set_AdvertisementType(Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType value)
		this.m_AdvertisementType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptionsInternal
	System.Void Set(Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions other)

		if (other != 0)
		    Epic.OnlineServices.Sessions.AttributeData SessionAttribute = other.<SessionAttribute>k__BackingField

		    this.SessionAttribute = SessionAttribute
		    Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType AdvertisementType = other.<AdvertisementType>k__BackingField
		    this.m_AdvertisementType = AdvertisementType
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_SessionAttribute()
		          = other.
		        this.m_AdvertisementType = local2
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


