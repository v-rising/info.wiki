Type: SessionDetailsAttribute


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsAttribute
	Epic.OnlineServices.Sessions.AttributeData get_Data()
		Epic.OnlineServices.Sessions.AttributeData Data = this.<Data>k__BackingField
		return Data



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsAttribute
	System.Void set_Data(Epic.OnlineServices.Sessions.AttributeData value)
		this.<Data>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsAttribute
	Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType get_AdvertisementType()
		Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType AdvertisementType = this.<AdvertisementType>k__BackingField
		return AdvertisementType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsAttribute
	System.Void set_AdvertisementType(Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType value)
		this.<AdvertisementType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsAttribute
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Sessions.SessionDetailsAttributeInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.AttributeDataInternal, Epic.OnlineServices.Sessions.AttributeData>()
		    this.<Data>k__BackingField = local4

		    T value2 = .Value
		    this.<AdvertisementType>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsAttribute
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1848CCF50
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.AttributeDataInternal, Epic.OnlineServices.Sessions.AttributeData>()
		this.<Data>k__BackingField = SessionDetailsAttributeInternal

		T value2 = .Value
		this.<AdvertisementType>k__BackingField = value2
		return

		INSN_1848CCF50:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetailsAttribute
	System.Void .ctor()

		base..ctor()
		return


