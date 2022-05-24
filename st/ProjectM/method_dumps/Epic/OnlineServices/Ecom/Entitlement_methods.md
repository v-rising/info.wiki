Type: Entitlement


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.String get_EntitlementName()
		System.String EntitlementName = this.<EntitlementName>k__BackingField
		return EntitlementName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.Void set_EntitlementName(System.String value)
		this.<EntitlementName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.String get_EntitlementId()
		System.String EntitlementId = this.<EntitlementId>k__BackingField
		return EntitlementId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.Void set_EntitlementId(System.String value)
		this.<EntitlementId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.String get_CatalogItemId()
		System.String CatalogItemId = this.<CatalogItemId>k__BackingField
		return CatalogItemId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.Void set_CatalogItemId(System.String value)
		this.<CatalogItemId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.Int32 get_ServerIndex()
		System.Int32 ServerIndex = this.<ServerIndex>k__BackingField
		return ServerIndex



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.Void set_ServerIndex(System.Int32 value)
		this.<ServerIndex>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.Boolean get_Redeemed()
		System.Boolean Redeemed = this.<Redeemed>k__BackingField
		return Redeemed



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.Void set_Redeemed(System.Boolean value)
		this.<Redeemed>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.Int64 get_EndTimestamp()
		System.Int64 EndTimestamp = this.<EndTimestamp>k__BackingField
		return EndTimestamp



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.Void set_EndTimestamp(System.Int64 value)
		this.<EndTimestamp>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Ecom.EntitlementInternal> other)

		if ( != 0)

		    T value = .Value
		      = .
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<EntitlementName>k__BackingField = other

		    T value2 = .Value
		      = .
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<EntitlementId>k__BackingField = other

		    T value3 = .Value
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<CatalogItemId>k__BackingField = other

		    T value4 = .Value
		      = .

		    T value5 = .Value
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Redeemed>k__BackingField = boolean4

		    T value6 = .Value
		      = .
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184A36F23
            endif
		endif
        

		this.Set()
		return

		INSN_184A36F23:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Entitlement
	System.Void .ctor()

		base..ctor()
		return


