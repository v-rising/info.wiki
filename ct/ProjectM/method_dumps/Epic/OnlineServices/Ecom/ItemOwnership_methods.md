Type: ItemOwnership


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.ItemOwnership
	System.String get_Id()
		System.String Id = this.<Id>k__BackingField
		return Id



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.ItemOwnership
	System.Void set_Id(System.String value)
		this.<Id>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.ItemOwnership
	Epic.OnlineServices.Ecom.OwnershipStatus get_OwnershipStatus()
		Epic.OnlineServices.Ecom.OwnershipStatus OwnershipStatus = this.<OwnershipStatus>k__BackingField
		return OwnershipStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.ItemOwnership
	System.Void set_OwnershipStatus(Epic.OnlineServices.Ecom.OwnershipStatus value)
		this.<OwnershipStatus>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.ItemOwnership
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Ecom.ItemOwnershipInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Id>k__BackingField = local4

		    T value2 = .Value
		    this.<OwnershipStatus>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.ItemOwnership
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18296BD50
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Id>k__BackingField = ItemOwnershipInternal

		T value2 = .Value
		this.<OwnershipStatus>k__BackingField = value2
		return

		INSN_18296BD50:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.ItemOwnership
	System.Void .ctor()

		base..ctor()
		return


