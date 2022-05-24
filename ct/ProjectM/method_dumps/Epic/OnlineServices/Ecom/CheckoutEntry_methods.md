Type: CheckoutEntry


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutEntry
	System.String get_OfferId()
		System.String OfferId = this.<OfferId>k__BackingField
		return OfferId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutEntry
	System.Void set_OfferId(System.String value)
		this.<OfferId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutEntry
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Ecom.CheckoutEntryInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<OfferId>k__BackingField = local4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutEntry
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1823E3B79
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<OfferId>k__BackingField = CheckoutEntryInternal
		return

		INSN_1823E3B79:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutEntry
	System.Void .ctor()

		base..ctor()
		return


