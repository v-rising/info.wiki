Type: SessionDetailsAttributeInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsAttributeInternal
	Epic.OnlineServices.Sessions.AttributeData get_Data()
		System.IntPtr m_Data = this.m_Data

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.AttributeDataInternal, Epic.OnlineServices.Sessions.AttributeData>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsAttributeInternal
	System.Void set_Data(Epic.OnlineServices.Sessions.AttributeData value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.AttributeDataInternal, Epic.OnlineServices.Sessions.AttributeData>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsAttributeInternal
	Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType get_AdvertisementType()
		Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType m_AdvertisementType = this.m_AdvertisementType
		return m_AdvertisementType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsAttributeInternal
	System.Void set_AdvertisementType(Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType value)
		this.m_AdvertisementType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsAttributeInternal
	System.Void Set(Epic.OnlineServices.Sessions.SessionDetailsAttribute other)

		if (other != 0)
		    Epic.OnlineServices.Sessions.AttributeData Data = other.<Data>k__BackingField

		    this.Data = Data
		    Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType AdvertisementType = other.<AdvertisementType>k__BackingField
		    this.m_AdvertisementType = AdvertisementType
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsAttributeInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_Data()
		          = other.
		        this.m_AdvertisementType = local2
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsAttributeInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


